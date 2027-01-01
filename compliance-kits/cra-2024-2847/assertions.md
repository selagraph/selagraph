# CRA kit — assertion catalogue

The kit checks a CRA user-information document in two layers:

- **Model constraints** enforced by validation for every instance
  (`SG-Type-002` for a missing required slot, `SG-Type-004` for a value
  outside an enum).
- **Document assertions** in `example.sel`, evaluated after rules
  (`SG-Eval-002` when false or non-boolean).

Regulation references are summaries of Regulation (EU) 2024/2847 (Cyber
Resilience Act), Annex II ("Information and instructions to the user") and
Article 13. The text in force governs.

## Model constraints

| ID | Model rule | Requirement (summary) | Diagnostic |
|---|---|---|---|
| C-CRA-01 | `cra.user-information` requires `manufacturer`, `postal-address`, `email`, `single-point-of-contact`, `cvd-policy-url`, `product-name`, `product-type`, `unique-identification`, `intended-purpose`, `security-environment`, `essential-functionalities`, `security-properties`, `risk-circumstances`, `technical-security-support`, `support-period-end` | Annex II points 1–7: manufacturer identity, single point of contact and CVD policy, product identification, intended purpose and security properties, risk circumstances, technical security support and support period | `SG-Type-002` |
| C-CRA-02 | `cra.instruction` requires `topic` and `text`; `topic` is one of `secure-use`, `data-change`, `security-updates`, `secure-decommissioning`, `automatic-updates-off`, `integrator` | Annex II point 8(a)–(f) | `SG-Type-002`, `SG-Type-004` |
| C-CRA-03 | Optional slots `declaration-url` (Annex II point 6), `sbom-location` (point 9), `trade-name`, `website`, `availability-years` | Annex II points 1, 6, 9 | — |

## Document assertions (as written in `example.sel`)

| ID | Requirement (summary) | Assertion | Failure diagnostic | Proposed case |
|---|---|---|---|---|
| A-CRA-01 | Annex II point 1: manufacturer's name | `assert #user-information.manufacturer != nil` | `SG-Eval-002` | `compliance/cra/001` |
| A-CRA-02 | Annex II point 2: single point of contact for vulnerability information | `assert #user-information.single-point-of-contact != nil` | `SG-Eval-002` | — |
| A-CRA-03 | Annex II point 2: coordinated vulnerability disclosure policy location | `assert #user-information.cvd-policy-url != nil` | `SG-Eval-002` | — |
| A-CRA-04 | Annex II point 3: unique identification of the product | `assert #user-information.unique-identification != nil` | `SG-Eval-002` | — |
| A-CRA-05 | Annex II point 7: end-date of the support period | `assert #user-information.support-period-end != nil` | `SG-Eval-002` | — |
| A-CRA-06 | Article 13: information kept available for at least 10 years after placing on the market (or the support period, if longer) | `assert #user-information.availability-years >= 10` | `SG-Eval-002` | `compliance/cra/004` |
| A-CRA-07 | Annex II point 8: the six instruction topics (a)–(f) are all present (kit policy) | `assert count(#user-information.instruction) == 6` | `SG-Eval-002` | `compliance/cra/005` |
| A-CRA-08 | Annex II point 8(a): measures for secure commissioning and use over the lifetime | `assert count(#user-information.instruction[? topic == "secure-use"]) == 1` | `SG-Eval-002` | — |
| A-CRA-09 | Annex II point 8(c): how security-relevant updates can be installed | `assert count(#user-information.instruction[? topic == "security-updates"]) == 1` | `SG-Eval-002` | — |
| A-CRA-10 | Annex II point 8(d): secure decommissioning and removal of user data | `assert count(#user-information.instruction[? topic == "secure-decommissioning"]) == 1` | `SG-Eval-002` | — |
| A-CRA-11 | Annex II point 8(e): how to turn off automatic installation of security updates | `assert count(#user-information.instruction[? topic == "automatic-updates-off"]) == 1` | `SG-Eval-002` | — |
| A-CRA-12 | Annex II point 8(f): information for integrators | `assert count(#user-information.instruction[? topic == "integrator"]) == 1` | `SG-Eval-002` | — |
| A-CRA-13 | Annex II point 1: postal address | `assert #user-information.postal-address != nil` | `SG-Eval-002` | — |
| A-CRA-14 | Annex II point 1: email or other digital contact | `assert #user-information.email != nil` | `SG-Eval-002` | — |
| A-CRA-15 | Annex II point 3: name of the product | `assert #user-information.product-name != nil` | `SG-Eval-002` | — |
| A-CRA-16 | Annex II point 3: type of the product | `assert #user-information.product-type != nil` | `SG-Eval-002` | — |
| A-CRA-17 | Annex II point 4: intended purpose | `assert #user-information.intended-purpose != nil` | `SG-Eval-002` | — |
| A-CRA-18 | Annex II point 4: security environment provided by the manufacturer | `assert #user-information.security-environment != nil` | `SG-Eval-002` | — |
| A-CRA-19 | Annex II point 4: essential functionalities | `assert #user-information.essential-functionalities != nil` | `SG-Eval-002` | — |
| A-CRA-20 | Annex II point 4: security properties | `assert #user-information.security-properties != nil` | `SG-Eval-002` | — |
| A-CRA-21 | Annex II point 5: known or foreseeable circumstances that may lead to significant cybersecurity risks | `assert #user-information.risk-circumstances != nil` | `SG-Eval-002` | — |
| A-CRA-22 | Annex II point 7: type of technical security support offered | `assert #user-information.technical-security-support != nil` | `SG-Eval-002` | — |
| A-CRA-23 | Annex II point 9: where the SBOM can be accessed (where made available) | `assert #user-information.sbom-location != nil` | `SG-Eval-002` | — |
| A-CRA-24 | Annex II point 6: internet address of the EU declaration of conformity | `assert #user-information.declaration-url != nil` | `SG-Eval-002` | — |
| A-CRA-25 | Annex II point 8(b): how changes to the product can affect the security of data | `assert count(#user-information.instruction[? topic == "data-change"]) == 1` | `SG-Eval-002` | — |

## Primmel obligations (`obligations.sel`)

`obligations.sel` carries the Annex II and Article 13 requirements, a limit
and a conformance-test as `primmel.*` profile instances. They are preserved
and reported as delegated (`SG-Profile-004`); Selagraph does not decide a
verdict and no verdict is fabricated (`SG-Evaluator-001` where no adapter is
available).

## Seeded errors

| Seeded error | Expected diagnostic | Case |
|---|---|---|
| The user information omits the required `single-point-of-contact` slot | `SG-Type-002` | `compliance/cra/002` |
| An instruction carries `topic: unknown-topic` outside the enum | `SG-Type-004` | `compliance/cra/003` |
| `availability-years: 9` | `SG-Eval-002` (A-CRA-06) | `compliance/cra/004` |
| The `secure-decommissioning` instruction is missing (count 5, not 6) | `SG-Eval-002` (A-CRA-07) | `compliance/cra/005` |
| A `primmel.requirement` with no evaluator adapter | `SG-Profile-004` | `compliance/cra/008` |

## What is not covered by assertions

- Linguistic quality ("a language easily understood by users and market
  surveillance authorities") is a review obligation; the model records the
  language via the document locale.
- The availability period ("at least 10 years after placing the product on
  the market or for the support period, whichever is longer") is recorded by
  `availability-years`; retention and archival are process controls beyond
  the model.
- The SBOM itself (CycloneDX 1.7 / SPDX 3.0.1) is a manufacturer artefact; the
  kit records its access location, it does not generate an SBOM.
- Annex VII technical documentation and Annex I essential requirements are a
  wider obligation set; this kit covers Annex II user information.
- Coordinated vulnerability disclosure reporting (11 Sep 2026) and the
  technical documentation are outside this kit's Annex II scope.
