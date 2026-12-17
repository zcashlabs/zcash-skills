# NU8 and Bonsai reference

**NU8 is active on public Testnet from block 4,726,000 and on Mainnet from block 3,685,000. ZIP 280 is still a Draft, and the ZIPs README still names NU7 as the most recent settled Mainnet upgrade. Check the network and the current height before treating any NU8 rule as active on a given chain.**

Verified on 2026-12-17 against Draft ZIPs 280, 248, 219, 273, 274, 333, related NU8 ZIPs, zcashjs 2.0.1, Zebra v8.0.1, Zinder v0.43.0, lightwalletd v0.7.0, Zallet v0.1.0-beta.5, and node release notes. These ZIPs are still Drafts even though NU8 is active on both public networks. Pin exact revisions before implementing byte-level behavior.

## ZIP map

| ZIP | Status on 2026-12-17 | What it changes or defines |
| --- | --- | --- |
| [ZIP 280](https://zips.z.cash/zip-0280) | Draft | NU8 deployment, branch ID `0x42E13092`, Testnet 4,726,000, Mainnet 3,685,000, protocol versions 170200/170210, active v7 bundle and sighash variants |
| [ZIP 248](https://zips.z.cash/zip-0248) | Draft | Extensible v7 transaction format, bundle registry, shared transparent outpoint space, v7 sighash and authorization structure |
| [ZIP 239](https://zips.z.cash/zip-0239) | Final; ZIP 248 specifies NU8 changes to it | wtxid relay terminology and rules extended so v5 and later transactions, including v7, use the existing mechanism without a new inv type or protocol version |
| [ZIP 219](https://zips.z.cash/zip-0219) | Draft | Stops new value entering Sapling from NU8; coinbase transactions may not contain Sapling outputs; existing Sapling funds remain spendable under its rules |
| [ZIP 2002](https://zips.z.cash/zip-2002) | Draft | Explicit transaction fee bundle type 5 in v7 |
| [ZIP 233](https://zips.z.cash/zip-0233) | Draft | Explicit NSM value-pool delta for removing funds from circulation as bundle type 6 |
| [ZIP 273](https://zips.z.cash/zip-0273) | Draft | Transparent post-quantum outputs and inputs, provisional Unified Address receiver typecode `0x04`, UIVK list, relay-policy guidance |
| [ZIP 274](https://zips.z.cash/zip-0274) | Draft | Bonsai stateless hash-based signatures, public-key and signature sizes, regular and high-volume signer profiles |
| [ZIP 333](https://zips.z.cash/zip-0333) | Draft | Post-quantum transparent key derivation, initial restrictions, windows, receiver issue, change, and watch-only export behavior |
| [ZIP 374](https://zips.z.cash/zip-0374) | Revision 0 Draft | PCZT versions, including PCZT v3 as the only version that can carry a v7 transaction with explicit fee, NSM amount, PQ inputs, and PQ outputs |
| [ZIP 316](https://zips.z.cash/zip-0316) | Revision 0 active; Revision 1 withdrawn; Revision 2 draft | Unified Address and viewing-key encoding framework used by the ZIP 273 receiver |
| [ZIP 317](https://zips.z.cash/zip-0317) | Revision 3 Proposed in the index but Draft in `zip-0317.rst` | NU8 weighted fee guidance for legacy transparent and PQ input bytes and PQ outputs; status is inconsistent upstream |

ZIP 274 is the specification source for Bonsai. Its listed owners are Dev Ojha and Roman Akhtariev; do not attribute the scheme to a node or vendor implementation.

## Scope and security posture

Bonsai is a post-quantum transparent signature mechanism, not a shielded pool. ZIP 273 outputs and spends are visible on chain. ZIP 280 describes NU8 as immediate post-quantum mitigation and groundwork for a future post-quantum shielded pool; it does not by itself make Zcash categorically quantum-safe. ZIP 2005's quantum-recoverable Ironwood note plaintexts are already live from NU6.3, but that ZIP says it does not by itself make the protocol secure against quantum adversaries.

NU8 keeps v5 and v6 transactions valid and adds v7. In the NU8 epoch the active bundle pairs are transparent `(0, 0)`, coinbase `(1, 0)`, Sapling `(2, 0)`, Orchard `(3, 0)`, Ironwood `(4, 0)`, transaction fee `(5, 0)`, and ZIP 233 NSM `(6, 0)`. Sighash variant 0 is active for the Transparent, Sapling, Orchard, and Ironwood bundles. A v7 Sapling bundle entry must contain at least one Sapling Spend or Output description; if both `nSpendsSapling` and `nOutputsSapling` would be zero, the bundle must be omitted instead.

## Outputs, inputs, and outpoints

A ZIP 273 format 0 output is 42 bytes:

| Field | Bytes | Meaning |
| --- | ---: | --- |
| value | 8 | zatoshi value |
| format | 1 | currently format 0 |
| scheme | 1 | scheme 1 is Bonsai |
| commitment | 32 | BLAKE2b-256 commitment to the script body |

ZIP 248 places legacy transparent and PQ outputs in one shared outpoint space, with legacy outputs first. Except for the null-outpoint input of a pre-v7 coinbase transaction, ZIP 273 requires a legacy input to spend a legacy coin; every PQ input must spend a PQ coin and ZIP 248 forbids it from referencing the null outpoint. The output index alone does not identify the coin kind; validation uses the referenced coin. As with legacy transparent coins, an outpoint must refer to an unspent coin and no coin may be spent twice.

A PQ output created by coinbase is subject to the same 100-block maturity boundary as a transparent coinbase output. ZIP 248 also carries forward the transparent-coinbase spend restriction: if a legacy transparent input or PQ input of a v7 transaction spends an output created by coinbase, both the legacy transparent and PQ output counts must be zero.

A Bonsai public key is 40 bytes. A Bonsai signature is exactly 7,812 bytes. A single-key input script is 7,858 bytes and ZIP 273 calculates the whole single-key input as 7,903 bytes. The same signature format is used by regular and high-volume signer profiles. Do not size transactions, memory, or relay policy with legacy P2PKH assumptions.

ZIP 273 relay policy is separate from consensus. It recommends a default maximum of 320,000 bytes for the complete serialized transaction, applying to all transactions including those with no PQ inputs, and 163 KiB (166,912 bytes) per PQ input script even though the consensus maximum is 174,080 bytes. Nodes should allow up to 20 signature operations per PQ input under this policy, and the ZIP applies the existing dust formula to a 42-byte PQ output as dust below 57 zatoshis. In the ZIP's non-normative worked shape of only 1-of-20 inputs, one P2PKH output, and no other bundles, each input contributes 8,724 bytes and the default limit permits at most 36 inputs; that bound depends on transaction shape and node configuration.

## Keys, derivation, and reuse

ZIP 274 defines Bonsai as a stateless hash-based signature scheme derived from SPHINCS+ and keeping the SLH-DSA structure. The signing budget is not visible to verifiers and is not a hard cliff:

| Profile | Budget | Notes |
| --- | ---: | --- |
| regular | 2^21 signatures | intended for hardware wallets and phones |
| high-volume | 2^28 signatures | intended for exchanges, mining pools, and similar high-volume signers |

Count signatures across every copy of the key. A signer that could exceed the regular budget should use a high-volume key. A signer that could exceed the high-volume budget must count in durable shared storage and stop or move to a new key at the budget. Past the budget, security degrades gradually rather than causing immediate failure, but that is not permission to ignore accounting.

ZIP 333 derives keys through a ZIP 32 registered subtree. In path notation the draft gives:

```text
m_pq / 333' / coin_type' / account' / scope' / (index', tag)
```

The key origin contains network, account, scope, index, scheme, and mode. Coin type is 133 on Mainnet and 1 on Testnet/Regtest. All keys in one account use one mode. The wallet must record the mode; a restore uses regular mode unless the user states the account was high-volume. Recovery must use the original Bonsai revision.

The general draft parameters are settlement depth 100 blocks, external window width 10, and internal window width 5. The current initial restrictions override important parts of that design: internal-scope keys must not be derived, the external window width is 1, wallets are recommended to issue only external key index 0, and PQ change goes to the receiver of an already issued external key. If the transaction spends a PQ output, that key belongs to the account of a PQ output it spends; otherwise it belongs to the account the transaction spends from. Treat these restrictions as current draft behavior, not as a permanent design.

The window exists because no party can derive a Bonsai public key from public data. A full wallet must not issue or reserve indices at or beyond the window end, must watch every index below it, and must recompute the window as settled payments are found during restore. It must store an issued-index record before showing that receiver. If every key below the window end is issued, the wallet should explain that a fresh receiver becomes available only after a payment settles.

## Unified Addresses and watch-only export

ZIP 273 provisionally assigns ZIP 316 receiver typecode `0x04` to post-quantum pay-to-script-hash format 0. It remains provisional while ZIP 273 is Draft. Receiver data is 33 bytes: scheme byte plus 32-byte commitment. A sender selecting it copies the scheme and commitment unchanged into the format 0 output.

Production rules in the current Draft:

- Use the Revision 2 `tu` Unified Address form.
- Include exactly one typecode `0x04` receiver if one is present.
- ZIP 273 permits one Orchard receiver at the same diversifier index; after NU6.3 a payment to that receiver lands in Ironwood. ZIP 333 additionally forbids a full wallet from including that Orchard receiver when it has been shown in another address, including when a pre-activation transaction paid it.
- Do not combine the PQ receiver with P2PKH, P2SH, or Sapling receivers.
- Sender preference is Orchard first, then the PQ receiver.

A Revision 2 UIVK may contain one typecode `0x04` item whose data is one or more concatenated 33-byte entries. It is not permitted in a UFVK under ZIP 273. Entry `j` maps to diversifier index `j`. A watch-only wallet watches every entry but cannot derive entries beyond the exported list. For the same account, an exporter's updated list must retain every earlier entry at its index and append new entries. On reimport, a wallet must reject a list that changes an already known entry. It should add genuinely new entries while continuing to watch the earlier ones, and it must accept an identical list or a shorter prefix while continuing to watch its full known list.

Privacy is weaker than shielded receivers. A party holding the PQ list can link its entries to one account. Everyone can link payments to a reused receiver. Server-assisted discovery also reveals watched receivers to that server. Under the initial restrictions, using only external key index 0 also links change back to the same receiver. Do not present a Bonsai address as a privacy-preserving shielded address.

## zcashjs v2 payment behavior

zcashjs 2.0.1 puts Bonsai and Ironwood payments through the same operation lifecycle. Explicit funding selects the route:

| Funding | Inputs | Permitted recipient |
| --- | --- | --- |
| omitted or `'policy'` | configured v6 transaction policy | ordinary addresses |
| `'ironwood'` | Ironwood notes | Bonsai only with `allowBonsaiRecipient: true` |
| `'bonsai'` | discovered Bonsai coins | Ironwood; Bonsai with `allowBonsaiRecipient`; legacy transparent with `allowTransparentRecipient` |

Important implementation behavior:

- PQ payments have one recipient and no memo.
- A Unified Address carrying expiry metadata is refused before coins are reserved.
- Missing recipient consent fails `INVALID_ARGUMENT` with detail `RECIPIENT_CONSENT_REQUIRED`.
- `funding: 'ironwood'` to an ordinary address fails `UNSUPPORTED_POOL` with detail `UNSUPPORTED_ROUTE`.
- An ordinary proposal to a Bonsai-only recipient can fail `BONSAI_SEND_REQUIRED`.
- The engine re-checks discovery and funding before submission against a light server index that must report `pqTransparentSupport`.
- In 2.0.1, `wallet.send`, `wallet.broadcast`, and `pending.broadcast` can explicitly pass `bonsai: { accounts: [senderId], discovery: 'public' }` to permit one public discovery pass for that funding account on that call. It can reveal receivers to the light server, and startup recovery never requests it.
- Bonsai discovery is per-account and opt-in through `sync({ bonsai: { accounts, discovery: 'public' } })`.
- `wallet.bonsai.provision({ accountId, mnemonic, passphrase? })` derives keys requested by discovery without issuing an address. The documented restore order is sync, provision, sync, then `addresses.bonsai`.
- `getBalance({ accountId, bonsai: true })` reports a separate Bonsai value with coverage. It is never included in `amounts.total`; incomplete coverage is unknown, not zero.
- `getHistory({ accountId, bonsai: true })` reports Bonsai movements apart from ordinary `items` so the same value is not counted twice.
- zcashjs 2.0.1 documentation quotes 250,000 zatoshis for a one-input Bonsai-to-Bonsai spend with change and 260,000 zatoshis for a one-input Bonsai-to-Ironwood spend. Those are versioned implementation observations, not consensus constants.
- `wallet.addresses.bonsai({ ..., pqOnly: true })` can issue a Bonsai-only address. If `issued.reused` is true, the address is linkable to an earlier one; do not silently present it as fresh.

External signing uses a PCZT v3 export/import flow bound to the reviewed proposal. ZIP 374 Revision 0 is still a Draft; PCZT v3 is the only PCZT version that can carry a v7 transaction, and it can carry no other transaction version. It represents the NU8 transparent, Sapling, Orchard, Ironwood, fee, and ZIP 233 NSM bundles at variant 0, but not the coinbase bundle or any other bundle or sighash variant. The 2026-12-14 ZIP 374 update also adds `position` to a PCZT v3 `SaplingSpend`; a Constructor must set it when adding the spend without a witness, roles must reject a mismatch with the witness position, and a v7 signature does not commit to `witness`, so the witness may be absent at signing when `position` is set. A v3 PCZT can disclose PQ bodies and key origins before they are public, so handle it as sensitive data. A mismatched zcashjs request or reply fails `PCZT_ASSOCIATION_MISMATCH`. Export records exposure before returning bytes. Abandoning exported work requires `confirmNoExternalSignature: true`; signed work fails `ALREADY_SIGNED`. Broadcast sends the exact stored bytes through the operation journal.

## Fees and node policy

ZIP 317 remains wallet guidance, not consensus. Its Revision 3 publication state is inconsistent upstream on 2026-12-17: the zcash/zips index says Proposed while `zip-0317.rst` says Draft. The text applies to all transaction versions from NU8, raises the standard P2PKH input size to 160 bytes, and uses `ceiling((5T + P) / 800)` for v7 transparent inputs, where `T` is legacy transparent input effecting and authorizing bytes including `sighashInfo`, and `P` is encoded PQ input bytes. The transparent bundle count fields are excluded. Outputs count legacy transparent output bytes plus 42 bytes per PQ output. ZIP 273 calculates ten input actions for one 7,903-byte single-key input under that weighting.

Node implementations can differ. The Zebra v8.0.0 release notes say its Revision 3 mempool relay, eviction, and block-template implementation counts one logical action per 800 bytes of post-quantum input data, reducing the minimum for a single-key post-quantum spend to 4,000 zatoshis. Zakura v1.10.0 says its mempool and mining policy counts one action per 800 post-quantum input bytes or 160 legacy transparent input bytes, also giving a 4,000-zatoshi minimum for a single-key Bonsai spend with one standard output. Always identify whether a number came from ZIP guidance, a node relay floor, mining template selection, or a wallet engine.

## Acceptance matrix

| Layer | Evidence required before a support claim |
| --- | --- |
| Consensus | Network, height, branch ID, transaction version, active bundle pairs, sighash variant, and exact Draft ZIP revision |
| Node | Release notes showing NU8/v7 support, corrected authorization commitment, protocol version, state-format migration, mempool rules, RPC encoding, and support-end block |
| Light service | Exact release, indexed range, `pqTransparentSupport` or equivalent capability, transaction submission behavior, and compatibility with the selected node state format |
| SDK/wallet | Installed version, network parameter document, account mode and key provisioning, discovery coverage, proposal review, consent flags, operation journal, and recovery path |
| Signer | Key origin, profile, budget accounting across copies, seed/secret custody, PCZT association, and behavior after restart or loss |
| Chain evidence | Exact txid, block hash and height, input outpoints and coin kinds, output values/commitments, fee, confirmations, reorg handling, and post-scan wallet state |

Current release facts useful for that matrix, verified 2026-12-17:

- Zakura v1.10.0 is the latest stable release at verification. It schedules Mainnet NU8 at block 3,685,000, advertises protocol version 170210, uses Bonsai 0.4.0-rc.3, and supports paying a miner reward to a Bonsai receiver from NU8. Testnet nodes need v1.9.3 or newer for the corrected v7 authorization commitment.
- Zakura v1.10.1 is a pre-release, not a stable release. It moves the post-quantum verification dependencies to Common 7.0.0, Zcash Script 0.0.4, and Bonsai 0.4.0, moves expensive verification work off async worker threads, and updates its managed zcashd sidecar to v1.4.1.
- Zebra v8.0.1 is the latest release at verification, a drop-in upgrade over v8.0.0 that keeps the v30 database and makes peer reconnection more reliable. Both releases follow NU8 on Mainnet from block 3,685,000, advertise protocol version 170210, and end Mainnet support after block 3,777,123. The release candidates stop after block 3,680,355 and cannot follow NU8, and the notes tell even rc.1 Mainnet nodes to upgrade. The 8.0.x line corrects the rc.0 v7 authorizing-data commitment and rejects trailing bytes in `sendrawtransaction` and lightwalletd `SendTransaction` with error `-22`.
- zcashjs 2.0.1 has NU8 in its Testnet preset at block 4,726,000 and Mainnet preset at block 3,685,000. It rebinds earlier built-in Mainnet presets, and its upgrade documentation required devices on 2.0.0 to move to 2.0.1 before Mainnet reached that height; the boundary has passed, so treat a device still on 2.0.0 as pinned to the pre-NU8 `Nu8: null` Mainnet network document.
- Zinder v0.43.0 is the latest release at verification. It keeps the compact post-quantum inputs and outputs with `pqCompactSupport` that v0.41.0 added. That compact capability is separate from `pqTransparentSupport`: the compatibility guide reports `pqTransparentSupport` only for RocksDB `wallet` serving with the admitted projection, transaction bodies, and NU8 schedule, while `pqCompactSupport` can be true in either serving preset. Do not infer one capability from the other. RocksDB `light-wallet` deployments restart without a rebuild, while `wallet` and `explorer` presets rebuild the wallet projection from schema 5 to 6 and PostgreSQL deployments rebuild the canonical store from schema 12 to 13.
- lightwalletd v0.7.0 is the latest tagged release at verification. Its notes say v0.6.3 and earlier stop syncing at Mainnet activation block 3,685,000, which has now passed, so treat an unupgraded Mainnet deployment as already halted. It parses ZIP 248 v7 transactions, serves compact PQ inputs and outputs with `pqCompactSupport`, accepts single-receiver PQ Unified Addresses in the transparent address methods, and reports `pqTransparentSupport` only while a `getaddressbalance` probe of the backing node with a zero-commitment PQ address succeeds. The answer depends on the node behind the service, so verify the pair.
- Zallet v0.1.0-beta.5 is the latest tagged release at verification, and the first with NU8 support: it follows NU8 on Mainnet from height 3,685,000 and on Testnet from height 4,726,000. It reports the v7 coinbase bundle as a `coinbase` object in `getrawtransaction` and `decoderawtransaction`, selects inputs within the 320,000-byte ZIP 273 relay limit, and rejects a Sapling output mixed with inputs from outside the Sapling pool from NU8. Its `zallet-zebra` backend is built against the Zebra 8.0.0 crates and reads state format v30, so pair it with Zebra 8.0.x rather than a 7.x node.
- The December librustzcash NU8 releases now span the wallet integration line. `zcash_protocol` 0.12.1 sets the NU8 heights and `zcash_primitives` 0.32.1 implements the ZIP 248 v7 format. `zcash_transparent` 0.13.1 adds PQ inputs, outputs, verification, and signing; `zcash_address` 0.15.1 parses the ZIP 273 receiver; `zcash_keys` 0.18.1 adds ZIP 333 derivation and a PQ signer. `zcash_client_backend` 0.26.0 adds PQ balances, PQ transfers, and a `zip-48` feature; `zcash_client_sqlite` 0.24.0 provisions PQ receivers; `pczt` 0.11.0 adds the `v3` module that carries a v7 transaction with explicit fee, ZIP 233 amount, and PQ inputs and outputs. Read the exact crate changelog before relying on an integration piece, because the lower-level pieces shipped days before the integration line.
- `zakura-core/wallet-libraries` is separate from upstream `librustzcash`. At verification it marks `zakura-pczt`, `zakura-client-backend`, `zakura-client-sqlite`, and `zakura-wallet-lib` at 0.2.0-rc.8 while `zakura-pq-keys` remains at 0.2.0-rc.7, with changelogs describing PCZT v3, PQ transparent keys, discovery, and payment support. Treat that as release-candidate library work, not a stable wallet API or evidence of a deployed light service.

## Operator checklist

Before calling a node, miner, indexer, or light service NU8-ready, record all applicable items:

1. Network and current height; whether the target is public Testnet, Mainnet, configured Testnet, or Regtest.
2. ZIP 280 branch ID `0x42E13092`, activation height, and minimum network protocol version for that network: 170200 on public Testnet and 170210 on Mainnet.
3. Exact node release and support-end height. Zakura v1.10.0 is the stable Mainnet release checked here; v1.10.1 is a pre-release, and v1.9.3 is the Testnet correction floor. Zebra v8.0.1 is the Mainnet release checked here, with support ending after block 3,777,123; the v8.0.0 release candidates stop after block 3,680,355 and cannot follow NU8.
4. State-format and wallet-format consequences. Zebra v8.0.0 moves state v29 to v30 without a resync for a node on the correct chain but without downgrade support; direct readers upgrade in coordination. Zakura v1.9.2's format 35 is a different database format and must not be conflated with Zebra v30. In the same release, PQ outputs moved from SHA-256 script commitments to the ZIP 273 BLAKE2b-256 commitment; every PQ address changed and old SHA-256 outputs cannot be spent, so fund only newly generated receivers from a compatible release pair.
5. Miner address and coinbase behavior. From NU8, the documented Zebra and Zakura block templates use v7 coinbase transactions and Sapling receivers cannot be paid. A v7 coinbase has no transparent input: its coinbase bundle carries the height, subsidy, lockbox deposits, coinbase data, and miner signals, so integrations must not detect it only through `vin[0].coinbase`. Zakura v1.10.0 can pay a Bonsai receiver, while an Orchard receiver in the same address remains preferred for Ironwood unless policy rejects that pool. Zebra v8.0.0 also supports a Bonsai receiver on a network with NU8 scheduled, but a Sapling-only address prevents startup and a Bonsai-only template cannot be built before NU8; when the address has both Orchard and post-quantum receivers, it uses Orchard when the coinbase can pay it. ZIP 248 also applies 100-block maturity to a PQ output created by coinbase, and a v7 spend of any coinbase-created output through a legacy transparent or PQ input must have no legacy transparent or PQ outputs.
6. zcashd-compat sidecar version where used. Zakura v1.10.0 documentation pins zcashd v1.4.0 and says externally managed sidecars must run a compatible version from activation, which has now passed; the v1.10.1 pre-release moves that pin to v1.4.1. Zebra v8.0.x uses `zebra-compat-v1.4.0` for NU8 on both networks.
7. Transaction parser, indexer, light-server, and submission behavior for v7, including direct database compatibility, `valuePoolDeltas`, `coinbase`, `pqVin`/`pqVout` or equivalent decoding, `pqTransparentSupport` for address discovery, `pqCompactSupport` for compact data where present, and trailing-byte rejection behavior. Zinder documents those two capabilities as independent.
8. Mempool and mining fee policy separately from ZIP 317 wallet guidance. The Zebra 8.0.x line treats unmined transactions over 320,000 bytes as non-standard, allows a PQ input to spend an unmined PQ output, and counts one logical action per 800 bytes of PQ input data. Zakura v1.10.0 documents the same 800-byte PQ weighting; still verify the deployed release rather than assuming policy parity.

## Review before signing or broadcast

Record every item that can change funds or visibility:

1. Network, target height, branch/consensus context, expiry, and exact network parameter document.
2. Recipient address encoding, selected receiver, visibility, and whether recipient consent was explicit.
3. Funding route, selected notes or coins, input outpoints, recipient value, total fee, change receiver, and any unspent or incomplete discovery coverage.
4. Key origin, regular/high-volume mode, signatures already counted, remaining budget, and whether any copy of the key exists elsewhere.
5. Proposal id, review commitment, PCZT association, operation id, idempotency key, exact signed bytes, and prior submission attempts.
6. Node and service release/capability evidence, especially `pqTransparentSupport` for zcashjs Bonsai funding.
7. Post-broadcast oracle: exact txid, mempool or rejection evidence, mined block hash/height, confirmations, reorg behavior, rediscovered spend, and final ordinary plus Bonsai balances.

A successful HTTP call, a nonzero visible balance, or an address that merely contains a PQ receiver is not enough evidence.

## Sources

Last verified: 2026-12-17.

- [ZIP 273](https://zips.z.cash/zip-0273): PQ transparent outputs, shared outpoints, receiver typecode `0x04`, UIVK item, input sizes
- [ZIP 274](https://zips.z.cash/zip-0274): Bonsai keys, signatures, signer profiles, budgets, verification
- [ZIP 333](https://zips.z.cash/zip-0333): key derivation, initial restrictions, windows, receiver issue and watch-only export
- [ZIP 248](https://zips.z.cash/zip-0248) and [ZIP 280](https://zips.z.cash/zip-0280): v7 bundles, sighash variant, NU8 activation context
- [ZIP 317](https://zips.z.cash/zip-0317): Revision 3 weighted fee text and upstream status inconsistency
- [ZIP 374](https://zips.z.cash/zip-0374): PCZT v3 scope, v7-only rule, PQ body and key-origin sensitivity
- [zcashjs 2.0.1 send-shield](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/send-shield.md), [operations](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/operations.md), [changelog](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/CHANGELOG.md), and [networks](https://github.com/zcashlabs/zcashjs/blob/4610c63c6d56186a5374ac14d339256052b2c32d/docs/api/networks-amounts.md)
- [Zebra v8.0.1](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.1) and [v8.0.0](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0), [Zakura v1.10.0](https://github.com/zakura-core/zakura/releases/tag/v1.10.0), and [Zakura v1.10.1 pre-release](https://github.com/zakura-core/zakura/releases/tag/v1.10.1) release notes
- [Zinder v0.43.0](https://github.com/ZcashFoundation/zinder/releases/tag/v0.43.0) release notes and [lightwalletd compatibility guide](https://github.com/ZcashFoundation/zinder/blob/v0.43.0/docs/reference/lightwalletd-compatibility.md)
- librustzcash changelogs for [zcash_protocol](https://github.com/zcash/librustzcash/blob/main/components/zcash_protocol/CHANGELOG.md), [zcash_primitives](https://github.com/zcash/librustzcash/blob/main/zcash_primitives/CHANGELOG.md), [zcash_transparent](https://github.com/zcash/librustzcash/blob/main/zcash_transparent/CHANGELOG.md), [zcash_address](https://github.com/zcash/librustzcash/blob/main/components/zcash_address/CHANGELOG.md), [zcash_keys](https://github.com/zcash/librustzcash/blob/main/zcash_keys/CHANGELOG.md), [zcash_client_backend](https://github.com/zcash/librustzcash/blob/main/zcash_client_backend/CHANGELOG.md), [zcash_client_sqlite](https://github.com/zcash/librustzcash/blob/main/zcash_client_sqlite/CHANGELOG.md), and [pczt](https://github.com/zcash/librustzcash/blob/main/pczt/CHANGELOG.md)
- [zakura-core/common](https://github.com/zakura-core/common) and [zakura-core/wallet-libraries](https://github.com/zakura-core/wallet-libraries) package manifests and changelogs
