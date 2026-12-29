# orderbook

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency, deterministic integer-tick L2/L3 financial matching engine core.

- **100% Pure Lin (`[pure]`) & Zero Floats**: Zero `std.ffi`, zero `@Extern`, zero `@Link`, zero `F16`/`F32`/`F64`. All prices and quantities are deterministic `I64` integer ticks/lots with checked overflow guards and exact `I128` notional/VWAP accumulation.
- **Price-Time Priority L3 Engine (`OrderBook`)**:
  - Sorted price levels (descending bids, ascending asks) with O(1) `BestBid`/`BestAsk` peek and O(1) best-level exhaustion.
  - Intrusive doubly-linked list arena with slot recycling per price level for O(1) FIFO queue operations and O(1) middle-of-queue cancel/modify via `Map[U64, I64]` order-ID index.
- **Full Order Lifecycle & Exchange Rules**:
  - `OrderType`: `Limit`, `Market`.
  - `TimeInForce`: `GTC`, `IOC`, `FOK` (all-or-nothing pre-flight check with zero mutation to resting orders on rejection), `PostOnly` (maker-only crossing rejection).
  - Self-Trade Prevention (`StpMode`): `None`, `CancelNewest`, `CancelOldest`, `CancelBoth`.
  - `Modify(orderId, newPriceTicks, newQty, timestampNs)`: preserves FIFO priority **only** on pure quantity decrease at the same price; loses priority (new `order.seq`, moves to tail, and matches immediately if crossing) on price change or quantity increase.
- **Market Data & Exact Integer Analytics**:
  - `BestBid`, `BestAsk`, `Spread`, overflow-safe `MidPrice`, exact `MidPriceHalfTicks` (`I128`), `L2Depth(maxLevels)`, `L3OrdersAt(side, priceTicks)`, `EstimateMarketImpact(side, qty)`, and `Vwap(side, qty)` with exact rational `vwapRemainder` and integer basis-point `slippageBps`.
- **Deterministic Event Log & Binary Snapshot/Replay**:
  - Monotonically sequenced `BookEvent` (`Accepted`, `Trade`, `Cancelled`, `Modified`, `Rejected`) and `BookSnapshot`.
  - CRC32-IEEE protected binary codec (`EncodeSnapshot`/`DecodeSnapshot`, `EncodeEvent`/`DecodeEvent`, `EncodeEventLog`/`DecodeEventLog`) with strict truncation, enum-tag, limit, and trailing-byte validation.
  - Deterministic `OrderBook.FromSnapshot`, `ApplyEvent`, `ReplayEvents`, and `VerifyInvariants` guaranteeing byte-exact book reconstruction and zero quantity conservation drift.

Built for [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0-rc.1`.

## Installation

```toml
[dependencies]
orderbook = { pkg = "lin-community/orderbook", version = "0.1.0" }
```

## Quick Start

```lin
import orderbook

fun Example() -> Unit ! orderbook.BookError {
	var book = orderbook.OrderBook.New()

	// Rest two sell orders (price-time priority)
	_ = try book.Submit(orderbook.OrderRequest.Limit(1u64, 10u64, .Sell, 10050, 40, .GTC, .None, 1000))
	_ = try book.Submit(orderbook.OrderRequest.Limit(2u64, 11u64, .Sell, 10060, 60, .GTC, .None, 1001))

	// Estimate integer-tick VWAP impact before sweeping 70 lots
	let impact = try book.EstimateMarketImpact(.Buy, 70)
	// impact.vwapTicks == 10054, impact.vwapRemainder == 20, impact.fullyFillable == true

	// Submit an aggressive Buy Limit order that sweeps across levels
	let res = try book.Submit(orderbook.OrderRequest.Limit(3u64, 20u64, .Buy, 10060, 70, .GTC, .CancelNewest, 1002))
	// res.status == .Filled, res.filledQty == 70, res.trades.Len() == 2

	// Serialize snapshot & event log and replay deterministically
	let snapBytes = orderbook.EncodeSnapshot(book.CreateSnapshot())
	let logBytes = orderbook.EncodeEventLog(book.EventLog())

	var replayed = orderbook.OrderBook.NewWithoutLog()
	_ = try replayed.ReplayEvents(try orderbook.DecodeEventLog(logBytes))
	// EncodeSnapshot(replayed.CreateSnapshot()) is byte-for-byte identical to snapBytes
	_ = try replayed.VerifyInvariants()
	.Ok(.())
}
```

## Module Architecture

Root `src/orderbook.lin` re-exports the complete public API via Lin `0.22.0-rc.1` same-package explicit `pub import` declarations:

- `orderbook.types`: `BookError`, `BookErrorKind`, checked integer arithmetic (`CheckedAddI64`, `CheckedSubI64`, `CheckedMulI64`, `CheckedAddI128`, `MulI64ToI128`, `SafeMidTicks`), and all domain structs/enums (`Side`, `OrderType`, `TimeInForce`, `StpMode`, `OrderStatus`, `RejectReason`, `CancelReason`, `Order`, `OrderRequest`, `Trade`, `BookEvent`, `SubmitResult`, `CancelResult`, `ModifyResult`, `L2Level`, `L2Snapshot`, `MarketImpact`, `BookSnapshot`).
- `orderbook.engine`: `OrderBook` matching engine, market data queries, analytics, invariant verification, and deterministic event replay.
- `orderbook.codec`: CRC32-protected binary serialization (`EncodeSnapshot`, `DecodeSnapshot`, `EncodeEvent`, `DecodeEvent`, `EncodeEventLog`, `DecodeEventLog`).

## Verification

```sh
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings --include-tests .
lin check --target wasm32-wasi --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## License

Apache-2.0. See [LICENSE](LICENSE).
