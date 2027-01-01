# Sample kit documents for an approved partner pilot

**Status: prepared description; not shared with any partner.** A partner
receives these documents only after the owner approves the contact and scope
note ([../owner-approval-checklist.md](../owner-approval-checklist.md)).
Engine checks below were run internally on 0.0.21 and recorded in
[../readiness-evidence.md](../readiness-evidence.md); no partner result is
claimed.

## 1. The three sample kits

| Kit | Instrument and first application | Directory | What the example covers |
|---|---|---|---|
| EU Machinery — digital instructions | Regulation (EU) 2023/1230, Art. 10(7)–(8), Annex III 1.7.4, Annex IV Part A; **20 Jan 2027** | [machinery-2023-1230](../../compliance-kits/machinery-2023-1230/README.md) | A complete digital instruction set: the 20 Annex III 1.7.4.2 content items, the Art. 10(7)–(8) fields, a technical-documentation block and assertions. |
| EU Battery passport / DPP | Regulation (EU) 2023/1542, Art. 13, 77; Annex XIII, Annex VI; **18 Feb 2027** | [battery-passport-2023-1542](../../compliance-kits/battery-passport-2023-1542/README.md) | An industrial-battery passport with Annex XIII point 1 data slots, point 2 dismantling information, point 4 individual data and assertions. |
| EU Cyber Resilience Act — user information | Regulation (EU) 2024/2847, Annex II, Art. 13; **11 Dec 2027** | [cra-2024-2847](../../compliance-kits/cra-2024-2847/README.md) | An Annex II user-information document with the six instruction topics and assertions. |

Shared design documents:
[compliance-kits/README.md](../../compliance-kits/README.md),
[shared/architecture.md](../../compliance-kits/shared/architecture.md),
[shared/validation-plan.md](../../compliance-kits/shared/validation-plan.md),
[shared/provenance.md](../../compliance-kits/shared/provenance.md).

## 2. Files in each kit (sample documentation set)

| File | What it is | Engine 0.0.21 state |
|---|---|---|
| `model.selm` | Canonical LML model: classes, slots, cardinalities, enums and the kit `profile` declaring html, pdf, json, jsonld. | Imported by path (`use <kit> from "model.selm"`); not in the released suite registry. |
| `example.sel` | A working fill-in of the model with document assertions. | `selagraph check` exit 0, no diagnostics on all three kits. |
| `obligations.sel` | Executable obligations as `primmel.*` instances (requirement, limit, conformance-test). | `selagraph check` exit 1 with only `SG-Profile-004` (machinery 6, battery 6, CRA 7): preserved and delegated, no verdict fabricated. |
| `assertions.md` | Assertion catalogue mapped to regulatory clauses and proposed cases. | Document only; legal review is an owner decision. |
| `checklist.md` | Requirement → clause → model element → projection → case → status. | Document only. |
| `projections.md` | Per-target projection status and mapping notes. | Document; see boundaries in §4. |
| `templates/*.yaml` | iiRDS/H, AAS, DPP mapping templates. | Mapping plans; generic engine targets run, template fidelity is not measured. |
| `cases.proposed.yaml` | Proposed R8 conformance cases in the suite format. | 29 cases total pass in a scratch mini-suite on 0.0.21; not in `selagraph/testsuite`. |
| `README.md` | Kit overview, status boundaries, owner decisions. | Document only. |

## 3. Commands verified on engine 0.0.21

From a kit directory (no registry is needed; the model is imported by path):

```sh
selagraph check example.sel                 # exit 0, no diagnostics
selagraph matrix example.sel                # 12 / 16 / 8 rows for machinery / battery / CRA
selagraph project example.sel --target html
selagraph project example.sel --target pdf
selagraph project example.sel --target jsonld
selagraph project example.sel --target json
selagraph check obligations.sel             # exit 1, SG-Profile-004 only (preserved, delegated)

# Interoperability targets present in engine 0.0.21 (generic adapters; see boundary):
selagraph project example.sel --target niso-sts
selagraph project example.sel --target jats
selagraph project example.sel --target iirds
selagraph project example.sel --target aas-json
```

Confirmed results on 0.0.21: all three `example.sel` files check clean; all
three `obligations.sel` files report only `SG-Profile-004`; 48 projection
runs over 8 targets (two runs each) exit 0 with identical hash pairs and no
`loss:` lines; the 527-case conformance suite passes (0 failed, 527 passed);
the 29 proposed compliance cases pass in a scratch mini-suite (0 failed, 29
passed). Hashes and commands are in
[../../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness](../../showcase/measurements/2027-01-01-engine-0.0.21-internal-readiness/README.md).

A pilot could add the partner's corpus as a new model fill-in or as a kit
adaptation, then run the measurement protocol; the existing examples are
sample documents, not the partner's document.

## 4. Honest boundaries to state to the partner

- These are **sample kit documents and mapping aids**, not legal advice and
  not a conformity assessment. The regulation text in force governs.
- The kit models are **not in the standard model registry**; they are
  imported by path.
- The proposed compliance cases are **not in the conformance suite**; 29 pass
  in a scratch mini-suite only.
- Engine 0.0.21 has generic interoperability targets, but the **kit-specific
  iiRDS/H, AAS and DPP mapping fidelity is not measured**, and there is no
  `dpp` payload target.
- Primmel obligations are **preserved and delegated**; no verdict is
  produced without an external evaluator.
- No partner has seen, reviewed or approved these documents; no partner
  result exists.

## 5. Related documents

- [../onboarding-kit.md](../onboarding-kit.md) — pilot path and roles.
- [scope-note.md](scope-note.md), [baseline-worksheet.md](baseline-worksheet.md),
  [consent-and-publication.md](consent-and-publication.md),
  [preflight-checklist.md](preflight-checklist.md).
- [../../showcase/measurement-protocol.md](../../showcase/measurement-protocol.md)
  and [../../showcase/case-study-template.md](../../showcase/case-study-template.md).
- [../status-tracker.md](../status-tracker.md) and
  [../owner-approval-checklist.md](../owner-approval-checklist.md).
