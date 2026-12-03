# AOT 编码红线（动手前过一遍）

> 本文是 [`../README.md`](../README.md) 的延伸，逐条展开那 13 条编码红线。
> 速查表在 README 里，这里讲每一条的根因、症状和写法。

AOT 编译不是解释执行，**PHP 的宽松语义在这里会失效**。以下 13 条全是实测过的，
违反的后果从编译失败到"静默不干活"都有。为什么 AOT 和解释执行不一样，见 TypeServer 的
[`guide/08-aot-types.md`](https://github.com/hhr0815hhr/TypeServer/blob/main/docs/guide/08-aot-types.md)。

## 1. 不用 `mixed` 类型声明

不是性能问题（实测 `mixed` 与 `string` 无差异），是**类型安全**：

- `mixed` 等于放弃编译期检查：`$gw->send($fd, $id, $x)` 传错东西没人拦
- 消息体只可能是三种形态，写 `string|array|object` 就把约定变成了签名
- 配置值来自 JSON，就该是 `string|int|float|bool|array`

`tsf lint` 会拦，可以直接挂 CI。

## 2. 回调的形参个数必须精确匹配

```php
// 错：注册成功、返回 timerId，但一次都不触发，没有任何报错
\Swoole\Timer::tick(1000, function (): void { ... });

// 对：
\Swoole\Timer::tick(1000, function (int $timerId): void { ... });
```

根因：AOT 对闭包实参个数是**严格**的（PHP 忽略多余实参，AOT 抛 `ArgumentCountError`），
而 Swoole 固定按自己的参数个数调回调，异常被事件循环吞掉就成了"注册成功、一次不触发"。

**凡注册给框架或 Swoole 的回调，形参必须精确匹配。**

## 3. 不要直接 `switch` 对象属性

```php
switch ($m->msgId) { ... }   // 编译期报 cannot convert 'php::Variant' to 'php::Int'
```

AOT 生成 `php::Int tmp = m.attr(...)`，而属性访问返回 `php::Variant`，没有隐式转换。

```php
$msgId = $m->msgId;          // 先落成局部变量
switch ($msgId) { ... }
```

**规律**：任何要求具体类型的表达式，都不要直接喂属性访问——
`switch` / `intdiv` / 数学运算 / 字符串函数都可能踩。

同一规律的运行期版本：`filemtime($this->path)` 这类"内置函数直接吃属性"，编译期不报错，
跑到那一行才报 `Argument #1 ($filename) not passed`。看起来像"参数没传"，
其实是编译成了不传参的调用。

## 4. 闭包必须显式 `use`，嵌套的更要检查

PHP 闭包不会自动捕获外层变量。解释执行时漏 `use` 只是一条 `Undefined variable` 的 warning，
**AOT 直接当编译错误**：

```
main.cc:192:52: error: 'server' is not captured
```

最容易漏的是嵌套闭包——内层也要 `use`。

## 5. 闭包的引用参数不会写回

```php
$dec = function (string $buf, int &$consumed): ?array { $consumed = 24; return [...]; };
$frame = $dec($buf, $consumed);   // $consumed 仍然是 0
```

会打一条 Warning（`must be passed by reference, value given`），但程序继续跑、结果错。
日志级别一过滤就和静默没差别。

后果很隐蔽：循环里 `substr($buf, 0)` → 同一帧被反复解析上千次 →
**延迟从 0.2 ms 涨到 111 ms，但吞吐看起来还行**（重复劳动也算进度）。

**框架的做法**：需要"输出参数"的地方一律改成返回值携带。解码器返回
`[msgId, flags, body, consumed]`，而不是用引用参数回传消费长度。

## 6. 不用运行时反射做装配

AOT 需要编译期确定的类型图。所以本框架**不做容器**：依赖一律从构造函数显式传入。

## 7. 不要依赖"改 PHP 文件即生效"

`embedded-files` 的运行时 `require` 从**构建期生成的 opcode 表**加载，改磁盘文件不生效；
`eval()` 与动态 `include` 对 AOT 不可用。

**热更只有三条路**：配置数据（运行期读文件）、内嵌 PHP 脚本（`pkg/script`）、滚动重启。
配置热更必须用 `TSF\Kernel\FileLoader`（内部做 `opcache_invalidate`）。

## 8. 全局作用域不能有可执行语句

单个文件的入口约定是「定义 `main()`，编译器自动调用」，**不要自己在末尾写 `main();`**：

```
Fatal error: All execution code must be within a function, found stray code in main.php:143
```

AOT 的全局作用域只接受声明（class / function / use / const），任何控制流、赋值、
函数调用都不行。所以「把第三方库塞进 `sources`」的第一个拦路虎往往不是语法特性，
而是这些库入口文件里那些习惯性的全局代码（`vendor/autoload.php` 顶层有 `if` 就报）。

## 9. 基准必须走 `tsf build`，手写 `project.yml` 会漏 `-O2`

这是最严重的一次测量事故：手写 `project.yml` 只写了 `sources:`，忘了 `cxx-flags: -O2`，
**所有基准都跑在 -O0 上**，数据全线偏低约一倍：

| 指标 | `-O0`（错） | `-O2`（对） |
|:--|:--:|:--:|
| 单服务吞吐 | 510k msg/s | **1,144k** |
| 单条消息成本 | 1,959 ns | **874 ns** |
| 200 实体单帧 | 176 µs | **67 µs** |
| AOI 格内移动 | 940 ns | **322 ns** |

更糟的是"是否达标"的判断也错了——吞吐本来早就过了 50 万，却花半轮去优化一件已达标的事。

## 10. `max_conn` 会被 `ulimit -n` 静默截断

Swoole 实际上限是 `min(max_conn, SwooleG.max_sockets)`，而 `max_sockets` 来自进程的 fd 软限制。
超过时只打一行 warning 就继续跑：

```
WARNING Server::set_max_connection(): max_connection is exceed the maximum value, it's reset to 10240
```

**配了 2 万，实际只能接 1 万**，服务不报错。压测脚本与生产部署都要设：

```ini
LimitNOFILE=65535          # systemd
```
```yaml
ulimits: { nofile: { soft: 65535, hard: 65535 } }   # docker-compose
```

经验值：`nofile ≥ max_conn + 连接数 × 0.1 + 128`。
框架的 `Server::ensureFdLimit()` 会在 `start()` 时读 `/proc/self/limits` 并给出实际可用连接数。

## 11. 连接数到 8,000 就 OOM，但 RSS 只有 80 MB

现象极具误导性：报 `Allowed memory size exhausted`，但 RSS 只有 80 MB，
而且 7,000 连接正常、8,100 必崩——悬崖式，不像泄漏。

根因是两件事叠加：

1. Swoole reactor 线程为每个连接预留缓冲，**计入 PHP 的 `memory_limit`**，
   但预留页不触碰 → 记账约 64 KB / 连接，RSS 只有约 5 KB / 连接
2. `php85` 是 **ZTS 版本**，`memory_limit` 是**每线程**的。
   单 reactor 时所有连接记在一个线程账上 → `512MB ÷ 64KB = 8192`

**指纹**：崩溃点与某个配置量成整数关系时，先怀疑记账口径。

框架的 `Server::ensureMemoryLimit()` 会按 `max_conn` 自动抬高（96 KB / 连接 + 256 MB 基础）。
抬高后 2 万连接在 2G 上限下跑通，RSS 峰值 144 MB——这个需求是**虚拟的**。

## 12. 静态调用的返回值不要链式下钻

```php
// 内层返回 mixed、外层要求标量时容易踩类型校验
Logger::levelFromName(Config::getString("log.level"));
```

稳妥写法是先赋给中间变量再做转换。同理，嵌套的 `array<string, mixed>` 结构尽量在边界处
转成强类型对象，不要在多处反复下钻。

## 13. 测试必须能独立于时序通过

原来的拆包测试用"读一块 ≤64KB、解出第一帧就返回"，两帧一起到达时会丢第二帧。
它对慢实现能过，换成原生版立刻失败。

**判据**：如果某个测试只在慢实现上通过，它就是在依赖时序，不是真通过。
