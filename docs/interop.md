# Interoperability with the Open Agent Infrastructure Stack

AES-1 is one of four sibling open standards forming the **Open Agent Infrastructure Stack**. This document describes how AES-1 composes with the others. It is non-normative.

## The stack

| Standard | Subject | Role |
|---|---|---|
| [AIS-1](https://ais-1.org) | Agent identity | Carrier — present at all layers. |
| **AES-1** *(this standard)* | Execution environment | The contract that runs. |
| [AAS-1](https://aas-1.org) | Audit records | What ran, and what it did. |



Together, the five answer the questions a regulated counterparty must answer before transacting with an autonomous agent:

> Who is it? *(AIS-1)* · Where does it run? *(AES-1)* · What did it do? *(AAS-1)* · How does it move value? *(ARS-1)*

## AES-1 + AIS-1

Every AES-1 Enclave Certificate references an AIS-1 bond for the **deploying party**. This is the juridical link between the operator-excluded enclave and a person (natural, corporate, or autonomous-legal under [ALARGA](https://kadikoy.bm/alarga)) who is accountable for having deployed it.

At Tier II, an AIS-1 bond is also required for the **auditor**. At Tier III, an additional AIS-1 bond is required for **counsel** issuing the legal opinion.

Operator exclusion does not eliminate responsibility for the act of deployment. AIS-1 is what carries that responsibility into the on-chain record.



## AES-1 + AAS-1

AAS-1 records *what happened* inside the enclave. AES-1 certifies *the conditions under which it happened*.

The two standards compose at two anchor points:

1. **AAS-1 records reference the enclave's AES-1 certificate.** Every audit record produced under AAS-1 within a certified enclave includes the certificate URI. A relying party reading the audit trail can immediately see — in a single field — the architectural posture of the execution environment.
2. **AES-1 verification evidence may include AAS-1 records.** For the runtime portion of P3 (Deterministic Execution), AAS-1 records over a representative period can be cited as empirical evidence that execution paths have been deterministic across observed inputs.

A Tier III enclave running an AAS-1-conformant audit trail provides the strongest evidence available today for institutional counterparties.

## Composition with non-stack standards

AES-1 is technology-neutral and intended to compose with existing protocol-layer standards:

- **ERC-8004** (Trustless Agents) — AES-1 Tier II/III provides the architectural attestation an ERC-8004 agent needs in order to be reliably interacted with.
- **CAIP-2 / CAIP-10** — AES-1 uses CAIP-2 for chain identifiers throughout the Enclave Certificate schema.
- **W3C Verifiable Credentials** — AES-1 Enclave Certificates are intended to be expressible as VCs in v0.2.

- **x402** — Machine-to-machine payments under x402 may flow into an AES-1 enclave; the enclave's certificate is the architectural attestation against which the x402-secured transaction is evaluated.
- **XLS-80 Permissioned Domains (XRPL)** — A permissioned domain may require AES-1 certification as a credential for admission. This is the natural composition path for the Bermuda Agent Technology Zone (BATZ).

## Composition with settlement-finality regimes

AES-1 Tier III (Sovereign Enclave) is the architectural hook through which a settlement-finality statute attaches to enclave outputs. The reference jurisdiction is Bermuda under the Digital Asset Settlement and Stablecoin Act (an applicable settlement-finality statute), in drafting.

The composition is:

1. The statute recognises outputs of a certified enclave as legally final;
2. AES-1 defines what "certified enclave" means architecturally;
3. The legal opinion in the Tier III certificate maps the architectural certification onto the statutory definition;
4. The resulting transactions are both technically irreversible and legally final.

Other jurisdictions enacting similar statutes can recognise AES-1 Tier III without bespoke definitions of "enclave" in primary legislation — the standard does that work.
