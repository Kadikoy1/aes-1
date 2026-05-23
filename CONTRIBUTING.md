# Contributing to AES-1

AES-1 is a working draft open standard, released under [CC0 1.0 Universal](./LICENSE). Comment, critique, and contribution are welcomed from any quarter.

This document explains how to file substantive comment and how to contribute to the repository. The comment period for **v0.1 closes 30 June 2026**.

## What we are looking for

We are particularly interested in:

- **Technical review** of the five-property framework (§ 4). Are the five together sufficient? Is anything redundant? Are there enclave architectures that satisfy P1–P5 but should not be certified?
- **Edge cases** around governance mechanisms, oracle dependencies, upgradeable libraries, and multi-sig configurations.
- **Edge-case feedback on § 4.2.1 Statutory Halt constraints.** Particularly the disclosed trigger list, attestor-authority model, and how the constraints map onto real-world supervisory practice in different jurisdictions.
- **Regulatory perspectives** on the § 7 settlement-finality framing — including from regulators in jurisdictions other than Bermuda.
- **Real-world deployment use cases** and candidates for first Tier I and Tier II certifications.
- **Tooling proposals** for the automated P1–P5 verification toolchain (planned for v0.2).

## How to file comment

Three channels:

### 1. GitHub issues (preferred for technical comment)

Open an issue at <https://github.com/Kadikoy1/aes-1/issues> using one of the issue templates:

- **Technical comment** — for substantive points on §§ 1–8 of the spec;
- **Regulatory comment** — for points on § 7 or on jurisdiction-specific application;
- **Editorial / clarity** — for points on wording, definitions, examples;
- **Verification methodology** — for points on how P1–P5 should be checked in practice.

One issue per substantive point, where possible. Cross-reference other issues if a point relates to one already filed.

### 2. Pull requests

For concrete textual proposals — spec edits, schema corrections, doc improvements, example additions — open a PR. Small PRs are easier to evaluate than large ones; please err on the side of separating concerns.

The repository owners (Kadikoy Limited) reserve editorial control over the canonical spec, but every PR is read.

### 3. Written comment

For commenters who prefer written submission outside GitHub — including regulators, in-house counsel, and standards organisations — comment may be filed in writing to:

**Kadikoy Limited**
c/o BeesMont Law Limited
Hamilton, Bermuda

Submissions filed in writing will be acknowledged within five business days and published in summarised form (with the commenter's permission) at <https://aes-1.org/comment-log>.

## What happens to comments

Every comment received within the v0.1 comment window will be:

1. Logged in the public comment register;
2. Categorised (Technical / Regulatory / Editorial / Verification);
3. Reviewed for the v0.2 substantive update;
4. Acknowledged in the v0.2 changelog, with named attribution where the commenter consents.

The repository owners are not obliged to accept any particular comment. The standard is open under CC0; if you believe AES-1 should head in a direction the repository owners do not adopt, you are free to fork.

## Code of conduct

Substantive disagreement is welcomed; ad hominem and incivility are not. The repository follows the [Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/) in spirit; reports of conduct issues go to the same address as written comment.

## Attribution

By contributing — whether via issue, PR, or written comment — you confirm that your contribution is yours to give, and that you are content for it to be released under CC0 1.0 Universal alongside the rest of the standard. No assignment is required because no rights are claimed.

## Roadmap

| Window | Activity |
|---|---|
| **Now → 30 June 2026** | v0.1 public comment period. |
| **July 2026** | v0.1 comment review; v0.2 substantive drafting. |
| **Q3 2026** | v0.2 release: automated verification toolchain, first Tier I/II certifications. |
| **Q4 2026** | v0.3 release: Sovereign Enclave framework, multi-chain extensions. |
| **2027** | v1.0 — submission to IEEE / ISO / IETF; full registry; first Tier III under an enacted settlement-finality regime. |

---

**Published by Kadikoy Limited, Hamilton, Bermuda · Reg. 202302362**
