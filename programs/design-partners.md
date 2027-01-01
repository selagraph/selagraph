# Design-partner, case-study and measurable-proof programme

**Status: proposal requiring owner approval.** No partner has been identified,
contacted or engaged; no case study exists; no metric has been collected.
Every name, partner and number below is a placeholder or a target, not a
result. Any contact with a prospective partner requires the owner's prior
approval and the draft text shown to the owner first.

The executable preparation for this programme is in
[target-profiles.md](target-profiles.md) (profiles and qualification),
[target-list.md](target-list.md) (empty owner-approved register),
[outreach-templates.md](outreach-templates.md) (drafts, none sent),
[partner-kit/README.md](partner-kit/README.md) (onboarding package),
[owner-approval-checklist.md](owner-approval-checklist.md),
[decisions/README.md](decisions/README.md) (empty decision register),
[readiness-evidence.md](readiness-evidence.md) (engine 0.0.21 internal checks)
and [status-tracker.md](status-tracker.md) (prepared vs owner-approved vs
executed — all external items unexecuted).

Implements the proposal side of
[selagraph/selagraph#35](https://github.com/selagraph/selagraph/issues/35) and
[ROADMAP-2027 §4.5](../ROADMAP-2027.md#45-proof-distribution-community-education-and-analyst-relations).

## Goal (from the issue)

Prove adoption outcomes with at least three design partners — a standards
body/committee, a regulated manufacturer/documentation team, and a
knowledge/agent platform team — each producing a public case study or
anonymized results report with baseline vs Selagraph metrics (authoring time,
validation catches, build time, projection fidelity, agent answer accuracy),
and a public proof page linked from the website and docs with data and method
reproducible from the repository.

## Partner criteria

A prospective partner must meet all of these before engagement is proposed to
the owner:

1. **Real 2027 forcing function.** The partner has a live obligation or
   programme: a standards publication pipeline (ISO SMART / CEN OSD / NISO
   STS), a 2027 compliance deadline (Machinery 20 Jan, Battery passport
   18 Feb, CRA 11 Dec), or a production agent/context workload.
2. **An owned corpus.** A document, standard or corpus the partner has the
   right to use in the study, with a stated licence or NDA and a named
   responsible contact.
3. **Access to the baseline.** The partner can describe and let us measure
   (or provide numbers for) the current workflow for the baseline: authoring
   time, review cycles, validation/QA catches, build time, output fidelity.
4. **Willingness to publish or anonymize.** Consent to a public case study, or
   an anonymized results report with an agreed anonymization method; no
   publication without written consent and owner approval.
5. **A twelve-week commitment.** A named contact available for the engagement
   window and a review checkpoint at the draft stage.
6. **No procurement dependency.** Success is a measured outcome, not a
   purchase order or an endorsement; no fee is promised or charged in the
   pilot.
7. **Fit to one profile** (below), so results are comparable across the three.

Disqualifiers: a partner expecting a vendor relationship; a corpus whose
licence cannot be established; a request to file or post on a third-party
repository; a wish to skip baseline measurement.

## The three partner profiles

| Profile | Partner type | Corpus | Baseline | Primary metrics | Pilot deliverable |
|---|---|---|---|---|---|
| **P1 — Standards body / committee** | ISO/IEC TC, CEN/CENELEC, national standards body, consortium | A standard / draft / work item; the `rice.sel` workflow as the reference | Current authoring + XML production (OSD/FontoXML, Word, Metanorma/AsciiDoc, bespoke XML) | Authoring time; validation catches; build time; NISO STS/JATS/HTML/PDF projection fidelity; review cycles | Standards-as-code case study (a `rice.sel`-like rewrite of one clause/section; loss/equivalence notes) |
| **P2 — Regulated manufacturer / documentation team** | Machinery, battery, electronics or process manufacturer; technical documentation or regulatory affairs team | A product instruction set / technical file under a 2027 deadline | Current CCMS / DITA / Word pipeline and compliance checklist | Time to a compliant instruction set; validation catches (seeded-error tests); build time; HTML/PDF/JSON-LD projection fidelity; iiRDS/AAS once adapters exist | Compliance-kit validation report (one compliance kit on a real product document) |
| **P3 — Knowledge / agent platform team** | Enterprise context, RAG or agent platform team | A governed document corpus with reference questions and ground-truth answers | Vector RAG over Markdown/PDF chunks | Agent answer accuracy; citation grounding; retrieval latency; context tokens; validation catches | Retrieval benchmark: typed graph vs plain chunks, with the question set and method published |

Each profile has one primary metric family for comparability:

- **P1 / P2 shared:** authoring time (active authoring minutes), validation
  catches (seeded errors caught / seeded errors; false positives), build time
  (wall-clock per target; reproducible hash), projection fidelity (loss report
  counts; extracted content equivalence).
- **P3:** answer accuracy (correct answers / questions), citation correctness
  (valid citations / answers), latency, token cost.

## Metric definitions

| Metric | Definition | Instrument | Target (proposal — no result yet) |
|---|---|---|---|
| **Authoring time** | Active minutes from blank document to a checked, projected draft, same scope and same author | Timer/log with timestamps; partner-reported baseline | ≥ 25 % reduction vs baseline (to be set with the partner) |
| **Validation catches** | Seeded errors detected / seeded errors inserted; false positives per 100 checks | Seeded-error set in the partner corpus; `selagraph check` diagnostic log | 100 % of seeded errors caught; false-positive rate reported honestly |
| **Build time** | Wall-clock time to parse, check, evaluate and project to each target; median of 5 runs on fixed hardware | `measurement-protocol.md`; commit + engine version recorded | Reported with baseline comparison; regression threshold in CI |
| **Projection fidelity** | Constructs carried vs lost, from the Extension 3 loss report; byte-identical determinism hash across runs | `report: loss`, output hashes | Zero unexplained loss; every loss listed with a reason |
| **Agent answer accuracy** | Correct answers / questions; citation validity; latency; tokens | Fixed question set and ground truth; same model for both arms | Improvement reported against plain-chunk baseline, with the method |
| **Time-to-diagnostic** | Seconds from check start to the first diagnostic on a seeded error | Log timestamps | Reported, no target yet |

All measurements follow [../showcase/measurement-protocol.md](../showcase/measurement-protocol.md)
or the P3 retrieval protocol (proposed alongside the pilot). Numbers are
reported with engine version, commit, hardware, corpus and method. No number
is published without the run artefact in the repository.

## Engagement stages and gates

| Stage | What happens | Gate |
|---|---|---|
| 0. Candidate | Owner names or approves a prospective partner from the P1/P2/P3 profiles | **Owner approval** before any contact |
| 1. Contact | Owner-approved outreach; draft message shown to the owner first; no filing | Owner approval |
| 2. Scope | One-page scope note: corpus, baseline, metrics, timeline, data handling, consent/anonymization, publication | Partner + owner sign-off |
| 3. Onboarding | [onboarding-kit.md](onboarding-kit.md) week 0–2; baseline captured | Baseline worksheet complete |
| 4. Pilot | Week 3–8: authoring, assertions, projections, seeded errors, measurements | Measurement log complete; reproducibility check |
| 5. Draft | Week 9–10: case study / results report drafted; partner review; owner review | **Owner approval** of the exact public text |
| 6. Publish | Week 11–12: public case study or anonymized report; proof page update; retrospective | Owner approval; partner consent on record |
| 7. Feedback | Issues filed in our repos, roadmap input, next steps | Retrospective note |

## Public proof plan

When (and only when) the owner approves publication:

1. **Proof page** on the website and docs: one page per partner result, with
   the partner profile, corpus, baseline, measured results, and a link to the
   reproducible artefacts (corpus where licensed, scripts, engine/commit,
   measurement log). Anonymized results link to an anonymized artefact.
2. **Proof artefact table** mirroring the roadmap §2.3 matrix, updated only
   with results that have a run artefact.
3. **Reproduction**: a reader can re-run `selagraph check` / `project` /
   `test --conformance` with the recorded versions and compare hashes; the
   method is in [../showcase/measurement-protocol.md](../showcase/measurement-protocol.md).
4. **No fabricated content**: no partner logos, quotes condoned or invented,
   no aggregate "average" across incompatible partners, no claim of
   partnership before the engagement is complete and approved.
5. **Anonymization option**: partner name and corpus specifics omitted; the
   profile, size class, method and results still published; the anonymization
   method agreed in the scope note.

## Feedback loop

- Every finding becomes an issue in the owning repository (engine, docs,
  testsuite, models, website) — never a filing on a third-party repo.
- Monthly partner check-in (proposal); quarterly review with the roadmap
  review; partner advisory input to the next roadmap.
- Seeded-error and fidelity results feed the compliance-kit assertion
  catalogues and the conformance-case plan.

## Success criteria and stop conditions

- **Success at the programme level:** three partners (one per profile)
  engaged with owner approval, each with a published or anonymized results
  report and a reproducible artefact; the proof page live (owner-approved).
- **Stop / re-scope:** if a partner cannot provide a baseline, cannot consent
  to publication/anonymized results, or treats the pilot as procurement, stop
  and report to the owner; do not substitute a fabricated or informal
  "partner".
- **No partner is counted** until the scope note is signed and the owner
  approves the engagement.

## Risks

| Risk | Mitigation |
|---|---|
| Partner expects a product endorsement | Scope note states the pilot is measurement, not endorsement; no fee; owner approves wording |
| Baseline unavailable or incomparable | Baseline worksheet defines scope and units before the pilot; if unavailable, report as qualitative only |
| Confidential corpus | NDA, anonymization method agreed up front, no corpus publication without consent |
| Small sample / one partner | Report per partner without pooling; state n=1 per profile |
| Overclaim in public | Every claim cites a run artefact; owner reviews the exact final text |

## Owner approval checkpoints

1. Approve the partner criteria, profiles and metric definitions (this file).
2. Approve each candidate contact (stage 0–1).
3. Approve each scope note (stage 2).
4. Approve each public case study / results report before publication (stage 5–6).
5. Approve any proof-page wording and any external reference to the programme.
