# Community, partner, analyst and standards engagement plan

**Status: proposal requiring owner approval.** This is a plan and a message
library. No post, talk submission, analyst briefing, standards-body liaison,
partner contact or registry submission has been made or is implied. Every
external action requires the owner's prior approval, with the exact text
shown to the owner first. No third-party repository is contacted or filed
against; Discussions forums are for the human owner only.

Draft outreach templates are in [outreach-templates.md](outreach-templates.md)
(none sent). The owner-approved target and engagement register is
[target-list.md](target-list.md) (empty); approvals are recorded in
[decisions/](decisions/README.md); the state of every workstream is in
[status-tracker.md](status-tracker.md) (no owner-approved or executed external
actions).

Part of [selagraph/selagraph#36](https://github.com/selagraph/selagraph/issues/36)
and [ROADMAP-2027 §4.4](../ROADMAP-2027.md#44-standards-governance-and-owner-approved-outreach).

## 1. Objectives

1. Raise industry prominence for Selagraph through a credible community,
   governance and ecosystem (with [governance-and-rfc.md](governance-and-rfc.md)
   and [conformance-seal.md](conformance-seal.md)).
2. Reach the buyers and influencers the roadmap identifies — standards bodies
   and national mirrors, regulated manufacturers, technical/standards
   publishers, knowledge/agent platform teams, terminology teams and the
   analyst community — with **outcomes and proof artefacts**, not a syntax
   pitch.
3. Make every message traceable: an audience, a 2027 vocabulary anchor, a
   proof artefact from the roadmap §2.3 matrix, and an owner approval.

## 2. Audiences and messages

| Audience | 2027 vocabulary anchor | Message | Proof artefact to cite |
|---|---|---|---|
| Standards bodies / committees (ISO/IEC TC, CEN/CENELEC, NSBs) | Standards-as-code, ISO SMART, OSD | "Selagraph is the model layer above NISO STS / OSD, not a rival: one model-driven source, validated by assertion, projecting to NISO STS, HTML, PDF and JSON-LD." | [../showcase/standards-alignment.md](../showcase/standards-alignment.md), the `rice.sel` case-study plan |
| Regulated manufacturers / documentation teams | 2027 deadlines (Machinery, Battery passport, CRA), governed structured content, digital instructions | "Write product information once as a model graph; project compliant instructions and DPP/iiRDS/AAS-ready data from the same source." | [../compliance-kits/README.md](../compliance-kits/README.md), kit checklists and examples |
| Knowledge / agent platform teams | AI Context Platforms, semantic layer, governed context | "Agent context is a typed, validated graph, not a pile of chunks." | planned retrieval benchmark (P3 partner programme); graph vs chunks method |
| Technical and standards publishers | SMART content, accessibility, NISO TRACE provenance | "One source, deterministic multi-format output, with assertions and provenance." | roadmap §2.3 matrix; provenance `provenance create`/`verify` in engine 0.0.21 ([selagraph-rs#151](https://github.com/selagraph/selagraph-rs/issues/151) merged) |
| Terminology / semantic-layer teams | Concept modelling, SKOS, IEC 81346/81355 | "Terminology as typed concepts with designations, definitions and sources." | model library (glossarist, relaton, pubid, unitsml) |
| Analysts (AI context, CCMS, content technology) | AI Context Platforms, CCMS as AI infrastructure | Brief on the category and the evidence — benchmark and partner data only, never claims without artefacts. | roadmap §1–2; engine 0.0.21 benchmark report ([selagraph-rs#153](https://github.com/selagraph/selagraph-rs/issues/153) merged); partner data only when it exists |
| Community / contributors / implementers | Open specification, conformance suite, RFC process | "Open spec, one conformance suite, a real RFC process; help build it." | G1–G6 guides, testsuite, governance proposal |
| Open-standards and interoperability groups | NISO STS/JATS, DITA, S1000D, iiRDS, AAS, LinkML/SHACL | Interoperability first: import/export with fidelity reports, no forced migration. | [../showcase/standards-alignment.md](../showcase/standards-alignment.md); [selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149) |

### Message rules

- Lead with outcomes (standards-as-code, AI-ready structured content,
  governed context); let the language be the mechanism.
- Cite a proof artefact for every public claim; "AI-ready" is never used
  without a measured result.
- Never claim a partner, talk, briefing, liaison or publication that has not
  happened or lacks owner approval.
- Never disparage incumbents; state interoperability and differences plainly.
- Cite sources for external facts; mark analysis as analysis.

## 3. Target venues (proposals only — no submission made)

| Venue / forum | Audience | Message | Selagraph artefact to demonstrate | Status |
|---|---|---|---|---|
| ISO SMART / CEN OSD / NISO STS | standards bodies, NSBs | model layer above NISO STS/OSD; SMART levels 3–4 | alignment mapping; `rice.sel` case study | Proposal — **owner approval required before any liaison** |
| OASIS DITA TC / DITA Europe 2027 | DITA practitioners, CCMS buyers | interop from/to DITA; assertions replace BREX-like checks | contract/presentation proposal; migration guide | Proposal — owner approval; no TC filing |
| ASD S1000D & IPS User Forum | aerospace/defence publications | S1000D data modules + BREX as assertions | adapter issue #149; mapping | Proposal — owner approval |
| IDTA (AAS) | industrial twin / product data | AAS handover and DPP submodels from the model graph | battery passport kit AAS template | Proposal — owner approval |
| iiRDS Consortium / tcworld / tekom | technical communication | iiRDS/H and IEC 63485 handover from the same source | machinery/battery iiRDS templates; kit | Proposal — owner approval |
| LinkML Symposium | modelling/schema community | import/export, SHACL/OWL, formal conformance | model library; LinkML adapter issue | Proposal — owner approval |
| NISO Plus | standards publishers, libraries | NISO STS, JATS, TRACE provenance | alignment statement; provenance work #151 | Proposal — owner approval |
| W3C Data Shapes / RDF / JSON-LD WG | linked-data community | SHACL 1.2 / JSON-LD 1.2 export | JSON-LD projection runs today; `shacl`/`owl` targets in engine 0.0.21 (fidelity unmeasured) | Proposal — no WG filing |
| AI-context / CCMS analyst tracks | analysts, CCMS buyers | AI context platforms, CCMS as AI infrastructure | benchmarks + design-partner results when they exist | Proposal — owner approval |
| Community channels (site blog, GitHub releases, monthly call) | contributors, adopters | open spec, suite, RFC, good-first issues | docs G1–G6; governance; seal proposal | Proposal — owner approval for posts; monthly call TBD |

Venues and dates slip and change; the owner approves each submission
individually and the venue list is reviewed quarterly with the roadmap.

## 4. Owner approval workflow

Every external action follows this path, without exception:

1. **Proposal memo** — channel, audience, venue, exact text/abstract/draft
   (attached, not summarised), proof artefacts cited, date.
2. **Owner decision** — approve, amend or decline; recorded with date.
3. **Final draft** — the exact text to be posted is shown to the owner and
   approved.
4. **Publish / submit** — only after explicit approval; within the approved
   channel, no re-use in other channels without a new approval.
5. **Log** — record the action, URL, date and outcome in the engagement log
   (this repository or the owner's trackers).

### Prohibited without explicit owner approval

- Any external post, comment, talk, CFP submission, podcast, webinar or
  analyst briefing.
- Any standards-body liaison, committee comment, liaison statement or
  correspondence.
- Any external filing: an issue, PR, discussion or comment on a third-party
  repository is never made by an agent; findings are prepared and handed to
  the owner.
- Any IANA media-type/suffix submission, registry submission or model registry
  entry outside our repositories.
- Contacting a prospective design partner.
- Posting to a Discussions forum — that is for the human owner only.

### Engagement log

| Date | Channel / venue | Audience | Owner approval | Outcome |
|---|---|---|---|---|
| — | — | — | — | *no external actions taken* |

The log stays empty until an approved action happens; no entry is ever
fabricated. The venue/action register in [target-list.md](target-list.md) §2–3
mirrors this log (all rows: not approved, not executed).

## 5. Quarterly plan (aligned to the roadmap §4.7)

| Quarter | Theme | Proposals (all owner-approved before action) |
|---|---|---|
| Q1 2027 | Foundations | Governance/RFC draft and contributor onboarding; compliance kits v0.1 (Machinery, Battery) as the lead artifact; Q1 design-partner kickoff proposal; benchmark #1; no outreach without approval |
| Q2 2027 | Proof | Standards-as-code case study from `rice.sel`; first design-partner result; DITA Europe / LinkML / NISO Plus CFP proposals; conformance matrix |
| Q3 2027 | Ecosystem | CRA kit complete; iiRDS/H + IEC 63485 and AAS interop; training/certification proposal; conformance seal pilot; analyst briefings (owner-approved) |
| Q4 2027 | Consolidation | CRA deadline; Edition 1.0 publication; remaining case studies; annual landscape refresh; 2028 plan |

## 6. Engagement metrics (report only actual data)

- Approved external actions by channel and outcome (submitted/accepted/
  published) — only after they happen.
- Design partners engaged and results published (see
  [design-partners.md](design-partners.md)).
- Community: good-first issues closed, first-time contributor PRs, median
  review time, RFCs, conformance reports (including external ones).
- Adoption signals: releases downloaded, docs traffic (where measurable) —
  clearly labelled as directional.
- Nothing is reported as achieved before the action or run exists.

## 7. Guardrails

| Risk | Guardrail |
|---|---|
| Overclaiming "AI-ready" | No claim without a measured retrieval result; cite the benchmark |
| Premature liaison | Owner approval memo; no filing; draft shown first |
| Speaking for the owner or Primmel | No claim on behalf of the owner or Primmel; the Primmel programme is separate ([#38](https://github.com/selagraph/selagraph/issues/38)) |
| Stale public claims | Content-accuracy pass is a release gate; cite current proof artefacts |
| Analyst briefings based on hopes | Brief only on artefacts that exist; state proposals as proposals |
| A partner or quote invented | Written consent on record; owner approves exact text |

## 8. Owner decisions

1. Approve or decline this engagement plan and the venue list.
2. Approve each external action individually (memo → decision → draft →
   approval → publish).
3. Decide the community cadence (monthly call, newsletter) and moderation
   policy.
4. Decide governance adoption, licence, code of conduct and the seal
   ([governance-and-rfc.md](governance-and-rfc.md),
   [conformance-seal.md](conformance-seal.md)).
5. Any liaison with ISO SMART / CEN OSD / NISO STS or any standards body.
