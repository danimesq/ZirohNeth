# RFC 0002: leanSPHINCS site identities for content v2 and v3

- Status: Draft
- Date: 2026-12-18
- Companion implementation boundary: [danimesq/zeronet-rs](https://github.com/danimesq/zeronet-rs)
- Cryptographic primitive: [symbolicsoft/leansphincs-rs](https://github.com/symbolicsoft/leansphincs-rs), pinned to v0.2.0 for the initial integration work

## 1. Summary

Replace Ethereum EOA/secp256k1 and EIP-712 as the publisher identity/signature mechanism for ZirohNeth content v2 and v3 with leanSPHINCS site identities.

Content v2 is an unpublished draft in this project and may be rewritten directly. There is no deployed v2 client population whose interpretation must be preserved. This RFC therefore changes the v2 draft's identity and signature fields instead of inventing a new content version solely to preserve an unused draft.

Content v3 keeps its Iroh transport and BLAKE3-addressed blob behavior, but its publisher authentication also moves to leanSPHINCS. The Iroh endpoint identity remains a separate transport identity and MUST NOT be reused as the site publisher identity.

Legacy content v1 and Bitcoin-addressed ZeroNet compatibility are outside this change and must remain covered by regression tests.

## 2. Motivation and current state

The current implementation in `src/Crypt/CryptEthereum.py` defines:
- `ethereum-eoa-secp256k1` identity;
- `ethereum-eip712-v1` for content v2;
- `ethereum-eip712-v3` for content v3.

The v3 transport RFC currently relies on EIP-712 to authenticate the manifest and its signed Iroh provider list. That authentication must be replaced too; changing only v2 would leave two identity systems in the same new content architecture.

The Rust companion repository already has a versioned JSONL bridge and an independent Iroh bridge. The signer should be exposed through a narrow Rust API. Python must not implement leanSPHINCS or handle private signing material directly.

## 3. Protocol decision

### 3.1 Content versions

- Rewrite the unpublished content v2 draft to use the leanSPHINCS identity/signature profile.
- Rewrite content v3 publisher authentication to use the same primitive and identity model, with an explicit version-specific signing domain.
- Keep v3's Iroh transport, provider metadata, BLAKE3 blob verification and no-fallback behavior.
- Keep v1 legacy verification unchanged.
- Reject unsupported identity/signature schemes explicitly. Never silently try Ethereum or Bitcoin as a fallback for a v2/v3 manifest.

The manifest field names and exact schema are to be frozen by golden vectors in the implementation follow-up. The intended identifiers are `leansphincs-site-v1` and `leansphincs-signature-v1`; the version-specific domain must still distinguish v2 from v3.

### 3.2 Site identity

Proposed derivation:

```text
fingerprint = BLAKE3(
  "ZirohNeth site identity v1\\0" || public_key_40
)
site_id = Bech32m(hrp = "zrh", data = fingerprint)
```

The 40-byte leanSPHINCS public key is included in the manifest. The verifier recomputes the site ID and rejects a mismatch. The exact Bech32m encoding, HRP and domain bytes are provisional until test vectors are committed.

Do not reuse the legacy Base58 Bitcoin address field semantics. The new identity type must be explicit, and filesystem/URL routing must safely support it.

### 3.3 Signed message

leanSPHINCS accepts exactly 40 message bytes. Proposed construction:

```text
message = domain8 || BLAKE3(RFC8785(protected_manifest))
```

The 8-byte domain includes the product and content-version separation. v2 and v3 must have different fixed domain values. The protected manifest excludes signature material to avoid circular signing; all other exclusions must be enumerated. The exact byte strings and canonicalization profile must be fixed by cross-language golden vectors before publishing is enabled.

### 3.4 leanSPHINCS profile

Pin `leansphincs = "=0.2.0"` initially and use `Profile::Standard` by default:
- seed: 32 bytes, generated from an OS CSPRNG;
- public key: 40 bytes;
- signature: 6,772 bytes;
- message: 40 bytes;
- signing budget: at most 130,687 requests per key.

The crate does not count signing requests. The Rust signer must durably and atomically reserve a request before each attempt. Failed attempts count. A crash may waste a slot but must never permit reuse. Backups and rollback must not reset the counter silently.

### 3.5 Certificates, included manifests and migration

The current v2 code has Bitcoin-specific certificate verification and migration logic. This RFC does not silently declare those paths solved by replacing the root signature.

The implementation must inventory every signature consumer:
- root content.json;
- included/user manifests;
- certificate signatures and delegated identities;
- plugin or application authorization paths that reuse the old helpers;
- Bitcoin-to-Ethereum migration records and checkpoints.

Legacy v1 Bitcoin behavior remains available. New v2/v3 site identities must not accidentally pass through legacy certificate verification. Any migration from an existing Bitcoin site must be a separately specified, explicit authorization transition binding the old identity, new public key/site ID, final legacy manifest digest and local checkpoint. No automatic migration based only on possession of an Ethereum wallet is retained.

## 4. Rust/Python boundary

The companion `danimesq/zeronet-rs` repository owns:
- entropy acquisition;
- leanSPHINCS key generation, signing and verification;
- site ID derivation;
- persistent key storage and signature-budget accounting;
- a bounded, versioned JSONL interface.

ZirohNeth owns:
- manifest canonicalization and protected-field selection;
- v2/v3 domain construction;
- content schema and update-chain validation;
- Python integration and user-facing key lifecycle;
- cross-language golden vectors and regression tests.

The Iroh endpoint key remains in `iroh-bridge` and is not a publisher key.

Private seeds MUST NOT be passed in process arguments, returned by public bridge methods, printed to stdout or logged. The persistent key format must document permissions, encryption (if any), crash consistency, backup rollback and recovery. Owner-only permissions are not encryption.

## 5. Update chain and first contact

The existing sequence and previous-update digest model should remain, but its signed preimage must be defined under the new canonicalization and domain separation. A valid signature authenticates the publisher; it does not prove global freshness. First-contact verification must continue to expose an explicit unverified-freshness state until a witness, quorum or transparency mechanism is specified.

## 6. Compatibility and removal

- Remove Ethereum EIP-712 as the content v2/v3 publisher authentication mechanism.
- Remove EOA-specific assumptions from the new v2/v3 schema and verifier.
- Retain Ethereum utilities only if another feature demonstrably uses them; do not keep dead content-signing code merely for an unused draft.
- Preserve legacy Bitcoin v1 verification and unrelated Bitcoin features.
- Update the v3 transport documentation to state that Iroh provides transport/blob integrity, while leanSPHINCS authenticates publisher authorization and provider hints.
- Do not silently reinterpret legacy Bitcoin manifests as leanSPHINCS identities.

## 7. Implementation plan

1. Land the Rust identity boundary and its security contract in `danimesq/zeronet-rs`.
2. Freeze site ID and 40-byte message construction with deterministic Rust/Python vectors.
3. Implement durable signing-budget reservation, crash recovery and rollback policy.
4. Integrate root v2 signing/verification in ZirohNeth and update v2 tests.
5. Integrate v3 signing/verification while retaining Iroh transport; test signed provider metadata.
6. Audit and migrate certificates, included manifests and migration/checkpoint code.
7. Remove obsolete Ethereum content-signing paths only after all consumers are migrated.
8. Run full CI, cross-language tests and legacy v1 regression suite.

## 8. Acceptance criteria

- No v2/v3 publisher signature is produced or verified using EIP-712.
- v2 and v3 have distinct signed-message domains.
- Site IDs are derived from and verified against the 40-byte public key.
- Rust and Python produce identical canonical bytes, message bytes, site IDs and signatures for shared vectors.
- The signing budget survives concurrency, crashes and process restarts without reuse.
- Iroh endpoint keys remain independent of publisher keys.
- Legacy v1 Bitcoin signatures continue to verify unchanged.
- All certificate, included-manifest and migration consumers are covered by tests.
- The full supported test suite passes before the feature is described as ready.

## 9. Scope of this PR

This PR updates the protocol direction, documents the cross-repository implementation contract and corrects the roadmap. It does not claim that signing, verification, key persistence or migration have already been implemented. Those changes require the Rust implementation and cross-language test vectors described above.
