# Integrating StreamDCA

## From Solidity

```solidity
import {StreamDCAHook} from "stream-dca/src/hooks/StreamDCAHook.sol";
import {PoolKey} from "@uniswap/v4-core/src/types/PoolKey.sol";

// Deployed at a CREATE2 address ending in 0x80. The constructor takes only the PoolManager.

PoolKey memory key = PoolKey({
    currency0: currencyA,          // must sort below currency1
    currency1: currencyB,
    fee: 3000,
    tickSpacing: 60,
    hooks: IHooks(address(hook))
});
poolManager.initialize(key, startingSqrtPriceX96);

// Open a stream: approve the spent token to the hook, then
// open(key, zeroForOne, budget, targetPerPeriod, periodLength, periods).
IERC20(token0).approve(address(hook), 20e18);
uint256 id = hook.open(key, true, 20e18, 1e18, 1 days, 10);
```

Views: `periodsDue(key, id)`, `spendDue(key, id)` (what the next execution would spend at the current pool price), `streamOf(poolId, id)` and `streamCount(poolId)`. `poke(key)` settles due streams without a swap and `close(key, id)` (owner only) refunds the unspent budget and pays out what was bought. Events: `Opened`, `Executed`, `Closed`.

## From TypeScript

`@hookforge/sdk` is not published to npm. Build it from a clone of [HookForge](https://github.com/nirholas/hookforge) (`npm run build -w @hookforge/registry -w @hookforge/sdk`).

```ts
import {getHook, hookAddress, poolKeyFor, poolId} from "@hookforge/sdk";

const hook = getHook("stream-dca");
const address = hookAddress("stream-dca", 8453);              // Base
const key = poolKeyFor({
  hook: address,
  currencyA: TOKEN_A,
  currencyB: TOKEN_B,
  tickSpacing: 60,
});
console.log(poolId(key));
```

## Identifying the hook from an address

Any caller holding only a hook address can find out what it is, without a registry:

```solidity
IHookMetadata(hookAddress).hookName();   // "StreamDCA"
IHookMetadata(hookAddress).specURI();    // points at hook.json
```

The permission bits are in the address itself, so a caller can also decode what the hook participates in with no call at all:

```ts
import {permissionsOf} from "@hookforge/sdk";
permissionsOf(address);
```

## Things that will bite you

- **Open streams only on pools that name this hook.** `open` does not check `key.hooks`. A stream on another pool never executes, though `close` refunds it.
- **The pool's own price is the reference.** A pool that is cheap to move can make a stream buy the wrong amount.
- **Execution is bounded per swap.** At most 8 streams settle and 32 are scanned per pass, so a long list is worked through over several swaps or `poke` calls.
- **Deterministic addresses are not deployments.** An address published before a deploy is where the hook *will* be. There is no code at it until the deploy runs.

More at https://stream-dca.pages.dev.
