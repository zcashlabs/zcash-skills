---
name: zcash-nu8-bonsai
description: Use when implementing, reviewing, testing, or operating NU8 activation, consensus branch ID 0x42E13092, v7 transactions, Bonsai or post-quantum transparent outputs, ZIP 273/274/333 receivers and derivation, the Sapling deposit stop, or preparing wallets, indexers, miners, light services, or nodes for NU8.
---

# Zcash NU8 Bonsai

Use this skill for NU8 readiness and Bonsai post-quantum transparent spending. First resolve the target network, current height, exact node and service releases, wallet SDK, and Draft ZIP revisions. NU8 behavior is network- and height-dependent: public Testnet, Mainnet, configured Testnet, and Regtest do not share one answer.

Load [the NU8 and Bonsai reference](references/nu8-bonsai.md) before implementing or reviewing this surface. For general consensus method, load [zcash-protocol](../zcash-protocol/SKILL.md). For Unified Address parsing and receiver selection, load [zcash-wallet](../zcash-wallet/SKILL.md). For `@zcashlabs/zcash.js`, load [zcashjs](../zcashjs/SKILL.md).

## Non-negotiable boundaries

- Read ZIP 280 for the current Draft status, consensus branch ID, activation heights, and minimum network protocol versions. Sign and validate with the consensus branch ID active at the target height. Do not hard-code branch IDs, heights, transaction encodings, or network schedules in shipped code; read them from the pinned network parameters or implementation.
- In the NU8 epoch, nodes accept v5, v6, and well-formed v7 transactions when the other consensus rules permit them. Activate only the bundle and sighash variants named by ZIP 280.
- ZIP 219 stops new value entering Sapling from NU8 and forbids Sapling coinbase outputs. Do not invent a rule that existing Sapling funds are burned or immediately unspendable. Prefer Ironwood for new shielded receivers. Do not describe Ironwood change as mandatory for every ordinary Sapling spend; if a transaction has a Sapling output, do not fund it with inputs from outside Sapling, and use ZIP 318's extended migration procedure for migrations.
- A Bonsai output is transparent: its value, format, scheme, commitment, outpoint, and spend are publicly visible. It is not an Ironwood or Orchard payment, and NU8 does not ship a post-quantum shielded pool.
- A format 0, scheme 1 output commits to a Bonsai script. A single-key Bonsai public key is 40 bytes, its signature is 7,812 bytes, and ZIP 273 calculates a whole single-key input as 7,903 bytes. Do not reuse legacy P2PKH size or fee assumptions.
- Spending the same outpoint twice is invalid. Bonsai key reuse is a signing-budget problem: regular keys have a 2^21 budget and high-volume keys a 2^28 budget across every copy of the key.
- In zcashjs v2, PQ payments have one recipient and no memo. Bonsai or legacy-transparent recipients require explicit consent flags. Bonsai balance and history are opt-in and never part of ordinary totals.
- A watch-only wallet cannot derive more Bonsai public keys from public data. It can watch only the receivers in its exported append-only PQ list.

## Core workflow

1. Record network, current height, target height, transaction version, node release, light-service release and capabilities, SDK version, ZIP revision, account mode, and key origin.
2. Decode the recipient before proposing. Identify whether the selected receiver is Orchard/Ironwood, Bonsai typecode `0x04`, or legacy transparent, and whether expiry metadata makes the implementation refuse the address.
3. Review funding, recipient visibility, value, fee, change receiver, expiry, consent flags, signing-budget impact, and the exact operation or PCZT binding before signing.
4. For miners and node operators, check the exact release notes for coinbase transaction format, miner-address acceptance, protocol version, state migration, mempool policy, and support-end height before claiming readiness.
5. Treat broadcast as an operation-journal transition, not proof of inclusion. Recheck discovery coverage and server capability before assuming Bonsai funding is available. Test the integrated path on public Testnet or a controlled network with the same activation rules.
6. For a restore or watch-only import, verify derivation window state, provisioning, append-only list behavior, and rediscovery before asserting balance or spendability.

## Review examples

- A Bonsai-only address uses a Revision 2 `tu` Unified Address with exactly one provisional typecode `0x04` receiver. If an Orchard receiver is also present, the sender preference order is Orchard first, so "the address contains Bonsai" does not prove the payment used Bonsai.
- Reusing an issued Bonsai receiver publicly links payments to that receiver. ZIP 333 requires the wallet to tell the user that before showing the receiver again.
- A small Bonsai receipt can be economically unspendable because the input is large. In zcashjs 2.0.1 documentation, a one-input Bonsai-to-Bonsai spend with change quotes 250,000 zatoshis; inspect the actual proposal rather than memorizing that implementation figure.
- `coverage: 'incomplete'` or an absent Bonsai balance means discovery state is unknown, not zero. Check whether the light server reports `pqTransparentSupport` and whether provisioning and rediscovery completed.
- An exported PCZT may already have been signed elsewhere. Abandoning that operation in zcashjs requires explicit `confirmNoExternalSignature: true`; a signed operation cannot be cancelled as unsigned work.
- ZIP 280 remains a Draft and no post-quantum shielded pool is deployed. Do not turn Testnet activation, a Mainnet schedule, a release candidate, or a research prototype into a claim that Zcash is quantum-safe.

Report exact evidence: chain and height, node/service versions and capabilities, receiver type, funding route, reviewed recipient value and fee, key profile and budget accounting, operation id or PCZT association, submission observation, inclusion evidence, and post-scan wallet state.
