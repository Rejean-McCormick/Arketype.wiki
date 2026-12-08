# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** EkoH design candidates only; schema validation is not evidence of contribution, access or owner adoption.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Data-Formats) · [Home](Home)

## `contracts/kristal-ekoh/experience.schema.json`

SHA-256: `9c62fd3710d9497cf2d3578eb448e65f77c5c25260bd7294e4d8ded62baede07`

- `title`: `"Kristal EkoH — experience candidate (non-normative)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="arketype.kristal-ekoh.experience-candidate/0.2" |
| `state_ref` | yes | type="string"; pattern="^urn:kristal:state:[a-z0-9][a-z0-9-]*$" |
| `revision` | yes | type="integer"; minimum=1 |
| `subject_ref` | yes | $ref="#/$defs/reference" |
| `esco_release` | yes | type="string"; pattern="^[0-9]+\\.[0-9]+\\.[0-9]+$" |
| `synthetic` | yes | type="boolean" |
| `experiences` | yes | type="object"; additionalProperties={"$ref":"#/$defs/experience"} |

Named definitions: `text`, `reference`, `refs`, `esco_refs`, `context`, `task_ref`, `valuation`, `experience`.

## `contracts/kristal-ekoh/portfolio.schema.json`

SHA-256: `e31cd57ae738e13d413806ef47aa7a0c63e622d85b23767ce2ecf5c38fcbc4ed`

- `title`: `"Kristal EkoH — contrat métier candidat"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="arketype.kristal-ekoh.candidate/0.1" |
| `state_ref` | yes | type="string"; pattern="^urn:kristal:state:[a-z0-9][a-z0-9-]*$" |
| `revision` | yes | type="integer"; minimum=1 |
| `subject_ref` | yes | type="string"; pattern="^urn:[^\\s]+$" |
| `esco_release` | yes | type="string"; pattern="^[0-9]+\\.[0-9]+\\.[0-9]+$" |
| `synthetic` | no | type="boolean" |
| `claims` | yes | type="object"; additionalProperties={"$ref":"#/$defs/claim"} |

Named definitions: `text`, `reference`, `acquisition`, `assessment`, `claim`.

## `contracts/kristal-ekoh/excerpt-preview.schema.json`

SHA-256: `6e30485332c42bd453030011b65816aba7b98dd483c57f1c6eb2ab9891b86370`

- `title`: `"Kristal EkoH — non-authorizing excerpt preview"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `state_ref` | yes | type="string"; pattern="^urn:kristal:state:[a-z0-9][a-z0-9-]*$" |
| `revision` | yes | type="integer"; minimum=1 |
| `subject_ref` | yes | $ref="#/$defs/reference" |
| `esco_release` | yes | type="string"; pattern="^[0-9]+\\.[0-9]+\\.[0-9]+$" |
| `synthetic` | yes | type="boolean" |
| `format` | yes | const="arketype.kristal-ekoh.excerpt-preview/0.1" |
| `experiences` | yes | type="array"; uniqueItems=true; items: type="object" |

Named definitions: `reference`, `esco_refs`.
