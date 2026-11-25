# Reed-Solomon Erasure Coding

Ghost-Tag `v2` bulk vaults use **Cauchy Reed-Solomon erasure coding** over `GF(2^8)` ([src/vault/erasureCoding.ts](https://github.com/FROSTY-MUG/Ghost-Tag/blob/main/src/vault/erasureCoding.ts)) to survive physical tag loss or damage.

## How `K`-of-`K + M` Works
- Data is split into `K` data shards and `M` parity shards.
- Any `K` valid shards (in any order) are sufficient to reconstruct the original encrypted payload.
- Verified in [src/__tests__/fileEncryptionAndErasure.test.ts](https://github.com/FROSTY-MUG/Ghost-Tag/blob/main/src/__tests__/fileEncryptionAndErasure.test.ts) and [src/__tests__/bulkOperations.test.ts](https://github.com/FROSTY-MUG/Ghost-Tag/blob/main/src/__tests__/bulkOperations.test.ts).

## Canonical Sources
- [src/vault/erasureCoding.ts](https://github.com/FROSTY-MUG/Ghost-Tag/blob/main/src/vault/erasureCoding.ts)
- [Multi-Tag-Vaults.md](Multi-Tag-Vaults)
- [docs/bulk-scanning-v2.md](https://github.com/FROSTY-MUG/Ghost-Tag/blob/main/docs/bulk-scanning-v2.md)
