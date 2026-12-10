# StreamDCA

StreamDCA is a Uniswap v4 hook (Solidity, Foundry) that runs value-averaging buy orders on a pool. A stream names a budget, a period and how much the position's value should gain each period, and each due period it buys the shortfall at the pool's own price: more after a price fall, less or nothing after a rise. Due streams settle inside other people's swaps (or via `poke`), so no keeper bot is needed. **Unaudited.**

- **Site:** https://stream-dca.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/StreamDCAHook.sol`](src/hooks/StreamDCAHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
|---|---|
| Callbacks | `beforeSwap` only (address mask `0x80`). It returns a zero delta and does not change the swap it runs ahead of. |
| Stream | `open(key, zeroForOne, budget, targetPerPeriod, periodLength, periods)`. The budget is pulled from the caller at once. |
| Each due period | Target value is `targetPerPeriod x periods elapsed`. The buy is the target minus the value of what the stream already holds, at the pool's current price, capped by the budget left. A position ahead of target buys nothing and still advances. |
| When it runs | Inside the next swap on the pool, or when anyone calls `poke(key)`. At most `MAX_PER_SWAP` (8) streams settle and `MAX_SCAN` (32) are looked at per pass. |
| Batching | Streams due together in one direction trade as one swap and split the result in proportion to what each put in, so they share one price. |
| Where the funds sit | The hook holds the unspent budget as ERC-20 and the bought currency as ERC-6909 claims on the `PoolManager` until the owner calls `close`. |
| Pools served | Any pool whose key names the hook. Streams are stored per `PoolId`. |
| Admin | No owner, no pause switch, no upgrade path, no fee. The only constructor argument is the `PoolManager`. |

## How it works

Dollar-cost averaging spends a fixed amount per period. It is easy to explain, but it spends the same money whether the asset just halved or just doubled.

Value averaging commits to growing the *position* by a fixed amount each period rather than spending a fixed amount. If the price fell, the position is behind its target and the period buys more; if it rose, the position is ahead and the period buys less or nothing. It needs a price at every period and a recomputation per participant, which is awkward for a keeper bot and natural for a hook that already runs inside every swap.

A stream here names a budget, a period, and how much value the position should gain each period. Nothing runs on a schedule: due streams are settled inside the next swap anybody makes on the pool, in one batched trade per direction, priced by the pool itself. That batching is what makes it affordable, and it is also what makes it fair, since every stream due in the same block gets the same price rather than a queue position.

The reference price is the pool's own. That is deliberate and it is the sharp edge: a manipulated pool price makes a stream buy the wrong amount, so this belongs on pools deep enough that moving them costs more than the streams behind them are worth.

## Prior art

TWAMM, both the original paper and the v4 hooks implementing it, splits a large order over time at a constant rate. Mean Finance and the DCA protocols run keeper bots on fixed-size periodic buys. Sablier and Superfluid stream tokens without trading them.  Making the per-period amount a function of how far the position is from its target value, priced by the pool and settled in batches inside unrelated swaps, is the contribution here.

## Where it does not help

The pool's own price is the reference, so a pool shallow enough to move cheaply is a pool where streams can be made to buy at the wrong size; this belongs on deep pools. Streams settle when somebody swaps, so a pool with no flow leaves them late until anybody calls `poke`, and a late period is executed at the price it is finally seen at rather than the price it was due at. Work per swap is capped, both the streams settled and the streams looked at, so a pool with more due streams than the cap, or a long list of idle ones, catches up over several swaps rather than all at once. A stream can also finish under budget, since a position that keeps running ahead of target never spends the rest. A batch larger than the liquidity in range fills partially, and each stream is charged its share of what was actually spent; if that leaves the price pinned at the swap limit, streams due in that direction wait for the price to come back instead of trading. Settlement never makes the swap that carries it revert: streams due in the swapper's own direction trade only up to one step short of the swapper's price limit, so the swap always has room to run. A batch cut short by that limit charges each stream its share of what filled and leaves the period due, so the next swap or `poke` buys the rest.

## Using it

The hook has no per-pool configuration: deploy it (the constructor takes only the `PoolManager`), initialize a pool whose key names it, then anyone can open streams on that pool. Open streams only on pools that name this hook. `open` does not check the key's hook, and a stream on any other pool never executes (`close` still refunds it).

```solidity
// Deployed at a CREATE2 address whose low bits are 0x80 (script/Deploy.s.sol mines the salt).
StreamDCAHook hook = new StreamDCAHook{salt: salt}(poolManager);

PoolKey memory key = PoolKey(currency0, currency1, 3000, 60, IHooks(address(hook)));
poolManager.initialize(key, startingSqrtPriceX96);

// Spend up to 20 of currency0, aiming for the position to gain 1 of value per day for 10 days.
IERC20(token0).approve(address(hook), 20e18);
uint256 id = hook.open(key, true, 20e18, 1e18, 1 days, 10);

hook.periodsDue(key, id);   // periods owed right now
hook.spendDue(key, id);     // what the next execution would spend, at the current pool price
hook.poke(key);             // settle due streams without a swap (anyone may call)
hook.close(key, id);        // owner only: refunds unspent budget and pays out what was bought
```

### Parameters of `open`

| Argument | Meaning | Limits |
|---|---|---|
| `key` | The pool | Should name this hook |
| `zeroForOne` | `true` spends currency0 to acquire currency1 | None |
| `budget` | The most the stream will ever spend, in the spent currency | Not zero, else `InvalidStream` |
| `targetPerPeriod` | How much the position's value should gain each period, in the spent currency | Not zero, else `InvalidStream` |
| `periodLength` | Seconds per period | Not zero, else `InvalidStream` |
| `periods` | How many periods the stream runs | Not zero, else `InvalidStream` |

`close` works at any time, including mid-schedule. Only the stream's owner may call it (`NotYourStream`).

## What it reverts with

| Error | Meaning |
| --- | --- |
| `CallbackNotPoolManager()` | Only the `PoolManager` may drive the unlock callback. |
| `InvalidStream()` | A stream with no budget, no periods, or a zero-length period is not a stream. |
| `NoSuchStream()` | There is no stream at that index on this pool. |
| `NotYourStream()` | Only the account that opened a stream may change or close it. |
| `NothingToWithdraw()` | The stream has nothing left to withdraw. |
| `SafeCastOverflowedIntToUint(int256)` | An int value doesn't fit in a uint of `bits` size. |
| `SafeCastOverflowedUintDowncast(uint8,uint256)` | Value doesn't fit in a uint of `bits` size. |
| `SafeCastOverflowedUintToInt(uint256)` | A uint value doesn't fit in an int of `bits` size. |
| `SafeERC20FailedOperation(address)` | An operation with an ERC-20 token failed. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 1 of the fourteen:

- `beforeSwap`

Mask: `0x80`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # StreamDCA
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # order-types, dca, value-averaging, keeper-free, no-admin
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/stream-dca
cd stream-dca
forge build
forge test
```

Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage). Tested with Foundry 1.10.1.

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs `PRIVATE_KEY` in the environment and a funded deployer on the target chain. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Tested against a real `PoolManager` with 32 tests (including fuzz tests that a stream never overspends and that everything bought is withdrawable) and a stateful invariant suite, `test/StreamDCAHook.invariant.t.sol`, which opens, closes and settles streams in both directions among outside trades and checks that the hook always holds every unspent budget, backs everything bought, pays each close exactly what was recorded, never lets settlement freeze the pool, and never lets settlement make a trader's swap revert, whatever price limit the trader set. No third party has reviewed it. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

## FAQ

### What does StreamDCA do?

It runs standing buy orders that grow a position by a fixed value each period instead of spending a fixed amount. If the price fell the position is behind its target, so the period buys more. If the price rose it buys less, or nothing.

### How is the amount for each period decided?

`target = targetPerPeriod x periods elapsed`, `holding = what the stream bought, valued at the pool's current price`, and the buy is `target - holding`, capped by the budget left. `spendDue(key, id)` returns it for the current price.

### How is it different from dollar-cost averaging?

Dollar-cost averaging spends the same amount every period. A stream spends whatever closes the gap to its target, so the spend rises when the price falls and can be zero when the position is already ahead. The contract makes no claim about which strategy returns more.

### Who executes the streams and who pays for it?

Nobody has to run a bot. Due streams settle inside the next swap anyone makes on the pool, before that swap runs, and anyone can call `poke(key)` on a pool with no flow. The swapper's transaction carries the extra gas, which is why a swap settles at most 8 streams and looks at most 32. Settlement cannot make the swap itself revert: streams buying in the swapper's direction stop short of the swapper's price limit and finish the period on a later swap or `poke`.

### Where is my money while a stream runs?

The unspent budget sits in the hook as the ERC-20 you deposited. What the stream has bought is held as ERC-6909 claims on the `PoolManager`. `close` returns both in real tokens, and only the stream's owner can call it.

### What is the main risk?

The reference price is the pool's own price, so a pool that is cheap to move can make a stream buy the wrong amount. Use it on deep pools. A late period is executed at the price it is finally seen at, not the price it was due at, and a stream can finish under budget.

### Can one deployment serve several pools?

Yes. Streams are stored per `PoolId`, so any pool whose key names the hook can have streams.

### Is it audited?

No. Nobody outside this repository has reviewed it. Read the contract, "Where it does not help" above and `test/StreamDCAHook.t.sol` first.

### How do I deploy it and run the tests?

`forge test` runs the suite (33 tests passed with Foundry 1.10.1 on 2026-12-10). To deploy, set `PRIVATE_KEY` and run `forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast`. The script mines the CREATE2 salt for the `0x80` address bits. The constructor takes only the `PoolManager`.

<!-- three.ws:growth -->
## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/stream-dca/issues) or [start a discussion](https://github.com/nirholas/stream-dca/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
