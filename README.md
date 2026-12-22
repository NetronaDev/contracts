# Netrona contracts

The Solidity sources of every Netrona contract on Robinhood Chain (chain id 4663), exactly as they were compiled and
verified. Each file under `src/` and `lib/` is byte-identical to the source Sourcify holds for these addresses (exact
match).

## Deployed

| Contract | Address | Source | Role |
| --- | --- | --- | --- |
| NetronaRouter | [`0xA3b33Ce03A2A1c06FCf3D008C6f2893Beeb35A03`](https://robinhoodchain.blockscout.com/address/0xA3b33Ce03A2A1c06FCf3D008C6f2893Beeb35A03) | [`src/NetronaRouter.sol`](src/NetronaRouter.sol) | Runs a plan as one transaction through allowlisted adapters |
| UniswapV3Adapter | [`0x902b1702b9DfB22D4F12c7248Dde1C3039F3F955`](https://robinhoodchain.blockscout.com/address/0x902b1702b9DfB22D4F12c7248Dde1C3039F3F955) | [`src/adapters/UniswapV3Adapter.sol`](src/adapters/UniswapV3Adapter.sol) | Swaps on Uniswap V3 pools |
| UniswapV4Adapter | [`0xa889c07832E52F64Afa6C9f5d45dA14cFC0D9A42`](https://robinhoodchain.blockscout.com/address/0xa889c07832E52F64Afa6C9f5d45dA14cFC0D9A42) | [`src/adapters/UniswapV4Adapter.sol`](src/adapters/UniswapV4Adapter.sol) | Swaps on hook-free Uniswap V4 pools through the PoolManager |
| ERC4626Adapter | [`0xe23B3EaD8d652be0954C7A32a1caAcEC1cb6c23e`](https://robinhoodchain.blockscout.com/address/0xe23B3EaD8d652be0954C7A32a1caAcEC1cb6c23e) | [`src/adapters/ERC4626Adapter.sol`](src/adapters/ERC4626Adapter.sol) | Deposits into and redeems from ERC-4626 vaults |
| MorphoBlueAdapter | [`0xfd6ea91019c7c8e36694d018FBD78cD00af9b371`](https://robinhoodchain.blockscout.com/address/0xfd6ea91019c7c8e36694d018FBD78cD00af9b371) | [`src/adapters/MorphoBlueAdapter.sol`](src/adapters/MorphoBlueAdapter.sol) | Supplies to Morpho Blue markets |
| NetronaRegistry | [`0x2FE0bEE0A2e32350a04FecB61Ba5FedAd625d633`](https://robinhoodchain.blockscout.com/address/0x2FE0bEE0A2e32350a04FecB61Ba5FedAd625d633) | [`src/NetronaRegistry.sol`](src/NetronaRegistry.sol) | Published plans and adapter listings |
| NetronaAutomation | [`0x16b3CeD62C79CFb1AB8C231e8A246f15028944AE`](https://robinhoodchain.blockscout.com/address/0x16b3CeD62C79CFb1AB8C231e8A246f15028944AE) | [`src/NetronaAutomation.sol`](src/NetronaAutomation.sol) | Scheduled runs of a plan |
| NetronaLock | [`0x7c9E3492dfED336261285EA6463a760E445BF94c`](https://robinhoodchain.blockscout.com/address/0x7c9E3492dfED336261285EA6463a760E445BF94c) | [`src/ntr/NetronaLock.sol`](src/ntr/NetronaLock.sol) | Holds NTR locked for a coin and returns it 7 days after the unlock request |
| NetronaWorkflowPay | [`0x5ce0619D832a62c56C5dFd05f88c2eaE7C73b786`](https://robinhoodchain.blockscout.com/address/0x5ce0619D832a62c56C5dFd05f88c2eaE7C73b786) | [`src/ntr/NetronaWorkflowPay.sol`](src/ntr/NetronaWorkflowPay.sol) | Tips and sales of published workflows, paid in NTR straight to the author |
| NetronaFeeBurner | [`0x1cf6c6A852015aDbB49Bfa9896600BC19497eE20`](https://robinhoodchain.blockscout.com/address/0x1cf6c6A852015aDbB49Bfa9896600BC19497eE20) | [`src/ntr/NetronaFeeBurner.sol`](src/ntr/NetronaFeeBurner.sol) | Buys NTR through the router with the tokens it holds and burns it |

The same addresses are in [`deployed/4663.json`](deployed/4663.json).

## Fixed parameters

| Name | Value | Where |
| --- | --- | --- |
| Router fee | 10 bps of the amount in, shown in the plan before signing | `feeBps()` on the router |
| Router fee ceiling | 50 bps, a compile-time constant | `MAX_FEE_BPS` in `src/NetronaRouter.sol` |
| Steps per plan | at most 8 | `MAX_STEPS` in `src/NetronaRouter.sol` |
| Automation interval | at least 60 seconds | `MIN_INTERVAL` in `src/NetronaAutomation.sol` |
| NTR unlock notice | 7 days | `NOTICE` in `src/ntr/NetronaLock.sol` |

## How a plan runs

1. The user signs one call to `NetronaRouter.execute` with the plan: the token in, the amount, the steps, the
   recipient, a minimum final amount and a deadline.
2. The router takes the exact amount in, keeps the fee, and passes the funds through each step's adapter. Only
   allowlisted adapters can be called, and each adapter only calls its own protocol's contracts.
3. The final amount must meet the user's minimum, or the whole transaction reverts.
4. Any balance the plan left in the router is sent on: the result to the recipient, unused input back to the sender,
   so the router holds nothing afterwards.

## Build

Requires [Foundry](https://getfoundry.sh).

```sh
forge build
```

The settings in `foundry.toml` (solc 0.8.28, optimizer 200 runs, via IR, EVM cancun) are the ones used for the
deployment.

## Check it against the chain

Every address above has an exact match on [Sourcify](https://sourcify.dev), so its source, compiler settings and
metadata are proven. To compare the code yourself, build and diff against the chain without the trailing metadata hash:

```sh
RPC=https://rpc.mainnet.chain.robinhood.com
strip() { sed -E 's/a264697066735822.*$//'; }
forge build
diff <(jq -r .deployedBytecode.object out/NetronaRegistry.sol/NetronaRegistry.json | strip) \
     <(cast code 0x2FE0bEE0A2e32350a04FecB61Ba5FedAd625d633 --rpc-url $RPC | strip) && echo identical
```

The router and the adapters also carry immutables (addresses fixed at deployment), so their code differs from the
build only in those slots. The [verify](https://github.com/NetronaDev/verify) repository runs a wider set of read-only
checks against the deployment.

## License

MIT. See [LICENSE](LICENSE).
