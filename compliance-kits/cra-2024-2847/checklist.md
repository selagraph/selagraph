# CRA kit — requirement → clause/case checklist

Instrument: **Regulation (EU) 2024/2847** (Cyber Resilience Act), Annex II
("Information and instructions to the user") and Article 13.
Main obligations: **11 December 2027** (vulnerability reporting applied from
11 September 2026).

The clause references are summaries of the published instrument; the text in
force governs. Status vocabulary: [../README.md](../README.md#shared-status-vocabulary).

## Annex II — information and instructions to the user

| ID | Annex II point | Requirement (summary) | Model / assertion | Projection / template | Case | Status |
|---|---|---|---|---|---|---|
| CRA-01 | 1 | Manufacturer's name, registered trade name/trademark, postal address, email or other digital contact, and website where available | `manufacturer`, `trade-name`, `postal-address`, `email`, `website`; A-CRA-01, A-CRA-13, A-CRA-14 | HTML/PDF/JSON-LD (runs today) | 001 | Runs today |
| CRA-02 | 2 | Single point of contact for reporting/receiving vulnerability information; where the coordinated vulnerability disclosure policy can be found | `single-point-of-contact`, `cvd-policy-url`; A-CRA-02, A-CRA-03 | HTML/PDF/JSON-LD (runs today) | 001 | Runs today |
| CRA-03 | 3 | Name, type and additional information enabling unique identification of the product | `product-name`, `product-type`, `unique-identification`; A-CRA-04, A-CRA-15, A-CRA-16 | HTML/PDF/JSON-LD (runs today) | 001 | Runs today |
| CRA-04 | 4 | Intended purpose, security environment provided by the manufacturer, essential functionalities, security properties | `intended-purpose`, `security-environment`, `essential-functionalities`, `security-properties`; A-CRA-17 to A-CRA-20 | HTML/PDF/JSON-LD (runs today) | 001 | Runs today |
| CRA-05 | 5 | Known or foreseeable circumstances (intended use or reasonably foreseeable misuse) that may lead to significant cybersecurity risks | `risk-circumstances`; A-CRA-21 | HTML/PDF/JSON-LD (runs today) | 001 | Runs today |
| CRA-06 | 6 | Where applicable, the internet address at which the EU declaration of conformity can be accessed | `declaration-url`; A-CRA-24 | JSON-LD (runs today) | 001 | Runs today |
| CRA-07 | 7 | Type of technical security support offered and the end-date of the support period | `technical-security-support`, `support-period-end`; A-CRA-05, A-CRA-22 | HTML/PDF/JSON-LD (runs today) | 001 | Runs today |
| CRA-08 | 8(a) | Measures during initial commissioning and throughout the lifetime for secure use | instruction `topic: secure-use`; A-CRA-08 | HTML/PDF (runs today) | 001 | Runs today |
| CRA-09 | 8(b) | How changes to the product can affect the security of data | instruction `topic: data-change`; A-CRA-25 | HTML/PDF (runs today) | 001 | Runs today |
| CRA-10 | 8(c) | How security-relevant updates can be installed | instruction `topic: security-updates`; A-CRA-09 | HTML/PDF (runs today) | 001 | Runs today |
| CRA-11 | 8(d) | Secure decommissioning, including how user data can be securely removed | instruction `topic: secure-decommissioning`; A-CRA-10 | HTML/PDF (runs today) | 001 | Runs today |
| CRA-12 | 8(e) | How to turn off the default setting that enables automatic installation of security updates | instruction `topic: automatic-updates-off`; A-CRA-11 | HTML/PDF (runs today) | 001 | Runs today |
| CRA-13 | 8(f) | Where intended for integration into other products: information the integrator needs to comply with Annex I and Annex VII | instruction `topic: integrator`; A-CRA-12 | HTML/PDF (runs today) | 001 | Runs today |
| CRA-14 | 9 | Where the software bill of materials is made available to the user: where it can be accessed | `sbom-location`; A-CRA-23 | JSON-LD (runs today); SBOM itself is a CycloneDX/SPDX artefact | 001 | Runs today (location recorded) |
| CRA-15 | Annex II heading; Art. 13 | Information in paper or electronic form, in a language easily understood by users and market surveillance authorities, available at least 10 years after placing on the market or the support period, whichever is longer | `availability-years`; A-CRA-06; language via document locale | HTML/PDF/JSON-LD (runs today) | 004 | Partly — period recorded, retention/linguistic quality are review |
| CRA-16 | Annex VII(1)(d) | Technical documentation mirrors the Annex II content | The same `cra.user-information` nodes can be included in the technical-documentation block (not a separate class yet) | JSON-LD (runs today) | — | Proposed — add a `cra.technical-documentation` class |
| CRA-17 | Art. 13; Annex II | Instructions given in clear, intelligible and legible language | review obligation; no assertion | — | — | Out of scope — review |

## Cross-cutting

| Requirement | Artifact | Status |
|---|---|---|
| Executable obligations delegated to Primmel | `obligations.sel`; `SG-Profile-004` | Profile-preserved |
| Provenance / authenticity | Extension 7 `security.chain-anchor`; [../shared/provenance.md](../shared/provenance.md) | Runs today (anchor, protect, verify-chain); engine 0.0.21 `provenance create`/`verify` available (unsigned smoke only, no signed manifest claimed) |
| AAS / iiRDS projection | none prescribed by Annex II; optional iiRDS through the Machinery/Battery templates | Engine 0.0.21 generic `iirds`/`aas-json` targets run; templates remain plans, fidelity unmeasured |
| Conformance cases | `cases.proposed.yaml`; [../shared/validation-plan.md](../shared/validation-plan.md) | Proposed — 29 cases pass in a scratch mini-suite on 0.0.21; not in the 527-case suite |
| Kit model in the registry | proposed module `cra` | Proposed — not in the released suite registry at `1d69270` |

## Owner decisions

- Legal review of the Annex II summaries and the "where applicable"
  qualifications (points 6, 9 and 8(f)).
- Whether to add a `cra.technical-documentation` class (Annex VII mirror).
- Whether the kit model is published in the registry and under which version.
- Any external use of the kit.
