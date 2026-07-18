## Les 10 piliers du SDD à l'ère du codage par IA

Citation d'ouverture qui résume la posture : *"If the spec is right, the code will be right. If the code is wrong, fix the spec first."* Les agents IA (Cursor, Claude Code, GitHub Copilot...) excellent à exécuter des instructions claires mais échouent quand ils doivent deviner l'intention — d'où l'exigence renforcée de rigueur sur la spec elle-même.

Dix pratiques concrètes formant un référentiel (certaines recoupent des principes déjà vus plus haut, ici synthétisés sous un autre angle) :

1. **Non-Goals explicites** *(cf. Template minimal de spec)* — lister ce qu'on ne construit pas prévient le scope creep, aussi bien humain qu'IA (sur-ingénierie, dépendances inutiles).
2. **Priorité à la revue humaine — règle des 5 minutes** — une spec doit être relisible par un humain en moins de 5 minutes. Si le lecteur se met à "survoler" en se disant "l'IA a probablement raison", la fonctionnalité est trop grosse : il faut décomposer jusqu'à ce que chaque ligne soit vérifiable à l'œil humain. La compréhension humaine reste le garde-fou contre les hallucinations de l'IA.
3. **"Plan Mode" avant "Act Mode"** — exploiter les modes Plan/Architect intégrés aux outils IA modernes : l'IA rédige d'abord un brouillon de l'approche technique dans le fichier spec, un humain le relit (défauts architecturaux, risques de sécurité, alignement avec la tech stack), et la génération de code n'est autorisée qu'après validation. Cette séparation des phases capture les erreurs conceptuelles avant qu'elles ne se cristallisent en code.
4. **"Project Constitution"** *(cf. Un modèle en couches, ci-dessous)* — fichier de règles globales (`.cursorrules`, `constitution.md`) que chaque session IA doit lire en premier : standards de code, exigences de tests, patterns de gestion d'erreurs, conventions d'architecture. Crée une "mémoire organisationnelle" que l'agent assimile avant d'agir, réduisant les divergences entre sessions.
5. **Décomposition en "Atomic Slices"** — appliquer le framework **INVEST** (Independent, Negotiable, Valuable, Estimable, Small, Testable) : remplacer une spec massive ("User Dashboard") par plusieurs specs distinctes ("User Profile Header", "Activity Feed API", "Sidebar Navigation"). Bénéfices : meilleure tenue dans la fenêtre de contexte de l'IA, moins d'hallucinations dues à la saturation contextuelle, testabilité indépendante par tranche.
6. **Modèle "System-First"** — abandonner les vagues user stories ("En tant qu'utilisateur, je veux...") au profit d'une organisation autour des réalités systémiques : **Data** (quelles entités gère-t-on ?), **Capabilities** (que peut réellement faire le système ?), **Events** (qu'est-ce qui déclenche un changement d'état ?), **Constraints** (quelles limites incontournables ?). Réduit l'ambiguïté en décrivant le "quoi" technique plutôt que le "pourquoi" émotionnel.
7. **Alignement spec-code — zéro code ombragé** — ne jamais corriger le code directement sans mettre à jour la spec. Scénario à éviter : un hotfix appliqué au code sans toucher la spec ; la session IA suivante "corrige" le code pour revenir à la version obsolète décrite par la spec. Chaque hotfix exige une synchronisation immédiate spec-code.
8. **Outils de "Living Documentation"** — specs exécutables (OpenAPI/Swagger pour les APIs, Zod pour la validation de schémas) que l'IA peut exploiter directement pour générer types et logique de validation. Garantit l'alignement implémentation-design par fusion entre spécification et validation.
9. **"Quality Gates"** — aller au-delà de "le code compile" : vérifier la satisfaction des critères d'acceptation à trois moments — **pré-implémentation** (revue de la spec), **mid-implémentation** (test contre les AC), **post-implémentation** (scan par un agent "Cleanup" pour les améliorations de style). Chaque gate est une occasion de resynchroniser réalité et intention.
10. **Le problème du "Lost in the Middle"** — les modèles IA perdent les détails dans les documents très longs. Contre-mesure : la **délégation à des sous-agents** — fragmenter la spec principale en fichiers de tâches plus petits, assigner chaque fragment à des sessions d'agent séparées, maintenir le contexte focalisé. Prévient l'oubli des premières exigences à mesure que le document s'allonge.

### Synthèse

Trois principes sous-jacents traversent les dix piliers :
- **Clarté** : les specs doivent être humainement compréhensibles (règle des 5 minutes).
- **Atomicité** : les tâches doivent être décomposées (atomic slices, délégation à des sous-agents).
- **Synchronisation** : code et spec doivent rester alignés en permanence (zéro code ombragé).

Ces pratiques transforment les agents IA de "boîtes noires imprévisibles" en "exécuteurs fiables d'instructions bien articulées".

