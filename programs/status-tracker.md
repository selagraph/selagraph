# GTM execution status tracker — issue #42

**Status: living tracker, last updated 2027-01-01 (branch
`feat/followup-engagement`).** It distinguishes three states that must not be
conflated:

- **Prepared** — an artefact exists in this repository and (where applicable)
  was internally verified. Prepared is **not** approval and **not** permission
  to act.
- **Owner-approved** — the owner approved a named action in a decision record
  ([decisions/](decisions/README.md)). **None exist.**
- **Executed** — the action actually happened (a message sent, a partner
  onboarded, a result published, a talk submitted). **None have happened.**

No partner has been identified, contacted or onboarded; no case study or
measurement has been published; no external email, post, comment, issue, PR,
briefing, liaison or contact has been made. No partner commitment, quote, logo
or result is fabricated.

## 1. Headline counts

| Measure | Count |
|---|---:|
| Owner decision records | 0 |
| Owner-approved partner targets | 0 |
| Partners approached / contacted | 0 |
| Partners onboarded (scope signed) | 0 |
| Partner results published | 0 |
| Case studies / proof pages published | 0 |
| External actions executed (post, talk, briefing, liaison, filing) | 0 |
| Internal readiness artefacts prepared | 1 (engine 0.0.21 smoke) |
| Proposed compliance cases passing in a scratch mini-suite | 29 of 29 (not in the suite) |

## 2. Workstream tracker

| ID | Work item | Prepared artefact | Internal readiness / evidence | Owner approval | Executed | Owner-gated boundary / next step |
|---|---|---|---|---|---|---|
| GTM-01 | Compliance-kit design-partner onboarding package | [partner-kit/README.md](partner-kit/README.md) and its templates (scope note, baseline, consent, preflight, sample kit documents) | Engine 0.0.21 checks/projections on kit examples ([readiness-evidence.md](readiness-evidence.md)) | **Not approved** (no record) | **No** — not shared with any partner | Owner approves exact document set before sharing ([owner-approval-checklist.md](owner-approval-checklist.md) §B) |
| GTM-02 | Target profiles and qualification | [target-profiles.md](target-profiles.md) | — | **Not approved** (profiles are proposals) | **No** | Owner adopts/amends profiles; target list approved |
| GTM-03 | Target list and candidate register | [target-list.md](target-list.md) (empty) | — | **Not approved** — 0 entries | **No** | Owner fills/approves the target list |
| GTM-04 | Outreach templates | [outreach-templates.md](outreach-templates.md) (drafts) | — | **Not approved** | **No** — none sent/posted | Each exact text needs a decision record |
| GTM-05 | Case-study / results report template | [showcase/case-study-template.md](../showcase/case-study-template.md) | — | **Not approved** | **No** — not published | Owner approves exact public text |
| GTM-06 | Measurement protocol | [showcase/measurement-protocol.md](../showcase/measurement-protocol.md) | Exercised on kit examples (no benchmark claim) | Prepared protocol; publication decisions owner-gated | **No** — no partner/baseline measured | Baseline/hardware/publication owner decisions |
| GTM-07 | Internal readiness evidence (engine 0.0.21) | [readiness-evidence.md](readiness-evidence.md); raw artefact [measurements/2027-01-01-engine-0.0.21-internal-readiness](../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md) | 3 kit examples clean; 48 projection runs deterministic; 527/527 suite; 29/29 proposed cases in scratch; 4/4 seeded codes | Internal only; **no external publication approved** | **No external action** — internal repository smoke recorded only | Not a benchmark, partner result or case study; publication owner-gated |
| GTM-08 | Owner approval checklist and gates | [owner-approval-checklist.md](owner-approval-checklist.md) | — | **Not approved** | **No** | Owner uses to record decisions |
| GTM-09 | Owner decision records | [decisions/README.md](decisions/README.md), [decisions/TEMPLATE.md](decisions/TEMPLATE.md) | — | **0 records** | **No** | Owner records decisions; agent never fills owner fields |
| GTM-10 | Status tracker | this file | — | — | — | Updated only with real approvals/outcomes |
| GTM-11 | P1 standards-body partner | — (no candidate) | Entry artefacts: [standards-alignment.md](../showcase/standards-alignment.md), [rice-case-study.md](../showcase/rice-case-study.md) | **Not approved** | **No** — none identified/contacted/onboarded | Owner approves target + contact; then scope note; `rice.sel` 0.0.21 check blocked by `math` registry gap |
| GTM-12 | P2 regulated-manufacturer partner | — (no candidate) | Entry artefacts: [compliance-kits/README.md](../compliance-kits/README.md), [sample-kit-documents.md](partner-kit/sample-kit-documents.md) | **Not approved** | **No** — none identified/contacted/onboarded | Owner approves target + contact; legal review of kit mappings; baseline; scope note |
| GTM-13 | P3 knowledge/agent partner | — (no candidate) | Entry artefacts: JSON-LD/typed-graph capability; no measured retrieval result | **Not approved** | **No** — none identified/contacted/onboarded | Owner approves target + contact; P3 question set and retrieval benchmark protocol not yet written |
| GTM-14 | Published case study / showcase result | [rice-case-study.md](../showcase/rice-case-study.md) is a narrative + plan; [case-study-template.md](../showcase/case-study-template.md) template | [readiness-evidence.md](readiness-evidence.md) is internal smoke, not a case study | **Not approved** | **No** — nothing published | Evidence-backed result and owner approval required; no fabricated result |
| GTM-15 | Conference / analyst / community actions | Proposals in [engagement-plan.md](engagement-plan.md) §3; [target-list.md](target-list.md) §2–3 | — | **Not approved** — all venues | **No** — 0 submissions/posts/briefings | Owner approves each exact action; no third-party filing |
| GTM-16 | Compliance-kit model registry publication | Kit READMEs / [shared/architecture.md](../compliance-kits/shared/architecture.md) | Kits import by path; not in released suite registry at `1d69270` | **Not approved** | **No** | Owner decides namespace/version/publication |
| GTM-17 | Compliance conformance cases in `selagraph/testsuite` | [compliance-kits/shared/validation-plan.md](../compliance-kits/shared/validation-plan.md); `cases.proposed.yaml` | 29/29 pass in scratch mini-suite on 0.0.21; suite validator not run on mini-suite (traceability gate) | **Not approved** (cross-repo change) | **No** — not in the suite | Tests suite PR + compliance clauses in `selagraph/docs`; owner/owning repos decide |
| GTM-18 | Kit feedback-loop updates from partners | Process in [onboarding-kit.md](onboarding-kit.md) §Feedback loop | No partner feedback exists | — | **No** | Update kits/models/tests only from real feedback |
| GTM-19 | Legal review of kit regulatory mappings | Kit READMEs list owner decisions | — | **Not performed** | **No** | Owner decides reviewer and scope before any public compliance claim |
| GTM-20 | Client/partner data handling and consent | [partner-kit/consent-and-publication.md](partner-kit/consent-and-publication.md) template | — | **Not approved** | **No** — no partner data exists | Signed scope note + consent before data collection |
| GTM-21 | Public proof page / benchmark comparison | [measurement-protocol.md](../showcase/measurement-protocol.md) | No benchmark comparison run in this repo; no partner baseline; engine 0.0.21 internal smoke only | **Not approved** | **No** | Owner decides baseline, hardware, evidence and publication |
| GTM-22 | Standards-body liaison / third-party filing | Proposal rules in [engagement-plan.md](engagement-plan.md) §4 | — | **Not approved** | **No** — none attempted | Owner sends any liaison; agents never file on third-party repositories |

## 3. Issue #42 acceptance criteria — status

| Acceptance criterion | Status | Blocking / owner-gated |
|---|---|---|
| Owner approves partner/engagement outreach and target list | **Not met — owner-gated** | Owner must complete and approve the target list and each contact; no approval exists |
| Onboard ≥1 standards body, ≥1 regulated manufacturer, ≥1 knowledge/agent partner | **Not met — 0 onboarded** | Requires owner-approved candidate, contact, scope note, consent; not executed here |
| Publish ≥1 evidence-backed case study/showcase result (reproducible measurements, conformance/benchmark evidence) | **Not met — nothing published** | Internal 0.0.21 readiness evidence exists only; a benchmark/partner result and owner approval are required |
| Update compliance kits/models/tests as feedback arrives | **Not met — no partner feedback yet** | Internal 0.0.21 re-verification recorded; no partner feedback exists to act on |
| Track owner-approved conference/analyst/community actions | **Tracker prepared — 0 approved, 0 executed** | [target-list.md](target-list.md) §2–3 and this tracker; every action pending owner approval |
| Record owner boundary for anything not approved | **Done** | [owner-approval-checklist.md](owner-approval-checklist.md), [decisions/README.md](decisions/README.md), this tracker |
| Do not fabricate partners or results | **Done** | No partner, commitment, quote, logo, result or approval is claimed anywhere |

## 4. What the owner must decide next

1. Adopt or amend the partner profiles, criteria and metrics
   ([target-profiles.md](target-profiles.md), [design-partners.md](design-partners.md)).
2. Fill and approve the target list ([target-list.md](target-list.md)) — or
   nominate candidates for it.
3. Approve (or decline) the first candidate contact and its exact message
   (decision record in [decisions/](decisions/README.md)).
4. Decide whether any compliance-kit mapping needs legal review before a
   partner sees it.
5. Decide whether to publish the internal 0.0.21 readiness evidence or keep it
   internal, and whether to commission a rice.sel 0.0.21 measurement
   (registry `math` model gap) and a partner-baseline benchmark.
6. Approve any venue, conference, analyst or community action individually.

## 5. Non-fabrication statement

Every "No" in the Executed column above is deliberate. No partner has been
named or contacted; no owner approval has been recorded; no metric, quote,
logo, case study, benchmark or compliance claim has been invented. When the
owner records a decision, the corresponding row's owner-approval and execution
cells may change — and only then.
