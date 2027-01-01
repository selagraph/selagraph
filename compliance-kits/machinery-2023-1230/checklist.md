# Machinery kit — requirement → clause/case checklist

Instrument: **Regulation (EU) 2023/1230** (Machinery Regulation).
First application: **20 January 2027** (Art. 5 and Annex IV from 20 Jan 2027).

The clause references are summaries of the published instrument; the text in
force governs. Column meanings:

- **Model / assertion** — the class, slot, model constraint or document
  assertion that carries the requirement.
- **Projection / template** — where the requirement is projected; `runs today`
  means engine 0.0.21 serves the target (kit-specific adapter mappings are
  unmeasured), `template` means the mapping is a plan.
- **Case** — the proposed R8 case in `cases.proposed.yaml` (`compliance/machinery/NNN`).
- **Status** — see the vocabulary in [../README.md](../README.md#shared-status-vocabulary).

## Digital instructions (Art. 10(7)–(8))

| ID | Clause | Requirement (summary) | Model / assertion | Projection / template | Case | Status |
|---|---|---|---|---|---|---|
| MACH-01 | Art. 10(7) | Instructions for use and Annex III information may be provided in digital format, clearly identifying the product model | `machinery.instruction-set` (`designation`, `language`, `digital` required); `model.selm` | HTML/PDF/JSON-LD (runs today); iiRDS `iirds:Document` template | 001 | Runs today |
| MACH-02 | Art. 10(7)(a) | Mark on the machinery (or packaging/accompanying document) how to access the digital instructions | `access-marking` slot; assertion A-MACH-03 (`compliance/machinery/006`) | HTML/PDF (runs today) | 006 | Runs today |
| MACH-03 | Art. 10(7)(b) | Instructions in a format allowing the user to print, download and save them on an electronic device | `online-url` slot; assertion A-MACH-01 (`004`); HTML and PDF targets; records the `digital` choice | HTML/PDF (runs today) | 004 | Runs today |
| MACH-04 | Art. 10(7)(c) | Keep the digital instructions online for the expected lifetime and at least 10 years after placing on the market | `retention-years` slot; assertion A-MACH-02 (`005`) | JSON-LD numeric slot (runs today); retention is a process commitment | 005 | Runs today |
| MACH-05 | Art. 10(7) | Paper instructions on request at the time of purchase, free of charge, within one month | `paper-on-request` slot; assertion A-MACH-04 (`007`) | JSON-LD (runs today); delivery time is a process commitment | 007 | Runs today |
| MACH-06 | Art. 10(7), Annex III 1.7.4.3 | Safety information in paper format for non-professional users | `non-professional`, `safety-paper` slots; assertion A-MACH-05 (`008`) | HTML/PDF (runs today) | 008 | Runs today |
| MACH-07 | Art. 10(7) | Instructions clear, intelligible, legible, in the language of the Member State, easily understood by users | `language` required slot; content-language rule is a review/translation obligation (`XLIFF`/localization pending [selagraph-rs#150](https://github.com/selagraph/selagraph-rs/issues/150)) | HTML/PDF (runs today); localised editions pending | 001 | Partly — language recorded, linguistic quality is review |
| MACH-08 | Art. 10(8) | EU declaration of conformity accompanies the machinery, or its internet address / machine-readable code is given in the instructions | `declaration-url` slot; instruction item `declaration-of-conformity` (MACH-10) | JSON-LD (runs today); AAS/iiRDS template | 001 | Runs today |

## Instructions content (Annex III, point 1.7.4.2)

| ID | Annex point | Requirement (summary) | Model / assertion | Case | Status |
|---|---|---|---|---|---|
| MACH-10 | 1.7.4.2(a) | Business name and full address of the manufacturer and authorised representative | item code `manufacturer-details`; A-MACH-07 | 001 / 009 | Runs today |
| MACH-11 | 1.7.4.2(b) | Designation of the machinery | `designation` required slot; item `designation`; A-MACH-08 | 001 | Runs today |
| MACH-12 | 1.7.4.2(c) | EU declaration of conformity or the internet address / machine-readable code (Art. 10(8)) | item `declaration-of-conformity`; A-MACH-09; `declaration-url` | 001 | Runs today |
| MACH-13 | 1.7.4.2(d) | General description of the machinery | item `general-description`; A-MACH-10 | 001 | Runs today |
| MACH-14 | 1.7.4.2(e) | Drawings, circuit diagrams, descriptions and explanations for use, maintenance, repair and verification | item `drawings-and-diagrams`; A-MACH-11 | 001 | Runs today |
| MACH-15 | 1.7.4.2(f) | Description of the workstation(s) likely occupied by operators | item `workstations`; A-MACH-12 | 001 | Runs today |
| MACH-16 | 1.7.4.2(g) | Description of the intended use | `intended-use` required slot; item `intended-use`; A-MACH-13 | 001 | Runs today |
| MACH-17 | 1.7.4.2(h) | Warnings regarding foreseeable misuse | item `misuse-warnings`; A-MACH-14 | 001 | Runs today |
| MACH-18 | 1.7.4.2(i) | Instructions for assembly, set-up and connection including drawings, diagrams and fasteners | item `assembly-and-connection`; A-MACH-15 | 001 | Runs today |
| MACH-19 | 1.7.4.2(j) | Installation and assembly instructions to reduce noise and vibration | item `noise-and-vibration`; A-MACH-16 | 001 | Runs today |
| MACH-20 | 1.7.4.2(k) | Instructions for commissioning and operation; training of operators where needed | item `commissioning-and-operation`; A-MACH-17 | 001 | Runs today |
| MACH-21 | 1.7.4.2(l) | Information on residual risks | item `residual-risks`; A-MACH-18 | 001 | Runs today |
| MACH-22 | 1.7.4.2(m) | Instructions on user protective measures, including PPE to be provided | item `protective-measures`; A-MACH-19 | 001 | Runs today |
| MACH-23 | 1.7.4.2(n) | Essential characteristics of tools that can be fitted | item `tools`; A-MACH-20 | 001 | Runs today |
| MACH-24 | 1.7.4.2(o) | Conditions under which the machinery meets stability requirements | item `stability`; A-MACH-21 | 001 | Runs today |
| MACH-25 | 1.7.4.2(p) | Safety instructions for transport, handling and storage, including mass of parts transported separately | item `transport-and-storage`; A-MACH-22 | 001 | Runs today |
| MACH-26 | 1.7.4.2(q) | Procedure in case of accident or breakdown; safe unblocking procedure | item `accident-and-breakdown`; A-MACH-23 | 001 | Runs today |
| MACH-27 | 1.7.4.2(r) | User adjustment and maintenance operations; preventive maintenance measures | item `maintenance`; A-MACH-24 | 001 | Runs today |
| MACH-28 | 1.7.4.2(s) | Specifications for spare parts affecting health and safety | item `spare-parts`; A-MACH-25 | 001 | Runs today |
| MACH-29 | 1.7.4.2(t) | Details of safety functions and, where applicable, references to the declaration of conformity or incorporation | item `safety-functions`; A-MACH-26 | 001 | Runs today |

The instrument qualifies this list with "where applicable". The kit treats the
full list as the complete checklist (the count assertion A-MACH-06); a
production profile can mark an item with the `applicable` slot.

## General information, technical documentation and safety information

| ID | Clause | Requirement (summary) | Model / assertion | Projection / template | Case | Status |
|---|---|---|---|---|---|---|
| MACH-30 | Annex III 1.7.4.1 | General information and the conditions on digital provision of instructions | `language`, `digital`, `manufacturer`; checklist review | HTML/PDF (runs today) | 001 | Partly — recorded, conditions reviewed |
| MACH-31 | Annex III 1.7.4.3 | Instructions for machinery intended for non-professional users | `non-professional`, `safety-paper`; A-MACH-05 | HTML/PDF paper copy (runs today) | 008 | Runs today |
| MACH-32 | Annex IV Part A (a)–(l) | Technical documentation: description, risk assessment, drawings, standards applied, test reports, manufacturing controls, copy of the instructions, declarations | `machinery.technical-documentation` (`description`, `risk-assessment`, `instructions` required; other clauses recorded in the narrative) | JSON-LD/HTML (runs today) | 001 | Partly — core slots required, the full Annex IV list is a review checklist |
| MACH-33 | Annex IV Part A(m) | Source code or programming logic of safety-related software on reasoned request of a national authority | `source-code` slot; classification/protection via Extension 7 ([../shared/provenance.md](../shared/provenance.md)) | JSON-LD (runs today); protected view (`security.protected`) | — | Runs today for recording; protection via Extension 7 |
| MACH-34 | Annex IV Part A(n) | Description of general characteristics, capabilities and limitations for self-evolving, remote-controlled or autonomous machinery | `self-evolving` slot | JSON-LD (runs today) | — | Runs today for recording |
| MACH-35 | Annex III (software, connectivity and cybersecurity) | Safety and reliability of software, connectivity and cybersecurity instructions where applicable | instruction item narrative (no dedicated code yet); Primmel requirement objects in `obligations.sel` | Template only — content is prose; no dedicated enum code | — | Proposed — add item code only with owner/spec review |
| MACH-36 | Annex V | EU declaration of conformity content | `declaration-url`; declaration itself is not modelled (Relaton/pubid bibliographic models could carry the reference) | JSON-LD (runs today) | 001 | Partly — reference recorded, declaration content out of scope |

## Cross-cutting

| Requirement | Artifact | Status |
|---|---|---|
| Executable obligations delegated to Primmel | `obligations.sel` — `primmel.requirement`, `primmel.limit`, `primmel.conformance-test`; `SG-Profile-004` | Profile-preserved |
| Provenance / authenticity | Extension 7 `security.chain-anchor`; [../shared/provenance.md](../shared/provenance.md) | Runs today (anchor and verify-chain); engine 0.0.21 `provenance create`/`verify` available (unsigned smoke only, no signed manifest claimed) |
| iiRDS/H handover and AAS handover documentation | [projections.md](projections.md), `templates/iirds-mapping.yaml`, `templates/aas-mapping.yaml` | Engine 0.0.21 generic targets (`iirds`, `aas-json`) run deterministically; kit mapping templates remain plans, fidelity unmeasured |
| Conformance cases in the suite | `cases.proposed.yaml`; [../shared/validation-plan.md](../shared/validation-plan.md) | Proposed — 29 cases pass in a scratch mini-suite on 0.0.21; needs a testsuite PR and a specification clause |
| Kit model in the registry | `model.selm` (proposed module `machinery`) | Proposed — not in the released suite registry at `1d69270` |

## Owner decisions

- Legal review of the summaries and the "where applicable" treatment.
- Whether to add a dedicated instruction item code for software, connectivity
  and cybersecurity content (MACH-35).
- Whether the kit model is published in the registry and under which version.
- Any external use of the kit.
