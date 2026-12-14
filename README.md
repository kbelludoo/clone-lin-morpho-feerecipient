# clone-lin-morpho-feerecipient

Experimental **LIN** clone of Morpho Blue `setFeeRecipient` leftover
(uint64-scale already-set leftover of `newFeeRecipient != feeRecipient`;
zero leftover of recipient may be `address(0)`, unlike supply `onBehalf`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_feerecipient.lin`](src/lin_morpho_feerecipient.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_feerecipient_c11.c`](test/oracles/morpho_feerecipient_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_feerecipient_kernel.c`](test/oracles/morpho_feerecipient_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_feerecipient/` and `make morpho-feerecipient-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit. Not a production Morpho Blue fee-recipient setter.

Named goldens (uint64-scale leftover of `setFeeRecipient`):

| id | inputs | result |
|---|---|---|
| already(1,1) | leftover of ALREADY_SET | **1** |
| already(0,1) | leftover of first set | **0** |
| already(1,2) | leftover of rotate | **0** |
| already(0,0) | leftover of 0→0 already | **1** |
| zero_ok(0) | leftover of recipient may be 0 | **1** |
| next(0,1) | leftover of first write | **1** |
| next(1,2) | leftover of rotate | **2** |
| ok(1,0) | leftover of disable to zero | **1** (next=0) |
| already / WAD / I64MIN | leftover of uint160/address | **ok=0** |

Current and new recipient ids are function arguments
(Solidity uses `onlyOwner`, `feeRecipient` storage, `address`, and `emit`).
Distinct from `setFee` leftover of `MAX_FEE` (`clone-lin-morpho-setfee`),
`setOwner` leftover of `ALREADY_SET` on owner, `enableIrm` leftover,
`enableLltv` leftover of `MAX_LLTV`, `_accrueInterest` leftover,
liquidate leftover LIF/isHealthy/seize, liquidate leftover bad-debt,
MathLib leftover, AdaptiveCurveIRM leftover, and SharesMathLib leftover.

## Reproduce proofs (in lin-open)

```
make morpho-feerecipient-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
