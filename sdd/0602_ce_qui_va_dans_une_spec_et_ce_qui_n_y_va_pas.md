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

### Alternative structurelle : le Zachman Framework appliqué à la spec (visrow)

Plutôt qu'un template narratif (prose + puces), l'auteur propose d'adapter le **Zachman Framework** (cadre d'architecture d'entreprise) aux specs logicielles, sous forme de six questions structurantes — **What** (entités de données), **How** (capacités du système), **Where** (infrastructure et intégrations), **Who** (rôles des acteurs), **When** (événements déclencheurs), **Why** (contraintes et règles) — auxquelles l'auteur ajoute une septième dimension, **Integrations**, pour les systèmes distribués. Argument central : une spec en prose fait perdre de l'information à chaque traduction (PM → BA → Développeur → QA), et chaque ambiguïté restante devient un *"coin flip"* pour un agent IA qui doit inférer les schémas, statuts, permissions et effets de bord manquants ; une spec structurée, versionnée et diffable (YAML/JSON/DSL dédié plutôt que Confluence/Linear en prose) élimine ce point de devinette. Recoupe directement le principe déjà établi dans ce corpus qu'une spec doit rester un artefact vivant, versionné et interrogeable plutôt qu'un document figé — mais propose ici un schéma de structuration plus formel que le template minimal ci-dessus, à rapprocher du format EARS (Kiro) déjà documenté ailleurs dans ce corpus comme autre tentative de formaliser les exigences pour réduire l'ambiguïté côté agent IA.

