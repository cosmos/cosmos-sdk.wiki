The Cosmos SDK Core Team hosts bi-weekly Architecture Review calls on alternating Fridays at 4pm CET / 10am ET / 7am PT. These calls are an opportunity to discuss pending ADR's and host architectural conversations that warrant a longer discussion.

The meeting invite list is closed, but open to invitation and guest appearances from contributors working on important pieces of the SDK.

Notes are take on HackMD, and are archived here for wider visibility:

Rolling up [**Meeting Notes**](https://hackmd.io/puCjy9rJQiK1S_TzCKt5yw).

Past meeting notes:

- [2021.02.11 HackMD](https://hackmd.io/Ru5VZNxeQ4GWfahzxTESwg)
- [2021.01.28 HackMD](https://hackmd.io/puCjy9rJQiK1S_TzCKt5yw)
  Agenda: Decide about Expiration in authz (now it’s required); Custom sign modes; ADR-048 a multi-tier in-protocol gas price system; Event hoooks; gov: Only burn on vetoed proposals; ORM codegen; Overview of upcoming pulsar integration/sdk.Msg changes;
- [2021.01.14 HackMD](https://hackmd.io/gJoyev6DSmqqkO667WQlGw)
  Agenda:  State sync hooks for app modules;  ABCI++/BaseApp++ updates.
- [2021.12.17 HackMD](https://hackmd.io/1-NGGWQ8SkeElQxkrwKIgA)
- [2021.10.08 HackMD](https://hackmd.io/lZl5_2UhSEmA_Dg5z0ghUw)
  - **Agenda Items:** ADR-38 serialization and streaming, x/bank.Send to implement IBC, gRPC Query Load test, Protobuf interface codegen, ABCI++/BaseApp++
- [2021.09.24 HackMD](https://hackmd.io/G722tacjQC67I3ZVkNTv6g)
  - **Agenda Items:** Structure x/upgrade.Plan, ADR 043 Interchain Identifiers, Upgrade Determinism, Auxiliary Sign Modes, ADR-038 Implementation
- [2021.09.10 HackMD](https://hackmd.io/9Sx1BvcuTaWlfgjVxnMLvA)
  - **Agenda Items:** Extend Software Upgrade Proposal Plan, Event History / Event Hooks, Tendermint / Cosmos IPLD, migration from Amino multisig
- [2021.08.27 HackMD](https://hackmd.io/zt7u2WMWQLaTvSVG2qdEMw)
  - **Agenda Items:** Event History / Event Hooks, Expedited Governance Proposal, ADR for Check/Deliver Tx Middleware, x/bank.Send + IBC, Decompose BaseApp into Middleware
- [2021.08.13 HackMD](https://hackmd.io/n7xr5crMQ3KdAFQWeH5DwA)
  - **Agenda Items:** Tendermint v0.35 Key Migration, Deprecate x/params, Decide about future of sdk.Dec, Event History / Event Hooks, Protobuf Guidelines
- [2021.07.30 HackMD](https://hackmd.io/vh9ck9qvSiaM1ivb50NWMg)
  - **Agenda Items:** Sign Mode Textual or JSON, ADR-40 Updates
- [2021.07.16 HackMD](https://hackmd.io/v6hbH275RDOykYYAN0n-JA)
  - **Agenda Items:** ADR-40 and IBC, x/gov deposit queries, moving bech32 prefixes to x/auth, separate go.mod's for modules, x/bank and x/nft interoperability, proto v2 codegen breaking changes
- [2021.07.02 HackMD](https://hackmd.io/_SwQNUtOQACEEz3Xhp9aaQ)
  - **Agenda Items:** Typed Events, ADR-043 NFT Module, Storage and SMT State Commitments, App Module Wiring
- [2021.06.18 HackMD](https://hackmd.io/6zdha7FTTuiIjgViJ4BJEw)
  - **Agenda Items:** x/bank denom metadata, ADR-043 NFT Module, x/gov & x/group Alignment, Meta Transactions support, ADR-33 and ADR-34, Protobuf versioning
- [2021.06.04 HackMD](https://hackmd.io/hDXDo2vKTqKJLJlij2SkSg)
  - **Agenda Items:** Meta Transactions support, Bank Module fund movement events, ADR043 NFT Module, ADR040 (use prefix instead of multistory)
- [2021.05.21 HackMD](https://hackmd.io/0SPw3slBT9SrwuIEe42mAQ)
  - **Agenda Items:** Updating module specs to align with ADR031, ADR036 Implementation & follow-ups, Typed Events, Gov deposits issue, ADR040, Module Hooks, Standardize Bank Module Funds Movement Events
- [2021.05.07 HackMD](https://hackmd.io/DkC39KuuQTi0iMBQ-b9Isw)
  - **Agenda Items:** Change sdk.Msg.GetSigners() return type, `SIGN_MODE_TEXTUAL`, Custom Protobuf service codeine, ADR033 Router
- [2021.04.22 HackMD](https://hackmd.io/FIbJihXeSA-L4_jUehYe-g)
  - **Agenda Items:** Remove ServiceMsg TypeURLs from ADR-031, Gov & Group Module aligment, ADR-040 SMT based storage, Epoched Staking, Hooks, ADR33 anti-reentry mechanism & app/module wiring
- [2021.04.09 HackMD](https://hackmd.io/eUmSGgJFQ9akClmNtphyBw?view)
  - **Agenda Items:** Gas Fee Framework, pulling in tm-db, discuss snapshotting hooks, x/gov & x/group alignment
- [2021.03.26 HackMD](https://hackmd.io/GbXm-C-aR_GxcWrT0TWjaw?view)
  - **Agenda Items:** ADR33, Min/Fixed Fees, DID updates, Rosetta Future, Technical Debt Refactoring, Module Readiness Checklists
- [2021.03.12 HackMD](https://hackmd.io/qjogzekARI2imNqjr2-54w?view)
  - **Agenda Items:** Keys discussion, Decimals in bank, TxBuilder UX (ADR031), QA Checklists, Performance Regressions
- [2021.02.26 HackMD](https://hackmd.io/Y80EV8FHQtaBJwGmmQ_hoQ?view)
  - **Agenda Items:** v0.42.4 Blockers, ADR Epoched Staking, ADR041 (in-place store migrations), Consensus Min Fees, Old ADRs review (Arb Signature, WASM based light client, modular server), DID Module & Group Module intersection
- [2021.02.12 HackMD](https://hackmd.io/yYIOaR2QQjauAOBdZOxIAQ?view)
  - **Agenda Items:** Gas-floor, Moving off gogoproto, Bank Refactor unsafe API, Tendermint event issue, Gov Split Votes
- [2021.01.29 HackMD](https://hackmd.io/CIusfoNYS2u99zBMm-8LNA?view)
  - **Agenda Items:** Discussion on `SIGN_MODE_TEXTUAL`, ADR028 (Public Key Addresses), ADR038 (State Listening), Rosetta API Balance Tracking Feature, Bank Module refactoring
- [2021.01.15 HackMD](https://hackmd.io/8f0Y-a4tSgeKTLO0eYWWcA?view)
  - **Agenda Items:** ADR028 Follow-ups, Group Module walkthrough, RFCs to improve ADR process, Gov Split Votes review, Fee distribution spec (slashing)
- [2020.12.18 HackMD](https://hackmd.io/Xl62thQZRtiZlk3V1GO5qg?view)
  - **Agenda Items:** ADR038, ADR033 (inter module communication), Stargate update, x/bank, group module in SDK, proto v2 learnings