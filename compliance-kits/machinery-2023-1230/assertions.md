# Machinery kit — assertion catalogue

The kit checks a document in two layers:

- **Model constraints** are enforced by validation for every instance of a
  class, whether or not the document asserts anything: a missing required
  slot is `SG-Type-002`, a value outside an enum is `SG-Type-004`.
- **Document assertions** are `assert <expression>` statements in
  `example.sel`, evaluated after rules: a false or non-boolean assertion is
  `SG-Eval-002`.

Both are marked in the checklist. The regulation references are summaries;
the text of Regulation (EU) 2023/1230 in force governs. The Annex III
1.7.4.2 content list is written "where applicable" in the instrument: the
presence assertions below (`A-MACH-06` and the per-item assertions) apply the
full checklist as the kit's policy for a complete instruction set, and an
item can be marked with the model's `applicable` slot when a production
profile relaxes a "where applicable" item.

## Model constraints

| ID | Model rule | Requirement (summary) | Diagnostic |
|---|---|---|---|
| C-MACH-01 | `machinery.instruction-set` requires `manufacturer`, `designation`, `intended-use`, `language`, `digital`, `online-url`, `retention-years`, `access-marking`, `paper-on-request`, `non-professional`, `safety-paper`, `declaration-url` | Art. 10(7)(a)–(c) (online access, retention, access marking, paper copy on request), the non-professional safety-information rule (Annex III 1.7.4.3), Art. 10(8) (declaration address); the model describes a digital instruction set, so the digital-provision slots are required | `SG-Type-002` |
| C-MACH-02 | `machinery.instruction-item` requires `code` and `text`; `code` is one of the 20 `ItemCode` values | Annex III 1.7.4.2 (a)–(t) content items | `SG-Type-002` (missing slot), `SG-Type-004` (code outside the enum) |
| C-MACH-03 | `machinery.technical-documentation` requires `description`, `risk-assessment`, `instructions` | Annex IV Part A (a) description, (b) risk assessment, (i) a copy of the instructions and information in Annex III, point 1.7.4 | `SG-Type-002` |

## Document assertions (as written in `example.sel`)

| ID | Requirement (summary) | Assertion | Failure diagnostic | Proposed case |
|---|---|---|---|---|
| A-MACH-01 | Art. 10(7): digital instructions are reachable and the user can print, download and save them | `assert #instructions.online-url != nil` | `SG-Eval-002` (assertion); `SG-Type-002` when the required slot is absent | `compliance/machinery/004` |
| A-MACH-02 | Art. 10(7): instructions kept online for the expected lifetime and at least 10 years after placing on the market | `assert #instructions.retention-years >= 10` | `SG-Eval-002` | `compliance/machinery/005` |
| A-MACH-03 | Art. 10(7)(a): mark on the machinery how to access the digital instructions | `assert #instructions.access-marking != nil` | `SG-Eval-002` (assertion); `SG-Type-002` when the required slot is absent | `compliance/machinery/006` |
| A-MACH-04 | Art. 10(7): paper instructions provided free of charge on request within one month | `assert #instructions.paper-on-request == true` | `SG-Eval-002` | `compliance/machinery/007` |
| A-MACH-05 | Art. 10(7) / Annex III 1.7.4.3: safety information in paper format for non-professional users | `assert not #instructions.non-professional or #instructions.safety-paper == true` | `SG-Eval-002` | `compliance/machinery/008` |
| A-MACH-06 | Annex III 1.7.4.2: the content checklist is complete (kit policy) | `assert count(#instructions.item) == 20` | `SG-Eval-002` | `compliance/machinery/009` |
| A-MACH-07 | Annex III 1.7.4.2(a) business name and address of the manufacturer and authorised representative | `assert count(#instructions.item[? code == "manufacturer-details"]) == 1` | `SG-Eval-002` | — |
| A-MACH-08 | Annex III 1.7.4.2(b) designation of the machinery | `assert count(#instructions.item[? code == "designation"]) == 1` | `SG-Eval-002` | — |
| A-MACH-09 | Annex III 1.7.4.2(c) the EU declaration of conformity or its internet address / machine-readable code (Art. 10(8)) | `assert count(#instructions.item[? code == "declaration-of-conformity"]) == 1` | `SG-Eval-002` | — |
| A-MACH-10 | Annex III 1.7.4.2(d) general description | `assert count(#instructions.item[? code == "general-description"]) == 1` | `SG-Eval-002` | — |
| A-MACH-11 | Annex III 1.7.4.2(e) drawings, circuit diagrams, descriptions and explanations | `assert count(#instructions.item[? code == "drawings-and-diagrams"]) == 1` | `SG-Eval-002` | — |
| A-MACH-12 | Annex III 1.7.4.2(f) description of the workstation(s) | `assert count(#instructions.item[? code == "workstations"]) == 1` | `SG-Eval-002` | — |
| A-MACH-13 | Annex III 1.7.4.2(g) description of the intended use | `assert count(#instructions.item[? code == "intended-use"]) == 1` | `SG-Eval-002` | — |
| A-MACH-14 | Annex III 1.7.4.2(h) warnings regarding foreseeable misuse | `assert count(#instructions.item[? code == "misuse-warnings"]) == 1` | `SG-Eval-002` | — |
| A-MACH-15 | Annex III 1.7.4.2(i) instructions for assembly, set-up and connection | `assert count(#instructions.item[? code == "assembly-and-connection"]) == 1` | `SG-Eval-002` | — |
| A-MACH-16 | Annex III 1.7.4.2(j) installation and assembly instructions to reduce noise and vibration | `assert count(#instructions.item[? code == "noise-and-vibration"]) == 1` | `SG-Eval-002` | — |
| A-MACH-17 | Annex III 1.7.4.2(k) commissioning, operation and training where needed | `assert count(#instructions.item[? code == "commissioning-and-operation"]) == 1` | `SG-Eval-002` | — |
| A-MACH-18 | Annex III 1.7.4.2(l) information on residual risks | `assert count(#instructions.item[? code == "residual-risks"]) == 1` | `SG-Eval-002` | — |
| A-MACH-19 | Annex III 1.7.4.2(m) user protective measures, including PPE | `assert count(#instructions.item[? code == "protective-measures"]) == 1` | `SG-Eval-002` | — |
| A-MACH-20 | Annex III 1.7.4.2(n) essential characteristics of tools that can be fitted | `assert count(#instructions.item[? code == "tools"]) == 1` | `SG-Eval-002` | — |
| A-MACH-21 | Annex III 1.7.4.2(o) conditions for meeting stability requirements | `assert count(#instructions.item[? code == "stability"]) == 1` | `SG-Eval-002` | — |
| A-MACH-22 | Annex III 1.7.4.2(p) safety instructions for transport, handling and storage | `assert count(#instructions.item[? code == "transport-and-storage"]) == 1` | `SG-Eval-002` | — |
| A-MACH-23 | Annex III 1.7.4.2(q) procedure in case of accident or breakdown; safe unblocking | `assert count(#instructions.item[? code == "accident-and-breakdown"]) == 1` | `SG-Eval-002` | — |
| A-MACH-24 | Annex III 1.7.4.2(r) user adjustment and maintenance operations; preventive maintenance | `assert count(#instructions.item[? code == "maintenance"]) == 1` | `SG-Eval-002` | — |
| A-MACH-25 | Annex III 1.7.4.2(s) specifications for spare parts affecting health and safety | `assert count(#instructions.item[? code == "spare-parts"]) == 1` | `SG-Eval-002` | — |
| A-MACH-26 | Annex III 1.7.4.2(t) details of safety functions and related declarations | `assert count(#instructions.item[? code == "safety-functions"]) == 1` | `SG-Eval-002` | — |

## Primmel obligations (`obligations.sel`)

The executable obligation objects are `primmel.requirement`,
`primmel.limit` and `primmel.conformance-test` instances in
`obligations.sel`. They are preserved as typed graph data and reported as
delegated (`SG-Profile-004`); Selagraph does not evaluate them and no verdict
is fabricated. `SG-Evaluator-001` applies where no evaluator adapter is
available at evaluation time. The verdict/evidence classes
(`primmel.verdict`, `primmel.evidence`) are filled only from an external
evaluator result.

## Seeded errors

`cases.proposed.yaml` seeds the representative errors above:

| Seeded error | Expected diagnostic | Case |
|---|---|---|
| The instruction set omits the required `designation` slot | `SG-Type-002` | `compliance/machinery/002` |
| An item carries a `code` outside the 20-value enum | `SG-Type-004` | `compliance/machinery/003` |
| Digital instructions without the required `online-url` slot | `SG-Type-002` | `compliance/machinery/004` |
| `retention-years: 9` | `SG-Eval-002` (A-MACH-02) | `compliance/machinery/005` |
| Digital instructions without the required `access-marking` slot | `SG-Type-002` | `compliance/machinery/006` |
| Digital instructions with `paper-on-request: false` | `SG-Eval-002` (A-MACH-04) | `compliance/machinery/007` |
| Non-professional users without paper safety information | `SG-Eval-002` (A-MACH-05) | `compliance/machinery/008` |
| Only 19 of the 20 instructions items | `SG-Eval-002` (A-MACH-06) | `compliance/machinery/009` |
| A `primmel.requirement` with no evaluator adapter | `SG-Profile-004` | `compliance/machinery/012` |

## What is not covered by assertions

- The legal question whether an item is "applicable" to a particular machine
  is a conformity-assessment judgement; the kit records the checklist and
  surfaces an explicit `applicable` slot rather than deciding it.
- Legal-review of the summaries, the language requirement
  ("easily understood by users") and the conformity assessment procedure are
  outside the model and are responsible-person decisions.
- The paper-copy "within one month" timing is recorded as a process
  commitment; the model's `paper-on-request` boolean records that the offer
  exists, not a delivery timestamp.
