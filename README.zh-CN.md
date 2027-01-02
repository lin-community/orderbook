# orderbook

[English](README.md) | 简体中文

纯 Lin、零依赖、确定性整数 tick L2/L3 金融撮合引擎核心库。

- **100% 纯 Lin（`[pure]`）与零浮点**：零 `std.ffi`、零 `@Extern`、零 `@Link`、零 `F16`/`F32`/`F64`。所有价格与数量均采用确定性 `I64` 整数 tick/手数并执行溢出检查，名义成交额与 VWAP 内部采用 `I128` 精确累计。
- **价格-时间优先 L3 撮合引擎（`OrderBook`）**：
  - 买卖双边均采用紧凑 `List[PriceLevel]` 价位 Arena 配合并行 `sortedLevelIds` 与 `OrderNode.levelIdx`，`BestBid`/`BestAsk` 读取与最优价位耗尽均为 O(1)，撮合扫单、撤单、同价减量、L2 深度快照与 VWAP 市场冲击估算全程**零价位哈希表查找**。
  - 价位内采用侵入式双向链表 Arena（带空闲槽回收）配合 `Map[U64, I64]` 订单索引，实现 O(1) 订单查询、撤单与队中摘除。
- **完整交易所订单规则**：
  - `OrderType`：`Limit`、`Market`。
  - `TimeInForce`：`GTC`、`IOC`、`FOK`（无副作用预检，流动性不足或触发 STP 时原子拒单，绝不修改任何挂单）、`PostOnly`（触碰对手盘即拒单）。
  - 防自成交（`StpMode`）：`None`、`CancelNewest`、`CancelOldest`、`CancelBoth`。
  - `Modify(orderId, newPriceTicks, newQty, timestampNs)`：遵循主流交易所优先权规则——仅在同价位纯减量时保留原 FIFO 队位与 `order.seq`；改价或加量均失去时间优先权（分配新 `order.seq`、移至队尾，若跨价则立即主动撮合）。
- **行情深度与精确整数分析**：
  - 提供 `BestBid`、`BestAsk`、`Spread`、防溢出 `MidPrice`、精确半 tick `MidPriceHalfTicks`（`I128`）、`L2Depth(maxLevels)`、`L3OrdersAt(side, priceTicks)`、`EstimateMarketImpact(side, qty)` 与 `Vwap(side, qty)`（含精确分数余数 `vwapRemainder` 与整数基点滑点 `slippageBps`）。
- **确定性事件日志与二进制快照回放**：
  - 单调递增序列号的 `BookEvent`（`Accepted`、`Trade`、`Cancelled`、`Modified`、`Rejected`）与 `BookSnapshot`。
  - 内置 CRC32-IEEE 校验的二进制编解码（`EncodeSnapshot`/`DecodeSnapshot`、`EncodeEvent`/`DecodeEvent`、`EncodeEventLog`/`DecodeEventLog`），严格校验截断、非法枚举值、上限及尾随垃圾字节。
  - `OrderBook.FromSnapshot`、`ApplyEvent`、`ReplayEvents` 与 `VerifyInvariants` 确保快照与事件日志回放达到**字节级完全一致**且**零数量守恒漂移**。

适配 [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`。

## 安装

```toml
[dependencies]
orderbook = { pkg = "lin-community/orderbook", version = "0.1.3" }
```

## 快速上手

```lin
import orderbook

fun Example() -> Unit ! orderbook.BookError {
	var book = orderbook.OrderBook.New()

	// 挂出两笔卖单（价格-时间优先）
	_ = try book.Submit(orderbook.OrderRequest.Limit(1u64, 10u64, .Sell, 10050, 40, .GTC, .None, 1000))
	_ = try book.Submit(orderbook.OrderRequest.Limit(2u64, 11u64, .Sell, 10060, 60, .GTC, .None, 1001))

	// 扫单 70 手前估算精确整数 VWAP 与滑点冲击
	let impact = try book.EstimateMarketImpact(.Buy, 70)
	// impact.vwapTicks == 10054, impact.vwapRemainder == 20, impact.fullyFillable == true

	// 提交跨价买单撮合
	let res = try book.Submit(orderbook.OrderRequest.Limit(3u64, 20u64, .Buy, 10060, 70, .GTC, .CancelNewest, 1002))
	// res.status == .Filled, res.filledQty == 70, res.trades.Len() == 2

	// 二进制序列化快照与事件日志并确定性回放
	let snapBytes = orderbook.EncodeSnapshot(book.CreateSnapshot())
	let logBytes = orderbook.EncodeEventLog(book.EventLog())

	var replayed = orderbook.OrderBook.NewWithoutLog()
	_ = try replayed.ReplayEvents(try orderbook.DecodeEventLog(logBytes))
	// EncodeSnapshot(replayed.CreateSnapshot()) 与 snapBytes 逐字节完全一致
	_ = try replayed.VerifyInvariants()
	.Ok(.())
}
```

## 模块结构

根模块 `src/orderbook.lin` 基于 Lin `0.22.0` 同包显式 `pub import` 门面统一导出全部公开 API：

- `orderbook.types`（`error.lin`、`math.lin`、`types.lin`、`models.lin`）：错误类型（`BookError`/`BookErrorKind`）、溢出检查整数算术及全部领域结构体/枚举。
- `orderbook.engine`（`side.lin`、`book.lin`、`storage.lin`、`submit.lin`、`modify.lin`、`matching.lin`、`analytics.lin`、`replay.lin`）：`OrderBook` 撮合引擎、深度/VWAP 分析、不变量校验与确定性回放。
- `orderbook.codec`（`wire.lin`、`tags.lin`、`snapshot.lin`、`codec.lin`）：带 CRC32 校验的二进制快照与事件日志编解码器。

## 性能基准（Performance）

以下为 Apple Silicon（`aarch64-macos`、`Lin 0.22.0`、`--opt speed`、零 `unsafe`、零浮点）下执行 `lin bench --opt speed --time 200ms --samples 5 .` 的实测结果：

| 基准测试 | v0.1.0 基线 | v0.1.3 (Lin 0.22.0) | 加速比 | 吞吐量 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchEncodeSnapshot200` | 319.0 us | **47.3 us** | **6.74×** | 239.2 MB/s | 11.6 KB | 2 |
| `BenchEncodeEventLog500` | 1.1 ms | **196.3 us** | **5.60×** | 169.1 MB/s | 34.0 KB | 2 |
| `BenchDecodeSnapshot200` | 249.7 us | **57.5 us** | **4.34×** | 196.8 MB/s | 14.2 KB | 4 |
| `BenchDecodeEventLog500` | 910.8 us | **212.9 us** | **4.28×** | 155.9 MB/s | 43.0 KB | 2 |
| `BenchL2Depth20` | 3.0 us | **890.2 ns** | **3.37×** | — | 1.1 KB | 4 |
| `BenchMarketImpactVwap50` | 4.2 us | **1.4 us** | **3.00×** | — | 0 B | 0 |
| `BenchSubmitMatchSweep1k` | 1.5 ms | **959.6 us** | **1.56×** | — | 917.7 KB | 3,883 |
| `BenchModifyAndCancel500` | 724.5 us | **518.8 us** | **1.40×** | — | 282.2 KB | 2,342 |
| `BenchSubmitPassiveGtc1k` | 978.5 us | **718.0 us** | **1.36×** | — | 458.8 KB | 3,087 |

## 验证命令

```sh
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings --include-tests .
lin check --target wasm32-wasi --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
