## Ce qui va dans une spec (et ce qui n'y va pas)

Test décisif : **les contraintes réduisent l'espace de solutions ; les solutions le remplissent.**
- Spec produit = contraintes. Spec technique = solutions.
- Exemple : "Le manager doit approuver toute facture > 5000$" (spec produit) vs "Service de file d'approbation avec routage par rôle" (spec technique/ADR).

### Template minimal de spec

```markdown
# [Nom de la fonctionnalité]
**Status:** Draft | In Review | Approved | Superseded
**Owner:** [Nom / Équipe]
**Last Updated:** [YYYY-MM-DD]

## Problem
Une histoire précise montrant pourquoi le statu quo ne fonctionne pas. Nommer l'utilisateur.

## Users
| User | Role | Context |

## Goals
- [Résultat que cette fonctionnalité sert]

## Non-Goals
- [Ce qu'on ne fait délibérément pas — évite le scope creep]

## Acceptance Criteria
- **AC-1:** [Comportement concret, testable, en langage clair]

## Constraints
| Constraint | Source | Impact |

## Risks & Open Questions
- [ ] [Décision encore à trancher]
```

- Les sections **Problem** et **Users** sont souvent négligées mais essentielles : elles forcent à nommer la personne affectée avant de foncer dans les exigences.
- **Non-Goals** empêche le scope creep en rendant les exclusions explicites.
- Chaque critère d'acceptation a un ID stable (`AC-1`, `AC-2`...) référençable depuis commits, tickets, tests.
- Un critère déprécié est barré plutôt que supprimé : `~~AC-3: ...~~ [DEPRECATED: raison]` — l'historique a de la valeur.

### Une chaîne de quatre artefacts plutôt qu'un seul document (Rost Glukhov, PDF complet fourni par l'utilisateur)

Complément opérationnel au template minimal ci-dessus : plutôt qu'un unique fichier de spec, l'auteur propose une **chaîne de quatre artefacts réutilisables**, un par phase du workflow SDD (voir ci-dessous "Ce que le workflow ajoute au SDD" dans la section Frameworks/Gouvernance) — chacun révisé avant que le suivant ne commence.

```markdown
# Requirements
## Problem
## Users
## Goals
## Non-goals
## Acceptance criteria
## Open questions
```
```markdown
# Design
## Summary
## Affected modules
## Data model changes
## API contracts
## Migrations
## Security
## Observability
## Test strategy
## Risks and mitigations
```
```markdown
# Tasks
## Task 1 -- [title]
Depends on:
Files:
Satisfies:
Validate:
Review checkpoint:
```
```markdown
# Validation
## Automated
- [ ] All tests pass / Lint clean / Type check clean
## Acceptance criteria
- [ ] AC-1 -- ...
## Spec-to-code
- [ ] Changed files match plan
- [ ] No undocumented architectural changes
- [ ] Spec updated if implementation differed
```

- **Règle de taille des tâches** : une tâche touche un ensemble borné de fichiers, se termine en une session d'agent, et se conclut par une étape de vérification explicite — les tâches déclarent leurs dépendances (une tâche de migration s'exécute avant le code qui lit le nouveau schéma, un changement de bibliothèque partagée avant ses consommateurs).
- **Piège des listes de tâches qui explosent** : un agent IA peut générer une liste de cinquante tâches en quelques secondes — la plupart redondantes ou trop granulaires pour être relues efficacement. Une liste utile pour une fonctionnalité de taille moyenne compte cinq à quinze items, pas cinquante ; traiter une liste générée comme un premier brouillon à fusionner/découper/élaguer, jamais comme un planning définitif.
- **Le "spec-to-code diff"** comme étape de validation finale : comparer les fichiers réellement modifiés à ceux prédits par le plan de design — des fichiers inattendus dans le diff signalent soit un plan incomplet, soit un agent qui a dérivé hors périmètre ; les deux méritent une attention avant fusion.
- **Six erreurs qui tuent le SDD**, recoupant en partie les anti-patterns déjà documentés (Wasowski, Piskala) sans les dupliquer : specs énormes avant toute validation (paperasse waterfall, pas du SDD) ; critères d'acceptation vagues (des adjectifs comme "rapide" ou "propre" ne sont pas des critères testables) ; non-goals manquants (sans eux, un agent élargit le périmètre par défaut) ; absence de plan de test dès la phase de design (des tests écrits seulement après coup confirment ce qui a été construit, pas ce qui était prévu) ; sauter les revues aux frontières de phase (chaque porte est bon marché, corriger la dérive après une grosse fusion est cher) ; laisser les listes de tâches générées exploser (ci-dessus).

### Alternative structurelle : le Zachman Framework appliqué à la spec (visrow)

Plutôt qu'un template narratif (prose + puces), l'auteur propose d'adapter le **Zachman Framework** (cadre d'architecture d'entreprise) aux specs logicielles, sous forme de six questions structurantes — **What** (entités de données), **How** (capacités du système), **Where** (infrastructure et intégrations), **Who** (rôles des acteurs), **When** (événements déclencheurs), **Why** (contraintes et règles) — auxquelles l'auteur ajoute une septième dimension, **Integrations**, pour les systèmes distribués. Argument central : une spec en prose fait perdre de l'information à chaque traduction (PM → BA → Développeur → QA), et chaque ambiguïté restante devient un *"coin flip"* pour un agent IA qui doit inférer les schémas, statuts, permissions et effets de bord manquants ; une spec structurée, versionnée et diffable (YAML/JSON/DSL dédié plutôt que Confluence/Linear en prose) élimine ce point de devinette. Recoupe directement le principe déjà établi dans ce corpus qu'une spec doit rester un artefact vivant, versionné et interrogeable plutôt qu'un document figé — mais propose ici un schéma de structuration plus formel que le template minimal ci-dessus, à rapprocher du format EARS (Kiro) déjà documenté ailleurs dans ce corpus comme autre tentative de formaliser les exigences pour réduire l'ambiguïté côté agent IA.

