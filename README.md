# Awesome Uniswap Orderbooks [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Onchain orderbooks, limit-order hooks and order-matching hooks for Uniswap v4, plus the EVM orderbooks worth learning from.

Most of these are hackathon projects or prototypes. A listing is not an endorsement or a security review: read the code,
and assume it is unaudited unless the project shows otherwise. Many repositories have no license, so check before
reusing code.

*Maintained by the author of Async Swap, which is listed below.*

## Contents

- [Orderbooks on Uniswap v4](#orderbooks-on-uniswap-v4)
- [Limit-order hooks](#limit-order-hooks)
- [Stop and trailing-order hooks](#stop-and-trailing-order-hooks)
- [Private order hooks](#private-order-hooks)
- [Order matching and batch auctions](#order-matching-and-batch-auctions)
- [Other EVM orderbooks](#other-evm-orderbooks)
- [Related projects](#related-projects)
- [Resources](#resources)
- [Contributing](#contributing)

## Orderbooks on Uniswap v4

Bids and asks that trade against each other, with v4 for custody, settlement or routing.

- [Async Swap](https://github.com/asyncswap/contracts) - Fully onchain orderbook where every swap is a limit order: it fills from the best resting order or the pool, and the rest waits on the book.
- [Async Swap Orderbook](https://github.com/asyncswap/orderbook) - Fully onchain, peer-to-peer orderbook for trades of any size, with price-time priority, partial fills and flash fills. Clearing a price level costs the same gas for one order or a thousand. No admin or upgrades; unaudited and not yet deployed.
- [DeepState Aggregator Hook](https://github.com/CryptoPoltr/deepstate-uniswap-v4-aggregator-hook) - Routes v4 swaps through DeepState's onchain orderbook.
- [ShadowBook](https://github.com/cryptanu/ShadowBook-Hook) - Encrypted orderbook that compares orders pair by pair under fully homomorphic encryption (FHE).
- [SwapbookV2](https://github.com/joyhuang9473/swapbook-v2) - Matches offchain through an EigenLayer AVS and keeps one best price per side onchain.
- [UniswapV4Hook_Orderbook](https://github.com/OuailT/UniswapV4Hook_Orderbook) - Unfinished hook that bundles the Standard matching engine.
- [v4-orderbook](https://github.com/standarddotim/v4-orderbook) - Unfinished hook that sends v4 swaps to the Standard matching engine as limit orders.

## Limit-order hooks

Orders wait at a tick and fill through the pool when the price gets there. They don't match each other.

- [IL-Aware Limit Order Hook](https://github.com/impetus82/il-aware-limit-order-hook) - Limit orders as NFTs, kept in a linked list of active ticks, whose output earns yield.
- [OpenZeppelin LimitOrderHook](https://github.com/OpenZeppelin/uniswap-hooks/blob/master/src/general/LimitOrderHook.sol) - Library implementation that places orders as out-of-range liquidity and removes it once crossed.
- [OrderBookHook](https://github.com/Jaseempk/UniV4-OrderBookHook) - Take-profit orders pooled per tick, with ERC-1155 claims.
- [Take Profits with Swap Simulation](https://github.com/Tidal-dev/take-profits-with-swapSim-hook) - Simulates a swap and the orders it triggers, then sends the pool one net swap.
- [Uniswap LimitOrder example](https://github.com/Uniswap/v4-periphery/blob/example-contracts/contracts/hooks/examples/LimitOrder.sol) - Uniswap's early example, on an old branch.
- [White Belt Hook](https://github.com/julio75012/white-belt-hook) - Limit orders as single-tick liquidity, with sorted lists of bids and asks.

## Stop and trailing-order hooks

- [Advanced Orders](https://github.com/akshatmittal/v4-advanced-orders) - Stop loss, buy stop, buy limit and take profit, filled by outside settlers.
- [Mega Quant](https://github.com/DarkArtistry/mega-quant-community-version) - Limit, stop and bracket orders with a volatility-based fee.
- [Ontra](https://github.com/lilyanB/ontra) - Trailing stops pooled by tier, with idle funds lent on Aave.
- [TickForge](https://github.com/Nanasark/tickforge) - Trailing stops as claimable tokens.
- [Trail Hook](https://github.com/pzprado/trail-hook) - Trailing orders to enter or exit a position.
- [Trailing Stop Hook](https://github.com/youtpout/trailing-hook) - Trailing stops that merge at the same percentage.
- [v4-stoploss](https://github.com/saucepoint/v4-stoploss) - Early stop-loss hook that executes in `afterSwap` without keepers.

## Private order hooks

Order details stay encrypted until, or after, execution.

- [FheatherX](https://github.com/daveaneo/pheatherx) - Encrypted AMM with limit orders in per-tick buckets.
- [Iceberg](https://github.com/cNoveron/iceberg-cofhe) - Limit orders with a public price and a hidden size and direction.
- [ShadowTrade](https://github.com/Najnomics/ShadowTrade) - Limit orders with encrypted price, size and direction.
- [Susanoo](https://github.com/Jaybee020/Susanoo) - Take-profit and stop-loss orders with encrypted triggers.

## Order matching and batch auctions

Opposing orders trade with each other first (a coincidence of wants, or CoW). There is no standing orderbook.

- [AIMHook](https://github.com/yusuf-abdoul/AIMSWAP-Hook) - CoW matching on encrypted amounts.
- [Aura](https://github.com/rainwaters11/Aura) - Batches orders, matches them and sends only the remainder to the pool.
- [CoW Hook](https://github.com/SecretBalkans/cow-hook) - Unfinished design that proves same-price matches with a Brevis ZK circuit.
- [Crow](https://github.com/0xfoudy/Crow) - Limit orders plus CoW orders kept in an onchain heap.
- [Essentials](https://github.com/abdraufdele/Essentials) - Clears queued swaps in batches at one price.
- [Firstless](https://github.com/aryan877/firstless) - Pays out at once, then nets the block's opposite orders to set the final cost.
- [IntentPool](https://github.com/Firrton/Intent-Pool-Hook) - Commit-reveal batches, matched peer to peer, with the surplus shared.
- [LeanSwap](https://github.com/Ade-yem/lean-swap) - Nets both sides of a batch at the pool price and swaps the difference.
- [Onyx](https://github.com/ariessa/onyx) - Dark pool that nets shielded intents and swaps only the remainder.
- [Otter](https://github.com/mansi0xc/otter) - Research prototype of a batch auction with an offchain solver that shares the surplus.
- [Private CoW Swaps](https://github.com/awesamarth/private-cow-swaps) - Offchain matching by EigenLayer operators, settled in batches.
- [RecorrHook](https://github.com/danelerr/recorr-hook) - Batches opposing stablecoin flows before using the pool.
- [UniCow](https://github.com/Sneh1999/UniCow) - EigenLayer operators find CoW matches between swaps.
- [UniCowV2](https://github.com/aravind33b/UniCowV2) - Builds on UniCow with matching across pools.
- [Walras](https://github.com/DeborahOlaboye/walras) - 60-second batches of public orders that clear at one price.

## Other EVM orderbooks

Not built on Uniswap v4, but useful designs to study.

- [Clober V2](https://github.com/clober-dex/v2-core) - Production orderbook with a singleton manager, hooks and segment-tree queues.
- [DeepState](https://github.com/Deepstate-Protocol/deepstate-contracts) - Matching engine that keeps orders in a radix tree and fills whole subtrees at once.
- [Ollo](https://github.com/JaredBorders/ollo) - First-in, first-out queues at each price, with atomic settlement.
- [Open CLOB](https://github.com/degenRobot/open-clob) - Red-black tree orderbook with v4-style hooks and spot and perpetual examples.
- [Rate](https://github.com/rate-limo/rate-contracts) - Onchain orderbook with liquidity pools and a token launcher.

## Related projects

Not orderbooks, but they solve neighboring problems.

- [Bebecita](https://github.com/gamween/bebecita) - 1inch Aqua orderbook funded from a Uniswap v4 position.
- [Counterbook](https://github.com/kunal-drall/counterbook) - Vault whose hook prices swaps from Hyperliquid's orderbook.
- [CoW Protocol](https://github.com/cowprotocol/contracts) - Batch auctions of signed orders, settled by solvers.
- [oorka](https://github.com/debojyoti10CC/oorka) - Vault managers compete to set the liquidity range.
- [UniCast](https://github.com/goliao/UniCast) - Fees and ranges set from expected volatility.
- [UniswapX](https://github.com/Uniswap/UniswapX) - Signed Dutch-auction orders filled by third parties.

## Resources

- [awesome-uniswap-hooks](https://github.com/fewwwww/awesome-uniswap-hooks) - Wider list of v4 hook resources.
- [UHI Hook Directory](https://atriumacademy.notion.site/hook-directory) - Projects from Atrium Academy's Uniswap Hook Incubator.
- [UHI Hook Data](https://github.com/AtriumAcademy/UHI-Hook-Data) - CSV and Markdown exports of that directory.
- [Uniswap v4 docs](https://docs.uniswap.org/contracts/v4/overview) - Official documentation.
- [v4-core](https://github.com/Uniswap/v4-core) - Pool manager contracts.
- [v4-periphery](https://github.com/Uniswap/v4-periphery) - Position manager, router base and hook helpers.

## Contributing

Open a pull request with one project per entry:

- The source must be public and contain real order logic, not only a README.
- Describe what the code does today in one sentence. Say so if it is unfinished.
- Put it in the section that matches how orders fill, in alphabetical order.
