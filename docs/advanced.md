# 进阶专题（用到时再看）

> 本文是 [`../README.md`](../README.md) 的延伸：跨节点通道、状态交接、事件日志检查点、指标导出。
> 四块都是「核心概念之外、用到才需要懂」的内容。文中的数字都是实测的，测量方法见
> TypeServer 仓库的 `docs/FRAMEWORK-TASK.md`。

## 跨节点通道（Cluster）

同机多进程用 unix socket，跨机用 TCP，**API 完全一样**：

```php
// 同机（默认）：裸路径或 unix:// 都行
$c = new Cluster(1, "/tmp/node1.sock", null, "shared-secret");
$c->listen();

// 跨机：tcp://host:port
$c = new Cluster(1, "tcp://0.0.0.0:9100", null, "shared-secret");
$c->listen();
$c->connect(2, "tcp://10.0.0.12:9100");
```

每条连接先握手，校验三件事：**对方是谁**（hello 里的节点号）、**协议是否一致**（codec 名）、
**密钥对不对**（sha256-HMAC，密钥不走线上）。任一项不过就断开并记 `hs_fail`，日志里带原因
（`bad-magic` / `bad-mac` / `codec-mismatch:json!=raw` / `node-is-self` / `dup`）——
这几个原因的处理方式完全不同，只记数不记原因等于没记。

**"连上了"不等于"能用了"**：握手没完成时 `hasPeer()` 为 false、`drain()` 返回空，
消息只会排在写缓冲里。"连接建立"和"可投递"是两个状态，别混。链路断了由 `watchPeer()` 自动重连。

三条边界：

1. **只校验不加密。** 载荷仍是明文，能监听链路的人照样能看。跨不可信网络要走隧道。
2. `secret` 为空时只校验结构不校验 mac——只适合单机调试。
3. **节点目录**：单机用 `Discovery\FileRegistry`（读本地目录），跨机用 `pkg/registry` 的
   `RedisRegistry`：

```php
$reg = new TSF\Registry\RedisRegistry("127.0.0.1", 6379, "", 0, 3000, "tsf");
$reg->connect();
$reg->register(new NodeInfo(1, "tcp://10.0.0.11:9100", "raw", ["region" => "hz"]));
$reg->heartbeat(1);                      // 每秒一次，TTL 3s 到期即判定死亡
$alive = $reg->alive();                  // 跨机的节点目录
```

> `pkg/registry` **不用 php-redis 扩展**，自带一个只够注册表用的 RESP 客户端
> （`stream_socket_*`，和 Cluster 是同一批原语），少一个部署依赖。
> 代价是**同步阻塞**：一次命令一个往返。跨机部署要开协程模式，否则一个慢 Redis 会挡住整个 worker。
> 要通用的 Redis 用法（pipeline、重连）用 `pkg/redis`，那一个才是扩展的薄包装。

## 状态交接（handoff）

`Shard\Ring` 只回答"这个 key 该归谁"，**不搬数据**。扩缩容、故障摘除、负载再平衡
真正缺的是后半步：归属变了，状态还在老节点上。`pkg/handoff` 补这一段：

```php
$h = new Handoff($nodeId, $entry, new ClusterTransport($cluster), 3000);

// 目标侧：装状态，返回 false 表示拒绝（版本冲突 / 容量满 / 校验不过）
$h->onInstall(function (string $key, string $state, int $ver): bool { /* ... */ return true; });
// 源侧：交接成功 → 可以删本地了
$h->onCommit(function (string $key, int $ver): void { /* ... */ });
// 源侧：被拒或超时 → **必须**恢复本地服务
$h->onRollback(function (string $key, int $ver, string $why): void { /* ... */ });

$h->begin($targetNode, $targetEntry, "room:1", $version, $stateBytes, nowMs());
$h->expire(nowMs());    // 超时扫描，由调用方周期性驱动（和 FrameLoop 一样）
```

三条不变量（测试就是照它们写的）：**失败必回滚**（交接失败不等于数据丢失）、
**同版本不重复安装**（重发只回 ACK）、**同 key 同时只有一次在飞**。

交接要花一个往返到几秒，这期间打到这个 key 的请求必须有去处——`Gate` 负责挡住并排队：

```php
$g = new Gate();
$g->freeze("room:1", $targetNode, $targetEntry, 256);   // 先冻结，再取快照
$g->submit("room:1", $opBytes);    // 四态：pass / queued / overflow / forward

$h->onCommit(function (string $k, int $v) use ($g) {
    $q = $g->commit($k);           // 队列按原序补交给**新宿主**
});
$h->onRollback(function (string $k, int $v, string $why) use ($g) {
    $q = $g->rollback($k);         // 队列按原序在**本地**重放
});
```

> **顺序不能反：先 `freeze()` 再 `export()` 快照。** 反了就有窗口——快照之后、
> 冻结之前到达的请求既不在快照里也不在队列里，交接完成后凭空消失。
>
> 队列满返回 `overflow`，由调用方明确拒绝；不做静默丢弃，也不做"丢最老的"——
> 那等于悄悄吞掉一次操作，玩家只会觉得"点了没反应"。

要让它在扩容时自动跑，用 `Rebalancer` 把三者串起来（它只做编排：扫差异、限并发、收口结果）：

```php
$rb = new Rebalancer($nodeId, $entry, $handoff, $gate, new RingOwnership($ring), 8);

$rb->onExport(function (string $key): ?string {        // null = 这个 key 现在不能搬
    return $stateOf[$key] ?? null;
});
$rb->onMoved(function (string $key, int $target, array $queued): void {
    // 删本地状态；把 $queued 按原序转发给 $target
});
$rb->onFailed(function (string $key, int $target, string $why): void {
    // 保持本地，闸门已回 OPEN
});

$rb->own("room:1");        // 业务创建时登记，销毁时 disown()
$rb->scan(nowMs());        // 每轮：驱动超时 → 收口结果 → 发起新交接（受 limit 约束）
```

两个容易漏的点：

- **目标侧 `onInstall` 里要 `own($key)`**，否则交接完成后新宿主不把它纳入后续重平衡，
  下次扩容时它就成了"没人管"的孤儿。
- 交接失败会进入退避（默认 1 秒）。没有退避，目标持续拒绝会变成每轮打一次的热循环，
  同一份快照在链路上反复传。

跨机还要一层**归属租约**——Ring 只说明"应该归谁"，不证明"实际是谁在跑"：

```php
// 跨机：Redis 实现（SET NX PX + Lua 校验）
$rb->useLease(new \TSF\Registry\RedisLease("10.0.0.5", 6379, "", 0, "tsf", $nodeId), 30000);

// 单机：进程内实现，没有跨进程互斥能力
$rb->useLease(new MemoryLease($nodeId), 30000);
```

**拿到租约才允许发起交接。** 业务若在两个节点上都 `own()` 了同一个 key（代码 bug，
或上次交接没清理干净），没有租约时两边会同时发起、把同一份状态往两个方向搬——
这是最难恢复的一类数据错乱。

> 续期 / 释放也必须原子（Lua 里比对值），不能只做 `SET XX PX`：租约过期被别人拿走之后，
> 老持有者的续期会把**别人的**锁续上，释放会删掉**别人的**锁。取错了立刻能看出来，
> 续 / 放错了要等下一次事故才暴露。

源侧反悔（典型是租约中途丢了）时撤销这次交接：

```php
if (!$h->abort($key, nowMs())) {
    // 发不出去：只能等 expire() 超时收敛
}
```

撤销不是"本地不认"就完了：目标侧可能已经把状态装进去了，所以会发 `ABORT` 让对方
`onUninstall` 卸掉、回 `ABORTED` 之后源侧才回滚。

> 目标侧**必须**实现 `onUninstall`，否则撤销只是源侧不认、目标侧那份还在——
> 数据分家比不撤销更糟。
>
> 目标侧还会记一条墓碑（`key → 被撤销的最大版本`）：`ABORT` 和 `MIGRATE` 是两条独立
> 链路，可能乱序；没有墓碑的话，迟到的 `MIGRATE` 会把状态又装回去。

> 协议号必须落在 `0..65535`：跨节点包的 msgId 只有 2 字节，超了会被静默截断
> ——发送端正常、接收端"没收到"、两端日志都干净。`Packet::encode()` 现在会直接抛错。

交接还要核对**状态版本**（和 `Snapshot\Schema` 的 `current` 对齐）：

```php
$h = new Handoff($nodeId, $entry, new ClusterTransport($cluster), 3000, 8);  // 本节点认识 v8
```

- 目标比自己**旧** → 拒绝，源侧保留状态（`onRollback` 的 `why="version"`）
- 目标比自己**新** → 放行，目标用 `Schema` 把旧状态迁上去（这正是升级路径）

不加这一层的话，滚动升级会出现"交接成功但对方读不懂"：源侧以为交出去了，
目标侧拿到半坏数据，**两边都没有完整的一份**。

## 事件日志的检查点

`EventLog` 只追加，恢复 = 从头重放。跑三个月的账本可能是几十万条事件，
每次启动都重算一遍确定的历史——恢复时间随日志长度线性增长。

`Checkpoint` 把"折叠后的状态"和"折到哪一条"一起落盘，恢复变成「读检查点 + 重放尾巴」：

```php
$cp = new Checkpoint("/data/settle/ledger.ckpt");

// 启动：有检查点就从它之后重放，没有就从头
if ($cp->load()) {
    $ledger->restore($cp->state());
    $ledger->replayFrom($cp->seq() + 1);
} else {
    $ledger->replayFrom(1);          // 慢，但正确
}

// 运行中：每折 N 条压一次，顺手把老日志截掉
$cp->saveAndPrune($log, $log->lastSeq(), $ledger->export());
```

**顺序不能反：先写检查点，再截断日志。** 反过来的话，进程崩在两步之间时唯一的旧状态
副本已经被删了——这是不可恢复的数据丢失。`saveAndPrune()` 把这个顺序固化在 API 里，
单独调 `truncate()` 是危险动作。

检查点写失败（磁盘满 / 权限）时 `saveAndPrune()` 返回 `-1` 且**不截断**：宁可日志涨着，
也不能在没有退路的情况下删历史。

> 文件带 crc32 校验，被外部改坏时拒绝加载、退回从头重放。**读一个坏检查点比不读更危险**：
> 它会把错误的余额当成起点，而日志里对不上的部分已经被截掉了。
>
> 实测（3 万条事件）：全量重放 81 ms，检查点 + 尾巴 1.9 ms。

另外两条：

- **一个日志文件只能有一个写入进程。** 多进程时按节点分文件，读侧用 `MergedLog` 归并。
- `replay()` 返回全量数组，几十万条事件就是几百 MB 内存。大日志要配合检查点截断，
  或者别在内存里全量重放。

## 指标导出（Prometheus）

`Metrics::inc / gauge / observe` 走热路径，`Metrics::table()` 给人看，抓取给机器看：

```php
// 一行接上（pkg/http）
\TSF\Http\MetricsRoute::register($app, "/metrics");

// 或者只要文本，自己塞进任何响应 / 文件
$txt = \TSF\Metrics\Prometheus::render();
```

| 埋点 | 导出成 |
|:--|:--|
| `Metrics::inc("room.created")` | `room_created 3` + `# TYPE ... counter` |
| `Metrics::gauge("room.online", 7.5)` | `room_online 7.5` + `gauge` |
| `Metrics::observe("net.rtt.us", 900)` | `summary` + `{quantile="0.5/0.9/0.99"}` + `_sum` + `_count` |

三个必须知道的点：

- **直方图导出成 `summary` 而不是 `histogram`**：`Histogram` 只存分位数，没有桶边界；
  硬造 `le` 等于编数据。代价是 summary 的分位数**不能跨实例聚合**。
- **名字里的点会被换成下划线**（`room.created` → `room_created`）。抓取端只认
  `[a-zA-Z0-9_:]`，违规时是**整批 400**——一个名字写错，整个进程的指标全丢。
- **`/metrics` 要挂内网**：它会暴露在线人数、结算金额、进程内存。
