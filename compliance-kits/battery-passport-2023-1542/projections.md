# Battery passport kit — projections and templates

## Target status

| Content | Target | Projection | Status |
|---|---|---|---|
| Battery passport model data, individual data, dismantling information | `jsonld` | JSON-LD projection (Extension 3) with the `dpp:` context | **Runs today** — `selagraph project example.sel --target jsonld` |
| Battery passport data as JSON | `json` | flattening target | **Runs today** |
| Human-readable passport sheet | `html`, `pdf` | document presentation projections | **Runs today** |
| AAS Digital Product Passport metadata / Handover Documentation | `aas` (proposed) | template — `templates/aas-mapping.yaml` | **Template only** — [selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149) |
| iiRDS / iiRDS-H handover package | `iirds` (proposed) | template — `templates/iirds-mapping.yaml` | **Template only** — [selagraph-rs#149](https://github.com/selagraph/selagraph-rs/issues/149) |
| Annex XIII data-point payload | `dpp` (proposed) | template — `templates/dpp-mapping.yaml` | **Template only** — no DPP target in engine 0.0.19 |

`selagraph project example.sel --target aas`, `--target iirds` and
`--target dpp` report `SG-Unresolved-006` on engine 0.0.19. The templates are
mapping plans for the adapter work, not runnable projections.

## Running the projections today

```sh
selagraph check example.sel
selagraph project example.sel --target jsonld > out/passport.jsonld
selagraph project example.sel --target json > out/passport.json
selagraph matrix example.sel
```

The model declares the runnable rows in `profile dpp` (`html`, `pdf`, `json`,
`jsonld`).

## JSON-LD shape

```json
{
  "@context": { "dpp": "https://www.selagraph.org/ns/dpp#" },
  "@type": "document",
  "content": [
    {
      "@type": "dpp:battery-passport",
      "@id": "passport",
      "slots": {
        "identifier": "urn:iso:std:iso:15459:1:AB12345",
        "category": "industrial",
        "qr-link": "https://example.org/dpp/AB12345"
      }
    }
  ]
}
```

(Trimmed; the actual projection includes the `model-data` and
`individual-data` nested node objects and every populated slot.)

## DPP data-point template

`templates/dpp-mapping.yaml` maps each Annex XIII data point to the kit slot
and the access tier, and records the proposed JSON-LD term for a future DPP
payload. It is a mapping template, not a registry-conformant payload: the
Commission's "Digital Batteries Passport — data points by category" guidance
(2026) and the harmonised standards (EN 18216, 18219–18223, 18239, 18246) fix
the eventual field names, formats and access rules. In particular, the
carbon-footprint format is awaiting an implementing act and is not filled or
displayed as of 18 February 2027 under the Commission guidance.

## AAS template

`templates/aas-mapping.yaml` targets the IDTA AAS:

- **IDTA 02099-1** — `DppMetadata` submodel metadata: `digitalProductPassportId`,
  `uniqueProductIdentifier`, `granularity`, `dppSchemaVersion`, `dppStatus`,
  `contentSpecificationIds`; content submodels for the DPP payload.
- **IDTA 02004** — `HandoverDocumentation` submodel: `Documents` entries
  pointing at the rendered instruction content.

The IDTA package has known version differences (IDTA 02004-1-2 vs 2.0;
02099-1 content specification IDs) and a documented identifier collision
between 02035-2 and 02004. The template uses placeholders for semanticIds and
requires the adapter to pin the package version; no IDTA semanticId is
invented here.

## iiRDS/H template

`templates/iirds-mapping.yaml` maps the passport and its dismantling
information to `iirds:Document` / `iirds:Topic` with iiRDS 1.2/1.3 classes.
iiRDS 1.3 and IEC 63485 are 2027 work items; the adapter must pin the
version. The handover package is the surface IDTA 02004 and iiRDS share.

## Owner decisions

- Which IDTA submodel versions (02099-1, 02004, 02035-2) and harmonised DPP
  standards the adapter pins.
- Whether to add runnable `iirds` / `aas` / `dpp` targets to the engine
  (`selagraph-rs#149`).
- Any external publication of rendered examples or payloads.
