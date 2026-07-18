### Kiro Specs — Best Practices (documentation officielle AWS)

- **Auteur / date** : AWS / équipe Kiro, documentation officielle (kiro.dev), date de dernière mise à jour non indiquée.
- **Lien** : https://kiro.dev/docs/specs/best-practices/ (complété par https://kiro.dev/docs/specs/ pour la structure générale)
- **Résumé** : Documentation officielle des bonnes pratiques pour les specs Kiro — distinction Feature Specs / Bugfix Specs, choix figé entre workflow Requirements-First et Design-First, structure en trois fichiers (`requirements.md`, `design.md`, `tasks.md`), exécution parallélisée des tâches indépendantes par "vagues", boucle d'itération outillée (Refine, Sync Files).
- **Points positifs** : source primaire officielle, intégralement accessible ; révèle un mécanisme non documenté ailleurs dans le corpus (parallélisation des tâches par vagues de dépendances) ; précise utilement le format EARS appliqué spécifiquement aux bugfix (`SHALL CONTINUE TO`).
- **Points négatifs** : documentation orientée procédure plutôt que pédagogie — aucun exemple concret de requirements/design/tasks fourni malgré le titre "best practices" ; pas d'indication sur la granularité recommandée des tâches ni sur la taille idéale d'une spec ; le concept de "steering"/memory bank (mentionné par Böckeler) n'apparaît pas sur ces pages, seulement dans une source secondaire.
- *(Traité le 2026-07-18)*

