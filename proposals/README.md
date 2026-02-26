# Proposals

Design documents and specifications for Gonka network features. Implemented specs are in [implemented/](implemented/); active (in progress or planned) proposals stay in this tree.

## Index

### Implemented (shipped)

| Proposal | Shipped in | Links |
|----------|------------|--------|
| [invalid-participant-exclusion](implemented/invalid-participant-exclusion/) | v0.2.5 | [PR #404](https://github.com/gonka-ai/gonka/pull/404), [upgrade v0.2.5](governance-artifacts/update-v0.2.5/README.md) |
| [ethereum-bridge-contact](implemented/ethereum-bridge-contact/) | v0.2.5 | [PR #404](https://github.com/gonka-ai/gonka/pull/404), [upgrades v0_2_5](https://github.com/gonka-ai/gonka/blob/main/inference-chain/app/upgrades/v0_2_5/upgrades.go) |
| [random-poc](implemented/random-poc/) | v0.2.5 | [PR #404](https://github.com/gonka-ai/gonka/pull/404), [migrations_confirmation_weight](https://github.com/gonka-ai/gonka/blob/main/inference-chain/x/inference/keeper/migrations_confirmation_weight.go) |

See [implemented/README.md](implemented/README.md) for more detail.

### Active proposals (this directory)

| Proposal | Description | Related PRs / upgrades |
|----------|-------------|-------------------------|
| [bls](bls/) | BLS signatures workflow and plan | v0.2.8 [PR #609](https://github.com/gonka-ai/gonka/pull/609) BLS optimized |
| [bookkeeping](bookkeeping/) | Bookkeeping and flows | — |
| [cleanup_1](cleanup_1/) | Collections quickstart, validate_basic | — |
| [early-network-protection](early-network-protection/) | Early network protection plan | — |
| [genesis-account-ownership](genesis-account-ownership/) | Genesis account ownership | — |
| [governance-artifacts](governance-artifacts/) | Upgrade proposals (v0.2.2–v0.2.10) | See table below |
| [inference-validation](inference-validation/) | Inference validation (e.g. PPL) | — |
| [invalidation-limits](invalidation-limits/) | Invalidation limits | v0.2.4 [PR #358](https://github.com/gonka-ai/gonka/pull/358) |
| [keys](keys/) | Role-based key management | Partially done (see keys/todo.md) |
| [limits](limits/) | Request bandwidth limitations | Implemented (see limits/todo.md) |
| [missed_validations](missed_validations/) | Missed validations recovery | v0.2.2 [update-v0.2.2](governance-artifacts/update-v0.2.2/README.md) |
| [mlnode-autodownload](mlnode-autodownload/) | MLNode model auto-download | v0.2.4 [PR #385](https://github.com/gonka-ai/gonka/pull/385) |
| [mlnode-upgrade](mlnode-upgrade/) | MLNode upgrade process | — |
| [node-identification](node-identification/) | Node identification | — |
| [offchain-payloads](offchain-payloads/) | Offchain payloads (phases 1–6) | — |
| [paginator](paginator/) | Pagination | — |
| [poc](poc/) | PoC design, dev notes, optimize | v0.2.8 [PR #618](https://github.com/gonka-ai/gonka/pull/618) PoC v2; v0.2.10 [PR #710](https://github.com/gonka-ai/gonka/pull/710), [PR #725](https://github.com/gonka-ai/gonka/pull/725) |
| [poc-schedule-v2](poc-schedule-v2/) | PoC schedule v2 | v0.2.5 [PR #404](https://github.com/gonka-ai/gonka/pull/404) |
| [pruning_v1](pruning_v1/) | Pruning design and testing | v0.2.4 [PR #358](https://github.com/gonka-ai/gonka/pull/358) |
| [pruning_v2](pruning_v2/) | Pruning v2 design | — |
| [simple-schedule-v1](simple-schedule-v1/) | Simple schedule v1, models | — |
| [tokenomics-v2](tokenomics-v2/) | Tokenomics v2 (bitcoin reward, vesting, etc.) | v0.2.10 [PR #641](https://github.com/gonka-ai/gonka/pull/641) streamvesting |
| [training_development](training_development/) | Training allow list | v0.2.4 [PR #358](https://github.com/gonka-ai/gonka/pull/358), [PR #385](https://github.com/gonka-ai/gonka/pull/385) |
| [transfer-restrictions-v1](transfer-restrictions-v1/) | Transfer restrictions (bootstrap) | — |

### Governance artifacts (upgrades and merged PRs)

| Upgrade | README | Notable merged PRs |
|---------|--------|----------------------|
| v0.2.2 | [update-v0.2.2](governance-artifacts/update-v0.2.2/README.md) | Missed validations recovery, exact token enforcement, negative-coin fixes |
| v0.2.3 | [update-v0.2.3](governance-artifacts/update-v0.2.3/README.md) | Cosmos SDK bump |
| v0.2.4 | [update-v0.2.4](governance-artifacts/update-v0.2.4/README.md) | [PR #358](https://github.com/gonka-ai/gonka/pull/358), [PR #385](https://github.com/gonka-ai/gonka/pull/385) — pruning, invalidation limits, training allow list, MLNode |
| v0.2.5 | [update-v0.2.5](governance-artifacts/update-v0.2.5/README.md) | [PR #404](https://github.com/gonka-ai/gonka/pull/404) — bridge, invalid participant exclusion, random PoC, poc-schedule-v2 |
| v0.2.6 | [update-v0.2.6](governance-artifacts/update-v0.2.6/README.md) | — |
| v0.2.7 | [update-v0.2.7](governance-artifacts/update-v0.2.7/README.md) | — |
| v0.2.8 | [update-v0.2.8](governance-artifacts/update-v0.2.8/README.md) | [PR #505](https://github.com/gonka-ai/gonka/pull/505), [PR #609](https://github.com/gonka-ai/gonka/pull/609) BLS, [PR #618](https://github.com/gonka-ai/gonka/pull/618) PoC v2 & offchain |
| v0.2.9 | [update-v0.2.9](governance-artifacts/update-v0.2.9/README.md) | [PR #674](https://github.com/gonka-ai/gonka/pull/674), [PR #678](https://github.com/gonka-ai/gonka/pull/678) |
| v0.2.10 | [update-v0.2.10](governance-artifacts/update-v0.2.10/README.md) | [PR #710](https://github.com/gonka-ai/gonka/pull/710), [PR #725](https://github.com/gonka-ai/gonka/pull/725), [PR #767](https://github.com/gonka-ai/gonka/pull/767), [PR #641](https://github.com/gonka-ai/gonka/pull/641), and API hardening PRs |

Upgrade process: [docs/upgrades.md](../docs/upgrades.md).  
Upgrade handlers (code): [inference-chain/app/upgrades](https://github.com/gonka-ai/gonka/tree/main/inference-chain/app/upgrades).

## Conventions

- **Implemented**: Specs that have been merged and shipped live in [implemented/](implemented/). No content is deleted; we only move and index.
- **Todo lists**: Many proposals have `todo.md` or `*-todo.md`; where possible they are updated with concrete PR/issue links.
- **Links**: Prefer full GitHub URLs for PRs and key files (e.g. `https://github.com/gonka-ai/gonka/pull/404`) so the index stays valid across clones and branches.
