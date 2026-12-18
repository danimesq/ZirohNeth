# ZirohNeth ToDo

This file tracks work that is not yet implemented or not yet verified. An item moves out of this list only after code, tests, compatibility checks and documentation are complete.

## Content v2 audit remediation (2026-11-19)

The first remediation tranche is implemented. Focused cryptography/migration tests and Python 3.11 dependency/syntax checks pass; crash recovery, destination idempotency, peer interoperability and end-to-end runtime validation remain open.

- [x] Test tampered legacy files, missing required files and absent optional files during migration pre-verification (focused migration tests pass).
- [x] Test that the local recovery journal binds protocol, source, destination and the exact signed proof digest.
- [ ] Add crash/fault-injection tests before copy, during copy, before promotion, after promotion, during signing and after publish; verify journal-bound resume and safe conflict rejection.
- [x] Test that the dual-signed migration proof is embedded in and binds the final Bitcoin root manifest.
- [ ] Add destination-reuse tests proving an unrelated but valid Ethereum destination cannot be reused, while an exact proof-bound destination is idempotent.
- [x] Test sequential updates, replay, rollback, skipped sequence, same-sequence fork and idempotent re-verification against the local predecessor.
- [ ] Test persisted predecessor recovery and anti-rollback behavior across process restarts.
- [ ] Define first-contact freshness witnesses or quorum/transparency policy. A valid signature alone does not prove freshness; current clients must surface this limitation.
- [ ] Version peer hashfield encoding with digest-algorithm namespaces while preserving legacy peer interoperability. Do not reinterpret the existing 16-bit wire format.
- [x] Test protocol v2 dual-signature round trips, explicit SHA-256/BLAKE3-256 digest identifiers, both RFC 8785 canonicalization identifiers, version-2 EIP-712 domain and rejection of unknown schema values; retain the v1 verifier unchanged.
- [ ] Add v1/v2 migration golden vectors and cross-implementation signature/digest tests.
- [x] Validate clean-environment pip install -r requirements.txt, compileall and 24 focused Content v2 cryptography/migration tests on Python 3.11 (GitHub Actions run 31 passed).
- [ ] Verify the full supported-Python version matrix; only Python 3.11 is covered by the current dependency workflow.
- [ ] Keep includes/user_contents migration fail-closed; document preflight behavior and design a trust-preserving migration format before supporting them.
- [ ] Add automated transport tests for per-site onion restrictions.
- [x] Document Ethereum per-site onion restrictions separately from global Tor and tracker proxy behavior in the Content v2 implementation guide.
- [ ] Add browser-to-backend tests for direct Ethereum navigation, listing, reload, internal links, invalid manifests and peer/transport failures.
- [ ] Execute the complete unit/integration suite and record actual results before declaring Content v2 release-ready.

## Content protocol

- [ ] Complete the content v2 implementation and run the full test suite.
- [ ] Add golden compatibility tests proving that v1 manifests, legacy SHA-512-truncated-256 hashes and Bitcoin signatures remain unchanged.
- [ ] Define and test the v2 hashfield/cache compatibility policy. The current compact hashfield stores only 16-bit prefixes and does not encode the digest algorithm.
- [ ] Replace the root-only Ethereum signing model with the leanSPHINCS v2/v3 profile; audit included manifests and certificates under RFC 0002.
- [ ] Add adversarial tests for unknown versions, unknown algorithms, malformed manifests, duplicate JSON keys, replay and rollback.
- [ ] Add cross-language RFC 8785 + leanSPHINCS golden vectors for Rust and Python, including v2/v3 domain separation.

## Bitcoin → Ethereum migration

- [x] Implement dual-signed migration proof primitives: legacy Bitcoin authorization plus EIP-712 Ethereum acceptance over the same migration payload.
- [x] Bind the proof to the final legacy manifest digest, old Bitcoin identity, new Ethereum identity, protocol version and terminal sequence; verify the legacy manifest signature and digest.
- [x] Implement an atomic local checkpoint ledger with explicit trust-anchor pinning, hash linkage, contiguous sequence checks and replay rejection.
- [x] Enforce the locally checkpointed final-manifest boundary in ContentManager verification.
- [x] Embed the dual-signed migration proof in the terminal Bitcoin content.json so the old site itself advertises its Ethereum destination.
- [x] Resolve a visited Bitcoin address to its Ethereum destination after verifying the embedded proof; preserve the old address and site directory as historical data.
- [x] Pin the first verified migration proof locally and reject a conflicting/rolled-back Bitcoin root manifest.
- [x] Add a migration workflow that copies authorized root-manifest files to a new Ethereum site, signs a v2/BLAKE3 root manifest and publishes it.
- [ ] Add a user-facing CLI/UI to initiate migration, display verification state and recover safely from interrupted steps.
- [x] Enforce backend historical mode: block new signatures under the old identity and allow only re-advertising its exact terminal root manifest.
- [ ] Complete and test historical/read-only UI lifecycle, including clear redirect messaging and preventing edit controls from being offered for the old identity.
- [ ] Add stale-peer withholding, rollback, conflicting destination, malformed proof and file-copy adversarial tests. Tests are added but not yet executed.
- [ ] Migrate included/user manifests and their signer lifecycle before lifting the current restriction.
- [ ] Run and expand migration tests for missing/mismatched signatures, final-manifest mismatch, replay, checkpoint forks, stale peers and checkpoint-source equivocation. Tests are added but not yet executed.

## Post-quantum site identities (RFC 0002)

The unpublished v2 draft is being rewritten to use leanSPHINCS directly. Content v3 keeps Iroh transport but moves publisher authentication away from EIP-712 as well. This supersedes the earlier plan to add post-quantum support as a separate future content version.

- [ ] Implement the Rust identity boundary in danimesq/zeronet-rs using pinned leansphincs-rs v0.2.0.
- [ ] Freeze the site ID encoding and v2/v3 40-byte signing-message domains with Rust/Python golden vectors.
- [ ] Implement durable, atomic signing-budget reservation (130,687 Standard-profile requests per key), including crash, concurrency and backup-rollback tests.
- [ ] Replace Ethereum EIP-712 publisher signing and verification for content v2 and v3; retain Iroh transport and keep Iroh endpoint keys separate.
- [ ] Audit certificates, included/user manifests, plugins and all consumers of the legacy Ethereum signing helpers.
- [ ] Redesign Bitcoin-to-new-identity migration as an explicit old-key authorization transition; do not reuse the Ethereum destination proof without review.
- [ ] Preserve v1 Bitcoin signatures and unrelated Ethereum functionality with regression tests.
- [ ] Define key rotation, recovery, compromise handling and first-contact freshness behavior.

## Content v3 and IPFS

- [ ] Design content.json v3 with IPFS CIDv1 using the BLAKE3 multihash code.
- [ ] Decide the CID codec, raw-leaves policy, chunker and UnixFS import parameters. A CID for a UnixFS DAG is not the same as a raw BLAKE3 file digest.
- [ ] Specify whether v3 stores both a direct BLAKE3 file digest and a CID, and how each is verified.
- [ ] Verify Kubo and library support for the selected BLAKE3 multihash code across supported versions.
- [ ] Add CIDv1 interoperability vectors and migration tests from v2.

## Tor policy for Ethereum sites

- [ ] Add automated tests proving Ethereum-addressed sites never create hidden services, advertise onion endpoints, discover onion peers or connect to onion peers.
- [ ] Audit tracker proxying and global Tor modes to document precisely which traffic remains Tor-routed independently of per-site hidden-service policy.
- [ ] Verify legacy Bitcoin/Base58 sites retain their existing Tor behavior.

## Social identity and Sybil resistance

- [ ] Prototype an optional Human Passport integration without making a third-party score mandatory for reading, publishing or account ownership.
- [ ] Define a decentralized fallback based on portable credentials, local trust relationships and user-controlled attestations.
- [ ] Design privacy-preserving proof storage and selective disclosure; never publish raw Passport stamps or personal verification data in site content.
- [ ] Define appeal, recovery and false-positive handling before any score can limit posting or interaction.
- [ ] Evaluate API, on-chain and self-hosted verification paths, including provider outage and vendor lock-in behavior.

## ZeroNet ecosystem parity

- [ ] Audit ZeroHello and related ZeroNet/ZeroNet-Conservancy repositories against ZirohNeth; classify each feature as implemented, partially implemented, intentionally omitted or not yet reviewed.
- [ ] Decide whether ZeroHello is to be ported, redesigned as a native ZirohNeth portal, or kept as an external companion project.
- [ ] Review 0Me, 0dashboard, fid, znapi and the supporting Python networking/crypto repositories listed in docs/ECOSYSTEM-COMPATIBILITY.md.
- [ ] Keep the ecosystem inventory current when upstream sibling repositories receive relevant changes.

## Content filtering and blocklist inheritance

- [ ] Audit the inherited ContentFilter implementation and define signed, versioned shared-list metadata, publisher-key lifecycle and safe update behavior.
- [ ] Implement effective local + enabled-community block evaluation consistently across navigation, lookup, cache, download, pinning and serving paths.
- [ ] Inherit a v1 block onto a v2 successor only through a cryptographically verified migration relationship; define a bounded proof-resolution path when v2 is visited first.
- [ ] Preserve per-list provenance so removing one list cannot erase another list's block or a direct local block.
- [ ] Add tests for v1→v2 inherited blocks, invalid/missing proofs, multiple lists/ancestors, list updates/removal, cached sites and peer-serving behavior.

## Release and maintenance

- [ ] Run unit/integration tests on supported Python versions and operating systems.
- [ ] Verify dependency versions, packaging, reproducible installs and licensing.
- [ ] Update user-facing documentation and protocol compatibility notes after implementation is verified.
