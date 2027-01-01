# Standards-as-code alignment: ISO SMART, NISO STS and Selagraph

**Status: analysis and mapping tables.** This is an alignment statement and a
set of mapping tables for the required adapters; it is not an implemented
export. No external liaison, filing or standards-body contact is made or
claimed. Every external use is owner-approved.

## 1. Position

Selagraph is the **model layer above the publishing XML**, not a replacement
for it:

- **NISO STS** (ANSI/NISO Z39.102-2022, STS v1.2) is the XML backbone that
  ISO, IEC and CEN publish in. It is built on JATS (ANSI/NISO Z39.96; JATS
  1.4 is Z39.96-2024). ISO OSD is built on FontoXML + NISO STS; CEN made OSD
  the default for new in-scope deliverables from 1 July 2026, and ISO has used
  OSD for new projects since 1 January 2025.
- **ISO/IEC SMART** is the maturity frame: **0** paper → **1** PDF →
  **2** machine-readable XML → **3** machine-readable content →
  **4** machine-interpretable. The current target is level 3. Roadmap
  research records 719 ISO + 696 IEC projects in the programme, a SMART plugin
  (May 2026), a SMART API (Q3 2026) and full deployment in 2027+.
- **Selagraph's claim** is the typed model graph, assertions and deterministic
  multi-projection above that XML: a document is a model instance, validation
  and evaluation run on the graph, and a NISO STS / JATS XML output is one
  projection of the same source. That is the level 3–4 semantics layer; the
  NISO STS projection is the adapter that carries it into the existing
  publishing pipeline.

No NISO STS / JATS export exists in engine 0.0.19. The engine's `xml` target
is the generic node XML (`<node type="…">`), not NISO STS. The mapping below
is the specification for the adapter tracked by
[selagraph/selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149).

## 2. Construct ↔ NISO STS element mapping

Element names follow STS v1.2 (JATS-based). The adapter must verify each one
against the published Tag Library before release; the table is the design
contract.

| Selagraph construct / class | NISO STS element (template) | Status |
|---|---|---|
| `iso-standard.document` (document metadata) | `<standard>`, `<front>`, `<std-doc-meta>`, `<std-meta>` (organization-specific: `<iso-meta>`, `<reg-meta>`, `<nat-meta>`), `<std-ident>`, `<doc-ident>` | Model runs today; **export pending #149** |
| `pubid.iso` identifier (docnumber, part, edition, year, stage) | `<doc-ident>` children (`<doc-number>`, `<part-number>`, `<edition>`, `<year>`), `<std-ref>` | Model runs today; **export pending #149** |
| `relaton.bibliographic-item` (title, contributor, date, identifier, status) | `<std-doc-meta>` title group, `<contrib-group>`, `<pub-date>`, `<doc-ident>`, `<std>` / `<mixed-citation>` in references | Model runs today; **export pending #149** |
| `iso-standard.section.foreword` / `.introduction` | `<sec sec-type="foreword">` / `<sec sec-type="introduction">` | Model + title delegation run today; export pending |
| `iso-standard.section.scope` | `<sec sec-type="scope">` with `<title>`, `<p>` | Model + title delegation run today; export pending |
| `iso-standard.section.normref` | `<sec sec-type="norm-refs">` or `<ref-list>` in body/back | Model runs today; export pending |
| `iso-standard.section.terms` | `<term-sec>` | Model runs today; export pending |
| `iso-standard.section.clause` (title, number, statement) | `<sec>` with `<label>`, `<title>`; `@id` from the node id | Model runs today; export pending |
| `iso-standard.section.annex` | `<app>` with `<label>`, `<title>` | Model runs today; export pending |
| paragraph text | `<p>` | Runs today in graph; export pending |
| list (`* ` / ordered list) | `<list list-type="bullet">` / `<list list-type="order">`, `<list-item>` | Runs today in graph; export pending |
| table construct / data block | `<table-wrap>`, `<table>`, `<thead>`, `<tbody>`, `<caption>` | Runs today in graph; export pending |
| figure / media / diagram | `<fig>`, `<caption>`, `<graphic>` | Diagram surfaces pending [selagraph-rs#147](https://github.com/selagraph/selagraph-rs/issues/147); export pending #149 |
| `glossarist.concept` (designation, definition, notes, sources) | `<term-sec>` entries: `<term>`, `<def>`, `<def-item>` / `<def-list>` | Model runs today (glossarist fixtures); export pending #149 |
| bibliography item (`relaton.bibliographic-item`) | `<ref-list>`, `<ref>`, `<std>` or `<mixed-citation>`, `<element-citation>` | Model runs today; export pending #149 |
| `#id` reference, `xref(...)` | `<xref>` / `<std-ref>` with `@rid` | Runs today in graph; export pending |
| `math.formula` (MathML projection) | `<disp-formula>` / `<inline-formula>` carrying MathML | MathML projection runs today; embedding in STS pending #149 |
| `units.quantity` / unitsml | units notation inside `<named-content>` or text (adapter-defined) | Quantity model runs today; STS mapping pending #149 |
| `assert` / model constraint (validation, rules) | No STS element: the XML is the publication, the assertions stay in the model graph | **By design** — assertions do not project into STS |
| `security.chain-anchor` / classification | No STS element; provenance manifest is an accompanying artefact | Extension 7 anchor runs today; manifest pending [selagraph-rs#151](https://github.com/selagraph/selagraph-rs/issues/151) |
| `publication` metadata (OSD/SMART identifiers) | `<std-meta>` overrides, `<ics>`, `<std-org>` | **Gap** — schema import/export coverage pending [selagraph-rs#146](https://github.com/selagraph/selagraph-rs/issues/146) |

### Round-trip direction

- **Projection (Selagraph → NISO STS/JATS):** the primary direction for
  standards publishing: from the model graph to `<standard>` XML with a
  fidelity/loss report (Extension 3 `report: loss`).
- **Import (NISO STS/JATS → Selagraph):** the migration direction; schema
  import coverage in [selagraph-rs#146](https://github.com/selagraph/selagraph-rs/issues/146)
  and the adapter in #149. No lossless round-trip is claimed until tested.

## 3. Other formats in the alignment roadmap

| Format | Target relation | Status |
|---|---|---|
| JATS 1.4 (ANSI/NISO Z39.96-2024) | article/journal sibling of STS; same family | Pending [selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149) |
| DITA 1.3 / 2.0 (2.0 still Beta 03, Jul 2026; no OASIS Standard) | import from and export to topic maps; migration path first | Pending #149 |
| S1000D Issue 6/7 (Issue 7 schemas published 16 Jul 2026; BREX rules) | data module and BREX validation as assertions; import/export | Pending #149 |
| iiRDS 1.3 / iiRDS-H / IEC 63485 (2027) | handover packages; RDF metadata (see compliance kits) | Pending #149; template only |
| AAS (IDTA 02004, 02099-1, AAS API v3.2, IEC 63278-4:2026) | handover / DPP submodels | Pending #149; template only |
| LinkML 2.0 | model import/export; coopetition not rivalry | Pending #149 |
| SHACL 1.2 / JSON-LD 1.2 / OWL / Turtle | validation shapes and linked-data export | JSON-LD projection runs today; SHACL/OWL export pending #149 |
| XLIFF 2.2 | translation round-trip | Pending [selagraph-rs#150](https://github.com/selagraph/selagraph-rs/issues/150) |
| PDF/UA-2, WCAG 2.2 AA, EPUB accessibility | accessible publication outputs | Pending #150 |

## 4. ISO SMART alignment statement

1. **Level 2 (machine-readable XML).** NISO STS is the level-2 backbone;
   Selagraph projects to it through the pending adapter and does not compete
   with OSD/FontoXML.
2. **Level 3 (machine-readable content).** Selagraph's typed model graph,
   identity per node, typed slots, references and deterministic projections
   provide structure that XML alone leaves implicit.
3. **Level 4 (machine-interpretable).** Assertions, rules, evaluation and
   (via Primmel) executable requirements and limits give the content
   machine-interpretable semantics; a NISO STS export carries the publication,
   the graph carries the semantics.
4. **What must be true first** (falsifiers from the roadmap §2.4): a
   demonstrated NISO STS/JATS export on `rice.sel` and a compliance kit with a
   loss/equivalence report; the standards-alignment statement published as
   part of [selagraph/docs#59](https://github.com/selagraph/docs/issues/59);
   the Edition 1.0 freeze ([selagraph/docs#56](https://github.com/selagraph/docs/issues/56));
   and an owner-approved liaison before any standards-body contact.

## 5. Required adapters and issues

| Adapter / capability | Issue |
|---|---|
| Interoperability adapters: NISO STS, JATS 1.4, DITA, S1000D, iiRDS/H, AAS, LinkML/SHACL/OWL, XLIFF 2.2 | [selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149) |
| Schema import coverage (RELAX NG, EXPRESS, UML, remaining JSON Schema) | [selagraph-rs#146](https://github.com/selagraph/selagraph-rs/issues/146) |
| Diagram surfaces and R4 visual/domain targets | [selagraph-rs#147](https://github.com/selagraph/selagraph-rs/issues/147) |
| Accessibility and localisation outputs | [selagraph-rs#150](https://github.com/selagraph/selagraph-rs/issues/150) |
| Content provenance manifest (NISO TRACE MPP / C2PA-style) | [selagraph-rs#151](https://github.com/selagraph/selagraph-rs/issues/151) |
| Reproducible benchmarks and performance report | [selagraph-rs#153](https://github.com/selagraph/selagraph-rs/issues/153) |
| Conformance traceability and clause/SHALL coverage gate | [selagraph/testsuite#15](https://github.com/selagraph/testsuite/issues/15) |
| Standards-alignment statement, IANA dossier, standalone grammar artifact | [selagraph/docs#59](https://github.com/selagraph/docs/issues/59) |
| Model library completion and registry | [selagraph-models#4](https://github.com/selagraph/selagraph-models/issues/4) |

## 6. Owner decisions

- Whether to publish this alignment statement (and as what document;
  `selagraph/docs#59` tracks the series' alignment artifact).
- Any liaison with ISO SMART, CEN OSD, NISO STS, OASIS DITA, ASD S1000D,
  IDTA, iiRDS Consortium or W3C — approval required, draft shown first, no
  filing.
- The priority and scope of the NISO STS/JATS adapter in
  [selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149).
