# CRA kit — projections and templates

## Target status

| Content | Target | Projection | Status |
|---|---|---|---|
| Annex II user information and instructions | `html` | document html projection | **Runs today** — `selagraph project example.sel --target html` |
| User information as a printable/electronic document (Art. 13) | `pdf` | document pdf projection | **Runs today** — `selagraph project example.sel --target pdf` |
| Machine-readable user information | `jsonld` | JSON-LD projection with the `cra:` context | **Runs today** — `selagraph project example.sel --target jsonld` |
| Machine-readable user information (flat) | `json` | flattening target | **Runs today** |
| Annex II point → slot mapping and delivery checklist | — | `templates/cra-user-info-mapping.yaml` | Template/checklist |
| SBOM (CycloneDX 1.7 / SPDX 3.0.1) | — | not projected; `sbom-location` links to the manufacturer's SBOM | Out of scope |

CRA Annex II does not prescribe iiRDS, AAS or a DPP payload. If a
manufacturer delivers the same content through iiRDS/H or an AAS handover
package, the Machinery/Battery kit templates apply; engine 0.0.21 provides
generic `iirds` and `aas-json` targets that run deterministically on the
example, but the templates remain mapping plans and content fidelity is not
measured (see
[../../programs/readiness-evidence.md](../../programs/readiness-evidence.md)).

## Running the projections today

```sh
selagraph check example.sel
selagraph project example.sel --target jsonld > out/user-information.jsonld
selagraph project example.sel --target html > out/user-information.html
selagraph project example.sel --target pdf > out/user-information.pdf
selagraph matrix example.sel
```

The model declares `html`, `pdf`, `json` and `jsonld` in `profile cra`.

## JSON-LD shape

```json
{
  "@context": { "cra": "https://www.selagraph.org/ns/cra#" },
  "@type": "document",
  "content": [
    {
      "@type": "cra:user-information",
      "@id": "user-information",
      "slots": {
        "product-name": "Example Gateway G1",
        "product-type": "Network gateway",
        "support-period-end": "2032-12-11"
      }
    }
  ]
}
```

(Trimmed; the actual projection includes every slot and the `instruction`
collection.)

## Annex II mapping template

`templates/cra-user-info-mapping.yaml` maps each Annex II point to the kit
slot, the assertion and the delivery target (HTML, PDF, JSON-LD, or a
manufacturer SBOM link). The `sbom-location` slot holds a URL; the SBOM itself
is a CycloneDX 1.7 or SPDX 3.0.1 artefact produced by the manufacturer's build
pipeline, not a projection of this model.

## Owner decisions

- Whether to add a `cra`-specific presentation template for the instruction
  layout (an `output { html { … } }` / `output { pdf { … } }` theme).
- Any external publication of rendered examples.
