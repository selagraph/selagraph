# Case study / results report template

**Status: unfilled template, with publication owner-gated.** Use this for a
partner case study or anonymized results report, and for the flagship
`rice.sel` case study ([rice-case-study.md](rice-case-study.md)) when the
measurements exist. Nothing here has been published; no partner has reviewed
any draft. Any publication requires the partner's written consent (or agreed
anonymization) and the owner's approval of the exact text recorded in
[programs/decisions/](../programs/decisions/README.md).

Every number must trace to a row in the measurement artefact laid out by
[measurement-protocol.md](measurement-protocol.md). If no run exists, write
"not measured", never an estimate presented as a result.

## 0. Publication record (to complete before publishing)

| Field | Value |
|---|---|
| Status | `draft — not approved` / `partner reviewed` / `owner approved` / `published` |
| Partner (named, or "anonymized") | `<owner-approved name or Anonymized>` |
| Profile | `P1` / `P2` / `P3` |
| Scope note / consent record | `<links>` |
| Owner decision record | `<DR-2027-NNN — pending>` |
| Evidence artefact | `<link to showcase/measurements/...>` |
| Publication channel / date | `<owner-approved channel>` |
| Publication URL (after publishing) | `<url>` |

## 1. Summary

- **Problem** — `<the partner's documented workflow and pain, in their words
  as reviewed by them>`.
- **Approach** — `<the model-graph fill-in, assertions, projections used;
  which compliance kit / showcase artefact>`.
- **Result** — `<the measured outcome, or "no measured result"; state n=1
  if one partner>`.
- **Limits** — `<what did not work, what is pending, sample size, adapter
  fidelity not measured, etc.>`.

## 2. Partner and corpus

| Field | Value |
|---|---|
| Partner profile (P1/P2/P3) | `<profile>` |
| Sector / size class (for anonymized: no re-identifying details) | `<...>` |
| Corpus / document(s) | `<description; link only if licensed for publication>` |
| Size (words, nodes, pages) | `<measured>` |
| Licence / consent | `<reference to signed consent or anonymization method>` |
| Baseline source (measured / partner-reported / estimated) | `<choose; method>` |

## 3. Method

- Protocol: [measurement-protocol.md](measurement-protocol.md).
- Engine version and commit: `<selagraph version, commit / binary sha256>`.
- Suite commit: `<testsuite commit>`.
- Hardware / OS / storage: `<cpu, ram, os, local/network>`.
- Commands: `<link to commands.txt in the artefact>`.
- Seeded-error list (if used): `<link>`; retrieval question set and grading
  rule (P3): `<link>`.
- Environment and inputs hashes: `<link to environment.json, inputs.sha256>`.

## 4. Measured results

Report only values present in the artefact; include ranges and outliers, not
only medians.

| Metric | Baseline | Selagraph | Unit / method | Artefact rows |
|---|---|---|---|---|
| Authoring time | `<value>` | `<value>` | active minutes, same scope/author | `<runs.csv rows>` |
| Validation catches | `<baseline>` | `<caught>/<seeded>; false positives / 100` | seeded-error set | `<seeded-errors.csv>` |
| Build time | `<value>` | `<median/min/max>` | wall-clock per target; 5 runs | `<runs.csv rows>` |
| Projection fidelity | `<baseline>` | `<loss counts; equivalence>` | loss report + hashes | `<loss-report.txt>` |
| Agent answer accuracy / citations (P3) | `<value>` | `<value>` | fixed question set, same model | `<retrieval artefact>` |
| Time-to-diagnostic | `<value>` | `<value>` | seconds to first diagnostic | `<log>` |

Explicitly declare: `n = <n>`; no pooling across partners/models; missing
numbers are "not measured", not blank or invented.

## 5. Projections and loss/equivalence notes

| Target | Output bytes / hash | Loss lines | Equivalence criteria | Status |
|---|---|---|---|---|
| html | `<bytes; sha256>` | `<none/listed>` | `<criteria>` | `<measured>` |
| pdf | `<bytes; sha256>` | `<none/listed>` | `<criteria>` | `<measured>` |
| json / jsonld | `<bytes; sha256>` | `<none/listed>` | `<criteria>` | `<measured>` |
| niso-sts / jats | `<bytes; sha256>` | `<none/listed>` | `<criteria>` | `<generic adapter; fidelity unmeasured>` |
| iirds / aas-json | `<bytes; sha256>` | `<none/listed>` | `<criteria>` | `<generic adapter; fidelity unmeasured>` |
| other | `<...>` | `<...>` | `<...>` | `<measured / not measured>` |

Every loss is listed with a reason; an unexplained loss is a finding, not
silently omitted. "Zero unexplained loss" is the pass condition.

## 6. Reproducibility

- [ ] Environment recorded (`environment.json`).
- [ ] Every input hashed (`inputs.sha256`); no private data if published.
- [ ] Commands listed exactly as run (`commands.txt`).
- [ ] `runs.csv` has one row per run; output hashes identical across runs.
- [ ] `loss-report.txt` captured and every loss explained.
- [ ] `results.json` names the rows it summarises; every quoted number
      appears there.
- [ ] A reader can re-run the documented commands and compare the hash.
- [ ] Partner-reviewed; consent/anonymization on record.
- [ ] Owner approved the exact public text.

## 7. Limits and next steps

- **Limits** — `<sample size, single document/corpus, baseline source,
  adapters not measured, Primmel delegation not executed, etc.>`.
- **Feedback filed** — issues opened in owning Selagraph repositories only
  (never a third-party repository), with links.
- **Next steps** — `<what the partner/roadmap should change>`.

## 8. Publication approval checklist (all unchecked until true)

- [ ] Measurement artefact complete and linked.
- [ ] Every quoted number traces to a run row.
- [ ] Partner reviewed the draft; written consent or agreed anonymization is
      on record.
- [ ] Owner decision record approves the exact text
      ([programs/decisions/](../programs/decisions/README.md)).
- [ ] No partner logo, quote or name beyond what was approved.
- [ ] For anonymized results: no combination of details re-identifies the
      partner (checked with the partner).
- [ ] Proof page / docs links updated only after publication; status in
      [programs/status-tracker.md](../programs/status-tracker.md) updated.
