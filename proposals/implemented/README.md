# Implemented Proposals

This folder contains **specifications of proposals that have been merged and shipped** to the chain. They are kept for reference and traceability. Nothing here is deleted; active (not-yet-implemented) proposals remain in the parent [`proposals/`](../) directory.

## Implemented proposals (with PR / upgrade links)

| Proposal | Description | Shipped in | Main PR / links |
|----------|-------------|------------|------------------|
| [invalid-participant-exclusion](./invalid-participant-exclusion/) | Exclude invalid participants from EpochGroup; ExcludedParticipants query; SPRT-based exclusion | v0.2.5 | [PR #404](https://github.com/gonka-ai/gonka/pull/404) — [governance v0.2.5](https://github.com/gonka-ai/gonka/blob/main/proposals/governance-artifacts/update-v0.2.5/README.md) |
| [ethereum-bridge-contact](./ethereum-bridge-contact/) | Ethereum bridge smart contract; BLS threshold signatures; deposit/withdraw | v0.2.5 | [PR #404](https://github.com/gonka-ai/gonka/pull/404) — [upgrade handler](https://github.com/gonka-ai/gonka/blob/main/inference-chain/app/upgrades/v0_2_5/upgrades.go) |
| [random-poc](./random-poc/) | Random Confirmation PoC; verify inference-serving capacity during epoch | v0.2.5 | [PR #404](https://github.com/gonka-ai/gonka/pull/404) — [migrations_confirmation_weight.go](https://github.com/gonka-ai/gonka/blob/main/inference-chain/x/inference/keeper/migrations_confirmation_weight.go) |

## Related upgrades

- **v0.2.2**: Missed validations recovery — [proposals/missed_validations](../missed_validations/), [update-v0.2.2](../governance-artifacts/update-v0.2.2/README.md).
- **v0.2.4**: Pruning improvements, invalidation limits, training allow lists — [PR #358](https://github.com/gonka-ai/gonka/pull/358), [PR #385](https://github.com/gonka-ai/gonka/pull/385), [update-v0.2.4](../governance-artifacts/update-v0.2.4/README.md).
- **v0.2.5**: Bridge, Invalid Participant Exclusion, Random PoC, PoC schedule v2, and others — [PR #404](https://github.com/gonka-ai/gonka/pull/404), [update-v0.2.5](../governance-artifacts/update-v0.2.5/README.md).
- **v0.2.8**: BLS optimizations, PoC v2 & offchain PoC — [PR #609](https://github.com/gonka-ai/gonka/pull/609), [PR #618](https://github.com/gonka-ai/gonka/pull/618), [update-v0.2.8](../governance-artifacts/update-v0.2.8/README.md).
- **v0.2.10**: PoC validation sampling, PoC weight normalization, streamvesting — [update-v0.2.10](../governance-artifacts/update-v0.2.10/README.md).

For the full list of upgrades and PRs, see [proposals/README.md](../README.md) and the [governance-artifacts](../governance-artifacts/) folder.
