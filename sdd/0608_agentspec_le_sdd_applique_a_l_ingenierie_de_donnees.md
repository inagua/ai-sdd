## AgentSpec : le SDD appliqué à l'ingénierie de données

Les frameworks vus jusqu'ici (Spec-Kit, OpenSpec, SDD-Skill) restent généralistes. **AgentSpec**, développé par Luan Moreno Maciel, décline le SDD pour un domaine précis — l'ingénierie de données — en partant d'un principe de répartition des rôles : l'humain reste responsable du **quoi** et du **pourquoi** (la spec), l'agent IA du **comment** (l'implémentation), à l'intérieur d'un cadre volontairement plus contraint que les outils open-source généralistes (Spec-Kit, OpenSpec, bmad-method), cités par l'auteur comme les alternatives qu'il a écartées au profit d'une solution "haute confiance" pour des pipelines de données en production.

### AgentSpec : architecture

- **58 agents spécialisés**, répartis en **8 catégories** (couvrant a minima : ingestion, modélisation, orchestration, qualité de données, gouvernance, observabilité, plateforme, revue).
- **31 commandes slash** pour piloter le workflow de bout en bout.
- Un nombre de **skills** dont les sources divergent légèrement : 19 selon la documentation publique du dépôt GitHub (v3.2.0), 5 selon l'article personnel de Lorenzo Uriel (juin 2026) — écart non résolu, possiblement lié à des versions différentes de l'outil ou à une définition différente de ce que compte comme "skill".
- Un nombre de **domaines de base de connaissance (KB)** également légèrement divergent : 24 selon le dépôt GitHub, 23 selon l'article de Uriel.
- Positionnement revendiqué : offrir *"la plus grande confiance"* pour les pipelines de données assistés par IA, par opposition à une génération de code non vérifiée.
- Trois alternatives open-source explicitement écartées par l'auteur au profit d'AgentSpec, avec liens vers leurs dépôts : GitHub Spec-Kit, OpenSpec (Fission-AI), bmad-method.

### Workflow en 5 phases (+ itération) — confirmé par le workflow personnel de l'auteur

1. **Brainstorm** (`/brainstorm`) — phase optionnelle de cadrage libre : clarifier le scope et l'approche, combler les trous de l'architecture ou du PRD ; l'agent pose des questions pour préciser la demande ("littéralement une session de brainstorming").
2. **Define** (`/define`) — la phase des exigences : capturer le contexte dont l'IA a besoin, plus les **quality gates** ("quel est le niveau de confiance de l'IA qu'elle peut réellement construire cela ?").
3. **Design** (`/design`) — l'architecture complète sur laquelle l'IA va travailler : structure des dossiers, ce que chaque agent doit construire.
4. **Build** (`/build`) — "là où la magie opère" : l'agent construit tout ce qui a été convenu dans les documents précédents (architecture + code) ; l'auteur insiste : il faut prendre le temps dans les phases précédentes, lire/modifier/mettre à jour les documents jusqu'à ce qu'ils disent exactement ce qui est voulu, *avant* de lancer le Build.
5. **Ship** (`/ship`) — la phase de déploiement (ex. gestion automatique du déploiement AWS si le CLI est configuré, IaC ou CLI direct selon ce qui a été défini dans les documents).
6. **Iterate** (`/iterate`) — boucle de retour : si le PRD change ou qu'un trou est repéré pendant le Build, `/iterate` évalue/critique le code, la doc et la performance existants, puis ré-exécute automatiquement les phases Build et Ship.

Chaque phase produit un artefact Markdown nommé et versionné : `BRAINSTORM_*.md`, `DEFINE_*.md`, `DESIGN_*.md`, puis en sortie de Build des fichiers de code, un `BUILD_REPORT_*.md` et des `EXECUTION_LOGS_*.md`, et en sortie de Ship une archive plus un recueil de "leçons apprises". Citation de l'auteur sur l'intérêt de cette approche : *"vous avez toujours des artefacts vivants. Votre documentation et vos accords ne deviennent jamais obsolètes, et restent faciles à retrouver."*

Chaque phase est verrouillée par une **porte de sortie (exit gate)** : on ne passe à la phase suivante qu'après validation explicite des critères de la phase courante — mécanisme proche des Acceptance Criteria vus dans les articles précédents, mais appliqué phase par phase plutôt qu'une seule fois en fin de spec.

### Cadre cognitif des agents

AgentSpec impose à ses agents un **"contrat cognitif"** commun en quatre principes (confirmé texto par l'article de Uriel) :

- **KB-first** : vérifier la base de connaissance locale avant de chercher des sources externes — logique anti-hallucination.
- **Confidence-scored** : calculer un niveau de confiance à partir des preuves récupérées plutôt que de l'auto-affirmer.
- **Escalation-aware** : transmettre la main à un autre agent quand la tâche sort du domaine de compétence.
- **Quality-gated** : exécuter une checklist de pré-vol avant de répondre.

Un agent "router" (toujours chargé) associe chaque tâche à l'agent spécialiste correspondant ; en cas de confiance insuffisante, il escalade vers un agent de palier de confiance supérieur ; certains agents (niveau "T3" uniquement) disposent en plus d'une validation MCP en temps réel contre une instance/documentation vivante, au-delà de la simple base de connaissance statique.

### Personnalisation via Context7 MCP

- L'auteur documente explicitement comment étendre AgentSpec au-delà de ses domaines packagés : construire son propre agent avec le **Context7 MCP**, en suivant la même architecture que celle utilisée nativement par AgentSpec (exemple donné : un agent spécialisé C#, avec sa base de connaissance pointée vers Context7 pour toujours puiser une documentation à jour plutôt que de deviner).
- Positionnement des deux sources de vérité en cas de mise à jour : la base de connaissance locale reste la source **primaire**, Context7 MCP sert de source **secondaire** de vérification.

### Intégration Claude Code

- Installation via un marketplace de plugins Claude Code (commandes d'installation dédiées, dans la logique des plugins déjà vus pour SDD-Skill).
- Possibilité de **surcharge locale** : un agent peut être redéfini au niveau du projet via un fichier `.claude/agents/<catégorie>/<nom-agent>.md`, permettant d'adapter un agent générique du framework aux spécificités d'un projet sans forker l'ensemble du système.

### Ce que ça change concrètement

- La séparation stricte quoi/pourquoi (humain) vs comment (IA) rend explicite une frontière que les frameworks généralistes laissent souvent implicite.
- Le cadre KB-first + Confidence-scored fonctionne comme un garde-fou anti-hallucination spécifique aux contextes où l'erreur de données a un coût élevé (conformité, reporting, decision-making).
- L'auto-délégation entre agents (via l'aspect Escalation-aware) et les exit gates quantifiées par phase rapprochent AgentSpec d'un pipeline CI/CD appliqué au raisonnement des agents eux-mêmes, plutôt que d'une simple checklist de spec.
- Le témoignage personnel de l'auteur confirme un bénéfice pragmatique rarement mis en avant ailleurs dans le corpus : la disparition de la documentation obsolète, non par discipline d'équipe, mais parce que les artefacts de chaque phase sont physiquement générés et retrouvables — recoupe directement la sous-section "Documentation automatisée : la spec comme source de vérité (Wasowski)" plus haut dans ce document.

