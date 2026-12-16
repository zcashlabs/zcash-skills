# zcashskills

Agent skills for building on Zcash — the current stack, not your training data.

Zcash in 2026 is not the Zcash most models learned: `zcashd` is deprecated and
halted, the Orchard pool was sealed at NU6.3 in favor of Ironwood, NU7 is live
on Mainnet (25-second blocks, no v4 transactions, Sprout unspendable), NU8 is
active on public Testnet from block 4,726,000, and ZIP 280 schedules Mainnet
activation at block 3,685,000 while remaining a Draft. NU8 adds the v7
transaction format, Bonsai post-quantum transparent spending, and a Sapling
deposit stop; it does not make every wallet, indexer, or light-wallet service
ready. The dev stack is Zakura + lightwalletd/Zaino + the
`librustzcash`/`zakura-*` crates. [Thus Spoke
Zakura](https://github.com/zcashlabs/thus-spoke-zakura) runs that stack as a
disposable Regtest environment with a dashboard, faucet, and development wallet.
Each skill is a `SKILL.md` an agent reads before working; specialists keep depth
in `references/`.

## Skills

| Skill | Scope |
| --- | --- |
| [zcash](skills/zcash/SKILL.md) | Routes Zcash work across wallet, payments, light-client sync, and protocol rules. Start here when it's unclear which layer owns the task. |
| [zcash-wallet](skills/zcash-wallet/SKILL.md) | Accounts, seeds, keys, viewing authority, Unified Addresses, receiver selection, ZIP 321 payment requests. |
| [zcash-payments](skills/zcash-payments/SKILL.md) | Proposals, fees (ZIP 317), input selection, memos, expiry (ZIP 203), broadcast and confirmation. |
| [zcash-light-client](skills/zcash-light-client/SKILL.md) | Compact-block sync, birthdays, commitment trees, reorgs, service boundaries (lightwalletd/Zaino). |
| [zcash-protocol](skills/zcash-protocol/SKILL.md) | Consensus rules, network-upgrade activation, transaction encodings (v5/v6/v7), proof verification, node validation. |
| [zcash-nu8-bonsai](skills/zcash-nu8-bonsai/SKILL.md) | NU8 Bonsai keys, recipients, Unified Address receiver handling, signature budgets, consent, and payment evidence. |
| [zcashjs](skills/zcashjs/SKILL.md) | The `@zcashlabs/zcash.js` SDK: public/light clients, local wallets, proposals, NU8 Bonsai payments, send/shield, PCZT signing, recovery on Node, browsers, and React Native. |
| [sprout-rescue](skills/sprout-rescue/SKILL.md) | Sprout holders after NU7 (funds unspendable, keys only in `wallet.dat`), recovery-service scams, and the historical `z_setmigration` tool. |
| [zakura](skills/zakura/SKILL.md) | The Zakura full node (`zakurad`): install, zcashd-compat mode, pruning/snapshots, Regtest, P2P v2. |
| [ths](skills/ths/SKILL.md) | Routes work in the [Thus Spoke Zakura](https://github.com/zcashlabs/thus-spoke-zakura) repo — a disposable Zcash Regtest stack. |
| [ths-runtime](skills/ths-runtime/SKILL.md) | `ths` CLI, named instances (native or Docker), service startup/cleanup, images, installer, endpoints. |
| [ths-wallet-server](skills/ths-wallet-server/SKILL.md) | `ths-server` wallet sync, treasury, send/faucet, APIs, activity, persisted state. |
| [ths-dashboard](skills/ths-dashboard/SKILL.md) | React dashboard, API schemas, query hooks, mutations, SSE updates. |
| [ths-regtest-verifier](skills/ths-regtest-verifier/SKILL.md) | Live Docker validation: real proofs, mining, recovery, reward history. |
| [ths-release](skills/ths-release/SKILL.md) | Versioned launcher builds, installer/updater, image tags, release workflows. |

The `zcash-*` skills are implementation-independent — use them with whatever
node/library the project pins. The `ths-*` skills describe a specific repository;
always confirm behavior against its current `AGENTS.md` and source.

## Site

`index.html` renders the skill set as a single static page — serve the repo
root (`python3 -m http.server`) and open `/`, or publish it with GitHub Pages
("Deploy from a branch" → `/ (root)`). After adding or removing `.md` files,
regenerate its embedded file list with `python3 docs/gen-manifest.py`.

## Usage

Install the whole `skills/` tree into your agent's skills directory — the
routers and references link between siblings (`../zcash-wallet/SKILL.md`,
`references/…`), so copying only some folders breaks routing:

```sh
cp -r skills/* ~/.claude/skills/   # user-wide, Claude Code
cp -r skills/* .agents/skills/     # per-project, Devin-compatible agents
```

The root `SKILL.md` is the entry point for agents that read a URL: point them
at `https://zcashlabs.github.io/zcash-skills/SKILL.md` (or the file itself).
It is not a discoverable skill on its own — each `skills/<name>/SKILL.md` is.

## Evaluations

[Agent evaluations](evals/README.md) compare three realistic THS investigation
tasks with and without the candidate skills and test catalog selection on positive
and near-miss prompts. These are separate from the deterministic fact-checker
tests. Model runs are opt-in; results include their provenance and limitations.

Run `python3 docs/check-facts.py` for local consistency and add `--upstream` to
compare registered version, behavior, CI-selection, and source-owner oracles.
Exit `1` reports contradictions or invalid definitions; exit `2` reports
incomplete upstream verification. The nightly drift workflow fails for either
status. A successful offline run does not establish upstream agreement.

## Sources and provenance

The `zcash-*` and `ths-*` skills were seeded from
[amiabix/zcash-and-ths-skills](https://github.com/amiabix/zcash-and-ths-skills)
and updated against the current
[thus-spoke-zakura](https://github.com/zcashlabs/thus-spoke-zakura) source
(the `tsz-*` crates are now `ths-*`, the shielded pool is Ironwood, and the
pinned node image is `zakuracore/zakura:1.7.0`).

Primary references:

- [zips.z.cash](https://zips.z.cash/) — protocol specification and ZIPs
- [zcash.readthedocs.io](https://zcash.readthedocs.io/en/latest/) — user/dev docs
  ([source](https://github.com/zodl-inc/zcash-docs)); note that several pages
  predate Unified Addresses, NU6, and the zcashd deprecation
- [z.cash/learn](https://z.cash/learn/) — concepts and ecosystem links
- [zcash/zcash-test-vectors](https://github.com/zcash/zcash-test-vectors) —
  official test vectors
- [zakura-core/zakura](https://github.com/zakura-core/zakura) — the Zakura node
- [zcash.github.io/ironwood](https://zcash.github.io/ironwood/) — the Ironwood
  pool book (NU6.3)

Last verified: 2026-12-16, against these sources for the current-state claims
above:

- [zcash/zips README.rst](https://github.com/zcash/zips/blob/main/README.rst)
  "Settled Mainnet Network Upgrade", [ZIP 259](https://zips.z.cash/zip-0259)
  and [ZIP 2003](https://zips.z.cash/zip-2003): NU7 and Sprout
- [ZIP 280](https://zips.z.cash/zip-0280) (Draft), [ZIP 248](https://zips.z.cash/zip-0248), [ZIP 273](https://zips.z.cash/zip-0273), [ZIP 274](https://zips.z.cash/zip-0274), [ZIP 333](https://zips.z.cash/zip-0333), and [ZIP 374](https://zips.z.cash/zip-0374): NU8 and post-quantum status
- [zcashjs 2.0.1 changelog at commit 4610c63](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/CHANGELOG.md); npm `latest`/`next` dist-tags were read with `npm view`, and no GitHub v2.0.1 release existed at verification
- [Zebra v8.0.0](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0), [Zakura v1.10.0](https://github.com/zakura-core/zakura/releases/tag/v1.10.0), and [Zakura v1.10.1 pre-release](https://github.com/zakura-core/zakura/releases/tag/v1.10.1): node release status
- [zcashd end-of-life notice](https://zcash.github.io/zcash/user/end-of-life.html)
  and [zcashd deprecation page](https://z.cash/support/zcashd-deprecation/)
- [Zallet book: Migrating from zcashd](https://zcash.github.io/zallet/zcashd/index.html)
- [zodl.com/about](https://zodl.com/about/): ECC's team formed ZODL
- [thus-spoke-zakura CHANGELOG](https://github.com/zcashlabs/thus-spoke-zakura/blob/main/CHANGELOG.md)
  v0.5.1

## License

MIT
