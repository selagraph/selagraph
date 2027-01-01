# Security and provenance overlay for the compliance kits

Regulated documentation must be authentic, attributable and tamper-evident.
Extension 7 (the security layer) is the graph-native mechanism the kits use;
engine 0.0.21 adds `provenance create` / `verify` for content provenance
manifests aligned with the NISO TRACE Minimum Provenance Payload and
C2PA-style credentials ([selagraph/selagraph-rs#151](https://github.com/selagraph/selagraph-rs/issues/151),
merged in 0.0.21). The kits' checklists do not yet exercise it; this file
states the boundary.

## What is merged today

- **The security declaration surface (Extension 7).** Reserved slots on any
  node: `classification`, `security.immutable`, `security.muted`,
  `security.protected` (`recipients`, `algorithm`, `deterministic`),
  `security.stored` (`algorithm`, `address`, `muted`), `security.chain-anchor`
  (`id`, `parents`, `signer`, `timestamp`, `payload-hash`, `signature`),
  `security.key`, `security.cert`, `security.threshold`,
  `security.declassify-at`, `security.policy` (`trust-root`,
  `monotonic-timestamps`, `rule`), `security.escrow`, `security.rotation`.
  Evaluation options: `view` (`full`, `protected`, `sanitized`),
  `capabilities`, `keys`, `now`; the content store is a host option.
- **The CLI verbs.** `selagraph protect` and `selagraph verify-chain` are in
  the 0.0.19+ verb set. A chain anchor records that a payload had a given hash
  at a given time, signed by a given signer; `verify-chain` verifies parents,
  signer, payload hash, signature and monotonic timestamps, and a failed
  verification is `SG-Security-007`.
- **Content provenance manifests (engine 0.0.21).** `selagraph provenance
  create <file> --target <t> --out <projection> --manifest <file>` writes a
  `selagraph.provenance.manifest` 1.0 manifest (source PID/hash, projection
  hash, engine version, NISO TRACE / C2PA compatibility mapping); `selagraph
  provenance verify <manifest> --projection <file> --document <file>` checks
  the shape and hashes and reports `{valid, signature_verified, checks}`.
  Unsigned smoke on the battery kit `example.sel` (`--target jsonld`) exits 0
  with `valid: true`, `signature_verified: null` (no signing key supplied):
  [../../programs/readiness-evidence.md](../../programs/readiness-evidence.md)
  §6.
- **Pure-Rust Extension 7 cryptography for the WebAssembly build**
  ([selagraph/selagraph-rs#139](https://github.com/selagraph/selagraph-rs/pull/139));
  the native protection pipeline delegates cryptography to enprot
  ([selagraph/selagraph-rs#113](https://github.com/selagraph/selagraph-rs/pull/113)).
- **The worked sample** is `samples/security.sel` in `selagraph/docs`:
  classification levels, a `security.protected` block with recipients and an
  algorithm, and a `security.chain-anchor`.

## What is not claimed here

- **No signed manifest, credential or signing key is produced or verified
  here.** The provenance smoke is unsigned (`signature_verified: null`); the
  kit examples do not yet carry a provenance manifest or a signed chain
  anchor. A chain anchor is not a C2PA credential and is not an eIDAS
  qualified electronic signature.
- **Key management, HSM integration, certificate enrolment and timestamp
  authority services** — host/owner responsibilities, outside the engine.
- **Mapping a kit document to the DPP registry's eIDAS credentials** (the
  battery passport requires an authenticated access tier model) — the DPP
  registry integration is outside the engine target set (no `dpp` payload
  target in engine 0.0.21).

## How a kit uses the overlay

A kit document can classify its nodes and anchor an issued snapshot. The
security slots are reserved names and are read by the security layer regardless
of the model's classes, so `model.selm` needs no security class of its own.

```text
use machinery from "model.selm"

security {
  classification: internal
  levels: [public, internal, confidential, secret]
}

{
type: machinery.instruction-set
id: instructions
classification: internal
manufacturer: "Example Machinery GmbH"
designation: "Rice Mill RM-200"
intended-use: "Milling rice in a fixed installation"
language: en
digital: true
}

security.chain-anchor {
  id: anchor-machinery-1
  parents: []
  signer: alice
  timestamp: 2027-01-20T09:00:00Z
  payload-hash: "sha3-256:…"
  signature: "ml-dsa:…"
}
```

- `selagraph protect` applies `security.protected` / `security.stored`
  protection with the supplied keys and capabilities.
- `selagraph verify-chain` verifies the anchor chain against its parents,
  signer, payload hash, signature and monotonic timestamps.
- `view: protected` or `view: sanitized` withhold content the holder is not
  entitled to (`SG-Security-006`); the redaction is a view, not an edit of the
  graph.

## Per-kit use

| Kit | Confidential content | Provenance anchor |
|---|---|---|
| Machinery | `machinery.technical-documentation` (source code of safety-related software, risk assessment) marked `confidential`; protected for the notified body or market surveillance authority | Anchor the issued instruction set and its technical documentation at release |
| Battery passport | Annex XIII point 2 (detailed composition, dismantling information) and point 3 (test reports) are access-tiered; classify them and gate with capabilities | Anchor the published passport snapshot; the registry credential and eIDAS signature remain the DPP adapter's responsibility |
| CRA | Annex VII technical documentation and the SBOM location are protected; the Annex II user information is public | Anchor the released user-information package at release |

## Owner decisions

Signing keys, signer identity, the anchor registry (if any), certificate
enrolment and any external publication of an anchor are the owner's decision.
The chain anchor syntax is exercised by the engine; no certificate or
signature is generated or published by this repository.
