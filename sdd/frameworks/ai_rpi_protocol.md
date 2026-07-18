### AI-RPI Protocol (Papalini)

- Protocole de gouvernance de dépôt natif (Research, Plan, Implement) : 15 sous-agents, 12 skills, 23 règles comportementales nommées, 21 gabarits d'artefacts, structurés en trois phases (Research → Plan → Implement, chacune en sous-phases).
- Classification de confirmation à quatre niveaux pour toute action destructrice : `[NC]` sans confirmation, `[N]` notification, `[RC]` confirmation requise, `[NA]` jamais automatique.
- Mémoire structurée sans base de données : `decisions.md`, `lessons.md`, `research-cache.md`, `session-state.md`, `metrics-log.md`, chargés comme contexte persistant à chaque session.
- **Innovation signature : cérémonie adaptative** — trois niveaux de protocole (ultra-léger, léger, complet) qui dimensionnent la charge documentaire au risque de la tâche, plus un système de chargement de contexte progressif à 8 couches qui applique des budgets de tokens souples pour limiter le context rot.
- Fait notable sur l'architecture des agents : 6 de ses 15 sous-agents sont dédiés exclusivement à la revue de code spécialisée (architecture, conventions, documentation, patterns, sécurité, qualité des tests) — reflet du constat empirique que la revue est le moment où les LLM commettent le plus d'erreurs catastrophiques en s'auto-évaluant.
- Fonctionnalité secondaire : conditionnement de sortie par rôle — le même travail est reformaté différemment pour ingénieurs, tech leads, PM et parties prenantes.
