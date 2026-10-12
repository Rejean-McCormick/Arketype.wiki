# Use-Case Profiles

Arketype includes **five situated profiles**. Each links a primary archetype to optional supporting forms and a design-only assembly. Their examples below are fictitious and explain structure; they are not sample canonical domain records.

| Profile | Primary archetype | Supporting forms | Main shape |
| --- | --- | --- | --- |
| [System Troubleshooting](#system-troubleshooting) | `diagnostic-causal` | `registre-evenementiel`, `etat-systemes`, `composition-hybride` | Hub / satellites |
| [Procedural Environment](#procedural-environment) | `procedure-protocole` | `registre-evenementiel`, `simulation-transition` | Branching |
| [Nature Taxonomy](#nature-taxonomy) | `taxonomie-classification` | `referentiel-semantique` | Tree |
| [System-State Tracking](#system-state-tracking) | `etat-systemes` | `registre-evenementiel` | Matrix |
| [Employee Follow-Up](#employee-follow-up) | `dossier-suivi` | `registre-evenementiel`, `deposition-temoignage` | Casefile |

## System Troubleshooting

**Example scenario:** Service outage investigation.

An operator logs a service outage and preserves dated observations. The diagnosis model proposes competing failure explanations; a state matrix records component availability and versions; a separate timeline captures what happened and when.

```text
[Issue: service unavailable] → [Symptoms] → [Competing causes] → [Tests]
                         ↘ [Observed system state]
                         ↘ [Incident timeline]
```

**Primary archetype:** `diagnostic-causal`. **Supporting:** `registre-evenementiel`, `etat-systemes`, `composition-hybride`.

**Possible inputs:** symptômes, journaux, états, tests.

**Candidate outputs:** hypothèses priorisées, tests concluants, mesures recommandées.

**Integrity requirement:** Record observed results and uncertainty explicitly. An unconfirmed hypothesis remains unconfirmed even if it appears in a prominent diagram.

**Composition recipe:** `assemblages/troubleshooting-systeme.json`.

## Procedural Environment

**Example scenario:** Facility handover procedure.

Document a procedure that names prerequisites, authorized roles, branching conditions and exception paths. The event ledger can later record observed execution; a simulation can illustrate training scenarios.

```text
[Preconditions] → [Check] → {Pass?} ─yes→ [Next step]
                          └no→ [Exception / escalation]
                          [Execution log kept separately]
```

**Primary archetype:** `procedure-protocole`. **Supporting:** `registre-evenementiel`, `simulation-transition`.

**Possible inputs:** étapes, rôles, conditions, exceptions.

**Candidate outputs:** procédure structurée, grille d’exécution, points de contrôle.

**Integrity requirement:** A documented branch does not grant authorization to take that action. Operational safeguards remain external to this archetype.

**Composition recipe:** `assemblages/environnement-protocolaire.json`.

## Nature Taxonomy

**Example scenario:** Cataloguing a nature collection.

A collector organizes observational categories and related names. The taxonomy tree defines the classification scheme, while a semantic reference holds definitions, synonyms and source citations.

```text
                       [Natural category]
                        /           \
                   [Group A]    [Group B]
                     |             |
                 [Subgroup]    [Specimen]
```

**Primary archetype:** `taxonomie-classification`. **Supporting:** `referentiel-semantique`.

**Possible inputs:** noms, critères de classement, synonymes, sources.

**Candidate outputs:** arbre taxonomique, glossaire, référentiel de classes.

**Integrity requirement:** An observed specimen, a classification claim, and a nomenclature source are separate kinds of evidence.

**Composition recipe:** `assemblages/taxonomie-nature.json`.

## System-State Tracking

**Example scenario:** Tracking several workstations.

An inventory tracks system identity and observed condition across several dimensions. The associated event ledger can explain the sequence of changes without being substituted for the latest snapshot.

```text
                  availability | version | last observed
    workstation A       up       | v1.2    | date A
    workstation B       down     | v1.1    | date B
```

**Primary archetype:** `etat-systemes`. **Supporting:** `registre-evenementiel`.

**Possible inputs:** systèmes, indicateurs, dates, versions.

**Candidate outputs:** matrice d’état, écarts, suivis.

**Integrity requirement:** Do not equate desired configuration, current measurement, and interpreted health status.

**Composition recipe:** `assemblages/etat-de-systemes.json`.

## Employee Follow-Up

**Example scenario:** Sensitive follow-up dossier.

A restricted record may track meetings, agreed actions, supporting documents and later reviews. Statements and allegations can be referenced with their own provenance and assessed separately.

```text
[Case file] → [Meeting notes]
            → [Actions and review dates]
            → [Supporting documents]
            → [Referenced statements]
```

**Primary archetype:** `dossier-suivi`. **Supporting:** `registre-evenementiel`, `deposition-temoignage`.

**Possible inputs:** notes, rencontres, pièces, actions.

**Candidate outputs:** dossier structuré, suivi chronologique, synthèses.

**Integrity requirement:** This model is not an HR application. No real personal data belongs in the public template; permissions and retention must be enforceable outside the descriptive model.

**Composition recipe:** `assemblages/suivi-employe.json`.

## Using the profiles

Preview one: `python arketype.py profile troubleshooting-systeme`. Create an instance only if its primary archetype fits your own domain needs; the recipe does not automatically instantiate all supporting states or resolve their ownership.

**See also:** [Composition Recipes](Composition-Recipes) · [Archetype Catalog](Archetype-Catalog) · [Security and Boundaries](Security-and-Boundaries).
