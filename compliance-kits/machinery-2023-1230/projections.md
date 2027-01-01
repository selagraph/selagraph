# Machinery kit — projections and templates

Engine 0.0.21 update: the engine provides generic interoperability targets
`iirds` and `aas-json`; both run deterministically on `example.sel` (exit 0,
no emitted `loss:` lines) but the kit-specific mapping templates below remain
plans and content fidelity is not measured. There is no `dpp` target. See
[../../programs/readiness-evidence.md](../../programs/readiness-evidence.md).

## Target status

| Requirement / content | Target | Projection | Status |
|---|---|---|---|
| Instructions for use, content items, technical documentation | `html` | `document.document` html (Extension 3) | **Runs today** — `selagraph project example.sel --target html` |
| Printable/downloadable instruction set (Art. 10(7)(b)) | `pdf` | `document.document` pdf (Extension 3; deterministic pages) | **Runs today** — `selagraph project example.sel --target pdf` |
| Machine-readable instruction data | `json` | node/flattening target | **Runs today** |
| Linked-data instruction data | `jsonld` | JSON-LD projection (Extension 3) with the `machinery:` context | **Runs today** |
| iiRDS / iiRDS-H handover package (IEC 63485 target) | `iirds` | generic adapter target (`project --target iirds`) + template — `templates/iirds-mapping.yaml` | **Engine 0.0.21 target runs**; kit mapping template is a plan, fidelity unmeasured |
| AAS Handover Documentation (IDTA 02004) | `aas-json` | generic adapter target (`project --target aas-json`) + template — `templates/aas-mapping.yaml` | **Engine 0.0.21 target runs**; kit mapping template is a plan, fidelity unmeasured |

On engine 0.0.19 `selagraph project example.sel --target iirds` and
`--target aas` reported `SG-Unresolved-006` (unknown target). Engine 0.0.21
provides `iirds` and `aas-json` (the target name is `aas-json`, not `aas`);
they are generic adapters — the templates are mapping plans and content
fidelity is not measured.

The model declares its projection rows in `profile machinery`:

```selm
profile machinery {
  projection html { target: "html" }
  projection pdf { target: "pdf" }
  projection json { target: "json" }
  projection jsonld { target: "jsonld" }
}
```

`selagraph matrix example.sel` reports those rows for the loaded model.

## Running the projections today

From this directory (engine 0.0.21):

```sh
selagraph check example.sel
selagraph project example.sel --target html > out/instructions.html
selagraph project example.sel --target pdf  > out/instructions.pdf
selagraph project example.sel --target jsonld > out/instructions.jsonld
selagraph project example.sel --target json > out/instructions.json
```

`selagraph render example.sel --target html --out out/` writes the output and a
source map beside it; `--target pdf` uses the deterministic PDF projection with
the standard fonts unless an `output { pdf { font { … } } }` directive names
another font.

## JSON-LD shape

The root `@context` binds the model prefix to its namespace:

```json
{
  "@context": { "machinery": "https://www.selagraph.org/ns/machinery#" },
  "@type": "document",
  "content": [
    {
      "@type": "machinery:instruction-set",
      "@id": "instructions",
      "slots": {
        "designation": "Rice Mill RM-200",
        "digital": true,
        "retention-years": 10
      }
    }
  ]
}
```

(Trimmed: the actual projection includes every slot and the `use` node; the
`@context` is written once on the root. The projection is deterministic.)

## iiRDS/H mapping (template)

Source: iiRDS 1.2 / iiRDS 1.3, aligned to the iiRDS/H merge and the
IEC 63485 work. The class and property IRIs are illustrative until verified
against the published ontology by the adapter work.

| Selagraph node | iiRDS class | iiRDS properties (template) |
|---|---|---|
| `machinery.instruction-set` | `iirds:Document` | `iirds:has-document-type` → `iirds:OperatingInstructions`; `iirds:title` ← `designation`; `iirds:has-language` ← `language`; `iirds:relates-to-product-metadata` ← `designation` |
| `machinery.instruction-item` | `iirds:Topic` | `iirds:has-topic-type` → `iirds:GenericTask` (or `iirds:GenericConcept` for descriptions); `iirds:title` ← `text` |
| `machinery.technical-documentation` | `iirds:Document` (or a topic inside the document) | `iirds:has-document-type` → `iirds:TechnicalDocumentation` where the ontology defines it; otherwise a `iirds:GenericConcept` topic |
| `machinery.instruction-set.online-url` | rendition file reference | an `iirds:Fragment`/file reference; the exact rendition property is to be verified |

See `templates/iirds-mapping.yaml` for the machine-readable template. The
IEC 63485 internationalisation of iiRDS is a 2027 target and is itself still
under ballot; the adapter must pin the iiRDS version it targets.

## AAS mapping (template)

Target: Asset Administration Shell, IDTA Handover Documentation submodel
(IDTA 02004; v1.2 and v2.0 differ in element structure — pin the version).
The template maps an instruction set to a `HandoverDocumentation` submodel:

| Selagraph | AAS element (template) | Notes |
|---|---|---|
| `machinery.instruction-set` | `Submodel` `idShort: HandoverDocumentation` | semanticId from the IDTA 02004 package; verify version |
| `machinery.instruction-item` | element of `Documents` | `idShort` from the item `code`; `Value` from `text`; document classification from the item code |
| `machinery.instruction-set.designation` | `DocumentId` / `DocumentVersion` context | version identifier from the released document |
| `machinery.technical-documentation` | a `Documents` entry | same submodel |

IDTA 02004-2.0 models `Documents` as a `SubmodelElementList`; IDTA 02004-1-2
uses a `SubmodelElementCollection`. The template records both in
`templates/aas-mapping.yaml`; the adapter must pick one version explicitly.
`semanticId` values are placeholders to be filled from the published IDTA
package and must not be guessed.

## DPP interoperability note

The Machinery Regulation is not itself a DPP instrument, but the pending
amending proposals in the Council/Parliament documents connect the Annex V
information and Art. 10(7) instructions to a DPP where another Union act
requires one. The Battery passport kit's DPP template is the reference for
that data shape; the Machinery kit does not emit a DPP payload today.

## Owner decisions

- Which iiRDS version (1.3 / iiRDS-H / IEC 63485) and which AAS submodel
  version the adapter targets.
- Whether to add `iirds` / `aas-json` projection declarations to the kit model
  once their content fidelity is measured.
- Any external publication of rendered examples.
