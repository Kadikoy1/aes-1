# On-Chain Anchoring

This document describes how to anchor an AES-1 Enclave Certificate on supported chains. Non-normative; the normative requirement is in § 8 of [`SPEC.md`](../SPEC.md).

## What "anchoring" means

An AES-1 Enclave Certificate is a structured JSON document. **Anchoring** the certificate means writing the canonical hash of that document to a public chain in a way that any third party can:

1. Discover the certificate exists, given the enclave's contract address;
2. Verify the JSON they hold matches the anchored hash;
3. Determine when the certificate was anchored, and whether it has been revoked.

Anchoring is what makes AES-1 self-evidencing — it closes the loop for property P5 (On-Chain Verifiability).

## Canonical hashing

Hashes are computed over the certificate body **canonicalised under RFC 8785** (JSON Canonicalisation Scheme) and then keccak-256'd:

```
canonicalBytes  = RFC8785.canonicalise(certificateJson)
certificateHash = keccak256(canonicalBytes)
```

For chains where keccak-256 is not natively available, SHA-256 of the same canonical bytes is acceptable and must be indicated in the `anchor` block via a `hashAlg` field.

## EVM chains

On Ethereum, L2 rollups, EVM L2, and other EVM chains, anchoring is done via the **AES-1 Registry** — a single deployment per chain that stores certificate hashes against the enclave contract address.

```solidity
interface IAESRegistry {
    function anchor(
        address enclave,
        bytes32 certificateHash,
        string calldata certificateUri
    ) external;

    function getAnchor(address enclave)
        external view
        returns (bytes32 certificateHash, string memory certificateUri, uint64 anchoredAt);

    function revoke(address enclave, bytes32 certificateHash) external;
}
```

The `certificateUri` is the resolvable location of the JSON — typically an IPFS URI (`ipfs://baf...`). The registry emits `Anchored(enclave, certificateHash, anchoredAt)` and `Revoked(enclave, certificateHash, revokedAt)` events for indexing.

Registry deployments (v0.2):

| Chain | CAIP-2 | Address |
|---|---|---|
| Ethereum mainnet | `eip155:1` | *Planned v0.2* |
| Arbitrum One | `eip155:42161` | *Planned v0.2* |
| [chain] | `eip155:<chainId>` | *Planned v0.2* |
| Base | `eip155:8453` | *Planned v0.2* |

The registry is itself an AES-1 Tier II enclave: non-upgradeable, no operator surface, deterministic, participant-symmetric, on-chain verifiable. It carries its own Enclave Certificate.

## XRPL

On XRP Ledger, anchoring is done by writing the certificate URI and hash to the issuer's account via a `Memos` field on a zero-amount Payment, or via an account-set domain field for the canonical anchor.

```
{
  "TransactionType": "Payment",
  "Account": "<issuer-classic-address>",
  "Destination": "<issuer-classic-address>",
  "Amount": "0",
  "Memos": [{
    "Memo": {
      "MemoType":   "<hex>aes1-certificate-anchor",
      "MemoFormat": "<hex>application/json",
      "MemoData":   "<hex>{certificateHash, certificateUri}"
    }
  }]
}
```

For Permissioned Domain integrations, the AES-1 certificate can additionally be referenced from the credential issued by the domain authority — making AES-1 compliance an admissibility condition for the domain (see [interop.md](./interop.md)).



## Solana

On Solana, anchoring is done via a registry program with a PDA seeded from the enclave program ID. The certificate hash is stored in a `CertificateAccount` owned by the registry program. The certificate URI is included in the same account.

```rust
#[account]
pub struct CertificateAccount {
    pub enclave: Pubkey,
    pub certificate_hash: [u8; 32],
    pub certificate_uri: String,
    pub anchored_at: i64,
    pub revoked_at: Option<i64>,
}
```

Equivalent registry primitives may be implemented on non-EVM chains.

## Multi-chain enclaves

An enclave deployed across multiple chains (for example, a settlement venue with a primary deployment on EVM L2 and a routing adapter on Arbitrum) is certified once. The Enclave Certificate's `subject.contracts` array lists all addresses across all chains.

The certificate is anchored on the **primary chain** (the chain identified by `subject.chain`). On other chains, a `MirrorAnchor` may be written to make the certificate locally discoverable; this is informational and does not constitute the certificate itself.

## Anchoring cost and confirmation

Anchoring writes a single short transaction. On EVM L2s and XRPL, this is a cent-scale operation. On Ethereum mainnet, anchoring is more expensive (tens of dollars at typical gas), so L2 anchoring is preferred for Tier I/II.

For Tier III Sovereign Enclaves, anchoring on the chain identified in the legal opinion is constitutive of statutory recognition. The choice of chain is not purely an operational decision; it is part of the certificate's legal substance.

## Discovering certificates

To find the certificate for a given enclave address:

1. **EVM:** call `IAESRegistry.getAnchor(enclave)` on the relevant registry; if non-zero, fetch the JSON at the returned URI and verify the hash.
2. **XRPL:** query the issuer account's transaction history for `MemoType = aes1-certificate-anchor` records.
3. **Solana:** derive the PDA from the registry program ID and the enclave program ID; fetch the `CertificateAccount`.

A canonical resolver (`https://aes-1.org/resolve?chain=<caip2>&address=<addr>`) will be available at v0.2 launch.
