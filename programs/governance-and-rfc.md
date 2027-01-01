# Governance and RFC process

**Status: proposal requiring owner approval.** This describes a governance
model, an RFC/decision-record process and a contributor pipeline. None of it
is in force yet; adopting it (and choosing licence, code of conduct and the
RFC repository) is the owner's decision. No external body, working group or
third-party repository is contacted.

Implements the governance/RFC part of
[selagraph/selagraph#36](https://github.com/selagraph/selagraph/issues/36)
and [ROADMAP-2027 §4.4](../ROADMAP-2027.md#44-standards-governance-and-owner-approved-outreach).

## 1. Principles

1. **Open specification, owner decision.** The specification, grammar,
   conformance suite and model registry are public. The owner is the final
   decision authority on editions, versions, deprecations, releases and
   external submissions; an implementation reports options and waits.
2. **No silent changes.** Every normative change to the language, the
   conformance suite or a registry model goes through an RFC or a recorded
   decision, with its compatibility and conformance impact stated.
3. **One suite, one spec.** A behaviour change lands with a conformance case
   in `selagraph/testsuite` and, where normative, a clause in `selagraph/docs`.
   Cases are never copied into a runtime.
4. **Implementations prove conformance.** Claims cite a pinned engine/spec
   version and the suite result; see [conformance-seal.md](conformance-seal.md).
5. **No external filing.** Changes and findings stay in our repositories;
   third-party projects are not contacted or filed against.

## 2. Roles (proposal)

| Role | Responsibility | Who |
|---|---|---|
| **Owner** | Final decision on editions, versions, deprecations, releases, licences, external submissions and any external communication | The project owner |
| **Maintainer** | Triages issues, reviews PRs, runs the gate, merges within the owner's policy | Appointed by the owner |
| **Reviewer** | Reviews a specific area (engine, grammar, spec, suite, models) | Contributors with a track record |
| **Contributor** | Opens issues/PRs, adds cases, docs and models | Anyone following the contribution guide |
| **Implementer** | Maintains a runtime binding or independent implementation | External maintainers (none yet beyond the org runtimes) |

Role grants and removal, and the licence/code-of-conduct documents
([selagraph/docs#57](https://github.com/selagraph/docs/issues/57)), are owner
decisions. No new legal or CLA process is invented here.

## 3. RFC and decision-record process

### When an RFC is needed

- a normative change to Core/Extension/R documents or the grammar;
- a change to the conformance suite's rules or a new conformance class;
- a model-registry namespace, profile or versioning rule;
- a process change (governance, release, deprecation, seal).

A small docs typo or a non-normative edit does not need an RFC; it follows the
normal PR review.

### RFC lifecycle

| State | Meaning | Gate |
|---|---|---|
| **Draft** | Author writes the RFC from the template | — |
| **Discussion** | Public comment window (proposal: 14 days for normal, 30 days for edition changes) | — |
| **Accepted** | Owner accepts (or accepts with changes) and records the decision | **Owner decision** |
| **Rejected / Withdrawn** | Recorded with the reason; closed | — |
| **Implemented** | Code, spec clause, conformance case and docs updated | CI + gate |
| **Frozen** | Shipped in an edition/version | Owner release decision |

An RFC is never "accepted" by an implementation PR alone.

### RFC template (proposal)

```text
RFC number / title:
Status: Draft | Discussion | Accepted | Rejected | Withdrawn
Sponsor: <maintainer>
Owner decision: pending | accepted <date> | rejected <date>

1. Motivation and problem statement
2. Proposed change (normative text or grammar diff)
3. Compatibility and versioning impact (edition? deprecation window?)
4. Conformance impact (new/changed cases, class, gate)
5. Model impact (registry, profile, namespace, checksum)
6. Alternatives considered
7. Migration and documentation
8. Unresolved questions and owner decisions required
```

### Decision records

Smaller decisions (a diagnostic code wording, a template default, a docs
structure change) are recorded as a short ADR in the owning repository:
context, decision, consequences, owner sign-off where the decision is the
owner's. The record is linked from the issue/PR.

### Where RFCs live

Proposal: an `rfc/` directory in `selagraph/selagraph` (this repository) or
in `selagraph/docs`; the owner decides. Until adopted, use the issue tracker
with the `rfc` label and this template in the body.

## 4. Versioning, editions, errata and deprecation

- The specification is published in **editions** (Edition 5 syntax v2 is in
  the series). The Edition 1.0 freeze, versioning, errata and stability
  policy are tracked by
  [selagraph/docs#56](https://github.com/selagraph/docs/issues/56); this
  document does not decide them.
- **Version numbers are the owner's decision.** No implementation or agent
  infers a minor/major bump; release workflows take the version input from
  the owner ([ROADMAP-2027 §4.9](../ROADMAP-2027.md#49-canonical-lml-interchange-programme-selagraph-primmel)).
- **Deprecation:** a deprecation is proposed by RFC, has an owner-approved
  window, and is documented with the replacement. Nothing is removed from the
  established vocabulary (model symbols, compatibility spellings) without the
  owner's explicit instruction.
- **Errata:** a clearly wrong normative statement is corrected by an erratum
  PR referencing the edition and the affected clause; behavioural changes go
  through an RFC.
- **Profiles** (`selm`, `primmel`): the `selm` profile version is Selagraph's;
  the `primmel` profile version belongs to Primmel and the owner in the
  Primmel programme ([selagraph/selagraph#38](https://github.com/selagraph/selagraph/issues/38)).

## 5. Model-registry contribution process (proposal)

For a model to enter the standard model library / registry:

1. A model package: directory `registry/<module>/<version>/model.selm` (and a
   `manifest.lml` for a profile), with a declared namespace URI and prefix.
2. `index.yaml` entry: module, version, sha3-256 checksum, path, namespace,
   description (plus licence, provenance and profile metadata for a profile).
3. Provenance and licence stated; upstream source named where the model is a
   transcription (as for `primmel`).
4. The registry test (`verify_registry.py`) passes; a conformance fixture
   exercises the model.
5. Reviewed by a maintainer and accepted by the owner; versions are additive
   and old versions remain resolvable.

Tracked by [selagraph/selagraph-models#4](https://github.com/selagraph/selagraph-models/issues/4).
The compliance-kit models (`machinery`, `dpp`, `cra`) are proposals for this
process — see [../compliance-kits/README.md](../compliance-kits/README.md).

## 6. Good-first-issue pipeline and contributor onboarding

### Good-first-issue criteria

- Self-contained: one file/area, a clear acceptance check.
- Has the relevant spec clause or sample linked.
- Has a maintainer-written hint or a failing case (for engine work).
- The gate (`cargo test`, `cargo clippy`, `cargo fmt`, `testsuite/tools/validate.py`)
  is runnable locally.
- No dependency on an owner decision.

### Pipeline

1. **Label:** `good-first-issue` applied by a maintainer during triage (weekly
   proposal); each issue names its owner-mentor from among maintainers.
2. **Discoverability:** an index comment or `CONTRIBUTING` link lists the open
   good-first issues, plus the learning path:
   - `selagraph/docs` G1 (migration), G2/G3 (worked paths), G4 (sample
     corpus), G5 (toolchain), G6 (canonical LML interchange);
   - `selagraph-rs` README build/test commands;
   - the conformance suite `testsuite/README` and case schema.
3. **First contribution path:** run the suite/build → pick a good-first issue →
   PR with test/spec/case → review by mentor → merge. A first-time contributor
   gets a review within a stated SLA (proposal: 5 working days).
4. **Onboarding docs:** a `CONTRIBUTING.md` per repo (engine already has one)
   and a short "first PR" guide; docs tracked by
   [selagraph/docs#60](https://github.com/selagraph/docs/issues/60).
5. **Recognition:** contributors listed in release notes (human-authored, no
   AI attribution); no invented titles or badges.

### Review rules (proposal)

- Conventional commits (`feat:`, `fix:`, `docs:` …) drive release-plz;
  no AI attribution trailers or AI-acknowledgment footers.
- Every PR names the issue, the spec clause and the conformance case (or
  says why none is needed).
- The conformance gate and the suite validator run before review.
- Review is by a maintainer/owner; owner decisions are recorded before merge.
- Branch/PR flow: branch, PR, review, merge — never commit to main, never
  push tags, never merge without the owner's policy.

## 7. Code of conduct

A code of conduct is required for a public contributor community; its text
and enforcement contact are the owner's decision (not drafted here). Until
adopted, contributions follow the GitHub community guidance and the owner's
direction.

## 8. Owner decisions

1. Adopt or amend this governance model; appoint maintainers/reviewers.
2. Choose the RFC repository and the comment windows.
3. Decide licences ([selagraph/docs#57](https://github.com/selagraph/docs/issues/57)),
   the code of conduct and trademark/name use.
4. Decide the Edition 1.0 freeze and stability policy
   ([selagraph/docs#56](https://github.com/selagraph/docs/issues/56)).
5. Decide the model-registry contribution process and the compliance-kit
   model proposals.
6. Any external communication about the governance or the process.
