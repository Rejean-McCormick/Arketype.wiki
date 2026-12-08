# LattiK — crystalline navigation (2026-11-30)

Status: design-library extension for the 1.6.0 baseline; not a new Framework or runtime release. PRF-23 is registered as descriptive guidance; ARK-20 is a separate structural proposal, not registered or reserved globally.

## Intent and boundary

LattiK maps relationships before EncyKlopedia invests in enrichment. UNESCO, Wikidata and Wikipedia source maps remain distinct from maps of admitted Kristals. A source link, a statistically inferred corridor, a classification and an admitted assertion are different objects. A map owner owns its navigation design, not the referenced contents. References pin an authorized identity and version; unavailable, stale, unvisited and out-of-scope targets are distinguished. An algorithmic gap is not absence of knowledge. A navigation shortcut is not proof, entailment, equivalence or a new canonical fact.

## Recursive structure

A scoped map consists of territories (possibly overlapping), anchors/landmarks, typed corridors and references to more detailed maps, together with facets, derivation provenance and coverage. Recursion is adaptive, not a fixed depth; the same region may be viewed along different facets. A compressed map is a lossy projection, not a replacement for the detailed graph. Navigation must carry visited map identities and pinned versions, depth/node/edge/time budgets and explicit reasons for partial results. Cyclic cross-links may exist; expansion must terminate. Preserve exceptions, disagreements, variants and provenance; never merge them because a community algorithm places them together.

## Registered design composition

- PRF-23 `navigation-cristalline` uses ARK-02 `federation-topologie` as primary topology; ARK-03 `carte-jalons-preuves` contributes landmarks and summary edges without proof authority; ARK-09 `modele-multiplexe` separates facets; ARK-17 `taxonomie-classification` contributes declared classifications.
- Recipe `navigation-cristalline` is unresolved and design-only. The profile does not introduce a new native model, contract, state or format. Owner-reviewed scope guidance is outside canon.
- Candidate ARK-20 `reseau-cristallin`: see `proposals/ark-20-reseau-cristallin.json`. Register it only after the pilot identifies a structural gap that composition cannot satisfy. No invented semantic identifiers, no new template until reviewed.

## Local use

```sh
python arketype.py profile navigation-cristalline
python arketype.py scope-guide --profile navigation-cristalline
python arketype.py create --type federation-topologie --profile navigation-cristalline --slug lattik-pilot --title "LattiK pilot" --parent . --dry-run
```

Remove `--dry-run` only to instantiate a neutral workspace with new identity. This does not produce a navigation graph. Use the separately reviewed v11 workflow where required; it does not allocate semantic IDs automatically.

## Qualification and integration

First pilot: read-only EncyK UNESCO relation export, then actual HDFS and MapReduce indexes, then Spark for bounded graph analytics; compare maps with baseline graph access and record source revisions, completeness, loss/recall, traversal cost, and refresh cost. EncyK retains its acquisition authority. LattiK owns derived navigation jobs and projections; Framework and Authoring Kit govern any admission; Manager inventories; Kompiler assembles bounded context and Konstellation presents navigation. No Hadoop or Spark dependency is added to Arketype. No remote access, deployment, publication or admission is granted by the profile. All coverage questions remain unevaluated.

Sources: `LattiK_Documentation_v0.1.0-draft.zip` (docs/03, 04, 08 and proposed profile/assembly); `znapshot_arketype_11301444.zip` (existing library contracts and extension rules). The candidate native graph and metrics are design proposals, not implemented runtime contracts.

## Référence propriétaire — snapshot du 7 décembre 2026

Recorded scoped upgrade validation.

### LattiK extension — snapshot validation and installation

2026-11-30 · local source overlay against `znapshot_arketype_11301444.zip`.

The declared release remains 1.6.0; this extension is unreleased. The ZIP contains changed/new source files at repository root, not a replacement repository. Extract over the matching local checkout after committing/backing up local changes. Review the diff. No file deletion is required. Existing assets, model templates, generated receipts, and release inventory files are not overwritten by the overlay.

### Verification

- Baseline: 87 tests, 77 passed, 3 failures, 3 errors, 4 skipped.
- Updated: 93 tests, 83 passed, 3 failures, 3 errors, 4 skipped. All six new LattiK tests passed (including JSON Schema validation with the optional `jsonschema` package installed in the test environment).
- The same six historical test names fail/error in both suites: `test_new_build_receipts_match_their_models`, `test_19_historic_models_have_no_canon_mutation_and_valid_receipts`, `test_logo_exact_svg_from_user`, `test_integrity`, `test_all_kits_check_locally`, `test_logo_is_available_in_both_visual_interfaces`. The source snapshot omits the 19 generated v9 build receipts and logo assets. `validate` is therefore not green. This is not evidence that the full local checkout lacks them.
- New profile, recipe, taxonomy, diagram, recognition, neutral workspace creation and scope boundary tested. Existing ARK catalogue and model bytes are unchanged. No real LattiK navigation engine or HDFS/Spark runtime was built by this update. No GUI visual smoke test or native Windows test.
- The HTML catalogue is regenerated. Historical release manifests are intentionally not regenerated from the incomplete snapshot; do not treat them as current overlay integrity proofs.

Source du dépôt : `docs/19_LATTIK_UPGRADE_VALIDATION.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
