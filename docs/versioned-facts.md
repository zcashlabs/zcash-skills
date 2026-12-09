# Versioned facts

Single source of truth for version- and date-sensitive claims used by the
skills. When upstream changes one of these, update the value **and** the
`verified` date here, then run `python3 docs/check-facts.py` to find skill text
that disagrees. `pattern` is a Python regex — the checker flags any repo `.md`
file whose match text differs from `value`.

## Protocol / network upgrades

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Current deployed upgrade | NU7 (settled on Mainnet; activated at height 3,543,405 on 2026-11-06 02:34 UTC) | 2026-12-09 | [zcash/zips README.rst](https://github.com/zcash/zips/blob/main/README.rst) "Settled Mainnet Network Upgrade", [ZIP 259](https://zips.z.cash/zip-0259) |
| NU7 status | Final; activation heights Testnet 4,465,026, Mainnet 3,543,405; `NSM_REISSUANCE_HEIGHT` Testnet 7,305,222, Mainnet 8,939,664 | 2026-12-09 | [ZIP 259](https://zips.z.cash/zip-0259) |
| NU8 status | Not scheduled or deployed. ZIP 280 (Deployment of the NU8 Network Upgrade) is Draft, created 2026-12-04; activation heights Testnet and Mainnet "To be determined"; draft consensus branch ID `0x42E13092`; draft min network protocol version Testnet `170200` / Mainnet `170210`; v7 transactions (ZIP 248, Draft) added, v5 and v6 stay valid | 2026-12-09 | [ZIP 280](https://zips.z.cash/zip-0280) |
| NU8 contents (all Draft) | ZIP 219 (no new value into Sapling), ZIP 248 (v7 format), ZIP 233, ZIP 2002, ZIP 1018. Post-quantum transparent ZIPs 273, 274 and 333 are open pull requests zcash/zips#1518, #1520, #1521, not yet in the ZIP index | 2026-12-09 | [ZIP 280](https://zips.z.cash/zip-0280), [ZIP 219](https://zips.z.cash/zip-0219), [PR 1518](https://github.com/zcash/zips/pull/1518), [PR 1520](https://github.com/zcash/zips/pull/1520), [PR 1521](https://github.com/zcash/zips/pull/1521) |
| Ironwood quantum recoverability | ZIP 2005 Final; live with the Ironwood pool since NU6.3; does not by itself make Zcash quantum secure | 2026-12-09 | [ZIP 2005](https://zips.z.cash/zip-2005) |
| ZIP 223 (20-second blocks) | Draft; block spacing stays 25 s (ZIP 218) | 2026-12-09 | [ZIP 223](https://zips.z.cash/zip-0223) |
| NU7 transaction versions / Sprout | v4 invalid from NU7, v5 and v6 valid; Sprout funds unspendable (not burned; "may never be re-enabled") | 2026-12-09 | [ZIP 2003](https://zips.z.cash/zip-2003), ZIP 259 |
| NU7 consensus branch ID | `0x77190AD9` | 2026-11-26 | ZIP 259 |
| NU7 min network protocol version | Testnet `170180` / Mainnet `170190` | 2026-11-26 | ZIP 259 |
| NU7 block spacing / shielded action limits | 25 s; global 330, Orchard 330, Ironwood 330, Sapling 300 I/O, Sprout 0 | 2026-11-26 | [ZIP 218](https://zips.z.cash/zip-0218) (Final) |
| NU7 default expiry delta guidance | 120 blocks (was 40; ~50 min wall-clock) — non-consensus | 2026-11-26 | ZIP 218 |
| NU6.3 activation heights | Mainnet 3,428,143; Testnet 4,134,000 | 2026-12-09 | ZIP 258 (Final) |
| NU6.3 consensus branch ID | `0x37A5165B` | 2026-11-26 | ZIP 258 |
| NU6.3 min network protocol version | `170160` (both networks — last shared value; ZIP 204 requires distinct from NU7) | 2026-11-26 | ZIP 258 |
| ZIP 316 (Unified Addresses) | Revision 0 active; Revision 1 withdrawn; Revision 2 draft | 2026-12-09 | [ZIP 316](https://zips.z.cash/zip-0316) |
| ZIP 317 (conventional fee) | Rev 0 active; Rev 1 (Ironwood contribution) active, enacted at NU6.3; Rev 2 Proposed (ZIP 2009: `marginal_fee` 5,000 → 1,000, `weight_ratio_cap` 4 → 10) | 2026-12-09 | [ZIP 317](https://zips.z.cash/zip-0317) |
| ZIP 320 (TEX addresses) | Active; `tex`/`textest` HRP, Bech32m P2PKH re-encode | 2026-12-09 | [ZIP 320](https://zips.z.cash/zip-0320) |
| ZIP 321 (payment URIs) | Active | 2026-12-09 | [ZIP 321](https://zips.z.cash/zip-0321) |

## Thus Spoke Zakura (`zcashlabs/thus-spoke-zakura`)

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Workspace version | `0.5.0` | 2026-11-26 | `Cargo.toml` |
| Default runtime | native since v0.5.0; `start --docker` for Docker images; source builds need `build --dev` + `start --docker` or `--runtime-dir` | 2026-11-26 | `AGENTS.md`, `CHANGELOG.md` |
| Packages / binary | `ths-cli`, `ths-server`; package `thus-spoke-zakura`, binary `ths` | 2026-10-02 | `Cargo.toml` |
| Rust toolchain | `1.98.0` (`rust-toolchain.toml`); Node `24` for `web/` | 2026-10-02 | `rust-toolchain.toml`, `ci.yml` |
| Pinned node image | `zakuracore/zakura:1.7.0` (`ZAKURA_IMAGE` in `runtime/images.rs`, Docker runtime); native bundle builds `zakurad` from `zakura_commit` `c572f8faf88e58dcaefd80ec8e4ed05f2d8643b6`, the Zakura `v1.7.0` tag commit | 2026-11-26 | `crates/ths-cli/src/runtime/images.rs`, `native/runtime.json` |
| zcashd-compat sidecar image | `zakuracore/zcashd` — current docs tag `v1.3.1` (schedules Mainnet NU7; `v1.2.0` is Testnet-only for NU7; zcashd-versioned, independent of Zakura tags) | 2026-11-26 | `zakura` repo `docs/zcashd-compat.md` |
| App / lightwalletd images | `ghcr.io/zcashlabs/thus-spoke-zakura-app`, `-lightwalletd` | 2026-10-16 | `crates/ths-cli/src/runtime/images.rs`, `release.yml` |
| Wallet crate pins | `zakura-{keys,primitives,proofs,orchard,sapling-crypto,transparent,zip321} = 4.0.0`; `zakura-client-{backend,sqlite} = 0.1.0-rc9.4`; no direct `zakura-pczt` pin (PCZT via the `zakura-primitives` `pczt` feature); imported under `zcash_*` aliases. Upstream pins, not crates.io latest | 2026-11-26 | `crates/ths-server/Cargo.toml` |
| Account layout | accounts `1..=5` user-facing; account `6` treasury/miner | 2026-10-02 | `db.rs` |
| Default loopback ports | dashboard `32805`, RPC `18232`, lightwalletd `9067`, P2P `18233` (+offset stride 10) | 2026-10-16 | `crates/ths-cli/src/runtime/instance.rs` |
| Shielded pool | Ironwood; `orchard` rejected as destination pool post-NU6.3 | 2026-10-02 | `crates/ths-server/src/api/payments.rs`, `wallet/payments.rs` |
| Wallet DB schema names | `ext_tsz_*` — intentionally kept for migration stability despite the crate rename | 2026-10-16 | `crates/ths-server/src/wallet/journal.rs`, `wallet/recovery.rs` |
| Dev API env var | `THS_DEV_API` (not `TSZ_DEV_API`) | 2026-10-02 | `AGENTS.md` |
| Regtest NU activation | NU5–NU6.3 at height 1 in generated `zakurad.toml`; NU7 at the instance's stored height (`DEFAULT_NU7_ACTIVATION_HEIGHT = 1`, `ths start --nu7-height`), mirrored by `regtest_network_with_nu7` | 2026-11-26 | `crates/ths-server/src/bootstrap/config.rs`, `network.rs` |
| Address-faucet idempotency | `faucet_address` requires a key; `claim_address_faucet` persists to `address_faucets`; replay resumes the operation; `activities`/`address_faucets` share one key space (`IdempotencyConflict`) | 2026-10-16 | `crates/ths-server/src/api/payments.rs`, `db/address_faucet.rs`, `db/activity.rs`, `payments/progression.rs` |
| Address-faucet replay tests | `confirmed_address_faucet_replays_without_sending_a_second_payment`, `address_faucet_replay_survives_restart_and_rejects_conflicting_intents`, `address_faucet_reconciles_the_original_txid_after_a_lost_broadcast_response` | 2026-10-16 | `crates/ths-server/tests/unit/api/payments/tests.rs`, `tests/unit/db/address_faucet/tests.rs`, `tests/unit/payments/submission/tests.rs`; pair legacy adapter tests with production progression tests |
| CI live cases | `activity_recovery` selects seven: `broadcast_recovers_after_auto_mine_failure`, `concurrent_identical_sends_have_one_chain_effect`, `address_faucet_retry_after_server_restart_pays_each_destination_once`, `queued_send_retry_survives_lost_response_and_restart`, `queued_external_faucet_retry_survives_lost_response_and_restart`, `reorg_and_rollback_preserve_canonical_wallet_and_payment_state`, `external_ironwood_memo_is_recovered_by_receiving_wallet_sync`; the 10k-block workload is not selected | 2026-10-27 | `.github/workflows/ci.yml` |
| Chain SSE invalidation | status, blocks, mempool, block, transaction, wallet-transaction, address | 2026-10-27 | `web/src/hooks/useServerEvents.ts` `TOPICS.chain` |
| Runtime / payment orchestration owners | `runtime/startup.rs::start_owned`; `payments/progression.rs::payment_confirmation_loop` | 2026-10-16 | `crates/ths-cli/src/runtime/startup.rs`, `crates/ths-server/src/payments/progression.rs` |

## Zcash JS (`zcashlabs/zcashjs`)

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Package | `@zcashlabs/zcash.js` npm `latest` `0.1.3`; npm `next` `1.0.0-rc.1`; no `0.1.4` was published | 2026-12-09 | npm dist-tags, GitHub releases v0.1.3 and v1.0.0-rc.1 |
| Node engine | `22.23.4` at `0.1.3` (exact pin); `^22.23.4 \|\| ^24.22.1 \|\| >=26.12.1` at `1.0.0-rc.1` | 2026-12-09 | `package.json` `engines`, `CHANGELOG.md` |
| Bundled consensus | `zcash_protocol` `0.10.6` through NU6.3; `1.0.0-rc.1` presets carry genesis + activation through NU7 (mainnet 3543405, testnet 4465026) as version-2 documents; `0.1.3` presets leave NU7 inactive | 2026-12-09 | `docs/api/networks-amounts.md` |

## Sprout→Sapling migration tool (zcashd docs, historical)

The tool no longer has a live use: zcashd halted at block 3,417,100 on 2026-07-18
([end-of-life notice](https://zcash.github.io/zcash/user/end-of-life.html)), and
from NU7 Sprout funds are unspendable (ZIP 2003). The rows record what the doc
says, for reading old migration output.

| Fact | Value | Verified | Source |
| --- | --- | --- | --- |
| Available since | zcashd `2.0.5-2` | 2026-11-26 | [Sprout-to-Sapling Migration](https://zcash.readthedocs.io/en/master/rtd_pages/sapling_turnstile.html) |
| Batch cadence | up to 5 transactions whenever the blockchain reaches a 500-block-height interval | 2026-11-26 | same page |
| End condition | auto-disables when the wallet's Sprout balance falls below 0.01 ZEC | 2026-11-26 | same page |

## Machine-checkable facts

Each block maps a `pattern` (regex appearing in repo docs) to the canonical
`value`. A doc line is stale when the match does not contain the value after
normalisation (backticks, commas, spaces and case ignored) — a pattern may match
a span around the value, but a truncated value never passes. Without a `pattern`,
only the verification date and optional upstream oracle are checked. Keep one
`pattern` per fact; make it match the whole token
(e.g. `name:version`). A block may instead set `kind: forbid` (no `value`
needed): every match of the pattern is then a stale-claim failure — use this
for "X does not exist / X is not required" statements that upstream has since
made false. With `negation: true`, a forbid match inside a negated sentence
("X is *not* a consensus rule") is skipped, so the fact can cover claims that
correct prose correctly denies.

A block can also name its oracle: `upstream` is a raw URL of the file that
states the value, and `extract` is a regex whose first group captures it.
`python3 docs/check-facts.py --upstream` compares every oracle with `value` by
exact normalised equality, and the PR fact check uses the same oracles for the
lines a PR changes. Prefer an oracle whenever the value lives in a parseable
upstream file — this works for `.rst` ZIP sources as well as `.md`.
`upstream` must point at an allowed host, and GitHub URLs only count when the
repo owner is an official org — see `ORACLE_HOSTS`/`GITHUB_SOURCE_OWNERS` in
`docs/check-facts.py`.

For unordered source lists, set `extract_all: true`: every first capture is
collected into a comma-separated set and compared without regard to order. Use
this for selected CI case names. A `coverage` regex scopes extraction to each
selector line; every scope must yield exactly one capture or verification is
incomplete, including partially changed selector syntax. Behavioral oracles may omit `pattern` and
compare a source expression or owning symbol directly. Changed expressions or
case sets are drift; moved files and unrecognized formats leave verification
incomplete. A source-text oracle detects change for review; it does not prove
runtime behavior.

Exit statuses: `0` means the requested checks completed without contradictions,
`1` means a contradiction or invalid definition, and `2` means upstream
verification was incomplete. Without `--upstream`, `0` establishes local claim
consistency only. The nightly workflow reports and fails incomplete verification;
the PR claim report keeps its advisory policy and labels unverified rows.

```facts
id: ths-ci-live-cases
value: address_faucet_retry_after_server_restart_pays_each_destination_once, broadcast_recovers_after_auto_mine_failure, concurrent_identical_sends_have_one_chain_effect, external_ironwood_memo_is_recovered_by_receiving_wallet_sync, queued_external_faucet_retry_survives_lost_response_and_restart, queued_send_retry_survives_lost_response_and_restart, reorg_and_rollback_preserve_canonical_wallet_and_payment_state
verified: 2026-10-19
source: .github/workflows/ci.yml — exact ignored live selections
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/.github/workflows/ci.yml
extract: --exact\s+([A-Za-z_][A-Za-z0-9_]*)
extract_all: true
coverage: ^.*--ignored\b.*$
```

```facts
id: ths-chain-invalidation
value: [[...queryKeys.status], ['blocks'], [...queryKeys.mempool], ['block'], ['transaction'], ['wallet-transaction'], ['address']]
verified: 2026-10-27
source: web/src/hooks/useServerEvents.ts — TOPICS.chain expression
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/web/src/hooks/useServerEvents.ts
extract: ^  chain:\s*(\[\s*\n(?:    .*\n)+?  \]|\[[^\n]*\]),$
```

```facts
id: ths-runtime-startup-owner
value: start_owned
verified: 2026-10-16
source: crates/ths-cli/src/runtime/startup.rs — production startup entry
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/crates/ths-cli/src/runtime/startup.rs
extract: ^\s*fn (start_owned)\(
```

```facts
id: ths-payment-worker-owner
value: payment_confirmation_loop
verified: 2026-10-16
source: crates/ths-server/src/payments/progression.rs — background payment progression
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/crates/ths-server/src/payments/progression.rs
extract: ^pub\(crate\) async fn (payment_confirmation_loop)\(
```

```facts
id: zakura-image
value: zakuracore/zakura:1.7.0
pattern: zakuracore/zakura:[0-9a-zA-Z.\-]+
verified: 2026-12-09
source: crates/ths-cli/src/runtime/images.rs (ZAKURA_IMAGE)
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/crates/ths-cli/src/runtime/images.rs
extract: const ZAKURA_IMAGE: &str = "([^"]+)"
```

```facts
id: ths-rust-toolchain
value: 1.98.0
pattern: Rust 1\.[0-9]+\.[0-9]+|rust-toolchain[^;\n]*1\.[0-9]+\.[0-9]+
verified: 2026-10-02
source: rust-toolchain.toml
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/rust-toolchain.toml
extract: ^channel = "([^"]+)"
```

```facts
id: nu7-testnet-height
value: 4,465,026
pattern: 4,?465,?026|NU7[^\n]{0,40}Testnet[^\n]{0,40}[0-9][0-9,]{5,}[0-9]
verified: 2026-12-09
source: ZIP 259
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0259.md
extract: ^ACTIVATION_HEIGHT \(NU7\)\n: Testnet: ([0-9]+)
```

```facts
id: nu7-mainnet-height
value: 3,543,405
pattern: 3,?543,?405|NU7[^\n]{0,40}Mainnet[^\n]{0,40}height[^\n]{0,4}[0-9][0-9,]{5,}[0-9]
verified: 2026-12-09
source: ZIP 259 (Final); zcash/zips README.rst "Settled Mainnet Network Upgrade"
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0259.md
extract: ^ACTIVATION_HEIGHT \(NU7\)\n: Testnet: [0-9]+\n: Mainnet: ([0-9]+)
```

```facts
id: nu7-branch-id
value: 0x77190AD9
pattern: 0x77190AD9
verified: 2026-12-09
source: ZIP 259
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0259.md
extract: ^CONSENSUS_BRANCH_ID\n: `?(0x[0-9A-Fa-f]{8})
```

```facts
id: nu63-branch-id
value: 0x37A5165B
pattern: 0x37A5165B
verified: 2026-12-09
source: ZIP 258
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0258.md
extract: ^CONSENSUS_BRANCH_ID\n: `?(0x[0-9A-Fa-f]{8})
```

```facts
id: nu63-mainnet-height
value: 3,428,143
verified: 2026-12-09
source: ZIP 258
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0258.md
extract: ^ACTIVATION_HEIGHT \(NU6\.3\)\n: Testnet: [0-9]+\n: Mainnet: ([0-9]+)
```
```facts
id: nu8-zip280-status
value: Draft
verified: 2026-12-09
source: ZIP 280 Status line
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^\s*Status:\s*(\S+)
```
```facts
id: nu8-mainnet-height
value: To be determined.
verified: 2026-12-09
source: ZIP 280 ACTIVATION_HEIGHT (NU8); the value must change to a number when the ZIP assigns heights
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^ACTIVATION_HEIGHT \(NU8\)\n: Testnet: [^\n]*\n: Mainnet: ([^\n]*)
```
```facts
id: nu8-testnet-height
value: To be determined.
verified: 2026-12-09
source: ZIP 280 ACTIVATION_HEIGHT (NU8)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^ACTIVATION_HEIGHT \(NU8\)\n: Testnet: ([^\n]*)
```
```facts
id: nu8-branch-id
value: 0x42E13092
verified: 2026-12-09
source: ZIP 280 CONSENSUS_BRANCH_ID (Draft)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0280.md
extract: ^CONSENSUS_BRANCH_ID\n: `?(0[xX][0-9A-Fa-f]{8})
```
```facts
id: nu8-not-live
kind: forbid
negation: true
pattern: (?i)\bNU8\b[^\n.;]{0,40}\b(?:is|has been|was)\s+(?:live|activated|deployed|scheduled)\b|\bNU8\b[^\n.;]{0,20}\bactivat(?:ed|es)\s+(?:at|on)\b
verified: 2026-12-09
source: ZIP 280 is a Draft with activation heights "To be determined"; NU8 is not live or scheduled
```

```facts
id: ths-workspace-version
value: 0.5.0
verified: 2026-12-09
source: Cargo.toml ([workspace.package])
upstream: https://raw.githubusercontent.com/zcashlabs/thus-spoke-zakura/main/Cargo.toml
extract: ^\[workspace\.package\]\n(?:.*\n)*?version = "([^"]+)"
```

```facts
id: address-faucet-idempotency
kind: forbid
pattern: faucet[^\n]{0,100}(?:no idempotency|(?:creates?|has|requires?|needs?|with) no activity row|does not (?:create|persist)[^\n]{0,30}(?:activity|row)|without (?:an? )?idempotency)|(?:no idempotency|no activity row)[^\n]{0,60}faucet
verified: 2026-10-16
source: crates/ths-server/src/api/payments.rs — production faucet_address requires the key and persists via db/address_faucet.rs::claim_address_faucet; payments/progression.rs resumes intent
```

```facts
id: nu63-tx-versions
kind: forbid
pattern: transactions are (?:all )?version 6|(?:all|only) transactions (?:are|use|must be) (?:v6|version 6)|v6[- ]only transactions|version 6 transactions only
verified: 2026-10-08
source: ZIPs 229/2003 — NU6.3 permits v4, v5, and v6; v6 is required for Ironwood outputs and v4 is disallowed only from NU7
```
```facts
id: nu63-orchard-receives
kind: forbid
negation: true
pattern: (?i)\b(?:new|incoming)\s+(?:shielded\s+)?(?:value|notes?|outputs?)\b[^\n.;:!]{0,30}\b(?:goes?|flows?|sent|moves?|moved|enters?|entered|to|into)\b[^\n.;:!]{0,15}\bOrchard\b|\bOrchard\b[^\n.;:!]{0,40}\b(?:receives?|accepts?|gets)\s+(?:new|incoming)\b
verified: 2026-10-12
source: ZIP 229/NU6.3 — new shielded value goes to Ironwood; Orchard is spend-only for new value post-NU6.3
```

```facts
id: zip317-consensus
kind: forbid
negation: true
pattern: (?i)\bZIPs? ?317\b[^\n]{0,50}\bconsensus\b|\bconsensus\b[^\n]{0,50}\bZIPs? ?317\b
verified: 2026-10-12
source: ZIP 317 — the proportional fee is a wallet convention, not a consensus validity rule
```

```facts
id: zip320-tex-fixture
value: t1VmmGiyjVNeCjxDZzg7vZmd99WyzVby9yC
pattern: t1VmmGiyjVNeCjxDZzg7vZmd99WyzVby9yC
verified: 2026-11-26
source: ZIP 320 reference implementation — transparent P2PKH fixture address (rst oracle coverage)
upstream: https://raw.githubusercontent.com/zcash/zips/main/zips/zip-0320.rst
extract: bs58check\.decode\('([^']+)'\)
```

```facts
id: zcashjs-version
value: 0.1.3
pattern: zcashjs.{0,3}v?0\.1\.[0-9]+
verified: 2026-12-09
source: npm dist-tag latest (no allowed oracle host); GitHub release v0.1.3
```

```facts
id: zcashjs-node-engine
value: 22.23.4
pattern: [Nn]ode.{0,10}22\.23\.[0-9]+
verified: 2026-12-09
source: package.json at tag v0.1.3
```

```facts
id: zcashjs-protocol-crate
value: 0.10.6
pattern: zcash_protocol.{0,5}[0-9]+\.[0-9]+\.[0-9]+
verified: 2026-11-26
source: docs/api/networks-amounts.md — preset activation maps match bundled zcash_protocol
upstream: https://raw.githubusercontent.com/zcashlabs/zcashjs/main/docs/api/networks-amounts.md
extract: zcash_protocol.{0,4}?([0-9]+\.[0-9]+\.[0-9]+)
```

```facts
id: sprout-migration-since
value: 2.0.5-2
pattern: since zcashd (?:\*\*)?[0-9]+\.[0-9]+\.[0-9]+-[0-9]+|zcashd ≥ ?[0-9]+\.[0-9]+\.[0-9]+-[0-9]+
verified: 2026-11-26
source: zcashd docs — "As of version 2.0.5-2 of zcashd" the tool is available
upstream: https://zcash.readthedocs.io/en/master/rtd_pages/sapling_turnstile.html
extract: As of version ([0-9.\-]+)
```

```facts
id: sprout-migration-interval
value: 500
pattern: [0-9]+[- ]block[- ]height interval
verified: 2026-11-26
source: zcashd docs — batches "whenever the blockchain reaches a 500 block height interval"
upstream: https://zcash.readthedocs.io/en/master/rtd_pages/sapling_turnstile.html
extract: ([0-9]+) block height interval
```

```facts
id: sprout-migration-batch-cap
value: 5
pattern: up to [0-9]+ transactions
verified: 2026-11-26
source: zcashd docs — "creating up to 5 transactions" per interval
upstream: https://zcash.readthedocs.io/en/master/rtd_pages/sapling_turnstile.html
extract: up to ([0-9]+) transactions
```
