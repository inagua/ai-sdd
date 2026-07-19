### Don Cheli (doncheli/don-cheli-sdd)
- Présenté comme la référence pour les environnements d'entreprise régulés et à haute exigence de sécurité.
- Plus de 88 commandes, 51 compétences (skills), support de 15 modèles de raisonnement distincts.
- Traite le TDD non comme une suggestion mais comme une "loi de fer incontournable".
- Différenciateur principal : **6 portes de qualité strictes** obligatoires avant fusion dans le projet principal, incluant un audit de sécurité OWASP Top 10 intégré.
- Pratique de **"débat multi-rôles adversarial"** : force des sous-agents PM, Architecte et QA à critiquer le plan avant validation.
- 4 modèles d'estimation d'effort distincts (dont COCOMO et Planning Poker AI) pour prédire la portée d'une fonctionnalité avant le codage.
- **Détail du mécanisme de porte TDD (Wasowski, avril 2026)** : porte programmatique — un orchestrateur TypeScript bloque la fusion si la couverture de test descend sous 85 %, à la différence du HARD-GATE de Superpowers qui repose sur une phrase de blocage dans le prompt. Chiffre de commandes légèrement différent selon la source : "93+" ici contre 88 déjà documentées — probable évolution du projet entre les deux instantanés plutôt qu'une contradiction. Classé Spec-First (niveau 1) dans la taxonomie à trois niveaux de Piskala (2026), malgré son fonctionnement TDD obligatoire proche de celui de MUSUBI (niveau 2).

