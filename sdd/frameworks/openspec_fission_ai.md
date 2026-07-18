### OpenSpec (Fission-AI)
- Outil de spec-first **API** (spécification OpenAPI comme source de vérité), pensé pour s'intégrer à Claude Code, développé par Fission-AI.
- 5 commandes : `new`, `explore`, `ff` (fast-forward), `apply`, `archive`.
- Caractérisation complémentaire par MarkTechPost (mai 2026) : outil orienté **brownfield**, fonctionnant par "propositions" avec pistes d'audit explicites et marqueurs delta (`ADDED`/`MODIFIED`) pour tracer les changements ; limite signalée — les documents restent statiques et peuvent dériver du code réel dans le temps. *(Cette description, centrée sur le changement incrémental de specs existantes, complète sans le contredire le positionnement "spec-first API" documenté depuis l'article Fission-AI original, mais l'angle est sensiblement différent — à recouper si un article dédié à OpenSpec plus récent est traité.)*
- *(Détails complets : section "Spec-first API" plus bas.)*

