# Validation and Testing

Arketype 1.6.0 uses the standard-library `unittest` suite and bundled Authoring Kit tools to validate its **local design library and workspace scaffolds**.

## Documented 1.6.0 results

The shipped `VALIDATION_160.md` records **78 tests executed, 0 failures, 0 errors, 2 skips**, corresponding to **76 passing** and two skipped external-integration tests. The repository's `validate --check-kit` command also reports **PASS**.

The two skipped checks require independently configured exact copies of the external diK and Framework sources. **No production-size Wikidata test, complete cross-repo conformance qualification or native Windows deployment certification is claimed.** These figures describe the Arketype **1.6.0 release**, not a fresh test of the published GitHub Wiki.

## Run locally from the Arketype repository root

```bash
python -m unittest discover -s tests -v
python arketype.py validate
python arketype.py validate --check-kit
```

The source repository's GitHub Actions workflow can run unit tests and local workspace checks after hosting/configuration. The Wiki itself is a separate documentation repository and does not execute these tests when published.

## What checks cover

- The **19** archetypes, source slugs, families, identities and neutral workspaces.
- The **23** `design_only` recipes, **21** profiles and **40** situated diagrams.
- Distinct `state_ref` values and no claims of populated canonical domain truth.
- Regenerated **19 historical v9 build receipts**, with no invented canonical domain artifacts.
- Separation of the blank deposition form (`deposition-temoignage`) from the casefile form (`dossier-suivi`).
- Existence and exact hash of the **user-supplied SVG** (`assets/logo-k.svg`) and derived Tkinter PNG.
- Bundled Kit **4.0.0-draft.3** vendor-file pins and opt-in v11 empty creation; read-only diK references.
- HTML catalogue generation and local CLI/GUI smoke checks in the stated environments.

## What it does **not** prove

Technical `check` ≠ semantic qualification ≠ `build-v9` ≠ publication ≠ activation. No validation establishes factual correctness, clinical/legal suitability, production privacy, live network reachability, TCK completion, or integrity of an arbitrary user's Wikidata mirror.

**Sources in the Arketype release:** `VALIDATION_160.md`, `RAPPORT_TESTS.md`, `docs/15_MISE_A_JOUR_ARKETYPE_160.md`. **See also:** [[Security-and-Boundaries]] · [[diK-Catalog-Exchange-v11]] · [[Update-Notes-v1-6]].
