# TSF — TypePHP Server Framework

[![CI](https://github.com/hhr0815hhr/tsf/actions/workflows/ci.yml/badge.svg)](https://github.com/hhr0815hhr/tsf/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/hhr0815hhr/tsf?include_prereleases)](https://github.com/hhr0815hhr/tsf/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

用 PHP 写游戏服务器，由 TypePHP **AOT（Ahead-of-Time）编译**成原生可执行文件，用来替代「C++ + Lua」。

```
客户端 ──TCP/WS──> Gateway ──> Service（业务）──> pkg/db、pkg/redis、pkg/mail ...
                     │                │
                分帧+鉴权+心跳    Scheduler 调度
```

换来的东西只有一句：**性能接近原生，写法还是 PHP**。
付出的代价也只有一句：**编译之后改不了运行中的代码**。不停服的改动只有三条路：
配置表热更、内嵌 PHP 脚本（`pkg/script`）、滚动重启。

## 现在处在什么阶段

| 项 | 状态 |
|:--|:--|
| 版本 | **v1.0.0-rc.3**（1.0 的候选版，**不建议上生产**） |
| 为什么还是候选版 | 没有做过 24 小时以上的长跑，也没有真实流量；公开 API 的稳定性分级还没定 |
| 变更记录 | [CHANGELOG.md](CHANGELOG.md)（本文件）· [Releases](https://github.com/hhr0815hhr/tsf/releases) |
| 验证过的环境 | **只有 Linux / WSL**。Windows、macOS 没测过 |
| 可选包 | `pkg/` 下都是可选依赖，核心不引用它们 |

候选版期间 `composer require` 要显式写 `@rc`：默认的 `minimum-stability` 不装预发布版。

## 安装

**前置条件：Linux、PHP 8.5 线程安全版（ZTS）、swoole 6、一个 C++ 编译器。**

- **为什么必须 Linux**：传输层是 `new \Swoole\Server(...)`，Swoole 的 Windows 版不提供它；
  AOT 产物要链接 `libphpx.so`（Linux ELF）；实现依赖 `posix_getpid()`、`/proc/self/limits` 这些 POSIX 接口。
  在 Windows 上**编辑**代码没问题，构建和运行放到 WSL2 里。
- **为什么必须 ZTS**：AOT 运行时（phpx）用线程承载 worker，每个线程一份 PHP 请求上下文。
  8.4 及以下会被 composer 拒绝；非线程安全版能装上，但会在链接期报一堆和版本无关的错误。

```bash
# 1) 框架 + tsf 命令
composer require "hhr0815hhr/tsf:@rc"

# 2) 编译器（typephp，约 42MB）——composer 装不了它
curl -fsSL https://raw.githubusercontent.com/hhr0815hhr/TypeServer/main/scripts/install-toolchain.sh | bash

# 3) 自检：逐项检查，缺什么直接给修复命令
./vendor/bin/tsf doctor

# 4) 只在用到脚本热更（pkg/script）时：现编它的运行时
bash vendor/hhr0815hhr/tsf/ext/interp/build.sh
```

说明：

- **编译器有自己的版本号**，发布在独立的 `toolchain-x.y.z` tag 下，和框架版本不绑定。
  离线或内网环境用 TypeServer 的 `scripts/package-toolchain.sh` 自己打一个，
  再按 `TSF_TOOLCHAIN_URL=file:///path/to/pkg.tar.gz bash scripts/install-toolchain.sh` 安装。
- `tsf` 默认找 `~/.tsf/toolchain/typephp/bin/tpc.php` 和 PATH 里名为 `php85` 的 PHP。
  位置不同就用 `TPC=<tpc.php 路径>`、`TSF_PHP=<php 可执行文件>` 指过去。
- `tsf doctor` 检查：PHP 版本 + ZTS、swoole、phpx 运行时、tpc、编译用 PHP、php-config 版本一致性、C++ 编译器。

### 或者用 Docker

镜像里 PHP、swoole、编译器、phpx、phpredis 都已装好，省掉上面这一套：

```bash
docker build -f docker/Dockerfile -t tsf:latest .

docker run --rm -v "$PWD":/app -w /app tsf:latest composer require "hhr0815hhr/tsf:@rc"
docker run --rm -v "$PWD":/app -w /app tsf:latest tsf build .
docker run --rm -p 9001:9001 -v "$PWD":/app -w /app tsf:latest ./my-server
```

镜像**不预置框架代码**，工程靠 `-v` 挂进来。详细用法和构建期的坑见 [`docker/README.md`](docker/README.md)。

## 30 秒跑起来

```bash
tsf new my-server              # 生成工程（默认 9001 端口）
cd my-server && tsf serve .    # 编译并启动
php85 client.php 9001          # 另开终端验证
```

全部命令：

| 命令 | 作用 |
|:--|:--|
| `tsf new <名字>` | 生成工程。`.` 表示在当前目录生成；`--layout=layered` 生成分层骨架（Protocol / Domain / App / Infra） |
| `tsf list` · `tsf add` / `tsf remove <包>` | 查看可选包 · 启用 / 移除 |
| `tsf build [dir]` | 编译（生成 `project.yml` 并调 `tpc`） |
| `tsf serve [dir]` | 编译并启动 |
| `tsf watch [dir]` | 开发模式：改了构建输入自动重编重启，改一行到看到效果约两秒 |
| `tsf lint [dir]` | 结构检查：禁 `mixed`、命名空间与目录一致、核心不依赖 pkg。违反返回非 0，可挂 CI |
| `tsf proto build [dir]` | `.proto` → `gen/Proto/*.php`（消息类 + 编解码） |
| `tsf config build [dir]` · `tsf config check [dir]` | 配置表：xlsx → 强类型代码 + 二进制（改数值不用重编）· 只校验不导出 |
| `tsf migrate` · `tsf migrate-status` | 数据库迁移。**迁移是部署步骤，不是启动步骤** |
| `tsf mem [关键字]` | 看正在运行的 tsf 进程占了多少内存 |
| `tsf doctor` | 环境自检 |
| `tsf verify` · `tsf test` | 回归套件。**套件在 TypeServer 仓库里**，本包单独装出来时这两个命令跑不了东西 |

`tsf watch` 监听的是**构建输入**：`project.yml` 的 `sources` 里列的目录——`src/`、`gen/`、包目录、框架源码。

## 能力一览

三层：框架本体（编进产物）、可选功能包（按需启用）、`tsf` 命令（见上表）。

### 框架本体（`src/`）

| 模块 | 内容 |
|:--|:--|
| `Kernel` | `Bootstrap` 启动装配、`AppConfig`、`Logger` 与 `LogFile`（日志轮转 + 多通道）、`CrashDump`（崩溃现场落盘）、`FileLoader`（配置与脚本加载，处理 opcache 失效） |
| `Transport` | TCP / WebSocket，分帧在传输层做；TLS 由 `ssl_cert_file` + `ssl_key_file` 配置打开 |
| `Protocol` | 分帧 + 载荷两层独立可换（`native` / `header` × `raw` / `json` / `msgpack` / `protobuf`） |
| `Gateway` | 鉴权 `TokenAuth`（签发、过期、作废、多密钥轮换）、`RateLimiter`（未登录流量按来源限流）、登录时限与失败封禁、心跳、`Session` 会话与断线保留 |
| `Service` | `Scheduler` 单进程调度：`spawnOf`、`deliver`、`self`、`interval`、`every`、信箱上限、调度时间片与 tick 预算；`IdAllocator` 服务 id 分配（到顶回绕） |
| `Timer` | `Timers` 时间轮、`Cron`（5 字段或 6 字段含秒，支持 `*/n`、`a-b/n`、`n/n`） |
| `Rpc` · `Shard` | 跨进程调用（超时、并发、载荷版本协商、对端是旧二进制时自动降级）· `Ring` 分片路由与 `Router` 跨服路由（节点过期不发） |
| `Cluster` · `Discovery` · `Breaker` | 跨节点通道（握手校验身份）· 服务发现（`FileRegistry` 单机、`Membership` 注册表与 `watchPeer` 联动、`LocalNode` 心跳）· `CircuitBreaker` 熔断 |
| `Config` | 配置表读取 `Reader` + 热更监听 `Watcher` |
| `Gm` | 管理接口 `Server`（HTTP 端点、一人一个 token、请求体上限）、异步任务表 `Task`、审计 |
| `Metrics` | 指标埋点、`Histogram`、`Prometheus` 文本导出；`tsf_scheduler_*` 等内置指标自动导出 |
| `Proto` | protobuf 运行时（`Reader` / `Wire` / `Message`） |

### 可选功能包（`pkg/`）

| 包 | 内容 |
|:--|:--|
| `db` | `Repo`（声明式实体）+ `Db`（事务 / 分片）+ 三种驱动（sqlite / mysql / pgsql） |
| `redis` | `Client`（`\Redis` 的薄包装：重连、pipeline，不做 ORM）+ `Lock`（分布式锁：持有者校验、续期、过期） |
| `mail` | 站内信：发信 / 列表 / 已读 / 领取 / 过期清理，领取幂等 |
| `schedule` | 定时任务（cron + 延迟 + 周期） |
| `room` · `match` · `fsm` · `aoi` | 玩法层：房间、匹配、状态机、视野。命中判定用 `Scene::around()` 按半径查，`viewOf()` 只回答"我能看到谁" |
| `entity` · `snapshot` | 实体管理 · 状态快照与状态版本迁移链 |
| `frameloop` | 固定帧循环（10Hz / 20Hz 玩法） |
| `eventlog` | 事件日志（金币结算等）+ 检查点 `Checkpoint` + 多节点归并 `MergedLog` |
| `script` | 脚本热更（运行时是 `ext/interp` 扩展，源码随本包分发）。替 Lua 用 |
| `http` | HTTP 路由（登录服 / Web API）+ 出站客户端 `Client`（失败不抛异常、默认不读环境代理） |
| `handoff` | 单键状态交接：扩缩容、故障摘除时把状态从一台搬到另一台（三消息 + 超时回滚 + 幂等） |
| `registry` | Redis 版节点注册表 + 归属租约（跨机服务发现）。自带最小 RESP 客户端，不依赖 php-redis 扩展 |

### 目录结构

```
tsf/
├── bin/tsf              命令行入口（PHP CLI）
├── src/                 框架核心（会被编进产物）
│   ├── Kernel/          Bootstrap / AppConfig / Logger / LogFile / CrashDump / FileLoader
│   ├── Transport/       TCP / WebSocket
│   ├── Protocol/        分帧 + 载荷（可换）
│   ├── Gateway/         鉴权 / 限流 / 心跳 / 会话
│   ├── Service/         Scheduler / Message / Mailbox
│   ├── Timer/           时间轮 / 定时器 / Cron
│   ├── Rpc/ Discovery/ Shard/ Cluster/ Breaker/   跨进程与分布式
│   ├── Proto/           protobuf 运行时
│   └── Config/ Gm/ Metrics/
├── pkg/                 功能包（可选，用 project.json 的 packages 启用）
├── tpl/                 脚手架模板
├── tools/               config（xlsx 导出）/ proto（协议生成）
├── docs/                进阶专题、AOT 编码红线（README 只留速查表和入口）
├── CHANGELOG.md         面向 composer 用户的变更记录
├── ext/codec/           原生帧编解码（C++，比 PHP 版快 11~14%）
└── ext/interp/          脚本热更的运行时（C 扩展，源码随包，装机后现编）
```

**约定**：`src/` 编进可执行文件，`pkg/` 按需编入，`tools/` 只在开发机跑（不进产物）。

## 核心概念（动手前必须懂的四条）

### Service = Actor

整个并发模型只有三条规矩，都在 `Service` 基类的注释里：

1. **不共享内存。** 服务之间只能发消息，不能互相持有对象引用。
   直接调用会形成隐式依赖（A 调 B、B 回调 A 就死锁），也没法把一个服务挪到别的进程。
2. **同一服务的处理串行。** `onMessage` 永远不会与自己的另一次执行并发，
   所以服务内部的状态不需要锁——这是它最大的价值。
3. **地址里带节点号**（高 8 位），`deliver()` 对本地 / 远程写法一致，
   拆到多进程不用改业务代码。

**没有 Actor 这个第二概念**：Actor 就是轻量 Service——`spawn` 创建、`kill` 销毁、消息派发。

```php
final class RoomService extends Service
{
    public function onMessage(Message $m): void
    {
        if ($m->msgId === Msg::JOIN) {
            Scheduler::instance()->deliver($m->from, Msg::JOIN_OK, ["room" => $this->addr()], $m->session);
        }
    }
}

$s = Scheduler::instance();
$s->register("room", fn () => new RoomService());
$addr = $s->spawn("room");
$s->deliver($addr, Msg::JOIN, "uid=1001");
$s->tick();      // 或由网络事件循环驱动
```

### 信箱是有界的

每个信箱默认上限 **262144 条**，超限时丢弃**新**消息并计入 `overflow`：

```php
$s->setMailboxLimit(65536);   // 按业务调整
// 超限时 deliver() 返回 false
```

为什么必须有上限：消费慢或消息成环（A 发 B、B 又发 A）时，队列会一路涨到 OOM，
而进程是**被合法代码杀死的**，日志里什么都没有。

丢旧还是丢新？选**丢新的**：积压里的旧消息通常还有业务意义，而新的这条往往来自已经失控的上游。

### 定时器

```php
// 服务内部（$this 是 Service）
$this->timeout(500, Msg::READY_CHECK);              // 0.5s 后投一条
$this->interval(50, Msg::ROOM_TICK);                // 每 50ms 投一条
$this->every("0 5 * * *", Msg::DAILY_RESET);        // 每天 5:00（5 字段）
$this->every("0/10 * * * * *", Msg::TEN_SEC_TICK);  // 每 10 秒（6 字段含秒）
$this->cancelTimer($timerId);
```

- `kill` 会连带撤销该服务名下所有定时器，不用手动清理。
- cron 按墙钟算落点；回调用的是单调时钟。
- `Timer::after` 的回调不传参。

### 帧循环：可变 delta

```php
$this->timerId = $this->interval(50, self::MSG_TICK);   // 每 50ms 投一帧消息
```

每帧的 delta 用**真实经过时间**，不是固定 50：

```php
$delta = $now - $this->lastTickMs;
if ($delta > self::MAX_DELTA_MS) { $delta = self::MAX_DELTA_MS; }   // 上限 200
```

- 固定 50 会漂移：进程每帧多花 2ms，游戏内时间就比真实时间慢 4%。
- 不设上限，卡顿后一次把实体推出去很远，会「瞬移穿墙」。宁可丢掉一段时间。

**为什么不在 `onMessage` 里写 `while(true)` 跑帧**：那样会一直占着调度器，别的房间和网关消息都排不上。
用定时器投消息，每帧之间自然回到调度器。

## 进阶专题（用到时再看）

四块内容各有独立的文档，正文不展开：

| 专题 | 一句话 | 详见 |
|:--|:--|:--|
| 跨节点通道（Cluster） | 同机 unix socket、跨机 TCP，API 一样。握手只校验身份，**不加密**；`watchPeer()` 自动重连 | [`docs/advanced.md`](docs/advanced.md) 第一节 |
| 状态交接（handoff） | 扩缩容、故障摘除时把状态从一台搬到另一台。三条不变量：失败必回滚、同版本不重复安装、同 key 同时只有一次在飞 | 同上，第二节 |
| 事件日志的检查点 | 先写检查点、再截断日志，顺序不能反。`replay()` 是全量载入内存，大日志要配合截断 | 同上，第三节 |
| 指标导出（Prometheus） | 直方图导出成 `summary` 而不是 `histogram`；名字里的点换成下划线；`/metrics` 要挂内网 | 同上，第四节 |

## 最容易卡住的地方

这几条都是"看起来没问题、实际没生效"的类型，排查成本远高于修的成本。

### 1. 编译失败了，但看不到真正的错误

`tsf build` 默认并行编译（4 job），并行池会把 g++ 的 stderr 吞掉，只剩：

```
PHP Fatal error: Uncaught Exception: Compilation failed for: .../main.cc
```

真正的 `error: 'server' is not captured` 看不到。

**现在的行为**：检测到 g++ 阶段失败会自动用 `-j 1` 重试一次并打印完整错误
（已成功的文件命中增量缓存，只重编出错的）。手动方式：

```bash
php85 ~/.tsf/toolchain/typephp/bin/tpc.php project.yml -j 1 -O2
```

只有 **g++ 阶段**的失败才会被吞。PHP → C++ 转换阶段的失败（如
`Fatal error: The variable $a is undefined`）本来就打得很清楚。

### 2. 改了配置文件，进程里不生效

AOT 二进制里的 `include` 会命中 opcache，**不会**因为文件 mtime 变化自动失效，
即使 `opcache.validate_timestamps=On` 也一样。

症状极具误导性：文件监听正常、重载计数在涨、mtime 也变了，但读到的永远是旧值，
而且没有任何报错。重启进程就好了（冷启动时 opcache 是空的），所以容易误判成"缓存没清干净"。

**对策**：不要自己写 `include`，用 `TSF\Kernel\FileLoader`：

```php
$conf = \TSF\Kernel\FileLoader::array(__DIR__ . "/config/skill.php");   // 配置表
$hash = \TSF\Kernel\FileLoader::hash(__DIR__ . "/config/skill.php");    // 内容指纹
$fn   = \TSF\Kernel\FileLoader::closure(__DIR__ . "/hot/activity.php"); // 热更脚本
```

返回 `null` / 空串表示不可用，调用方应当**保留旧数据**而不是清空。

**判"变没变"看内容，不看 mtime**：`filemtime` 只到秒，改一个等长值（`12` → `45`）
连文件大小都不变。这个坑框架里踩过三次（服务发现判活、配置表、`Script::changed()`）。

注意区分：有热更机制的是**配置表和脚本**；进程配置（`config/tsf.json`）改了要重启。

### 3. 想改 `pkg/` 里的源码，改了却被覆盖

`vendor/hhr0815hhr/tsf` 是 composer 装的，直接改会被下一次 `composer update` 覆盖。
接成本地仓库：

```json
{
    "repositories": [
        { "type": "path", "url": "/path/to/tsf", "options": { "symlink": true } }
    ]
}
```

```bash
composer update hhr0815hhr/tsf
ls -la vendor/hhr0815hhr/tsf    # 应该看到 -> /path/to/tsf 的软链
```

如果 `composer update` 说 "Nothing to modify"，说明 lock 里记录的还是旧来源，
需要先删掉软链再 `composer install`。

### 4. 改了框架源码（`tsf/src`、`tsf/pkg`），行为却没变

`tsf watch` 能发现变化、也重编了，但增量构建可能没把框架源码的变更编进去。清掉构建缓存后全量重编：

```bash
rm -rf ~/typephp-src/build/cache   # 或你的 typephp 构建缓存目录
tsf build .                         # 全量重编
```

判断依据：改的是框架源码，而不是自己工程里的文件。清缓存后第一次编译会慢，但比"改了半天发现没生效"划算。

## AOT 编码红线（动手前过一遍）

AOT 编译不是解释执行，**PHP 的宽松语义在这里会失效**。下面 13 条全是实测过的，
违反的后果从编译失败到"静默不干活"都有。每条的根因、症状和写法见
[`docs/aot-rules.md`](docs/aot-rules.md)；为什么 AOT 和解释执行不一样，见 TypeServer 的
[`guide/08-aot-types.md`](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/08-aot-types.md)。

| # | 红线 | 违反了会怎样 |
|:--|:--|:--|
| 1 | 不用 `mixed` 类型声明 | 放弃编译期检查；`tsf lint` 会拦 |
| 2 | 回调的形参个数必须精确匹配 | 注册成功、一次都不触发，没有任何报错 |
| 3 | 不要直接 `switch` 对象属性，先落成局部变量 | 编译期 `cannot convert`；或运行期报"参数没传" |
| 4 | 闭包必须显式 `use`，嵌套的更要检查 | AOT 直接当编译错误 |
| 5 | 闭包的引用参数不会写回，输出用返回值携带 | 只打一条 Warning，程序继续跑、结果错 |
| 6 | 不用运行时反射做装配 | AOT 编不过；依赖从构造函数显式传入 |
| 7 | 不要依赖"改 PHP 文件即生效" | 热更只有三条路：配置数据、`pkg/script`、滚动重启 |
| 8 | 全局作用域不能有可执行语句 | 入口文件写 `main();` 直接报错 |
| 9 | 基准必须走 `tsf build` | 手写 `project.yml` 漏了 `-O2`，数据全线偏低约一倍 |
| 10 | `max_conn` 会被 `ulimit -n` 静默截断 | 配了 2 万实际只接 1 万，不报错 |
| 11 | ZTS 下 `memory_limit` 是每线程的 | 连接数到某个整数点必崩，但 RSS 很小 |
| 12 | 静态调用的返回值不要链式下钻 | 内层返回 `mixed` 时容易踩类型校验 |
| 13 | 测试必须能独立于时序通过 | 只在慢实现上通过的测试，不是真通过 |

## 设计取舍：几件不做的事

这些都是**实测否掉**或**语义上不该做**的，列出来避免重复踩：

| 不做 | 为什么 |
|:--|:--|
| 引入 ECS | 实测比现有 Entity 方案慢 |
| AOI 整帧 1000 人 p99 ≤ 50 µs | 物理下限约 200 µs（遍历 + 拷贝的内存带宽） |
| 快照热增量 | 1 万实体的全量仍在预算内，增量带来的复杂度不值得 |
| RPC 自动重试 | 幂等性只有业务知道，框架替它做决定会出事 |
| 熔断后重路由 | 玩家数据在故障节点上，转过去只会把"明确失败"变成"数据是错的" |
| ORM / 容器 / 反射装配 | AOT 编不过；依赖显式传入 |
| 默认开自动热更 | 生效时机不由任何人决定，还可能读到半成品 |
| 用 `viewOf()` 做命中判定 | 九宫格固定 3×3，技能半径大于格宽时**静默漏判 92.6%**（实测），命中判定要用 `Scene::around()` |
| 用 `Swoole\Thread` 做进程内并行 | 与「服务之间不共享内存、服务内部无锁」直接冲突。并行由 `worker_num` 多进程提供，线程不叠加收益 |

### 一个容易被误读的点：ZTS ≠ 要用线程

框架要求 PHP 8.5 **ZTS**，但这不意味着它用 `Swoole\Thread`——两者不是一回事。

ZTS 是 **phpx（AOT 运行时）的要求**：它用线程承载 worker，每个线程一个 PHP 请求上下文
（`base.cc` 里 `Every worker enters request_init()` + `call_once()` 串行化进程级初始化，
`runtime_request_startup()` 里用 `tsrm_is_main_thread()` 区分主线程）。NTS 没有 TSRM，
多线程同时执行 PHP 会崩，所以链接期就过不去。

而 `Swoole\Thread` 是 **PHP 层的线程 API**（`Thread\Map` / `Queue` 那些共享内存容器），
它解决的是「PHP 代码并行且共享内存」。这个能力 tsf 有意不用：

- actor 的核心价值是**服务内部状态不需要锁**，共享内存会把这个前提推翻
- 「并行」已经由 `worker_num` 的多进程给了；线程只是另一种并行方式，不会叠加收益
- 真要跨 worker 共享大表，`Swoole\Table`（共享内存）比线程合适——它不改并发模型

框架的选择是**每进程一份配置**：几十 MB，换来无锁读取和「改配置只需重启」的简单性。

顺带一条：`worker_num > 1` 是把每个 Service 在每个 worker 里**各复制一份**，状态互不共享，
不是分片。有状态的服务要扩容，起多个进程或多个节点。

**共同点**：多数"优化"是先量了才发现不需要（数字比直觉可靠），少数是语义上不该做。
**结论可能过时，方法不会**——硬件变了、数据量变了，重新量一遍再决定。

## 去哪里看更多

这个 README 只讲"用框架必须知道的"。更细的内容在
[TypeServer 仓库](https://github.com/hhr0815hhr/TypeServer)。

### 教程（14 篇，按顺序读）

| 篇目 | 内容 |
|:--|:--|
| [00 quickstart](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/00-quickstart.md) | 从零到跑通 |
| [01 ingress](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/01-ingress.md) | 接入层：传输 / 协议 / 鉴权 / 限流 |
| [02 service](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/02-service.md) | Service 调度模型、定时器、配置 |
| [03 gameplay](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/03-gameplay.md) | 房间 / 帧循环 / 状态机 / AOI |
| [04 data](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/04-data.md) | db / redis / mail / eventlog / 快照 |
| [05 distributed](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/05-distributed.md) | RPC / 发现 / 分片 / 跨服 / 熔断 |
| [06 ops](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/06-ops.md) | 指标 / GM / 脚本热更 / 工具链 |
| [07 walkthrough](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/07-walkthrough.md) | 端到端实战：一局斗地主 |
| [08 aot-types](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/08-aot-types.md) | AOT 类型契约（上面编码红线的展开） |
| [09 assembly](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/09-assembly.md) | 总装：把零件拼成一个能跑的业务 |
| [10 login-service](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/10-login-service.md) | 登录服：HTTP 和 TCP 怎么分工 |
| [11 http-api](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/11-http-api.md) | HTTP 接口：路由、中间件 |
| [12 hot-reload](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/12-hot-reload.md) | 热更：为什么不用 wasm，而是内嵌 PHP |
| [13 production](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/13-production.md) | 上线：停机、日志、TLS、集群自愈 |
| [14 architecture](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/14-architecture.md) | 工程组织：目录怎么分、分几层 |

### 可跑的示例

| 示例 | 看它学什么 |
|:--|:--|
| [demo-echo](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/demo-echo) | 最小 echo：登录 → 发消息 → 回显 |
| [battle](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/battle) | 战斗最小闭环：AOI + 帧循环 + 配置热更 + GM |
| [duel](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/duel) | 1v1 对战：集群、崩溃恢复、断线重连 |
| [doudizhu](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/doudizhu) | 斗地主：回合制 + 状态机，带网页端 |
| [ddz-hall](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/ddz-hall) | 同样是斗地主，按四层拆分——**分层参考** |
| [idle](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/idle) | 挂机：配置表与存档 |
| [mmo-mini](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/mmo-mini) · [sharded-world](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/sharded-world) | 小 MMO：AOI + 视野广播 · 分片地图 + 跨服路由 |
| [rule-hot](https://github.com/hhr0815hhr/TypeServer/tree/main/demo/rule-hot) | 脚本热更：哪层放 AOT、哪层放脚本，灰度怎么做 |

### 其他

- **[性能基线](https://github.com/hhr0815hhr/TypeServer/tree/main/bench)** —— `bench/` 下每个工程都能单独跑。
  本文和教程里引用的吞吐、延迟数字都出自这里。
- **[热更完整研究记录](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/research/hot-reload.md)**
  —— `ext/interp` 怎么做出来的、边界在哪。
- **[框架开发全过程存档](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/archive/tsf-readme-full.md)**
  —— 各模块的实测数据、测量方法、为什么否掉某些方案（ECS、Open Match、快照增量、RPC 重试……）。
- **[项目 skill](https://github.com/hhr0815hhr/TypeServer/tree/main/.workbuddy/skills/tsf-dev)**
  —— 给 AI 协作者用的操作手册：错误对照表、加功能的三步流程、配置热更与 GM 的规矩。

## 反馈与安全

- **提 Issue / PR**：先读 TypeServer 的 [CONTRIBUTING.md](https://github.com/hhr0815hhr/TypeServer/blob/main/CONTRIBUTING.md)。
  修 bug 的 PR 要带一个**修复之前是红的**回归用例。
- **安全问题**：走 TypeServer 的 [SECURITY.md](https://github.com/hhr0815hhr/TypeServer/blob/main/SECURITY.md) 里的私密渠道。

## 许可证

[MIT](LICENSE)。
