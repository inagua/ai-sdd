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

