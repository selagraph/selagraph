# Compliance-kit design-partner onboarding package

**Status: prepared template package for owner review.** Nothing in this
package has been sent, shared or agreed with any partner. No partner has been
identified or contacted. Contacting a prospective partner, sharing any document
with one, or running a pilot requires the owner's prior approval recorded in
[../decisions/](../decisions/README.md); see
[../owner-approval-checklist.md](../owner-approval-checklist.md).

This package refines the onboarding kit of
[../onboarding-kit.md](../onboarding-kit.md) for the three 2027 compliance
kits in [../../compliance-kits/README.md](../../compliance-kits/README.md). It
is the handout a P1, P2 or P3 partner receives **only after owner approval**,
together with a signed scope note.

## Package contents

| File | Purpose | State |
|---|---|---|
| [../onboarding-kit.md](../onboarding-kit.md) | Pilot overview and the twelve-week path. | Prepared template |
| [preflight-checklist.md](preflight-checklist.md) | Candidate qualification and pre-approval checklist before any contact or sharing. | Prepared template |
| [scope-note.md](scope-note.md) | One-page scope note: profile, corpus, baseline, metrics, timeline, data handling, consent, publication, sign-off. | Unfilled template |
| [baseline-worksheet.md](baseline-worksheet.md) | Baseline capture fields and sign-off. | Unfilled template |
| [measurement-log-template.csv](measurement-log-template.csv) | Header-only CSV template for pilot run rows. | Template |
| [consent-and-publication.md](consent-and-publication.md) | Consent, data handling and anonymization record. | Unfilled template |
| [sample-kit-documents.md](sample-kit-documents.md) | The sample kit documents available to a partner and what engine 0.0.21 runs today. | Prepared description |
| [../../showcase/case-study-template.md](../../showcase/case-study-template.md) | Case-study / anonymized results report template. | Template |
| [../../showcase/measurement-protocol.md](../../showcase/measurement-protocol.md) | Reproducible measurement protocol used for every number. | Prepared protocol |
| [../owner-approval-checklist.md](../owner-approval-checklist.md) | The owner gates by action class. | Prepared checklist |
| [../status-tracker.md](../status-tracker.md) | Prepared vs owner-approved vs executed status. | Living tracker |

## What the partner gets (after owner approval)

- One pilot scope: one real document or corpus, one baseline, one measured
  comparison, a twelve-week window, no fee. Measurement, not endorsement or
  procurement.
- The sample kit documents for the relevant profile (see
  [sample-kit-documents.md](sample-kit-documents.md)): the model, a working
  example, assertions, checklist, obligations, projection mappings and
  proposed cases, runnable on engine 0.0.21.
- An honest draft report the partner reviews before any publication, with the
  measurement log, commands and hashes as the reproducible artefact.
- Findings filed in the owning Selagraph repositories (never a third-party
  repository).

## What we ask from the partner

- One named contact and access to the chosen corpus under a stated licence or
  NDA.
- Baseline information: current workflow, recent timings or an observable
  baseline run.
- Two reviews: baseline sign-off (week 2) and draft report review (week 9).
- Written consent to publish, or an agreed anonymization method.

## Readiness state (2027-01-01)

Internally verified on engine 0.0.21 (see
[../readiness-evidence.md](../readiness-evidence.md) and the raw artefact
[../../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness](../../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md)):
the three kit `example.sel` documents check clean, their declared projections
and the interoperability targets run deterministically, the proposed compliance
cases pass in a scratch mini-suite, and the 527-case conformance suite passes.

**Not ready / owner-gated:** no partner target list is approved, no partner is
contacted or onboarded, no scope note is signed, no baseline or corpus exists,
no legal review is done, no kit-specific adapter fidelity is measured, and no
case study is published. See
[../status-tracker.md](../status-tracker.md).
