### Ralph Copilot (Papalini)

- Implémente le pattern "Ralph Wiggum" popularisé par Geoffrey Huntley (2025) : boucle autonome minimaliste. L'intégralité du framework tient en quatre fichiers Markdown d'agents, utilisant le système de fichiers et Git comme unique stockage d'état.
- **Quatre rôles** : RalphPlanner (traduit les exigences, génère `PRD.md` et initialise `PROGRESS.md`), RalphCoordinator (orchestre le workflow, distribue les tâches), RalphExecutor (implémente, met à jour la progression, exécute un commit Git atomique), RalphReviewer (assurance qualité, verdict PASS/FAIL avec instructions de correction).
- **Innovation signature : commit atomique par itération** — en détruisant la fenêtre de contexte après chaque commit Git, l'agent reste indéfiniment dans la "zone intelligente", empêchant mathématiquement la compaction de contexte sans infrastructure au-delà du système de fichiers.
- Positionnement : autonomie complète ("walk-away") obtenue par des primitives filesystem légères plutôt qu'une machine à états lourde — démontre qu'il existe deux voies viables vers l'autonomie (infrastructure lourde type GSD-2, ou boucle shell minimaliste).
