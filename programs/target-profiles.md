# Design-partner target profiles and qualification

**Status: prepared instrument for owner review.** No candidate partner is
named, approved, contacted or engaged. The owner approves the target list and
each contact; an agent never contacts or lists a prospective partner on its
own. Companion to [design-partners.md](design-partners.md) (programme design)
and [engagement-plan.md](engagement-plan.md) (venue messages); the register is
[target-list.md](target-list.md).

## 1. The three profiles

| | **P1 — Standards body / committee** | **P2 — Regulated manufacturer / documentation team** | **P3 — Knowledge / agent platform team** |
|---|---|---|---|
| **Who** | ISO/IEC TC, CEN/CENELEC, national standards body, consortium | Machinery, battery, electronics or process manufacturer; technical documentation or regulatory affairs team | Enterprise context, RAG or agent platform team |
| **2027 forcing function** | Standards publication pipeline (ISO SMART / CEN OSD / NISO STS) | A 2027 compliance deadline: Machinery 20 Jan, Battery passport 18 Feb, CRA 11 Dec 2027 | A production agent/context workload needing governed, typed context |
| **Corpus** | A standard, draft or work item for which the partner has the right of use | A product instruction set / technical file under a 2027 deadline | A governed document corpus with reference questions and ground-truth answers |
| **Baseline** | Current authoring + XML production (OSD/FontoXML, Word, Metanorma/AsciiDoc, bespoke XML) | Current CCMS / DITA / Word pipeline and compliance checklist | Vector RAG over Markdown/PDF chunks |
| **Primary metrics** | Authoring time; validation catches; build time; NISO STS/JATS/HTML/PDF fidelity; review cycles | Time to a compliant instruction set; validation catches (seeded-error tests); build time; HTML/PDF/JSON-LD fidelity; iiRDS/AAS fidelity once measured | Agent answer accuracy; citation grounding; retrieval latency; context tokens; validation catches |
| **Pilot deliverable** | Standards-as-code case study: one clause/section rewritten as a `rice.sel`-like fill-in with loss/equivalence notes | Compliance-kit validation report: one kit applied to a real product document | Retrieval benchmark: typed graph vs plain chunks, with question set and method published |
| **Entry artefacts today** | [standards-alignment.md](../showcase/standards-alignment.md), [rice-case-study.md](../showcase/rice-case-study.md), [readiness-evidence.md](readiness-evidence.md) | [compliance-kits/README.md](../compliance-kits/README.md), [sample-kit-documents.md](partner-kit/sample-kit-documents.md) | JSON-LD/typed-graph capability; no benchmark or measured result exists yet |
| **Readiness gaps** | `rice.sel` on engine 0.0.21 is blocked by the missing `math` registry model; adapter target fidelity unmeasured | Kit models not in registry; kit-specific iiRDS/AAS/DPP adapter fidelity unmeasured; legal review owner-gated | No fixed question set, no benchmark protocol for P3 yet, no measured result |

The profiles and metric definitions are proposals from
[design-partners.md](design-partners.md); the owner adopts or amends them.

## 2. Qualification scorecard (owner completes per candidate)

Every answer must be evidenced; a "yes" without evidence is a "no". The
candidate must meet all must-have criteria to be proposed to the owner.

| # | Criterion | Must-have | Evidence / notes |
|---|---|---|---|
| 1 | Fits exactly one profile (P1/P2/P3) | yes | `<profile>` |
| 2 | Real 2027 forcing function with a date or live programme | yes | `<link / date>` |
| 3 | Owns a corpus it may use; licence or NDA stated | yes | `<licence / NDA>` |
| 4 | Access to a measurable baseline (or partner-reported with method) | yes | `<baseline source>` |
| 5 | Willing to publish or agree an anonymization method | yes | `<consent state>` |
| 6 | Named contact for the twelve-week window and two reviews | yes | `<role>` |
| 7 | No procurement dependency; no fee or endorsement | yes | `<confirmation>` |
| 8 | Owner conflict / relationship check | yes | `<owner note>` |
| 9 | Real basis for the target (public signal, referral or owner nomination) | yes | `<basis>` |
| 10 | Not a competitor or vendor expecting a partnership claim | yes | `<note>` |

Disqualifiers: expects a vendor/purchase relationship; corpus licence cannot
be established; asks us to file on a third-party repository; refuses baseline
measurement; requests a quote, logo or result before any pilot.

Scorecard result: `<qualified / not qualified>` — owner decision record:
`<DR-2027-NNN — pending>`.

## 3. Candidate pipeline and owner gates

| Stage | Meaning | Gate to leave the stage |
|---|---|---|
| 0. Prospect | A candidate from a documented basis, not yet on the approved list | **Owner approves the target list / candidate** (decision record) |
| 1. Approved target | Candidate may be approached | **Owner approves the exact message** (decision record) |
| 2. Contacted | Owner-approved message sent; no reply yet | Partner response; no repeated contact without owner approval |
| 3. Scope agreed | Scope note signed by partner and owner | Signed scope note + decision record |
| 4. Onboarded | Baseline worksheet captured and signed | Baseline sign-off |
| 5. Pilot | Measurements run per protocol | Measurement artefact complete |
| 6. Draft | Draft case study / results report reviewed by partner | **Owner approves the exact public text** |
| 7. Published / closed | Result published or internal report filed; retrospective | Partner consent + owner approval on record |

No stage may be skipped. No candidate is counted as a partner until the scope
note is signed and the owner approves the engagement.

## 4. Finding candidates (owner-led)

- Standards bodies: committees and national mirrors with an active ISO SMART
  / CEN OSD / NISO STS publication programme.
- Regulated manufacturers: teams facing a 2027 deadline in the Machinery,
  Battery or CRA scope, with a real product document.
- Knowledge / agent teams: teams operating a governed corpus with real
  reference questions and domain ground truth.
- Record the basis for each candidate (public signal, referral, owner
  nomination) in [target-list.md](target-list.md) only after the owner
  approves the entry.
- Do not add names, email addresses, phone numbers or personal data to this
  repository without the owner's approval and the person's consent. No
  scraped contact lists.

## 5. Non-fabrication rule

No candidate name, organisation, commitment, letter of intent, quote or
result may be written anywhere in this repository unless it is real, has a
documented basis, and (for a commitment or quote) has written consent and an
owner approval record. The register in [target-list.md](target-list.md) is
empty until the owner fills and approves it.
