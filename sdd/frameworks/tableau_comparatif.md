### Tableau comparatif

| Framework | Créateur | Périmètre | Compatibilité agents | Workflow | Idéal pour |
|---|---|---|---|---|---|
| GitHub Spec-Kit | GitHub / Microsoft | Généraliste | 30+ agents (Copilot, Claude Code, Cursor...) | Constitution → Specify → Plan → Tasks → Implement | Socle méthodologique standard, adoption large ; niveau réel plutôt spec-first malgré l'ambition spec-anchored (Böckeler) |
| Kiro | AWS | Généraliste, intégré à un IDE dédié | IDE propre (fork VS Code) | Requirements (EARS) → Design → Tasks | Onboarding léger au SDD, équipes cherchant un IDE "tout-en-un" ; niveau spec-first |
| Tessl | Tessl | Généraliste | CLI doublant de serveur MCP | Spec → génération de code non éditable | Équipes voulant viser le niveau spec-as-source ; encore en beta privée |
| SDD-Skill | Spillwave Solutions | Généraliste (bâti sur Spec-Kit) | 14+ agents | Greenfield (6 étapes) / Brownfield (7 étapes) | Onboarding progressif au SDD, projets existants |
| OpenSpec | Fission-AI | API (contrat OpenAPI) | Pensé pour Claude Code | new → explore → ff → apply → archive | APIs à consommateurs multiples, stabilité de contrat |
| AgentSpec | Luan Moreno Maciel | Ingénierie de données | Claude Code (plugin) | Brainstorm → Define → Design → Build → Ship → Iterate | Pipelines de données complexes, équipes data |
| SAGE | Gustavo Barbosa | Généraliste, multi-plateforme (mobile/backend) | Claude, Cursor, Copilot, ChatGPT | Spec → Assert → Generate → Export | Équipes multi-disciplines (mobile/iOS/backend/QA/PM) sans outil dédié à installer |
| Runbook de transition (Wasowski) | Jaroslaw Wasowski | Conduite du changement, pas un outil technique | Agnostique | Diagnostic → Sélection outil → Bootcamp EARS → Pilote → Doc vivante → Porte CI/CD → Mise à l'échelle (6-8 semaines) | Équipes en transition vers le SDD à grande échelle |
| AI-DLC | AWS (Raja SP) | Cycle de vie logiciel complet | Agents de codage IA via steering rules open-source | Inception (Mob Elaboration) → Construction (Mob Construction) → Operations | Organisations voulant remplacer le SDLC/agile classique par un cycle piloté par l'IA |
| bmad-method | Communauté open-source | Généraliste, orchestration multi-agents | Cross-plateforme, sans lock-in vendor | 12+ agents spécialisés par rôle SDLC | Organisations pouvant absorber la complexité d'une orchestration multi-agents |
| GSD | Communauté open-source | Généraliste, léger (meta-prompting) | Model-agnostique | Parallélisation d'agents, contexte 200K tokens | Équipes voulant un framework jeune et flexible, au prix d'une stabilité moindre |
| Augment Code | Augment | Moteur contextuel (pas un rédacteur de specs) | S'intègre à d'autres outils | — (complémentaire, pas de workflow de spec propre) | Grandes bases de code multi-services (400k+ fichiers) |
| Cursor (Plan Mode) | Cursor | Fonctionnalité d'éditeur, pas un framework autonome | Intégré à l'éditeur Cursor | Plan (revue) → Implement | Équipes déjà sur Cursor voulant une revue de plan avant génération, sans spec vivante |
| Constitution + couches | Pattern (Santhoopa Jayawardhana) | Généraliste, léger | Agnostique (Markdown) | Plan → Implement → Verify | Petits projets, prototypage discipliné |
| `/spec` (Tecknoworks) | Interne (Evgeni Rusev) | Généraliste, produit | Agnostique | Manager → Implementer → Jira Sync | Grandes organisations avec Jira existant |
| Moteur de sync Specs↔PM | Pattern (Kishan) | Intégration outillage (Jira/ADO), pas un framework d'écriture de spec | Agnostique | Trigger repo→PM / PM→repo + dry-run PR | Organisations à forte exigence d'audit/traçabilité déjà équipées de Jira/ADO |
| Superpowers | Jesse Vincent / Prime Radiant | Généraliste, orchestration de sous-agents | Agnostique (219k+ ⭐ GitHub) | Socratic Brainstorming → Worktrees isolés → Planning → Subagent-Driven Dev → TDD → Code Review → Branch Completion | Équipes à haute vélocité cherchant des itérations parallélisées |
| Don Cheli | doncheli (communauté) | Généraliste, entreprise régulée/haute sécurité | 15 modèles de raisonnement, 88+ commandes | 6 portes de qualité strictes (OWASP incl.) | Entreprises fortement régulées avec builds complexes |
| MUSUBIX | nahisaho (communauté) | Neuro-symbolique (LLM + Knowledge Graph) | Agnostique | Vérification par contraintes symboliques (OWL 2 RL) avant génération | Systèmes critiques pour la sécurité et réseaux mission-critique |
| cc-sdd | gotalab | Généraliste, minimaliste, multi-IDE | Claude Code, Cursor, Windsurf, Copilot... | `/kiro-discovery` → requirements → design → tasks | Équipes distribuées utilisant des outils IA hétérogènes |
| JDS | Josip Musa | Généraliste, adaptation de Superpowers | GitHub Copilot | think → plan → execute | Environnements de travail GitHub Copilot |

