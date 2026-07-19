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

### Le SDD et le "triangle de fer" (scope/coût/temps)

Angle critique et anecdotique (codetodeploy, 4 juin 2026) sur un risque symétrique à ceux déjà documentés ailleurs dans ce corpus (spec theater, sur-spécification) : le SDD peut retarder plutôt qu'accélérer un projet quand la spec détaillée se substitue à la clarification de l'intention.

- Anecdote de l'auteur, présentée avec autodérision : cinq personnes ont passé trois mois à rédiger des spécifications détaillées sans que personne ne puisse répondre à la question *"pourquoi construit-on ça ?"*. Une fois l'intention clarifiée, les specs existantes ont été jetées intégralement — *"not edited. Gone."* — et le projet réellement nécessaire s'est réduit à environ dix jours de travail.
- Lecture proposée du **triangle de fer classique** (scope, coût, temps — les trois contraintes traditionnelles arbitrées en gestion de projet) : un excès de documentation technique sur le *comment* peut retarder la découverte du *pourquoi*, gonflant artificiellement les trois sommets du triangle simultanément plutôt que de les arbitrer.
- Recoupe directement, sous un angle différent (gestion de projet plutôt qu'ingénierie), les mises en garde contre la sur-spécification déjà documentées dans ce corpus (anti-patterns de Wasowski, `Non-Goals` du template minimal de spec) — la spec elle-même n'est jamais la garantie de valeur ; clarifier l'intention en amont reste la vérification préalable qu'aucun formalisme ne remplace.

