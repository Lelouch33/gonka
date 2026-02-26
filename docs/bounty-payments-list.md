# Bounty program payments

All bounty payments executed during chain upgrades (bug fixes, improvements, proposals, PR review). Amounts in **GNK** (1 GNK = 10^9 base units). “When” = upgrade during which the payment was made (on-chain execution).

Names are taken from code/README comments where available; otherwise “—” or address only.

---

## Upgrade v0.2.6

*Payments executed when upgrade **v0.2.6** ran.*

### v0.2.4 review & merge (Epoch 60) — total 24,000 GNK

| Name / handle | Address | Sum (GNK) | What for |
|---------------|---------|-----------|----------|
| AnzeKovac | gonka1ktl3kkn9l68c9amanu8u4868mcjmtsr5tgzmjk | ~1,451.93 | PR review |
| scuwan | gonka1d7p03cu2y2yt3vytq9wlfm6tlz0lfhlgv9h82p | ~2,628.50 | PR review |
| — | gonka1p2lhgng7tcqju7emk989s5fpdr7k2c3ek6h26m | ~3,124.45 | PR review |
| — | gonka1vhprg9epy683xghp8ddtdlw2y9cycecmm64tje | ~1,231.78 | PR review |
| — | gonka15p7s7w2hx0y8095lddd4ummm2y0kwpwljk00aq | ~68.73 | PR review |
| blizko | gonka12jaf7m4eysyqt32mrgarum6z96vt55tckvcleq | ~5,964.16 | PR review + potential issue |
| iamoeco | gonka1d9cewcmhq4ez9xgld54qgee06fhk3qy4tqza88 | ~6,056.90 | PR review |
| Pawel-TU | gonka19e5cl3ukk9yjmeza53eapnhwqqytelh77sq6gv | ~473.56 | PR review |
| PR Authors | gonka18lluv53n4h9z34qu20vxcvypgdkhsg6nn2cl2d | 3,000 | PR authors (reduced) |

### v0.2.5 review & merge (Epoch 89) — total 24,000 GNK

| Name / handle | Address | Sum (GNK) | What for |
|---------------|---------|-----------|----------|
| AnzeKovac | gonka1ktl3kkn9l68c9amanu8u4868mcjmtsr5tgzmjk | ~1,181.66 | PR review |
| Pegasus-starry | gonka1d7p03cu2y2yt3vytq9wlfm6tlz0lfhlgv9h82p | ~561.21 | PR review |
| — | gonka1p2lhgng7tcqju7emk989s5fpdr7k2c3ek6h26m | ~562.84 | PR review |
| — | gonka1vhprg9epy683xghp8ddtdlw2y9cycecmm64tje | ~2,251.19 | PR review |
| — | gonka15p7s7w2hx0y8095lddd4ummm2y0kwpwljk00aq | ~64.67 | PR review |
| blizko | gonka12jaf7m4eysyqt32mrgarum6z96vt55tckvcleq | ~4,925.74 | PR review |
| iamoeco | gonka1d9cewcmhq4ez9xgld54qgee06fhk3qy4tqza88 | ~12,052.68 | PR review |
| PR Authors | gonka18lluv53n4h9z34qu20vxcvypgdkhsg6nn2cl2d | 2,400 | PR authors (reduced) |

### Bounty program (bug bounties)

| Name | Address | Sum (GNK) | When | What for |
|------|---------|-----------|------|----------|
| — | gonka1gmuxdcxlsxn5z72elx77w9zym7yrgfxqgzg6ry | 20,000 | v0.2.6 | Bug bounty: vulnerability in Confirmation PoC (PR #459) |
| — | gonka1s8szs7n43jxgz4a4xaxmzm5emh7fmjxhach7w8 | 10,000 | v0.2.6 | Bug bounty: Bridge Exchange Double Vote Case Bypass |

---

## Upgrade v0.2.7

*Payments executed when upgrade **v0.2.7** ran.*

### Bounty program (bug bounties)

| Name | Address | Sum (GNK) | When | What for |
|------|---------|-----------|------|----------|
| — | gonka1z0phwa33ggyzs4djmntsahcjjrjqjyyjsg8f86 | 12 | v0.2.7 | Bug bounty: non-determinism in denom |
| — | gonka1z0phwa33ggyzs4djmntsahcjjrjqjyyjsg8f86 | 2.5 | v0.2.7 | Bug bounty: CICD vulnerability (PR #509) |
| — | gonka1wpan224906ant68frjd8vqreaxr87hudy2wvd9 | 3.5 | v0.2.7 | Bug bounty: Low-VRAM GPUs |

---

## Upgrade v0.2.8

*Payments executed when upgrade **v0.2.8** ran.*

| Name / handle | Address | Sum (GNK) | When | What for |
|---------------|---------|-----------|------|----------|
| x0152 | gonka18enyz7h6hh5zjveee5wnhkhrcexamfz0zdxxqe | 500 | v0.2.8 | Perf: optimize participants endpoint (PR #536) |
| x0152 | gonka18enyz7h6hh5zjveee5wnhkhrcexamfz0zdxxqe | 500 | v0.2.8 | Security: prevent SSRF via executor redirect (PR #534) |
| ouicate | gonka1f0elpwnx7ezytdlck35003nz6qk8kzvurvnj4a | 12,500 | v0.2.8 | Security fixes for v0.2.7 – SSRF, DoS, vote flipping, batch limits, PoC exclusion (PR #505) |
| ouicate | gonka1f0elpwnx7ezytdlck35003nz6qk8kzvurvnj4a | 5,000 | v0.2.8 | Auth bypass & replay – bind epochId to signatures (commit 8853af80) |
| akup | gonka1ejkupq3cy6p8xd64ew2wlzveml86ckpzn9dl56 | 2,000 | v0.2.8 | Request timestamp in future → missed inferences (Issue #518) |
| yapion | gonka1s8szs7n43jxgz4a4xaxmzm5emh7fmjxhach7w8 | 5,000 | v0.2.8 | Fix(bls): reject duplicate slot indices (PR #551) |
| ouicate | gonka1f0elpwnx7ezytdlck35003nz6qk8kzvurvnj4a | 11,988 | v0.2.8 | Non-determinism in denom (included in 0.2.7) |
| ouicate | gonka1f0elpwnx7ezytdlck35003nz6qk8kzvurvnj4a | 2,498 | v0.2.8 | CICD vulnerability (PR #509, included in 0.2.7) |
| — | gonka1wpan224906ant68frjd8vqreaxr87hudy2wvd9 | 3,497 | v0.2.8 | Low-VRAM GPUs (included in 0.2.7) |
| Axel-T | gonka1yhdhp4vwsvdsplv4acksntx0zxh8saueq6lj9m | 10,000 | v0.2.8 | vLLM 0.11.0 migration proposal (Issue #647) |
| ouicate | gonka1f0elpwnx7ezytdlck35003nz6qk8kzvurvnj4a | 25,000 | v0.2.8 | Inference: defense-in-depth against int overflow (PR #544) |
| yapion | gonka1s8szs7n43jxgz4a4xaxmzm5emh7fmjxhach7w8 | 500 | v0.2.8 | Fix(inference): update totalDistributed after debt deduction (PR #607) |

*Total v0.2.8 bounties: 78,983 GNK across 12 reward entries.*

---

## Upgrade v0.2.10

*Payments executed when upgrade **v0.2.10** ran.*

| Name / handle | Address | Sum (GNK) | When | What for |
|---------------|---------|-----------|------|----------|
| x0152 | gonka18enyz7h6hh5zjveee5wnhkhrcexamfz0zdxxqe | 500 | v0.2.10 | Valid fix for minor vulnerability (PR #661, issue #422) |
| x0152 | gonka18enyz7h6hh5zjveee5wnhkhrcexamfz0zdxxqe | 700 | v0.2.10 | Planned task, important for network (PR #644) |
| akup | gonka1ejkupq3cy6p8xd64ew2wlzveml86ckpzn9dl56 | 10,000 | v0.2.10 | Detailed report and fix for Medium risk vulnerability (PR #659) |
| — | gonka1c34w3r45f0uftjckt2yy4k22vnc3zqjnp0umyz | 5,000 | v0.2.10 | First report of vulnerability fixed in #659 |
| x0152 | gonka18enyz7h6hh5zjveee5wnhkhrcexamfz0zdxxqe | 1,000 | v0.2.10 | Report and fix of low risk vulnerability during PR review (PR #545) |
| — | gonka1jkydytz99gkh0t42gjj4lz0mmdeumqp7mtzke3 | 100 | v0.2.10 | Valid minor bug fix (PR #640) |
| — | gonka123khww9elhtj49zumz0daleaudl6jn9y87tf23 | 500 | v0.2.10 | First report and suggested fix, fixed in PR #661 (Issue #422) |
| — | gonka1jkydytz99gkh0t42gjj4lz0mmdeumqp7mtzke3 | 100 | v0.2.10 | Valid minor bug fix (PR #638) |
| — | gonka1jkydytz99gkh0t42gjj4lz0mmdeumqp7mtzke3 | 100 | v0.2.10 | Valid minor bug fix (PR #634) |
| ouicate | gonka1f0elpwnx7ezytdlck35003nz6qk8kzvurvnj4a | 5,000 | v0.2.10 | Independent report on issue addressed by PR #710 |
| x0152 | gonka18enyz7h6hh5zjveee5wnhkhrcexamfz0zdxxqe | 500 | v0.2.10 | Report and fix of low risk vulnerability (PR #643) |
| — | gonka1jkydytz99gkh0t42gjj4lz0mmdeumqp7mtzke3 | 1,500 | v0.2.10 | Valid implementation of planned task (PR #641) |
| yapion | gonka1s8szs7n43jxgz4a4xaxmzm5emh7fmjxhach7w8 | 700 | v0.2.10 | Valid minor vulnerability report and fix (PR #622) |
| yapion | gonka1s8szs7n43jxgz4a4xaxmzm5emh7fmjxhach7w8 | 1,500 | v0.2.10 | Valid implementation of planned task, important for network (PR #688) |
| blizko | gonka12jaf7m4eysyqt32mrgarum6z96vt55tckvcleq | 2,500 | v0.2.10 | PR review of upgrade v0.2.8 |
| x0152 | gonka18enyz7h6hh5zjveee5wnhkhrcexamfz0zdxxqe | 2,500 | v0.2.10 | PR review of upgrade v0.2.8 |
| ouicate | gonka1f0elpwnx7ezytdlck35003nz6qk8kzvurvnj4a | 2,500 | v0.2.10 | PR review of upgrade v0.2.8 |
| akup | gonka1ejkupq3cy6p8xd64ew2wlzveml86ckpzn9dl56 | 2,500 | v0.2.10 | PR review of upgrade v0.2.8 |
| jacky6block | gonka1zqss46r6jf6dhhyaa777kc2ppvjhn0ufkx4y57 | 2,500 | v0.2.10 | PR review of upgrade v0.2.8 |
| blizko | gonka12jaf7m4eysyqt32mrgarum6z96vt55tckvcleq | 2,500 | v0.2.10 | PR review of upgrade v0.2.9 |
| x0152 | gonka18enyz7h6hh5zjveee5wnhkhrcexamfz0zdxxqe | 2,500 | v0.2.10 | PR review of upgrade v0.2.9 |

---

## Summary by category

- **Bug fixes / vulnerability reports:** v0.2.6 (2), v0.2.7 (3), v0.2.8 (12), v0.2.10 (14).
- **Improvements / planned tasks:** v0.2.8 (proposal #647), v0.2.10 (PR #644, #641, #688).
- **Proposals:** v0.2.8 – vLLM migration (Axel-T).
- **PR review:** v0.2.6 (v0.2.4 and v0.2.5 review), v0.2.10 (v0.2.8 and v0.2.9 review).

*Source: `inference-chain/app/upgrades/v0_2_6/upgrades.go`, `v0_2_7/upgrades.go`, `v0_2_8/upgrades.go`, `v0_2_10/upgrades.go`, and `proposals/governance-artifacts/update-v0.2.*/README.md`.*
