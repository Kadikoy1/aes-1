# Enclave Certificate Lifecycle

This document describes the lifecycle of an AES-1 Enclave Certificate from drafting through expiry or revocation. It is non-normative and is intended as guidance for implementers; the normative requirements are in [`SPEC.md`](../SPEC.md).

## Overview

An Enclave Certificate has four lifecycle states:

| State | Meaning |
|---|---|
| **Draft** | Off-chain; the certifying party (and, for Tier II/III, the auditor and counsel) are assembling the evidence. |
| **Live** | Signed, anchored on-chain, and within its validity window. |
| **Expired** | Past `expiresAt`. Tier III certificates must be re-attested at least annually; Tier I/II certificates may be issued without expiry. |
| **Revoked** | The certifying party has issued a revocation per § 8 of the spec. |

A certificate moves only forward through these states. There is no path from Revoked back to Live; a re-certification produces a new `certificateId`.

## 1. Draft

The certifying party assembles:

- the contract address(es), deployment transaction, and verified source;
- the per-property evidence required for the target tier (P1–P5);
- for Tier II: an independent audit report (typically uploaded to IPFS);
- for Tier III: the audit report **and** a qualified legal opinion in the settlement-finality jurisdiction.

The draft certificate is assembled in JSON conformant with [`schemas/aes-1-certificate.schema.json`](../schemas/aes-1-certificate.schema.json). It is **not** valid until signed.

## 2. Signing

Signatures are produced over the canonical certificate body (the JSON minus the signature fields, serialised with [RFC 8785 JSON Canonicalisation Scheme](https://datatracker.ietf.org/doc/html/rfc8785)).

| Tier | Required signatures |
|---|---|
| I | Self-attestation, signed by the deployer's AIS-1 bond key. |
| II | Self-attestation **and** auditor co-signature. |
| III | Self-attestation, auditor co-signature, **and** counsel signature on the legal opinion. |

The auditor and counsel sign with their own AIS-1 bond keys. All three signature paths must verify before the certificate is considered Live.

## 3. On-chain anchoring

The signed certificate is anchored on-chain by hashing the canonical body and writing the hash to a public registry (or directly to a memo / data field on the underlying chain). See [`on-chain-anchoring.md`](./on-chain-anchoring.md) for chain-specific guidance.

The `anchor` block of the certificate records the chain, transaction, and block of the anchoring write. Once anchored, the certificate is **Live**.

A certificate that has been signed but not anchored is verifiable to a counterparty who has the JSON, but cannot be discovered by a counterparty inspecting the chain alone — and therefore fails P5 (On-Chain Verifiability) in spirit. Anchoring is not optional.

## 4. Validity window

| Tier | Validity |
|---|---|
| I | Indefinite. May be voluntarily renewed at any time. |
| II | Indefinite by default; the issuer may set an expiry. Re-audit recommended on any non-trivial dependency change (compiler version, oracle adapter, library). |
| III | **Mandatory** annual re-attestation. The Sovereign Enclave tier carries statutory consequences; expiry is constitutive, not aspirational. |

## 5. Renewal

Renewal is a re-issuance: the certifying party produces a new `certificateId`, with the same `subject` but updated evidence and a fresh `issuedAt`. The prior certificate may continue to be Live until its `expiresAt`, then transitions to Expired. The new certificate's `additionalEvidence` should reference the prior `certificateId` for continuity.

For Tier III, the legal opinion must be re-issued — not re-used — to confirm there has been no change in the statutory regime or in the enclave's compliance posture.

## 6. Revocation

A certifying party may revoke a certificate at any time before expiry. Revocation is appropriate where:

- a previously-undetected condition has been found that breaks one of P1–P5 (e.g., a delegated-call path to a mutable library);
- a chain-level change has compromised an underlying property (e.g., a hard fork that introduces operator-modifiable execution state);
- the legal opinion underpinning Tier III is withdrawn.

Revocation is recorded by adding a `revocation` block to the certificate and re-anchoring. The `signature` on the revocation block must come from the same AIS-1 bond key as the original self-attestation.

A revoked certificate **remains discoverable**. Counterparties verifying a historical transaction against the enclave can determine whether the certificate was Live at the time of the transaction. Revocation is not deletion.

## 7. Verifying a certificate

To verify an AES-1 Enclave Certificate, a third party:

1. Fetches the certificate JSON from the registry or counterparty;
2. Validates it against the JSON Schema;
3. Recomputes the canonical hash and confirms it matches the on-chain anchor;
4. Verifies the signature(s) against the issuer's, auditor's, and (for Tier III) counsel's AIS-1 bond keys via [AIS-1](https://ais-1.org) resolution;
5. Independently re-runs the P1–P5 verification methods (or accepts the cited evidence CIDs as sufficient);
6. Confirms the certificate is within its validity window and not revoked.

Steps 1–4 and 6 are mechanical and may be performed by tooling. Step 5 is the substantive verification and may be performed by the relying party, by their counsel, or by an AES-1-recognised auditor.
