# Owner approval checklist and gates

**Status: prepared checklist; no owner approval has been recorded.** The owner
is the sole approver. An agent prepares, drafts and checks; an agent never
marks an approval, sends a message, contacts a candidate, submits a talk,
briefs an analyst, liaises with a standards body or publishes a claim. Every
decision is recorded in [decisions/](decisions/README.md) with the exact text
attached ([TEMPLATE.md](decisions/TEMPLATE.md)).

## 1. How an approval is recorded

1. **Proposal memo** — action class, channel, audience, exact text/draft
   attached verbatim, proof artefacts cited, date, risks.
2. **Owner decision** — approve, amend or decline; recorded in a decision
   record (`DR-YYYY-NNN`) by the owner. The agent does not complete the
   decision field.
3. **Final draft** — the exact text to be posted/sent/shared is shown to the
   owner and approved.
4. **Execution** — only after explicit approval, by the person the owner
   names; then log the date, URL and outcome in
   [target-list.md](target-list.md) and the
   [engagement log](engagement-plan.md#4-owner-approval-workflow).
5. **No re-use** in another channel without a new approval.

Current state: decision register **empty (0 records)**. No action below is
approved or executed.

## 2. Approval gates by action class

### A. Partner target list and candidate contact

- [ ] Candidate entered in [target-list.md](target-list.md) only after owner
      approval; profile (P1/P2/P3) and qualification scorecard complete
      ([target-profiles.md](target-profiles.md)).
- [ ] Owner decision record approves the candidate and the exact message
      (template from [outreach-templates.md](outreach-templates.md)).
- [ ] Owner approves the sender identity; no agent sends.
- [ ] Written confirmation that the corpus licence/NDA is understood.
- [ ] Boundary: **owner-gated** — no contact before the decision record.

### B. Sharing onboarding or sample kit documents

- [ ] Owner decision record approves the exact document set/commit (for
      example [partner-kit/README.md](partner-kit/README.md) and
      [partner-kit/sample-kit-documents.md](partner-kit/sample-kit-documents.md)).
- [ ] Internal notes (`ROADMAP-2027.md`, `programs/decisions/`, internal
      readiness docs) are not shared wholesale.
- [ ] Legal review of the kit regulatory mappings is complete if the kit is
      shared as a compliance aid (owner decides whether legal review is needed
      first).
- [ ] No partner or private data in the shared documents.

### C. Scope note sign-off

- [ ] [scope-note.md](partner-kit/scope-note.md) filled: profile, corpus,
      baseline, metrics, timeline, data handling, publication, boundaries.
- [ ] Partner signs; owner signs; decision record id recorded.
- [ ] No work starts before both signatures.

### D. Baseline, corpus and consent

- [ ] [baseline-worksheet.md](partner-kit/baseline-worksheet.md) fixed and
      signed (units and scope agreed).
- [ ] [consent-and-publication.md](partner-kit/consent-and-publication.md)
      complete: data handling, retention, anonymization, publication choice.
- [ ] Corpus licence/NDA confirmed; private data never committed.
- [ ] Measurement protocol fixed ([showcase/measurement-protocol.md](../showcase/measurement-protocol.md)).

### E. Case study, results report or proof page publication

- [ ] Measurement artefact complete and linked: environment, inputs hashes,
      commands, runs, loss report, results.json.
- [ ] Every quoted number traces to a run row; no fabricated or pooled numbers.
- [ ] Partner reviewed the draft and written consent (or agreed anonymization)
      is on record.
- [ ] Owner decision record approves the exact public text and proof-page
      wording; [case-study-template.md](../showcase/case-study-template.md)
      fields complete.
- [ ] No partner logo, quote or name beyond what was approved.
- [ ] The status in [status-tracker.md](status-tracker.md) is updated only
      after publication.
- [ ] Boundary: **owner-gated** — nothing is published without this record.

### F. Compliance-kit legal review, external use and registry publication

- [ ] Legal review of the regulatory summaries/checklists (owner decides the
      reviewer and scope; the kits are not legal advice).
- [ ] Owner decision on publishing the kit models (`machinery`, `dpp`, `cra`)
      in the model registry, with namespaces and versions.
- [ ] Owner decision on external use of a kit (site, talk, briefing, partner
      engagement).
- [ ] Any public compliance claim is owner-approved and cites the evidence and
      legal review.

### G. Conference submission, talk, community post

- [ ] Exact abstract/post/deck shown to the owner; venue, audience, date and
      proof artefacts stated.
- [ ] Owner decision record approves the exact text and the submission.
- [ ] Only the named person submits; a submission is logged afterwards in
      [target-list.md](target-list.md) with outcome/URL.
- [ ] No third-party repository filing.

### H. Analyst briefing

- [ ] Owner approves the briefing proposal and the outline
      ([outreach-templates.md](outreach-templates.md) H).
- [ ] Brief only on artefacts that exist; label proposals as proposals; no
      partner name or result without approval.
- [ ] Record the briefing as executed only after it occurs, with date/outcome.

### I. Standards-body liaison

- [ ] Draft letter/memo shown verbatim to the owner; decision record exists.
- [ ] The human owner sends; an agent never contacts or files with a
      standards body, committee, WG or third-party repository.
- [ ] No IANA/registry submission without an owner decision.

## 3. Prohibited without exception

- Filing or commenting on a **third-party repository** (issue, PR, discussion
  or comment); findings are prepared and handed to the owner.
- An agent posting to **Discussions** (the human owner only).
- Contacting a prospective design partner, analyst, venue or standards body
  without an owner decision record.
- Fabricating a partner, commitment, quote, logo, metric, case study, citation
  or approval.
- Claiming "AI-ready" or compliance without a measured result / legal review.
- Marking any checkbox or decision record as approved on the owner's behalf.

## 4. Owner decisions pending in this programme

| Decision | Status |
|---|---|
| Adopt/amend partner criteria, profiles and metrics | Pending owner review — not approved |
| Approve target list and each candidate contact | Empty list; 0 approved |
| Approve scope note(s) and baseline data handling | None exist |
| Approve case study / proof-page publication | None; not approved |
| Approve venue list and each external action | None approved; 0 executed |
| Legal review of kit mappings and compliance claims | Not performed |
| Kit model registry publication and versions | Not approved |
| Any standards-body liaison | Not approved; none made |
