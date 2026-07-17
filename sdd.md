# Spec-Driven Development (SDD) — Résumé

> Sources résumées dans ce document. Voir la liste en bas de fichier.

## Pourquoi le Spec-Driven Development

- Le goulot d'étranglement n'est plus l'écriture du code (l'IA le fait bien avec un prompt bien défini), mais **comprendre quoi construire** et **donner le bon contexte à l'IA**.
- Fonctionne pour le prototypage rapide ("vibe-coding") mais pas pour du logiciel de production qui évolue dans le temps, avec plusieurs auteurs et des besoins qui changent chaque semaine.
- Aujourd'hui, les exigences sont dispersées (têtes des PM, Jira, Confluence, Notion, réunions) et le contexte technique vit dans la tête des ingénieurs seniors et d'anciennes PR — d'où une perte de temps en "archéologie des exigences".
- Une spec capture exigences, contraintes et contexte pertinent en Markdown — un format que le LLM consomme nativement.
- Les specs résolvent des problèmes d'alignement PM-développeur que le code seul ne peut pas résoudre : le code est une **projection avec perte** de l'intention (pourquoi une fonctionnalité existe, ce qui a été exclu, quelles contraintes ont façonné la conception).
- Éliminent deux modes d'échec :
  - **Tickets Jira obsolètes** qui se contredisent avec le temps.
  - **Débat bug vs fonctionnalité** : si le système ne correspond pas à la spec → bug ; si le comportement n'est pas dans la spec → demande de fonctionnalité.
- Avec une spec, l'IA dispose de la vue complète : **Goals**, **Non-goals**, **Constraints**, **Acceptance criteria** — elle ne devine plus les limites, elle les lit.
- Simplifie la reprise de tâches par un tiers (junior, autre équipe, IA) : "c'est dans /specs/reporting.md, prends-le en main."

## Ce qu'est réellement une spec

- Un fichier Markdown décrivant, en langage clair, ce que le système doit faire pour les utilisateurs.
- Le dossier `/specs` complet constitue un enregistrement exhaustif, versionné et **toujours à jour** du comportement produit.
- Principe central : **le code devient dérivé de la spec ; la spec devient le contrat.** (Inversion par rapport à l'approche classique où le code est la source de vérité et la doc devient vite obsolète.)
- Ce qui dérive de la spec : code source, tests, tâches, documentation. Un changement de spec propage un changement dans tout ce qui en dépend.

### Spec vs ticket Jira vs PRD

| Artefact | Forme | Horizon temporel |
|---|---|---|
| PRD | Livrable formel définissant ce que le produit *sera* | Instantané — écrit une fois au lancement |
| Ticket Jira | Unité de travail scopée pour le sprint | Instantané — figé dès l'approbation QA |
| Spec | Description vivante de ce que le produit *fait et doit faire* actuellement | Continu — mis à jour à chaque changement d'exigence |

- Les specs ne remplacent pas forcément Jira : par défaut elles coexistent (Jira = suivi de tâches/sprints/reporting ; spec = enregistrement exhaustif du comportement).
- Certaines équipes abandonnent totalement Jira une fois que les specs deviennent la surface d'alignement principale (y compris les PM).

### Specs vs documentation technique

- Spec produit = **quoi et pourquoi** (critères d'acceptation, workflows utilisateurs, contraintes métier, non-goals) — lisible par un non-technicien.
- Documentation technique = **comment** (architecture, contrats d'API, modèles de données, déploiement) — vit séparément (`docs/`, ADR, wiki).
- Test pratique : si la spec mentionne un endpoint API, un schéma de base de données ou un choix de framework, elle a dérivé vers le territoire technique.

### Structure du dossier `/specs`

```
/specs
├── README.md          # Index + carte de couverture
├── _template.md        # Template pour nouvelles specs
├── user-authentication.md
├── notifications.md
├── reports/             # Regrouper quand un domaine a plusieurs specs
│   ├── overview.md
│   ├── scheduling.md
│   └── export.md
├── payments/
│   ├── checkout-flow.md
│   └── refunds.md
└── archive/             # Specs remplacées (ne pas supprimer)
    └── old-feature.md
```

Règles pratiques :
- Un fichier spec par **workflow utilisateur**, pas par ticket ni par composant technique.
- Rester sous ~30 critères d'acceptation par spec ; scinder si ça grossit trop.
- Chaque exigence vit dans **une seule** spec (principe MECE : mutuellement exclusif, collectivement exhaustif). Le domaine propriétaire des données l'emporte ; les autres specs y font référence.
- Maintenir une **carte de couverture** dans le README (matrice rôles × workflows) avec des lignes **GAP** explicites pour ce qui manque.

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

## Ce qui fait une bonne spec

- **Pas de doublons** : chaque exigence vit dans une seule spec (principe MECE).
- **Langage clair, testable** : chaque AC doit être assez précis pour qu'un QA écrive un test dessus, sans jargon d'implémentation. Les AC vagues ("doit bien fonctionner") sont à bannir.
- **Pas de détails d'implémentation** : endpoint API, schéma BD, choix de framework → à déplacer vers un TDD ou ADR.
- **Les questions ouvertes sont une qualité, pas un défaut** : une spec sans questions ouvertes n'a probablement pas été confrontée à la réalité.
- Une spec correcte à 70% et mise à jour chaque semaine bat une spec correcte à 95% qui devient obsolète en deux mois. Itérer.

## Specs et gestion de projet

Deux modèles valables, selon l'équipe :

| Facteur | Specs + Jira | Specs + dossier `/tasks` |
|---|---|---|
| Idéal quand | L'organisation a besoin de Jira pour reporting/audit/time tracking | Petite/moyenne équipe qui optimise la vitesse |
| Exigences | `/specs` (source de vérité) | `/specs` (source de vérité) |
| Suivi de tâches | Epics/stories Jira | Dossier `/tasks` de fichiers Markdown |
| Piste d'audit | Historique Jira + Git | Historique Git + revues de PR |

- La plupart des projets d'entreprise combinent Specs + Jira, chaque outil faisant ce qu'il fait de mieux.
- Une skill de synchronisation Jira peut pousser les critères d'acceptation des specs vers Jira comme epics/stories.

## Mise en pratique

**Règle unique du workflow quotidien : toujours mettre à jour la spec avant d'écrire du code.**

Boucle en 4 étapes :
1. **Les exigences arrivent** (peu importe le canal : appel, ticket, email, transcript).
2. **Le développeur (ou le PM) met à jour la spec**, avec l'aide de l'IA pour structurer l'input brut selon le template.
3. **Le PM relit** le changement de spec (diff de PR ou aperçu Markdown). Le diff *est* le contrat.
4. **Le développeur implémente avec l'IA**, en la pointant vers la spec mise à jour et le `git diff`.

### Aller plus loin : la commande `/spec`

Chez Tecknoworks (>15 équipes de dev, 5-6 utilisant SDD), une seule commande slash `/spec` route vers trois skills spécialisées selon l'intention exprimée en langage naturel :

1. **Spec Manager Skill** — bootstrap, création, mise à jour, revue, archivage des specs. Applique les conventions (template, nommage, MECE). Le mode le plus délicat est le **bootstrap depuis un document technique** : l'IA a tendance à reproduire des détails techniques verbatim (produisant des specs qui ressemblent à des TDD repackagés). Contre-mesure : une étape d'**abstraction ascendante** — pour chaque énoncé technique, se demander "qu'est-ce que l'utilisateur essaie d'accomplir ?" et écrire cela à la place. Test en 3 questions pour savoir si quelque chose relève d'une spec produit :
   1. Un utilisateur dépend-il du résultat ?
   2. Peut-on le décrire sans protocole ni implémentation ?
   3. Un stakeholder non-technique aurait-il besoin de le valider ?

2. **Spec Implementer Skill** — transforme les changements de spec en code fonctionnel. Boucle : charger la spec complète → détecter les changements via `git diff` → explorer le code pour les patterns existants → planifier → implémenter incrémentalement → vérifier chaque AC avant de commit. Règle clé : **ne jamais dévier silencieusement de la spec** — en cas de conflit, le signaler comme "Risk & Open Question" pour décision humaine plutôt que de deviner.

3. **Jira Sync Skill** (optionnelle) — 3 modes : Specs → Jira (push des AC en stories), Jira → Specs (bootstrap depuis un backlog existant), et **Drift Check** (rapport d'écart entre les deux). Règles anti-échec : ne jamais créer de doublons, ne jamais écraser les métadonnées Jira (assigné, sprint, statut, points), ne jamais réécrire silencieusement le texte d'une story.

### Exemple de bout en bout (`/spec`)

Cas illustratif : file de revue de factures (Maya en AP re-saisit 80-120 PDF/jour, approbation double pour >5000$ par Tariq, intégration ERP sous 24h).
1. `/spec generate from these requirements: [...]` → crée `/specs/invoice-review.md` avec Problem, Users, Goals, Non-Goals, AC, Constraints, Open Questions.
2. Relecture/validation développeur + PM via diff de PR.
3. `/spec implement` → génère le code (service d'extraction, UI de revue, pipeline de confiance, approbation à deux niveaux, sync ERP...), vérifiant chaque AC.
4. `/spec sync to Jira` (optionnel) → pousse la spec en epic + 8 stories, labellisées pour traçabilité.

## Au-delà du code

Les gains apportés par l'IA au code s'appliquent à tout ce qui dépend de la spec.

### Génération de cas de test QA

- Les critères d'acceptation étant déjà structurés dans la spec, l'IA génère les cas de test (scénarios Given/When/Then) en quelques secondes, y compris des cas limites oubliés.
- Le rôle du QA passe de la **rédaction** à la **validation, l'expansion et l'exécution** des tests.
- Si les cas de test sont versionnés avec la spec, ils restent synchronisés avec les exigences — plus de dérive.

### Gestion des tâches avec un dossier `/tasks`

- Même logique que pour les specs : un dossier `/tasks` de fichiers Markdown versionnés aux côtés de `/specs` et du code.
- Un fichier de tâches par fonctionnalité/domaine, chaque entrée référence un AC ID, avec statut (Not Started / In Progress / Done) et questions ouvertes inline.
- Avantages : un seul modèle mental (tout est Markdown/diffable), pas de dérive (lien direct AC ↔ tâche), revue sans friction (spec + tâches + implémentation dans un seul diff de PR).
- Pour les organisations ayant besoin de Jira (reporting, audit, compliance), ce pattern ne le remplace pas.

## Par où commencer

Message clé : **arrêtez de jeter vos prompts.** Le prompt *est* votre spec — capturez-le une fois, versionnez-le, laissez l'IA régénérer le code au fil de l'évolution de la spec.

Plan concret pour la semaine :
1. Choisir une petite fonctionnalité (nouvelle ou en cours de changement actif).
2. Écrire ou bootstrapper sa spec avec le template (workflow utilisateur, AC, contraintes, non-goals).
3. Obtenir la validation du PM — le diff est le contrat.
4. Pointer l'IA vers la spec pour l'implémentation (nouvelle fonctionnalité : génération directe ; fonctionnalité existante : mettre à jour la spec d'abord, puis implémenter à partir du diff).
5. Pour chaque nouveau changement, toujours mettre à jour la spec en premier.

---

## Documents sources

- **Spec-Driven Development: A Practical Guide for AI-Accelerated Teams** — Evgeni Rusev, Medium, 10 mai 2026. (Traité le 2026-07-17, déplacé vers `inputs/done/`)
