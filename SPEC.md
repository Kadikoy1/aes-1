# AES-1: Agent Execution Standard

**Version:** 0.1 (working draft, public comment)
**Status:** Draft for comment — comment period closes 30 June 2026
**Licence:** [CC0 1.0 Universal](./LICENSE) — no rights reserved
**Companion standards:** [AIS-1](https://ais-1.org) · [AAS-1](https://aas-1.org) · 

The agentic economy depends on the ability of autonomous agents to transact with one another at scale, with finality, and without trusted operators standing between them. AES-1 specifies the positive properties that distinguish a true enclave from a contract that merely *describes itself* as one, and grades certified enclaves across three tiers: **Basic**, **Verified**, and **Sovereign**.

AES-1 is technology-neutral. It applies to any deterministic execution environment — EVM, MoveVM, Solana programmes, XRPL hooks and AMMs, Cosmos modules, or future virtual machines — and to any jurisdiction. Where a jurisdiction has enacted settlement-finality legislation, the Tier III Sovereign Enclave provides the mechanical hook by which that statute attaches to the enclave's outputs.

---

## § 1. Status and Scope

This is v0.1, published under CC0 1.0 Universal for public comment. The five properties and the tier framework are intended to be stable in substance; the schema, vocabulary, and verification toolchain are not yet stable and may change in v0.2.

**In scope.** The architectural definition of an execution enclave; the five required properties (P1–P5); the verification methodology for each property; the three-tier classification framework; the Enclave Certificate schema; the on-chain anchoring of the certificate; binding to AIS-1 identities; and the integration hooks for settlement-finality legislation.

**Out of scope (for v0.1).** A specific automated verification toolchain (planned for v0.2); detailed jurisdictional mappings beyond the deploying party's home jurisdiction (planned for v0.3); and the legal-opinion template for Tier III (planned for v0.3).

---

## § 2. Motivation: the operator-exclusion problem

A counterparty engaging with an autonomous agent — or with any smart contract holding value — needs to know one thing above all else: **can the operator change the outcome after I commit?**

In practice, most contracts deployed today fail this test. They include upgrade keys, owner-only functions, pausable execution, migration paths, proxy patterns, and access-controlled administrative surfaces. Some are necessary for early-stage development. Many are vestigial. All of them mean the operator remains present in the execution loop.

The existing audit industry partially addresses this: it tells you *which* control surfaces exist. It does not tell you whether the resulting environment is an enclave. That requires a **positive standard** — a set of properties that, together, define what an enclave *is*, rather than what a contract *does not have*.

AES-1 is that standard.

---

## § 3. Definitions

| Term | Definition |
|---|---|
| **Execution enclave** | A smart contract or set of smart contracts in which, once deployed, the deploying party and any other privileged party have no architectural surface through which to alter execution outcomes. |
| **Operator** | Any party — natural, legal, or autonomous — that holds privileged access to a deployed contract through an owner key, multisig, governance vote, upgrade mechanism, or equivalent. |
| **Operator exclusion** | The architectural condition in which no operator possesses a surface through which to modify execution outcomes after deployment. AES-1 certifies operator exclusion, not operator absence. |
| **Participant** | Any party — natural, legal, or autonomous — that interacts with the enclave via its callable interface on the same terms as any other participant. |
| **Enclave Certificate** | The on-chain artefact issued upon successful AES-1 certification. Contains contract address, deployment hash, satisfied tier, verification evidence, and the AIS-1 identity bond of the certifying party. |
| **Sovereign Enclave** | An AES-1 Tier III enclave operating in a jurisdiction that has enacted settlement-finality legislation recognising its outputs as legally final. |
| **Certifying party** | The party that issues the Enclave Certificate. At Tier I, the deploying party themselves (self-attested). At Tier II, an independent auditor co-attests. At Tier III, a Tier II auditor plus a qualified legal opinion. |

---

## § 4. The Five Properties

To qualify as an AES-1 certified execution enclave, an execution environment must satisfy **all five** of the following properties. Each is independently verifiable through on-chain code inspection. The properties are **conjunctive**: partial compliance is not graded; it is not certified.

### P1 — Non-Upgradeability

> The contract logic is immutable post-deployment. No proxy pattern, upgrade key, migration function, or equivalent mechanism exists through which the deployed bytecode may be modified or replaced by any party, including the deploying address.

Non-upgradeability is the foundational property. It ensures that what was deployed is what runs — permanently. A contract that can be upgraded is not an enclave because its future behaviour is not fully determined by its deployment state.

**Disqualifying patterns.** Transparent proxy, UUPS proxy, beacon proxy, diamond pattern with mutable facets, `delegatecall` to mutable implementation, `selfdestruct` instruction, owner-controlled migration, time-locked admin upgrade.

### P2 — No Operator Surface

> The contract exposes no function, modifier, or access-control mechanism callable exclusively by a privileged address (owner, admin, operator, or equivalent) that can alter execution outcomes, redirect assets, modify participant balances, or pause contract operation.

P2 is the positive architectural property that defines the enclave. It is not the proposition that the operator chose not to act, but that there is **no surface through which they could act**.

**Disqualifying patterns.** `onlyOwner` modifiers on execution-critical functions, `Pausable` patterns with privileged pausers, fee parameter setters callable by admin, treasury withdrawal functions, blacklist or freeze mechanisms, oracle override functions.

**Permitted.** Read-only privileged views (telemetry); participant-symmetric governance that affects future participants only and cannot retroactively alter outcomes; emergency exits available to *all* participants on equivalent terms.

### P3 — Deterministic Execution

> Given identical inputs and identical blockchain state, the contract will always produce identical outputs. All execution paths are fully specified in deployed code. No variable exists within the execution logic that a human actor can reach into and modify between transaction submission and execution.

Determinism is the computational expression of operator exclusion. If execution is deterministic, there is no space for human judgment or intervention in the execution loop. The contract runs its code. The code determines the outcome. The operator is irrelevant to that process.

**Disqualifying patterns.** Off-chain oracle calls in critical paths without commit-reveal or VRF; block-level randomness used directly (`block.timestamp`, `block.prevrandao`) for value-affecting decisions; mutable storage reads that depend on operator-controlled writes; cross-contract calls to upgradeable contracts whose logic could change between submission and execution.

**Tier II requirement.** Formal verification of the determinism property is required at Tier II and above.

### P4 — Participant-Only Interfacing

> The contract's callable interface is accessible to all participants on equivalent terms. There are no privileged-only entry points whose use produces participant-affecting outcomes. Read access is open; write access is uniform.

P4 ensures that the enclave's surface is **symmetric**: any participant can call any state-changing function on the same terms as any other. Eligibility criteria (e.g., possession of a valid AIS-1 bond, or holding a token balance above a threshold) are permitted, provided they are evaluated by the contract itself, not by an external operator.

**Disqualifying patterns.** Address allow-lists maintained off-chain or by an operator; admin-only mint functions; privileged routing or queue priority; off-chain signing requirements where the signer is a privileged party.

**Permitted.** Predicate-based eligibility evaluated on-chain (e.g., "any address holding a valid AIS-1 bond may participate"); permission membership administered by AES-1-compliant on-chain registries.

### P5 — On-Chain Verifiability

> The four prior properties are verifiable from public on-chain data alone, without reliance on any disclosure by the deploying party. Source code is published and matches deployed bytecode. The enclave's status is independently observable in perpetuity.

P5 is the meta-property: that everything claimed in P1–P4 can be checked by an external party reading the chain. It is not enough for the contract to be an enclave; it must be **demonstrably** an enclave to anyone with read access to the network.

**Required.** Source code published; deployment hash matches; verification of source-to-bytecode performed by at least one independent party at Tier II and above.

---

## § 5. Verification

Verification proceeds property-by-property. In v0.1, verification is conducted through a combination of automated on-chain analysis and human audit review. A fully automated verification toolchain is planned for v0.2.

| Property | Verification approach |
|---|---|
| P1 | Bytecode comparison against deployed source. Absence of `delegatecall` patterns directed at upgradeable proxies. No `selfdestruct`. Storage slot inspection for upgrade-pattern signatures. |
| P2 | Static analysis of access-control modifiers. Enumeration of privileged-only functions. Verification that no privileged function can alter participant state. Participant-symmetric review of any governance mechanisms. |
| P3 | Symbolic execution. Absence of off-chain oracle calls in critical paths. No use of block-level randomness without commit-reveal. At Tier II, formal verification of the determinism property. |
| P4 | Interface enumeration. Demonstration that all state-changing entry points are callable by any participant satisfying the contract's on-chain predicate. No address-gated functions producing participant-affecting outcomes. |
| P5 | Source-on-chain or verified-on-explorer equivalent. Deployment hash matches published code. All prior verification evidence reproducible from public chain data. |

---

## § 6. Tier Classification

AES-1 introduces three tiers of enclave certification. All tiers require satisfaction of the five core properties. Tiers differ in the level of independent verification, governance sophistication, and institutional assurance provided.

### Tier I — Basic Enclave
- All five AES-1 properties satisfied
- Verified source code published
- Self-attested property declaration by the deploying party
- On-chain Enclave Certificate issued
- No independent audit required
- Open to all deployers

**Use cases.** Experimentation, early-stage deployment, retail-scale agent commerce.

### Tier II — Verified Enclave
- All Tier I requirements
- Independent smart-contract audit by an AES-1-recognised auditor
- Formal verification of P3 (determinism)
- Audit report published on IPFS or equivalent content-addressed storage
- AES-1 registry co-attestation
- Eligible for institutional deployment

**Use cases.** Regulated counterparties, material flow, agent-to-agent commerce at institutional scale.

### Tier III — Sovereign Enclave
- All Tier II requirements
- Operating in a jurisdiction with settlement-finality legislation
- Statutory or equivalent finality recognition
- Qualified legal opinion on operator exclusion attached to the certificate
- AIS-1 principal/agent bond on file for the deploying party
- Eligible for regulated use cases

**Use cases.** Statutorily-final, legally-recognised execution. Cross-border institutional settlement. Regulated agent finance.

**Reference jurisdiction.** Bermuda, under the Digital Asset Settlement and Stablecoin Act (the applicable settlement-finality statute), in drafting.

---

## § 7. Settlement-Finality Integration

AES-1 is designed to operate in all jurisdictions — with or without formal settlement-finality legislation. In jurisdictions without such a framework, Tier I and Tier II certifications provide technical and audit-grade assurance. In jurisdictions that have enacted appropriate statute, Tier III provides a mechanical hook by which the statutory protection attaches to the enclave's outputs.

The architectural argument is straightforward. Settlement-finality statutes typically protect payments and transfers that are:

1. **Complete** — execution has terminated;
2. **Irrevocable** — the outcome cannot be reversed by either party or by any third party; and
3. **Not subject to reversal by an insolvency proceeding** of either party.

An AES-1 Sovereign Enclave satisfies the architectural preconditions for each of these. **Completeness** is given by deterministic execution (P3). **Irrevocability** is given by non-upgradeability (P1) and no-operator-surface (P2). **Resistance to reversal** is given by participant-only interfacing (P4) — no party including a liquidator has a privileged surface through which to claw back execution — and by on-chain verifiability (P5).

The legal argument — that the statute attaches — is the work of the Tier III legal opinion. AES-1 provides the architectural ground on which that opinion can stand.

---

## § 8. The Enclave Certificate

The Enclave Certificate is the on-chain artefact issued on successful AES-1 certification. It binds together:

1. The contract address and deployment hash;
2. The chain identifier (CAIP-2);
3. The tier achieved (I, II, or III);
4. Attestations against each of P1–P5;
5. The AIS-1 bond reference for the deploying party;
6. The certifying party's identity (self-attested at Tier I; auditor at Tier II; auditor plus legal opinion at Tier III);
7. The verification evidence (audit-report IPFS CID, formal-verification artefacts, legal-opinion IPFS CID);
8. Issuance and expiry dates (Tier III certificates require periodic re-attestation).

The full JSON Schema is at [`schemas/aes-1-certificate.schema.json`](./schemas/aes-1-certificate.schema.json). A worked Tier III example certificate is at [`examples/tier3-example-certificate.json`](./examples/tier3-example-certificate.json).

---

## § 9. Binding to AIS-1

Every AES-1 Enclave Certificate references an AIS-1 principal/agent bond for the deploying party. At Tier I this is informational; at Tier II it is required; at Tier III it is constitutive of the certificate.

The bond ensures that there is a juridical person — under AIS-1, the bonded sponsor — answerable for the deployment of the enclave. Operator exclusion does not eliminate responsibility for *deploying* the enclave; it ensures that, having deployed it, the operator cannot interfere with what runs inside.

---

## § 10. Roadmap

| Version | Window | Scope |
|---|---|---|
| **v0.1** | Q2 2026 | Five properties stable. Tier framework stable. the reference implementation (to be announced) reference deployed to testnet. Public comment closes 30 June 2026. |
| v0.2 | Q3 2026 | Automated verification toolchain. First Tier I and Tier II certifications issued. Public registry deployed. |
| v0.3 | Q4 2026 | Sovereign Enclave framework finalised. Statutory finality integration documented. Formal legal-opinion template. Multi-chain extensions (XRPL, Solana, Move). |
| v1.0 | 2027 | Formal standardisation: submission to IEEE / ISO / IETF. Full registry launch. Automated certification pipeline. Multi-jurisdictional recognition. First Tier III Sovereign Enclave certified under the applicable settlement-finality statute. |

---

## § 11. Public Comment and Governance

AES-1 v0.1 is published as a draft open standard for public comment, released under CC0 1.0 Universal — no rights reserved. Any person or organisation may implement, extend, or build upon AES-1 without restriction.

**Comment period closes 30 June 2026.** Comments may be filed by opening an issue or pull request on [github.com/Kadikoy1/aes-1](https://github.com/Kadikoy1/aes-1), or in writing to the contact recorded in [`CONTRIBUTING.md`](./CONTRIBUTING.md).

We are particularly seeking:
- Technical review of the five-property framework;
- Edge-case feedback on governance mechanisms, oracle dependencies, and multi-sig configurations;
- Input from regulatory bodies across jurisdictions on the regulatory significance framing in § 7;
- Feedback on the § 4.2.1 Statutory Halt constraints;
- Real-world deployment use cases and first Tier I certification candidates;
- Support for formal standardisation through IEEE, ISO, or IETF.

---

**Published by Kadikoy Limited, Hamilton, Bermuda · Reg. 202302362**
**Working paper · CC0 1.0 Universal · No rights reserved · Free to implement.**
