# Battery passport kit — assertion catalogue

The kit checks a battery passport document in two layers:

- **Model constraints** enforced by validation for every instance
  (`SG-Type-002` for a missing required slot, `SG-Type-004` for a value
  outside an enum).
- **Document assertions** in `example.sel`, evaluated after rules
  (`SG-Eval-002` when false or non-boolean).

Regulation references are summaries of Regulation (EU) 2023/1542; the text in
force governs. Clause/point numbering follows Annex XIII point 1 (publicly
accessible battery-model data, (a)–(s)), point 2 (legitimate-interest model
data), point 3 (test reports) and point 4 (individual-battery data), and
Articles 13, 14 and 77.

## Model constraints

| ID | Model rule | Requirement (summary) | Diagnostic |
|---|---|---|---|
| C-DPP-01 | `dpp.battery-passport` requires `identifier`, `category`, `manufacturer`, `model`, `qr-link`, `model-data` | Art. 77(1)–(3): the passport exists, identifies the battery model and is reachable through the QR code and unique identifier | `SG-Type-002` |
| C-DPP-02 | `dpp.battery-model-data` requires the 20 public-tier data slots (material composition, hazardous substances, critical raw materials, carbon footprint, responsible sourcing, recycled content, rated capacity, voltage, power capability, expected lifetime, reference test, temperature range, warranty, round-trip efficiency, internal resistance, c-rate, marking, declaration of conformity, waste information, access) | Annex XIII point 1(a)–(s) (the "where applicable" points are in the model as slots; `renewable-content` and `capacity-threshold` are optional) | `SG-Type-002` |
| C-DPP-03 | `dpp.dismantling-information` requires `exploded-diagram`, `disassembly-sequence`, `safety-measures`, `access` | Annex XIII point 2: dismantling information for persons with a legitimate interest | `SG-Type-002` |
| C-DPP-04 | `dpp.individual-battery-data` requires `performance-durability`, `state-of-health`, `status`, `use-data`, `access`; `status` is one of original, repurposed, reused, remanufactured, waste | Annex XIII point 4; Art. 14 (state of health); Art. 10(1) (performance and durability) | `SG-Type-002`, `SG-Type-004` |
| C-DPP-05 | `category` is one of `lmt`, `industrial`, `ev`; `access` is one of `public`, `legitimate-interest`, `notified-body`, `commission` | Art. 77(1) scope; Art. 77(5)/78 tiered access rights | `SG-Type-004` |

## Document assertions (as written in `example.sel`)

| ID | Requirement (summary) | Assertion | Failure diagnostic | Proposed case |
|---|---|---|---|---|
| A-DPP-01 | Art. 77(2)–(3): unique identifier | `assert #passport.identifier != nil` | `SG-Eval-002` | `compliance/battery-passport/001` |
| A-DPP-02 | Art. 77(1): the example is an industrial battery (> 2 kWh) within scope | `assert #passport.category == "industrial"` | `SG-Eval-002` | `compliance/battery-passport/004` |
| A-DPP-03 | Art. 13(6)–(7), Annex VI Part C: QR code linking to the passport | `assert #passport.qr-link != nil` | `SG-Eval-002` | `compliance/battery-passport/001` |
| A-DPP-04 | Annex XIII point 1 / Art. 77(5): public-tier model data | `assert #passport.model-data.access == "public"` | `SG-Eval-002` | `compliance/battery-passport/005` |
| A-DPP-05 | Annex XIII 1(c); Art. 7: carbon footprint declaration | `assert #passport.model-data.carbon-footprint != nil` | `SG-Eval-002` | — |
| A-DPP-06 | Annex XIII 1(e); Art. 8: recycled content | `assert #passport.model-data.recycled-content != nil` | `SG-Eval-002` | — |
| A-DPP-07 | Annex XIII point 2: dismantling information is legitimate-interest tier | `assert #passport.model-data.dismantling.access == "legitimate-interest"` | `SG-Eval-002` | — |
| A-DPP-08 | Annex XIII point 2: dismantling information | `assert #passport.model-data.dismantling.exploded-diagram != nil` | `SG-Eval-002` | — |
| A-DPP-09 | Annex XIII 1(m): commercial warranty period for calendar life | `assert #passport.model-data.warranty != nil` | `SG-Eval-002` | — |
| A-DPP-10 | Annex XIII point 4: battery status | `assert #passport.individual-data.status == "original"` | `SG-Eval-002` | `compliance/battery-passport/006` |
| A-DPP-11 | Annex XIII point 4; Art. 14: state of health | `assert #passport.individual-data.state-of-health != nil` | `SG-Eval-002` | — |
| A-DPP-12 | Annex XIII 1(g): rated capacity | `assert #passport.model-data.rated-capacity != nil` | `SG-Eval-002` | — |
| A-DPP-13 | Annex XIII 1(j): expected lifetime in cycles | `assert #passport.model-data.expected-lifetime != nil` | `SG-Eval-002` | — |
| A-DPP-14 | Annex XIII 1(j): reference test for the lifetime | `assert #passport.model-data.reference-test != nil` | `SG-Eval-002` | — |
| A-DPP-15 | Annex XIII 1(d); Art. 52(3): responsible-sourcing report | `assert #passport.model-data.responsible-sourcing != nil` | `SG-Eval-002` | — |
| A-DPP-16 | Annex XIII 1(r): EU declaration of conformity | `assert #passport.model-data.declaration-of-conformity != nil` | `SG-Eval-002` | — |

## Primmel obligations (`obligations.sel`)

`obligations.sel` carries the Art. 77 requirements, a limit and a
conformance-test as `primmel.*` profile instances. They are preserved and
reported as delegated (`SG-Profile-004`); Selagraph does not decide a verdict
and no verdict is fabricated (`SG-Evaluator-001` where no adapter is
available).

## Seeded errors

| Seeded error | Expected diagnostic | Case |
|---|---|---|
| The passport omits the required `identifier` slot | `SG-Type-002` | `compliance/battery-passport/002` |
| `category: gadget` outside the enum | `SG-Type-004` | `compliance/battery-passport/003` |
| The example passport is declared `ev` (fails the example's industrial scope assertion) | `SG-Eval-002` (A-DPP-02) | `compliance/battery-passport/004` |
| `model-data.access` is `legitimate-interest` instead of public | `SG-Eval-002` (A-DPP-04) | `compliance/battery-passport/005` |
| `individual-data.status` is `waste` (fails the example's original-status assertion) | `SG-Eval-002` (A-DPP-10) | `compliance/battery-passport/006` |
| A `primmel.requirement` with no evaluator adapter | `SG-Profile-004` | `compliance/battery-passport/008` |

## What is not covered by assertions

- The exact carbon-footprint *format* is to be set by a pending implementing
  act; the model records the declaration as text and does not validate the
  format. The Commission guidance notes the carbon-footprint label is not
  filled or displayed as of 18 February 2027.
- The DPP registry protocol, eIDAS credential, resolver and access-control
  enforcement are part of the DPP adapter / registry integration
  ([selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149)),
  not this kit.
- Economic-operator duties, conformity assessment and market surveillance
  procedure are outside the model.
- The data-point list "where applicable" per battery category is a guidance
  judgement; the kit's checklist notes it and the model keeps optional slots
  optional.
