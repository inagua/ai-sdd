## AI-DLC : le cycle de vie de développement piloté par l'IA (AWS)

Contrairement aux frameworks précédents (nés d'une pratique individuelle ou d'un article de blog), l'**AI-Driven Development Life Cycle (AI-DLC)** est une méthodologie officielle d'AWS, publiée le 31 juillet 2025 par Raja SP (Principal Solutions Architect) sur le blog AWS DevOps & Developer Productivity, puis présentée à re:Invent 2025 (session DVT214, avec Anupam Mishra). Elle propose un remplacement complet du cycle de vie logiciel traditionnel plutôt qu'un simple ajout de spec au processus existant — l'article de Dhaval Thakur en offre une vulgarisation grand public.

- Thèse : le SDLC traditionnel est *"lent, rigide et plein de longues réunions"*, avec des rôles humains séquentiels (analystes métier, chefs de projet, développeurs, testeurs) qui se passent le relais. *"AI-DLC throws that old playbook out the window."*
- Deux dimensions fondatrices : **exécution pilotée par l'IA avec supervision humaine** (l'IA élabore les plans et demande des clarifications, l'humain tranche les décisions critiques) et **collaboration d'équipe dynamique** (l'équipe se réunit en temps réel pendant que l'IA gère les tâches routinières).
- Principe central : *"l'IA élabore un plan, pose des questions de clarification pour obtenir du contexte, et n'implémente les solutions qu'après validation humaine."* — résumé par la formule "AI proposes, human approves".

### Les trois phases

1. **Inception — "Mob Elaboration"** : l'IA transforme l'intention métier en exigences, user stories et unités de travail détaillées ; toute l'équipe valide collectivement les questions et propositions de l'IA en temps réel.
2. **Construction — "Mob Construction"** : à partir du contexte validé en Inception, l'IA propose architecture logique, modèles de domaine, code et tests ; l'équipe apporte des clarifications en temps réel sur les décisions techniques et architecturales.
3. **Operations** : l'IA applique le contexte accumulé pour gérer l'infrastructure as code et les déploiements, sous supervision de l'équipe.

### Vocabulaire et rituels revisités

- Les **sprints** sont remplacés par des **"bolts"** — cycles de travail plus courts et plus intenses, mesurés en heures ou en jours plutôt qu'en semaines.
- Les **epics** sont remplacés par des **"Units of Work"**.
- Les rituels classiques (mob elaboration, mob construction) reprennent l'esprit du mob programming agile, mais appliqué à la collaboration humain-IA plutôt qu'humain-humain.

### Diffusion et résultats revendiqués

- Règles de workflow open-sourcées en novembre 2025 (dépôt `awslabs/aidlc-workflows`), utilisables comme "steering rules" pour des agents de codage IA.
- Gains de productivité revendiqués : 3-10x en général, jusqu'à 10-15x sur certains engagements clients selon AWS (ex. Wipro : environ trois mois de travail planifié compressés en une vingtaine d'heures) — chiffres présentés par AWS, non vérifiés indépendamment.

