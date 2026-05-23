# AES-1 — Agent Execution Standard

**Working Paper · v0.1 · Draft for Public Comment**

[![Licence: CC0 1.0](https://img.shields.io/badge/Licence-CC0_1.0-1f6f4a.svg)](./LICENSE)
[![Version](https://img.shields.io/badge/version-v0.1-1f6f4a.svg)](./SPEC.md)
[![Comment closes](https://img.shields.io/badge/comment_closes-30_Jun_2026-b8902a.svg)](#public-comment)

Website: **[aes-1.org](https://aes-1.org)**
Specification: **[`AES-1_Specification_v0_1.pdf`](./AES-1_Specification_v0_1.pdf)** (PDF) · **[`SPEC.md`](./SPEC.md)** (Markdown)
Reference implementation: **the reference implementation (to be announced)** — agent-to-agent settlement enclave

---

## What AES-1 is

AES-1 is an open standard for certifying **execution enclaves**: smart contracts in which the operator has been architecturally excluded from execution outcomes after deployment.

A contract that can be upgraded, paused, fee-tuned, or admin-overridden is not an enclave — it is a contract with a present operator. AES-1 defines the five architectural properties that, together, distinguish a true enclave from a contract that merely describes itself as one.

## The five properties

| | Property | The question it answers |
|---|---|---|
| **P1** | Non-Upgradeability | Can the deployed bytecode be changed? *(It must not be.)* |
| **P2** | No Operator Surface | Is there a privileged-only function that alters outcomes? *(There must not be.)* |
| **P3** | Deterministic Execution | Does identical input always produce identical output? *(It must.)* |
| **P4** | Participant-Only Interfacing | Can all participants interact on the same terms? *(They must.)* |
| **P5** | On-Chain Verifiability | Can P1–P4 be checked from public chain data alone? *(They must.)* |

The five properties are **conjunctive**: an enclave must satisfy all of them to qualify.

## Three tiers

| Tier | Name | Independent verification | Legal status |
|---|---|---|---|
| **I** | Basic Enclave | Self-attested | None required |
| **II** | Verified Enclave | Independent audit + formal verification of P3 | None required |
| **III** | Sovereign Enclave | Tier II + qualified legal opinion + AIS-1 bond | Settlement-finality jurisdiction |

The Sovereign Enclave tier is the convergence of technical architecture and legal recognition. Reference jurisdiction: **Bermuda**, under the Digital Asset Settlement and Stablecoin Act (an applicable settlement-finality statute), in drafting.

## The stack

AES-1 is the execution layer of a five-standard open agent infrastructure stack:

| Standard | Subject |
|---|---|
| [AIS-1](https://ais-1.org) | Agent identity |
| **AES-1** | **Execution environment** *(this standard)* |
| [AAS-1](https://aas-1.org) | Audit records |

## What's in this repo

```
aes-1/
├── SPEC.md                              The full specification
├── index.html                           Source for aes-1.org
├── schemas/
│   └── aes-1-certificate.schema.json    JSON Schema 2020-12 for the Enclave Certificate
├── examples/
│   └── tier3-example-certificate.json   Worked example: generic Tier III Sovereign Enclave certificate
├── docs/
│   ├── lifecycle.md                     Issuance, anchoring, renewal, revocation
│   ├── on-chain-anchoring.md            How to anchor a certificate on EVM / XRPL
│   └── interop.md                       Composition with AIS-1, AAS-1, ARS-1
├── CONTRIBUTING.md                      How to file comment and contribute
├── LICENSE                              CC0 1.0 Universal
└── README.md                            This file
```

## Roadmap

| Version | Window | Scope |
|---|---|---|
| **v0.1** | Q2 2026 | Public comment. Five properties stable. Tier framework stable. the reference implementation (to be announced) testnet. |
| v0.2 | Q3 2026 | Automated verification toolchain. First Tier I and II certifications. |
| v0.3 | Q4 2026 | Sovereign Enclave framework. Statutory-finality integration. Multi-chain extensions. |
| v1.0 | 2027 | IEEE / ISO / IETF submission. Full registry launch. First Tier III under an applicable settlement-finality statute. |

## Public comment

AES-1 v0.1 is a **working paper**, released under [CC0 1.0 Universal](./LICENSE) — no rights reserved.

The public comment period closes **30 June 2026**. To comment:

- Open an [issue](https://github.com/Kadikoy1/aes-1/issues)
- Submit a [pull request](https://github.com/Kadikoy1/aes-1/pulls)
- See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for written-comment instructions

We are particularly seeking technical review of the five-property framework, edge-case feedback (governance mechanisms, oracle dependencies, multi-sig configurations), and input from regulatory bodies on the § 7 settlement-finality framing.

## Reference implementation

A named reference implementation will be announced separately. The repository includes a generic worked Tier III certificate showing the structure of a Sovereign Enclave certification.

## Licence

AES-1 is released under [CC0 1.0 Universal](./LICENSE). No rights reserved. Free to implement, extend, fork, and build upon. Attribution is appreciated but not required.

---

**Published by Kadikoy Limited, Hamilton, Bermuda · Reg. 202302362**
