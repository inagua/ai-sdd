### Kiro (AWS)
- IDE piloté par l'IA (fork de VS Code / Code OSS) qui place le SDD au centre de l'expérience, plutôt que de l'ajouter comme option.
- Workflow en 3 documents Markdown séquentiels : **Requirements → Design → Tasks**. Les critères d'acceptation des requirements suivent le format EARS (*Easy Approach to Requirements Syntax*), présenté comme quasi standard de facto car il se traduit presque 1:1 en cas de test.
- Concept de **"steering"** : une mémoire persistante ("memory bank") de contexte général du projet, distincte des specs propres à chaque tâche.
- Approche jugée la plus légère des trois outils comparés par Böckeler (Kiro / GitHub Spec-Kit / Tessl), mais critiquée pour un formalisme parfois disproportionné (jusqu'à 16 critères d'acceptation générés pour un bug trivial).
- **Deux types de specs** (documentation officielle) : *Feature Specs* (nouvelles capacités) et *Bugfix Specs* (diagnostic systématique et prévention de régression — le format EARS s'y décline en `WHEN [condition] THEN the system SHALL CONTINUE TO [comportement existant]`).
- **Deux workflows au choix pour les Feature Specs**, figé dès la création de la spec (changer d'approche en cours de route impose de recréer une nouvelle spec) : *Requirements-First* (comportement d'abord, architecture libre d'évoluer) ou *Design-First* (quand une architecture existe déjà ou que des contraintes non-fonctionnelles strictes s'imposent — latence, conformité).
- **Exécution parallélisée des tâches** : Kiro analyse les dépendances entre tâches de `tasks.md` et les regroupe en "vagues" ("waves") — les tâches d'une même vague s'exécutent en parallèle, les vagues s'enchaînent séquentiellement, ce qui réduit le temps d'exécution total.
- Boucle d'itération outillée : mise à jour de `requirements.md`, puis action **Refine** dans `design.md`, puis **Sync Files** pour propager la cohérence jusqu'à `tasks.md`.

