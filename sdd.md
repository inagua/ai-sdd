# Spec-Driven Development (SDD) — Résumé

> Présentation / cours construit itérativement à partir d'articles sélectionnés. Voir la section **Sources** en bas de fichier pour le détail de chaque article traité.

## Table des matières

1. [Timeline](#timeline)
2. [Actors](#actors)
3. [Rôles & Responsabilités](#rôles--responsabilités)
4. [Frameworks](#frameworks)
5. [Gouvernance](#gouvernance)
6. [Pourquoi le Spec-Driven Development](#pourquoi-le-spec-driven-development)
7. [Ce qu'est réellement une spec](#ce-quest-réellement-une-spec)
8. [Ce qui va dans une spec (et ce qui n'y va pas)](#ce-qui-va-dans-une-spec-et-ce-qui-ny-va-pas)
9. [Ce qui fait une bonne spec](#ce-qui-fait-une-bonne-spec)
10. [Les 10 piliers du SDD à l'ère du codage par IA](#les-10-piliers-du-sdd-à-lère-du-codage-par-ia)
11. [Un modèle en couches : Constitution et specs par fonctionnalité](#un-modèle-en-couches--constitution-et-specs-par-fonctionnalité)
12. [Spec-first API : le cas OpenSpec + Claude Code](#spec-first-api--le-cas-openspec--claude-code)
13. [Outils du terrain : GitHub Spec-Kit et SDD-Skill](#outils-du-terrain--github-spec-kit-et-sdd-skill)
14. [AgentSpec : le SDD appliqué à l'ingénierie de données](#agentspec--le-sdd-appliqué-à-lingénierie-de-données)
15. [SAGE : combiner SDD, BDD et Harness Engineering](#sage--combiner-sdd-bdd-et-harness-engineering)
16. [AI-DLC : le cycle de vie de développement piloté par l'IA (AWS)](#ai-dlc--le-cycle-de-vie-de-développement-piloté-par-lia-aws)
17. [Specs et gestion de projet](#specs-et-gestion-de-projet)
18. [Le fossé outillage : synchroniser specs et outils PM](#le-fossé-outillage--synchroniser-specs-et-outils-pm)
19. [Mise en pratique](#mise-en-pratique)
20. [Au-delà du code](#au-delà-du-code)
21. [Par où commencer](#par-où-commencer)
22. [Adopter le SDD en équipe : conduite du changement (6 à 8 semaines)](#adopter-le-sdd-en-équipe--conduite-du-changement-6-à-8-semaines)
23. [Glossaire](#glossaire)
24. [Sources](#sources)

## Timeline

Jalons historiques importants du SDD (les dates de publication des articles traités n'apparaissent plus ici — voir la section **Sources** pour cela) :

| Date | Événement |
|---|---|
| 1997 | L'IRS (fisc américain) admet publiquement l'échec de son programme **Tax Systems Modernization** (lancé en 1986, basé sur l'approche "Information Engineering") : environ 4 milliards de dollars dépensés sans système utilisable, le projet est abandonné et redémarré à zéro — cité par Wasowski comme premier échec historique du principe "décrire le système comme un modèle et laisser l'outil générer le reste". |
| 2001 | L'OMG (Object Management Group) formalise la **Model-Driven Architecture (MDA)**, deuxième vague historique de la même idée (le modèle comme source de vérité, le code généré automatiquement) — citée par Wasowski comme précédent direct du SDD. |
| 2004 | Première occurrence académique documentée du terme : *"Agile Specification-Driven Development"*, article de Jonathan Ostroff, Richard Paige et David Makalsky présenté à la conférence XP2004. |
| 2016 | Sam Hatoum commence à employer industriellement l'expression "spec-driven development" — sans en revendiquer l'invention, le terme existant déjà académiquement depuis 2004. |
| 2020 | Sam Hatoum achète le nom de domaine specdriven.com. |
| 2025 | Sean Grove donne la conférence *"The New Code"* à l'AI Engineer World's Fair — l'événement le plus souvent cité comme déclencheur de l'adoption grand public du terme par l'industrie de l'IA. |
| 14 juillet 2025 | AWS lance en preview publique **Kiro**, IDE agentique organisé autour du spec-driven development (annoncé par Nikhil Swaminathan et Deepak Singh). |
| 31 juillet 2025 | AWS publie l'**AI-Driven Development Life Cycle (AI-DLC)**, méthodologie AI-native en 3 phases (Inception/Mob Elaboration, Construction/Mob Construction, Operations), sur le blog AWS DevOps & Developer Productivity (Raja SP). |
| 2 septembre 2025 | GitHub annonce **Spec Kit**, toolkit open-source pour le spec-driven development. |
| 14 novembre 2025 | Première release taguée de GitHub Spec Kit (v0.0.81). |
| Novembre 2025 | AWS open-source les règles de workflow AI-DLC (dépôt `awslabs/aidlc-workflows`). |
| 1-5 décembre 2025 | AWS re:Invent 2025 — session dédiée à l'AI-DLC (DVT214, Anupam Mishra et Raja SP), avec des gains de productivité revendiqués de 3-10x (jusqu'à 10-15x sur certains engagements clients, ex. Wipro). |
| Mars 2026 | Kiro devient disponible en accès général (après une phase réservée aux startups). |
| 16 juin 2026 | GitHub Spec Kit atteint la v0.11.0, avec intégration de 30+ agents de codage IA (Copilot, Claude Code, Cursor, Gemini CLI, Codex CLI...). |

Le terme ne connaît pas d'adoption large avant la vague IA de 2025 : sa cristallisation est progressive plutôt que ponctuelle, mais Spec Kit (GitHub) et Kiro (AWS) en restent les deux catalyseurs d'outillage les plus cités.

## Actors

Personnes notables qui façonnent le mouvement SDD, au fil des articles traités et des recherches complémentaires (voir Timeline) :

- **Sam Hatoum** — a commencé à employer industriellement l'expression "spec-driven development" en 2016 et a acquis le nom de domaine specdriven.com en 2020 ; revendique un usage soutenu précoce, pas l'invention du terme.
- **Jonathan Ostroff, Richard Paige, David Makalsky** — auteurs académiques de *"Agile Specification-Driven Development"* (XP2004), la plus ancienne occurrence documentée du terme.
- **Sean Grove** — sa conférence *"The New Code"* (AI Engineer World's Fair, 2025) est la référence la plus citée comme déclencheur de l'adoption grand public du SDD par l'industrie IA.
- **Nikhil Swaminathan et Deepak Singh** (AWS) — ont annoncé Kiro, l'IDE agentique spec-driven d'Amazon, le 14 juillet 2025.
- **Rick Hightower** — architecte Claude certifié par Anthropic, ancien cadre technologique (Apple, Capital One, NFL) ; créateur de SDD-Skill (Spillwave Solutions), compétence d'agent bâtie sur GitHub Spec-Kit *(cf. article "Unlocking AI-Native Development")*.
- **Luan Moreno Maciel** — créateur d'AgentSpec, système spec-driven open-source pour l'ingénierie de données (58 agents spécialisés, 24 domaines de connaissance) *(cf. article "My Workflow with Claude")*.
- **Raja SP** (Principal Solutions Architect, AWS) — auteur du billet fondateur de l'AI-Driven Development Life Cycle (AI-DLC), publié le 31 juillet 2025 sur le blog AWS DevOps & Developer Productivity ; co-présentateur de la session AI-DLC à re:Invent 2025 avec Anupam Mishra *(cf. article "What is the AI-Driven Development Life Cycle")*.

## Rôles & Responsabilités

Impact du SDD, rôle par rôle, tel que documenté dans les articles traités jusqu'ici.

### Product Manager / Product Owner
- Passe de la rédaction de tickets Jira à la **relecture de diffs de spec** — "le diff est le contrat" (Rusev).
- Valide les specs avant implémentation, y compris dans les workflows API-first (revue de conception impliquant systématiquement le produit, cf. OpenSpec).
- Peut piloter la synchronisation Specs → Jira (push des AC en epics/stories) sans dupliquer manuellement le travail (Rusev, Kishan).
- Risque identifié en l'absence de synchronisation outillée : maintien d'un "backlog fantôme" en parallèle des specs (Kishan).
- Dans AI-DLC, l'unité de planification n'est plus l'epic mais la "Unit of Work", produite par l'IA à partir de l'intention métier pendant la phase Inception ("Mob Elaboration") et validée collectivement par l'équipe en temps réel plutôt que rédigée seul en amont (AI-DLC / AWS).

### Développeur
- Doit mettre à jour la spec **avant** d'écrire du code — règle unique du workflow quotidien (Rusev).
- Responsable du principe "zéro code ombragé" : jamais de hotfix sans mise à jour de la spec correspondante (Visrow).
- Dans les workflows Constitution + couches, ne complète que la logique métier ; le scaffolding (DTOs, contrôleurs) est généré depuis la spec (Santhoopa, Rajan Raj).
- Doit signaler les conflits spec/besoin comme "Risk & Open Question" plutôt que de deviner silencieusement (Rusev).
- Rôle redéfini comme "senior navigator" face à l'IA "junior driver" : responsable actif de la vérification plutôt que simple accepteur de suggestions, pour contrer la "vigilance dormante" qui s'installe après plusieurs blocs de code acceptés sans relecture complète (Wasowski).
- Sur des équipes multi-plateformes (iOS/Android/backend), un contrat comportemental partagé (`behavior.md`) évite les réunions de spec dupliquées par plateforme — chaque équipe en extrait ce qui la concerne (scénarios d'erreur pour le backend, comportements UI pour le mobile) (Barbosa).
- Ne doit pas traiter un fichier d'instructions d'agent (`CLAUDE.md`, `AGENTS.md`...) comme de la configuration fiable : ce n'est que du texte injecté au prompt, que le modèle peut ignorer ; un fichier trop chargé (cas documenté à 42 000+ tokens/tour) ou généré automatiquement peut augmenter les coûts de plus de 20 % sans gain d'efficacité par rapport à un fichier minimal écrit à la main (Wasowski).

### QA / Testeur
- Rôle qui bascule de la **rédaction** de cas de test vers leur **validation, expansion et exécution** — les AC déjà structurés permettent à l'IA de générer les scénarios Given/When/Then en quelques secondes (Rusev).
- Dans le modèle "Quality Gates" (Visrow), intervient à trois moments : pré-implémentation (revue de la spec), mid-implémentation (test contre les AC), post-implémentation (scan par un agent "Cleanup").
- Dans SAGE, utilise directement les scénarios Given/When/Then du fichier `behavior.md` comme plans de test, sans traduction intermédiaire depuis une spec produit (Barbosa).

### Architecte
- Le mode "Plan/Architect" des outils IA modernes (Visrow) lui donne un point de contrôle formel avant génération de code : relecture des risques de sécurité, de l'alignement avec la tech stack.
- Dans AgentSpec, une catégorie entière d'agents (8 "Architecte") est dédiée aux schémas et pipelines ; la phase DESIGN produit systématiquement des Architecture Decision Records (ADR).

### Scrum Master / Coach Agile
- Les "replans" délibérés entre phases (Santhoopa) et le tracking automatique de statut des fonctionnalités (Hightower) recoupent directement les rituels de sprint planning/review — le SDD ne remplace pas ces rituels mais leur donne une source de vérité commune plutôt que des tickets qui divergent.
- Doit arbitrer entre le modèle "Specs + Jira" et le modèle "Specs + dossier `/tasks`" selon la maturité et la taille de l'équipe (Rusev).
- Quand la synchronisation specs ↔ outil PM fonctionne, les sprint reviews accélèrent : les mêmes items sont en revue que ceux qui pilotent réellement le code, ce qui simplifie l'animation des rituels (Kishan).
- Dans AI-DLC, le sprint classique est remplacé par le "bolt" — cycle plus court et plus intense, mesuré en heures ou jours ; les rituels "mob elaboration" et "mob construction" reprennent l'esprit du mob programming agile mais appliqué à la collaboration humain-IA plutôt qu'humain-humain (AI-DLC / AWS).

### Ingénieur Data / Data Engineer
- Rôle explicitement pris en charge par un framework dédié : AgentSpec applique le SDD à l'ingénierie de données via 58 agents spécialisés (dbt, Spark, Airflow, Terraform...) et 24 domaines de connaissance, remplaçant l'improvisation "à partir de zéro à chaque pipeline" par une base de connaissance persistante (Uriel / AgentSpec).

### Direction technique / Engineering Manager
- Rôle mis en avant par l'angle "conduite du changement" : porteur de la transition SDD à l'échelle de l'équipe, au-delà de l'adoption individuelle par un développeur (Wasowski).
- Doit gérer une tension spécifique identifiée par l'article : le regard scrutateur de la direction pendant la période de transition peut lui-même contribuer à la baisse de vélocité qu'on cherche à éviter.
- Responsable, avant tout déploiement à grande échelle, de la cartographie de résistance de l'équipe et d'une évaluation de sa maturité/disponibilité ("readiness assessment") (Wasowski).
- Doit composer avec un taux d'échec de transformation élevé (47-85 % selon les études citées) et une baisse de vélocité transitoire "normale" de 15-35 %, en s'appuyant sur un programme pilote plutôt qu'un déploiement big-bang (Wasowski).
- Pilote concrètement le runbook en 7 étapes de Wasowski : diagnostic chiffré des 5 derniers déploiements, sélection d'outil adaptée au profil d'équipe (brownfield → delta spec léger), bootcamp EARS d'une journée, pilote de 2-4 semaines sur une fonctionnalité de complexité moyenne, ancrage de la documentation dans le repo, mise en place d'une porte CI/CD en mode "indicator-first, gate-later", puis mise à l'échelle pilotée par des métriques non-vanité (taux de retouche, taux d'évasion de défauts).
- Doit reconnaître et traverser la courbe de Satir (chute de vélocité en semaine 2-3 suivie d'un rebond) sans céder à la panique ni annuler l'implémentation à quelques jours du redressement — l'échec se joue souvent sur le "moment où le dirigeant perd son sang-froid" plutôt que sur l'outil choisi (Wasowski).
- Face à la résistance des développeurs seniors (perte d'autonomie perçue, identité professionnelle menacée, aversion à la perte), privilégier l'influence par les pairs et la co-écriture plutôt qu'un mandat descendant ; le **pattern champion-sceptique** — inviter le développeur senior le plus sceptique comme "sceptique officiel" — est cité comme le plus efficace (Wasowski).

### DevOps / Ingénieur Plateforme
- Rôle qui apparaît dès que le SDD dépasse la productivité individuelle : construire et maintenir le moteur de synchronisation bidirectionnel specs ↔ outil PM (triggers repo→PM via GitHub Action/pipeline ADO, endpoint webhook persistant PM→repo type Azure Function/Cloudflare Worker) (Kishan).
- Responsable de points de friction spécifiquement "plateforme" : obtention des champs personnalisés nécessitant un accès admin/template côté outil PM, gestion des credentials des deux côtés (PAT, GitHub App, service principal) et de leur rotation/révocation au départ d'un employé (Kishan).
- Dans AgentSpec, recoupe la catégorie d'agents dédiée à l'intégration Claude Code (installation via marketplace de plugins, surcharge locale d'agents par projet) (Uriel / AgentSpec).

### Auditeur / Fonction conformité
- Bénéficiaire direct de la traçabilité exigence → commit lorsque la synchronisation spec/outils PM fonctionne : "une requête plutôt qu'une chasse au trésor" (Kishan).
- Dépend de règles strictes de non-suppression silencieuse (transition vers un statut `Removed` plutôt que suppression physique) pour disposer d'un historique exploitable (Kishan).
- Les questions d'auth/secrets (stockage, rotation, révocation) que pose le moteur de synchronisation sont explicitement anticipées par l'auteur comme des points que "les revues d'entreprise poseront dès le premier jour" (Kishan).

## Frameworks

Panorama des frameworks et outils de SDD rencontrés au fil des articles.

### GitHub Spec-Kit
- Toolkit open-source de GitHub/Microsoft, annoncé le 2 septembre 2025. Workflow en 4 phases (cyclique selon Böckeler) : **Constitution → Specify → Plan → Tasks** (→ Implement).
- Intègre 30+ agents de codage IA (Copilot, Claude Code, Cursor, Gemini CLI, Codex CLI...) depuis la v0.11.0 (16 juin 2026).
- Sert de socle méthodologique à d'autres outils (ex. SDD-Skill s'appuie dessus).
- Distribué comme CLI (`specify`) ; chaque étape du workflow produit un ou plusieurs fichiers Markdown, et l'outil crée une branche Git dédiée par spec.
- Concept central : la **"constitution"** — un fichier Markdown de règles immuables, appliqué à chaque changement dans chaque session, qui devient le contrat persistant entre le développeur et l'agent (recoupe le pattern "Constitution + specs par fonctionnalité" documenté plus bas de manière indépendante). Selon Böckeler (Martin Fowler, oct. 2025), l'outil aspire à l'approche "spec-anchored" mais son fonctionnement par branche par spec le rapproche en pratique plutôt du niveau "spec-first".
- **Version étendue à 7 étapes** décrite par Microsoft (Apoorv Gupta, 10 juin 2026) : Constitution → Specify → **Clarify** (résolution des ambiguïtés) → Plan → Tasks → Implement → **Validate** (vérification du résultat par rapport à la spec). Les deux étapes supplémentaires (Clarify, Validate) n'apparaissent pas dans le workflow en 4-6 étapes décrit par SDD-Skill/Böckeler — signe que le socle Spec-Kit continue d'évoluer et que différentes sources en documentent des versions différentes selon la date de rédaction.
- Décrit par MarkTechPost (mai 2026) comme "l'outil à la communauté la plus adoptée" du panorama SDD, alors à 93 000 étoiles GitHub (v0.8.7) — cohérent avec la croissance observée jusqu'aux 121 000+ étoiles rapportées par la documentation officielle deux mois plus tard (juillet 2026).

### Kiro (AWS)
- IDE piloté par l'IA (fork de VS Code / Code OSS) qui place le SDD au centre de l'expérience, plutôt que de l'ajouter comme option.
- Workflow en 3 documents Markdown séquentiels : **Requirements → Design → Tasks**. Les critères d'acceptation des requirements suivent le format EARS (*Easy Approach to Requirements Syntax*), présenté comme quasi standard de facto car il se traduit presque 1:1 en cas de test.
- Concept de **"steering"** : une mémoire persistante ("memory bank") de contexte général du projet, distincte des specs propres à chaque tâche.
- Approche jugée la plus légère des trois outils comparés par Böckeler (Kiro / GitHub Spec-Kit / Tessl), mais critiquée pour un formalisme parfois disproportionné (jusqu'à 16 critères d'acceptation générés pour un bug trivial).
- **Deux types de specs** (documentation officielle) : *Feature Specs* (nouvelles capacités) et *Bugfix Specs* (diagnostic systématique et prévention de régression — le format EARS s'y décline en `WHEN [condition] THEN the system SHALL CONTINUE TO [comportement existant]`).
- **Deux workflows au choix pour les Feature Specs**, figé dès la création de la spec (changer d'approche en cours de route impose de recréer une nouvelle spec) : *Requirements-First* (comportement d'abord, architecture libre d'évoluer) ou *Design-First* (quand une architecture existe déjà ou que des contraintes non-fonctionnelles strictes s'imposent — latence, conformité).
- **Exécution parallélisée des tâches** : Kiro analyse les dépendances entre tâches de `tasks.md` et les regroupe en "vagues" ("waves") — les tâches d'une même vague s'exécutent en parallèle, les vagues s'enchaînent séquentiellement, ce qui réduit le temps d'exécution total.
- Boucle d'itération outillée : mise à jour de `requirements.md`, puis action **Refine** dans `design.md`, puis **Sync Files** pour propager la cohérence jusqu'à `tasks.md`.

### Tessl Framework
- Outil encore en **beta privée** au moment des sources disponibles (Böckeler, oct. 2025) ; seul des trois outils qu'elle compare à revendiquer explicitement le niveau **"spec-as-source"**.
- Le code généré est marqué comme non modifiable directement par un humain (commentaire type `// GENERATED FROM SPEC — DO NOT EDIT`), avec un mapping 1:1 entre chaque spec et un fichier de code.
- Le CLI double comme serveur MCP.
- Positionnement précisé par MarkTechPost (mai 2026, l'outil ayant visiblement quitté la beta privée entre-temps) : plateforme "d'enablement agentique" combinant méthodologie et **registry ouvert de plus de 10 000 specs** réutilisables ; approche en deux couches jugée moins familière que les frameworks concurrents.
- *(Détails complets sur les trois outils comparés par Böckeler : sous-section "Les limites du 'SDD structuré'" dans "Ce qu'est réellement une spec".)*

### GSD
- Framework de "meta-prompting" léger, jeune (moins de 5 mois d'existence au moment de la source) mais déjà à 61 000 étoiles GitHub.
- Différentiateurs : parallélisation des agents, conception "model-agnostique" (indépendante d'un fournisseur de LLM précis), fenêtres de contexte gérées jusqu'à 200K tokens.
- Limite signalée : projet jeune, stabilité moindre que les frameworks plus établis.

### Augment Code
- Positionné non pas comme un outil qui rédige des specs, mais comme un **moteur contextuel** pour naviguer et raisonner sur de grandes architectures multi-services (revendique la gestion de plus de 400 000 fichiers).
- Chiffre de performance cité : score de 70,6 % sur le benchmark SWE-bench.
- Limite explicite : n'assure pas nativement la rédaction/gestion des specs elles-mêmes — complémentaire à un framework de SDD plutôt que substitut.

### Cursor (Plan Mode)
- Fonctionnalité intégrée à l'éditeur Cursor plutôt qu'un framework de SDD à part entière : un mode de planification permettant de revoir un plan avant le déclenchement de l'implémentation par l'agent.
- Règles de projet portables (fichiers de règles versionnés avec le repo).
- Limite : pas de mécanisme natif de synchronisation "spec vivante" entre la spec et le code au fil du temps, contrairement aux outils spec-as-source.

### SDD-Skill (Spillwave Solutions)
- Compétence d'agent open-source (v2.1.0) bâtie sur GitHub Spec-Kit, packagée pour 14+ assistants IA.
- Ajoute : workflows greenfield (6 étapes, commandes `/speckit.*`) et brownfield (7 étapes, `/speckit.brownfield`), pilotage en langage naturel, résumés de transparence en 10 points.
- *(Détails complets : section "Outils du terrain" plus bas.)*

### OpenSpec (Fission-AI)
- Outil de spec-first **API** (spécification OpenAPI comme source de vérité), pensé pour s'intégrer à Claude Code, développé par Fission-AI.
- 5 commandes : `new`, `explore`, `ff` (fast-forward), `apply`, `archive`.
- Caractérisation complémentaire par MarkTechPost (mai 2026) : outil orienté **brownfield**, fonctionnant par "propositions" avec pistes d'audit explicites et marqueurs delta (`ADDED`/`MODIFIED`) pour tracer les changements ; limite signalée — les documents restent statiques et peuvent dériver du code réel dans le temps. *(Cette description, centrée sur le changement incrémental de specs existantes, complète sans le contredire le positionnement "spec-first API" documenté depuis l'article Fission-AI original, mais l'angle est sensiblement différent — à recouper si un article dédié à OpenSpec plus récent est traité.)*
- *(Détails complets : section "Spec-first API" plus bas.)*

### AgentSpec
- Système spec-driven open-source (licence MIT, v3.2.0, 224 ⭐, 107 forks) créé par Luan Moreno Maciel, spécialisé en **ingénierie de données**.
- Architecture : 58 agents répartis en 8 catégories, 31 commandes slash, 19 compétences métier, 24 domaines de connaissance (dbt, Spark, Airflow, lakehouse, cloud...).
- Workflow en 5 phases + itération : Brainstorm → Define → Design → Build → Ship → Iterate.
- *(Détails complets : section "AgentSpec" plus bas.)*

### bmad-method
- Cité initialement, sans détail, par Lorenzo Uriel comme l'un des trois projets open-source de référence du SDD, aux côtés de Spec-Kit et OpenSpec.
- Précisé par MarkTechPost (mai 2026, 46 700 étoiles GitHub) : framework orchestrant **12+ agents spécialisés**, avec séparation explicite des rôles du cycle de vie logiciel (SDLC) entre agents plutôt qu'un seul agent généraliste.
- Atouts revendiqués : fonctionnement cross-plateforme, absence de lock-in vendor (pas de dépendance à un fournisseur de LLM ou d'IDE unique).
- Limite signalée : complexité accrue, moins adaptée aux petites équipes qu'aux organisations pouvant absorber l'orchestration multi-agents.

### Superpowers (Jesse Vincent / Prime Radiant)
- Présenté par Papalini (juin 2026) comme le "poids lourd méthodologique" de l'écosystème SDD à mi-2026 : plus de 219 000 étoiles GitHub.
- Méthodologie professionnelle en 7 phases : **Socratic Brainstorming → Isolated Git Worktrees → Detailed Planning → Subagent-Driven Development → Test-Driven Development (TDD) → Systematic Code Review → Branch Completion**.
- Combat le "context rot" via le **Subagent-Driven Development** : un sous-agent neuf est dépêché avec un contexte isolé et propre pour chaque micro-tâche (module "smallest-agent" + Git worktrees).
- TDD appliqué en cycle strict **RED-GREEN-REFACTOR**, jusqu'à auto-supprimer le code écrit avant qu'un test en échec n'ait été établi.
- Aide cognitive intégrée : `private-journal-mcp`, un serveur MCP léger offrant à l'IA un espace de journalisation privé pour résoudre des contraintes architecturales complexes avant de produire le code final.

### Don Cheli (doncheli/don-cheli-sdd)
- Présenté comme la référence pour les environnements d'entreprise régulés et à haute exigence de sécurité.
- Plus de 88 commandes, 51 compétences (skills), support de 15 modèles de raisonnement distincts.
- Traite le TDD non comme une suggestion mais comme une "loi de fer incontournable".
- Différenciateur principal : **6 portes de qualité strictes** obligatoires avant fusion dans le projet principal, incluant un audit de sécurité OWASP Top 10 intégré.
- Pratique de **"débat multi-rôles adversarial"** : force des sous-agents PM, Architecte et QA à critiquer le plan avant validation.
- 4 modèles d'estimation d'effort distincts (dont COCOMO et Planning Poker AI) pour prédire la portée d'une fonctionnalité avant le codage.

### MUSUBIX (nahisaho/MUSUBIX)
- Positionné comme la "frontière neuro-symbolique" du SDD : combine la puissance générative d'un LLM avec un graphe de connaissances (Knowledge Graph) stocké dans `.knowledge/` pour appliquer une **"gouvernance constitutionnelle"**.
- Avant que le moteur neuronal ne produise la moindre syntaxe fonctionnelle, le code est évalué contre des contraintes symboliques via un moteur d'inférence OWL 2 RL et un `ConsistencyValidator` (vérification d'appartenance à des classes disjointes, dépendances circulaires).
- Chaîne de traçabilité complète depuis des exigences en langage naturel au format EARS jusqu'au code, preuve de théorème formelle via Lean, scans de sécurité automatisés équivalents à CodeQL.

### cc-sdd (gotalab/cc-sdd)
- Extrémité légère et hautement adaptable du spectre : harnais SDD minimaliste transformant des spécifications approuvées en implémentations autonomes de longue durée, sur plusieurs IDE (Claude Code, Cursor, Windsurf, Copilot...).
- Commandes de style Kiro guidant un workflow structuré **requirements → design → tasks**.
- Fonctionnalité phare : `/kiro-discovery`, point d'entrée dédié qui évalue les demandes entrantes, affine le périmètre, et rédige `brief.md` et `roadmap.md` — permet de mettre en pause, reprendre et transmettre des branches de fonctionnalités complexes sans perdre le contexte historique.
- Outil compagnon `skillport` (même éditeur, gotalab) : permet de packager des compétences SDD personnalisées et de les servir de façon universelle via CLI ou MCP.

### sdd-skill : confirmation croisée (Papalini)
- Le "10-Point Summary Template" et le pilotage en langage naturel déjà documentés dans la section "Outils du terrain" plus bas sont confirmés indépendamment par Papalini (juin 2026), qui décrit sdd-skill comme inversant l'Agile traditionnel en transformant les spécifications en jeux de fonctionnalités directement exécutables et suivies, avec un tableau de bord de statut hybride cartographiant les fonctionnalités de "Specified" à "Complete".

### JDS (Josip Musa)
- Adaptation de **Superpowers** taillée spécifiquement pour GitHub Copilot — apporte une discipline méthodologique à des environnements souvent sujets à une dérive conversationnelle non contrainte.
- Impose un pipeline strict **think → plan → execute**.
- Exploite les dépendances de tâches SQL natives de Copilot, impose des revues **"rubber duck"** obligatoires (l'agent doit expliquer sa logique d'implémentation étape par étape à un pair virtuel), et fournit un visualiseur de graphe de tâches en direct pour cartographier les chemins d'exécution parallèles et les workflows de sous-agents.

### SAGE (Gustavo Barbosa)
- Workflow personnel (pas un outil packagé/installable) combinant SDD, BDD, Harness Engineering, le principe du TDD et les ADR, en 4 étapes : Spec → Assert → Generate → Export.
- Artefacts versionnés dans `.sage/` : `harness.md` (contexte projet partagé) et, par fonctionnalité, `spec.md` + `behavior.md`, exportés vers `pr.md`/`doc.md`.
- Compatible avec Claude, Cursor, GitHub Copilot, ChatGPT ; connecteurs optionnels MCP, Jira/Linear/Asana/Trello, GitHub CLI, Confluence/Notion/Obsidian.
- *(Détails complets : section "SAGE" plus bas.)*

### Constitution + specs par fonctionnalité (pattern DIY)
- Pattern non packagé en outil, proposé par Santhoopa Jayawardhana : deux couches de fichiers Markdown (mission/tech-stack/roadmap + requirements/plan/validation) et une boucle Plan → Implement → Verify.
- *(Détails complets : section "Un modèle en couches" plus bas.)*

### La commande `/spec` (Tecknoworks, interne)
- Exemple de framework propriétaire (Evgeni Rusev) : une commande slash unique routant vers 3 skills spécialisées (Spec Manager, Spec Implementer, Jira Sync).
- *(Détails complets : section "Mise en pratique" plus bas.)*

### Moteur de synchronisation Specs ↔ outils PM (pattern, Kishan)
- Pattern architectural (non un outil packagé) proposé par Kishan pour combler "l'angle mort" du SDD : la synchronisation bidirectionnelle entre specs Markdown (repo) et outils PM (Jira/ADO), sur le principe *"Specs are truth, tools are the view"*.
- Composants clés : contrat d'identifiant stable (frontmatter `id`/`work_item_id`), triggers repo→PM et PM→repo séparés par domaine d'autorité, fichier de config `.spec-sync.yml` pour mapper les hiérarchies d'outils, dry-run de prévisualisation en PR.
- Assumé explicitement incomplet par son auteur (8 problèmes non résolus : conditions de course, collisions d'ID, migration de backlog existant, coût réel d'un trimestre de développement...).
- *(Détails complets : section "Le fossé outillage" plus bas.)*

### Runbook de transition SDD en 6-8 semaines (Wasowski)
- Pattern de conduite du changement (non un outil technique) pour faire adopter le SDD à une équipe entière sans perte de vélocité : parcours en 7 étapes, chacune associée à une action, un artefact et une métrique.
- Les 7 étapes : (1) Diagnostic — audit des 5 derniers déploiements pour situer où l'intention se perd ; (2) Sélection de l'outil selon le profil d'équipe (brownfield → delta spec léger) ; (3) Bootcamp d'écriture de specs en une journée (notation EARS) ; (4) Pilote sur une fonctionnalité de complexité moyenne, jamais un big-bang ; (5) Documentation vivante ancrée dans le repo (éviter le "markdown monster") ; (6) Porte CI/CD appliquant le contrat en mode "indicator-first, gate-later" ; (7) Mise à l'échelle pilotée par des métriques qui ne mentent pas (taux de retouche, taux d'évasion de défauts).
- Composants cités : cartographie de résistance de l'équipe, évaluation de maturité/disponibilité, portes de qualité CI/CD, structure de programme pilote.
- *(Détail complet : section "Adopter le SDD en équipe" plus haut.)*

### AI-DLC (AWS)
- Méthodologie officielle AWS (Raja SP, 31 juillet 2025), remplaçant l'intégralité du cycle de vie logiciel plutôt que d'ajouter une étape de spec au processus existant.
- Workflow en 3 phases : Inception ("Mob Elaboration") → Construction ("Mob Construction") → Operations, avec exécution pilotée par l'IA sous supervision humaine ("AI proposes, human approves").
- Vocabulaire propre : "bolts" (au lieu de sprints), "Units of Work" (au lieu d'epics).
- Règles de workflow open-sourcées en novembre 2025 (`awslabs/aidlc-workflows`), utilisables comme steering rules pour agents de codage.
- *(Détails complets : section "AI-DLC" plus bas.)*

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

## Gouvernance

Le SDD n'est pas qu'une pratique individuelle de développeur : dès qu'il dépasse l'échelle d'une personne ou d'une équipe, il touche directement à la gouvernance de projet — architecture, testing, release, sécurité, infrastructure, conformité. Cette section rassemble transversalement ce que les articles traités disent (parfois implicitement) sur cette dimension, en renvoyant vers le détail déjà présent ailleurs dans le document plutôt que de le dupliquer.

### Architecture
- La **Constitution** (pattern Santhoopa Jayawardhana, cf. section "Un modèle en couches") joue le rôle d'un artefact de gouvernance amont : mission, tech-stack et roadmap sont fixés une fois pour l'ensemble du projet, avant que la moindre spec de fonctionnalité soit écrite — un mécanisme de gouvernance architecturale léger, sans comité ni process formel.
- Le mode "Plan/Architect" (Visrow, cf. section "Les 10 piliers") introduit un point de contrôle humain obligatoire avant génération de code : l'IA propose une approche technique, un humain la relit pour les défauts architecturaux et l'alignement avec la tech stack — un gate de gouvernance intégré au workflow plutôt qu'un comité d'architecture séparé.
- AgentSpec impose la production systématique d'**Architecture Decision Records (ADR)** en phase DESIGN (Uriel), rendant traçable toute décision structurante — une pratique de gouvernance architecturale qui pourrait se généraliser au-delà du contexte data.

### Testing / Qualité
- Les **Acceptance Criteria** structurés dès la spec permettent un contrôle qualité formalisable à trois moments du cycle : pré-implémentation (revue de spec), mid-implémentation (test contre les AC), post-implémentation (scan par un agent "Cleanup") — le modèle "Quality Gates" de Visrow (cf. section "Rôles & Responsabilités", QA/Testeur).
- SAGE (Barbosa) rend le contrat de comportement (`behavior.md`, scénarios Given/When/Then) directement exécutable comme plan de test, réduisant le risque de dérive entre ce qui est spécifié et ce qui est testé.
- Risque de gouvernance identifié en creux : sans AC testables dès la spec, la qualité reste déléguée à la seule bonne volonté du développeur — le SDD ne garantit rien tant qu'il n'est pas adossé à un gate CI/CD qui vérifie réellement la conformité aux AC.

### Release / Déploiement
- Le runbook de transition de Wasowski (cf. section "Adopter le SDD en équipe") place explicitement la mise en place de **portes de qualité CI/CD** parmi les artefacts nécessaires à une adoption du SDD sans perte de vélocité — le release management devient un point de passage obligé de la gouvernance SDD, pas un sujet périphérique.
- Le moteur de synchronisation specs ↔ outils PM (Kishan) propose une **prévisualisation en dry-run dans la PR** avant tout merge — un principe transposable à la gouvernance de release en général : ne jamais laisser une divergence spec/implémentation franchir la porte de production sans visibilité préalable.
- Dans AI-DLC (AWS), la phase **Operations** confie explicitement à l'IA la gestion de l'infrastructure as code et des déploiements, sous supervision d'équipe — un déplacement du centre de gravité de la gouvernance release vers la relecture humaine de propositions IA plutôt que vers l'exécution manuelle.

### Sécurité
- Le mode Plan/Architect (Visrow) intègre explicitement la **relecture des risques de sécurité** comme étape du gate pré-génération de code — la sécurité n'est pas un audit a posteriori mais une case à cocher du workflow SDD lui-même.
- L'écosystème SDD-Skill mentionne un **Agent Skill Viewer**, outil dédié à l'évaluation de sécurité des compétences d'agent installées (Spillwave Solutions) — signe qu'à mesure que les agents gagnent en autonomie, la chaîne d'approvisionnement des compétences/plugins devient elle-même une surface de gouvernance sécurité.
- Le moteur de synchronisation Specs↔PM (Kishan) applique une règle de sécurité structurelle : **contenu et état sont strictement séparés**, chaque trigger ne pouvant écrire que dans son propre domaine d'autorité — un principe de moindre privilège appliqué à l'intégration outillage, qui prévient les écrasements accidentels de données.
- Risque de gouvernance spécifique aux agents IA (Wasowski, cf. section "Ce qu'est réellement une spec") : traiter les fichiers d'instructions (`CLAUDE.md`, `AGENTS.md`...) comme de la configuration fiable est une erreur de posture sécurité — ce ne sont que des chaînes de texte injectées au prompt, sans garantie d'application, qui peuvent être ignorées par le modèle ou gonflées par génération automatique sans revue humaine.

### Infrastructure
- Le rôle DevOps/Ingénieur Plateforme (cf. section "Rôles & Responsabilités") émerge directement du besoin de gouvernance outillage : construire et maintenir le moteur de synchronisation bidirectionnel (triggers repo→PM, endpoint webhook PM→repo), gérer les credentials des deux côtés et leur rotation/révocation (Kishan).
- AgentSpec dédie une catégorie entière d'agents à l'infrastructure (Terraform, Airflow, lakehouse) au sein de ses 58 agents spécialisés — la gouvernance infrastructure devient un domaine de compétence agent à part entière, documenté et versionné comme le reste de la base de connaissance (Uriel).
- Dans AI-DLC, la phase Operations traite l'infrastructure as code comme un livrable géré par l'IA au même titre que le code applicatif, avec le même principe de supervision humaine que les phases Inception/Construction (AI-DLC / AWS).

### Conformité et traçabilité
- Le rôle Auditeur/Fonction conformité (cf. section "Rôles & Responsabilités") est directement dépendant de la qualité de la synchronisation specs ↔ outils PM : quand elle fonctionne, la piste d'audit exigence → commit devient "une requête plutôt qu'une chasse au trésor" (Kishan).
- Règle de gouvernance documentaire explicite : **jamais de suppression silencieuse** d'un item côté PM — transition vers un statut `Removed`/`Won't Do` avec historique conservé, une vraie suppression nécessitant un champ `deleted: true` explicite en frontmatter, visible en diff de PR, avec approbation humaine (Kishan).
- Pour les organisations à forte exigence réglementaire (reporting, audit, compliance), aucun des patterns "légers" (Constitution + couches, dossier `/tasks`) ne remplace un outil PM établi type Jira/ADO — ils le complètent (Rusev, Kishan).

### Tension gouvernance vs vélocité
- Un piège de gouvernance documenté explicitement par Wasowski (cf. section "Adopter le SDD en équipe") : le regard scrutateur de la direction pendant la période de transition peut lui-même aggraver la baisse de vélocité que la gouvernance cherche à éviter — surveiller sans étouffer est un exercice d'équilibre, pas un simple ajout de reporting.
- D'où l'insistance sur une évaluation de maturité/disponibilité de l'équipe ("readiness assessment") et un programme pilote avant tout déploiement à grande échelle, plutôt qu'un mandat descendant imposé d'un coup (Wasowski).
- La courbe de Satir formalise cette tension : une gouvernance qui interprète la chute de vélocité normale des semaines 2-3 comme un échec, plutôt que comme une phase transitoire attendue, risque d'annuler une implémentation juste avant son rebond (Wasowski).
- Principe de gouvernance graduée pour la porte CI/CD : "indicator-first, gate-later" — faire tourner une nouvelle règle de conformité spec/code en mode dry-run pendant au moins deux sprints avant de la faire bloquer les fusions, pour construire la confiance sans provoquer de révolte (Wasowski). Fait écho au mécanisme de dry-run déjà documenté pour la synchronisation specs ↔ outils PM (Kishan).
- Métriques de gouvernance recommandées contre les métriques de vanité : taux de retouche, taux d'évasion de défauts, Contract Drift Rate et pourcentage de fonctionnalités avec spec approuvée avant le code (seuil de 70 % avant expansion) — à l'exclusion du nombre de specs écrites ou de la couverture de code sans lien avec les défauts réels (Wasowski).

### Gouvernance en open source vs en entreprise (Wasowski)
- Différence structurelle de légitimité : en entreprise, la spec fonctionne comme un **mandat descendant** — un contrat de travail donne à quelqu'un l'autorité de l'imposer. En open source, *"on ne peut dire à personne de faire quoi que ce soit"* : la spec doit se légitimer **horizontalement**, par consensus entre contributeurs volontaires, chaque étape de validation relevant de la persuasion plutôt que du décret.
- Conséquence pour la gouvernance de projet open source : la spec y assume simultanément plusieurs fonctions habituellement séparées — **onboarding** des nouveaux contributeurs, **contrat d'architecture** entre mainteneurs dispersés, et **assurance qualité** de facto — sans qu'aucune hiérarchie ne puisse imposer ces standards.
- Exemple cité : un outil d'orchestration de données open source aurait sécurisé plus de 50 traducteurs volontaires produisant 20+ langues d'interface sans perturber le dépôt, la spec formelle jouant le rôle de contrat de contribution partagé remplaçant plusieurs fonctions organisationnelles à la fois.
- Implication pour la gouvernance : les mécanismes de gouvernance SDD pensés pour l'entreprise (portes CI/CD imposées, mandat de la direction technique, cf. sous-sections ci-dessus) ne sont pas transposables tels quels à un projet open source — le SDD y devient un outil de coordination volontaire plutôt qu'un outil de contrôle hiérarchique.
- *(Article "Member-only story" très majoritairement paywallé — seuls l'argument central et l'exemple chiffré du projet de traduction ont pu être récupérés malgré plusieurs tentatives ; le détail de l'exemple et les autres illustrations citées par l'auteur restent inaccessibles.)*

### Synthèse
La gouvernance du SDD ne repose aujourd'hui sur aucun cadre unifié : elle est assemblée article par article, pattern par pattern (Constitution pour l'architecture, Quality Gates pour le testing, moteur de sync pour l'audit, règles de moindre privilège pour la sécurité). Le fil conducteur commun est que **la spec versionnée en devient le point de convergence** — le même artefact Markdown sert simultanément de contrat produit, de trace d'audit, de déclencheur de synchronisation outillage et de garde-fou pré-génération de code. C'est une force (un seul artefact à gouverner) autant qu'un risque : si cet artefact devient peu fiable — bloat, absence d'AC testables, absence de gate CI/CD — toute la chaîne de gouvernance qui en dépend se fragilise avec lui.

## Pourquoi le Spec-Driven Development

### Preuves chiffrées : la qualité du code généré par IA (CodeRabbit, cité par Papalini)

En préambule aux arguments qualitatifs qui suivent, une étude quantitative récente chiffre le problème que le SDD cherche à résoudre : le rapport *"State of AI vs Human Code Generation"* de CodeRabbit (17 décembre 2025), analysant 470 pull requests réelles sur GitHub (320 co-écrites par IA, 150 uniquement humaines), trouve que le code co-écrit par IA contient :
- **~1,7 fois plus d'incidents majeurs** en moyenne (10,83 incidents par PR contre 6,45 pour le code humain) et 1,4 fois plus d'incidents critiques.
- **Jusqu'à 2,74 fois plus de vulnérabilités de sécurité** selon le type (ex. XSS), et environ 1,9 fois plus de mauvaise gestion des mots de passe ou de références d'objets non sécurisées.
- **75 % de problèmes de logique/correction en plus**, et près de deux fois plus de lacunes de gestion d'erreurs.
- Contexte de citation (Papalini) : le "vibe coding" (popularisé comme terme en février 2025) produit des prototypes rapides qui se dégradent en systèmes ingérables en quelques mois à cause du **"context rot"** — une limite structurelle des transformers, pas seulement un manque de discipline d'équipe.
- *(Rapport CodeRabbit vérifié indépendamment par recherche complémentaire ; le reste de l'article de Papalini — 34 minutes de lecture annoncées, stades historiques de l'évolution du SDD, frameworks nommés — reste inaccessible derrière le paywall Medium malgré plusieurs tentatives. L'auteur y référence aussi un livre, "Non-Deterministic Spec-Driven Development: Enterprise Edition", non consulté.)*

### La "translation loss" : quatre points de perte entre besoin métier et code (Microsoft)

Cadrage complémentaire, du point de vue de l'ingénierie "IA-native" plutôt que de la qualité de code pure : sans artefact partagé faisant autorité, chaque transition entre étapes du cycle de vie logiciel devient une étape d'interprétation où du sens se perd — Apoorv Gupta (Principal Software Engineer, Microsoft) nomme ce phénomène la **"translation loss"** et identifie quatre points de perte successifs :

1. Du besoin métier vers les exigences produit.
2. Des exigences vers l'architecture.
3. Du design vers l'implémentation.
4. De l'implémentation vers la validation.

- Diagnostic sur les workflows "prompt-first" : ils génèrent du code rapidement, mais sans source de vérité durable — ce qui produit dérive architecturale et retouches ("rework") a posteriori, plutôt qu'un gain net de vélocité.
- Le SDD ("spec-first") est présenté comme la réponse structurelle : définir explicitement la spécification partagée *avant* l'implémentation, plutôt que de laisser chaque agent IA inférer l'intention à partir de prompts dispersés et non capitalisés.
- **Recommandations d'adoption en organisation** : démarrer par un projet pilote sur une fonctionnalité où les problèmes d'alignement sont déjà visibles et douloureux ; rester léger au départ (éviter la sur-spécification) ; traiter les specs comme des artefacts vivants, pas des documents figés ; n'adapter le workflow que là où il apporte une valeur réellement mesurable — recoupe la mise en garde de Böckeler contre le formalisme disproportionné.
- **Deux études de cas chiffrées citées** (contexte Microsoft, détail méthodologique non précisé) : l'onboarding de nouveaux types d'actifs ("asset types") réduit de 2-3 semaines à quelques jours ; amélioration de la coordination sur une plateforme multi-services complexe comportant des milliers de composants.

### "Vibe coding is over" : de la mémoire éphémère au contrat exécutable (Papalini, suite)

Article de suivi du précédent (Papalini), qui constate une maturation rapide du débat en quelques semaines seulement :

- Formule d'ouverture : *"Vibe coding is over"* — le vibe coding échoue à grande échelle car il repose sur la mémoire à court terme du modèle, "éphémère et de plus en plus polluée" (prolonge le concept de "context rot" : de petites hallucinations s'accumulent dans l'historique de conversation jusqu'à faire contredire à l'IA ses propres décisions architecturales antérieures).
- Solution proposée : **externaliser la mémoire** dans des spécifications durables, lisibles par machine, orientées comportement, qui fonctionnent comme des **contrats exécutables** — plutôt que de compter sur la mémoire conversationnelle du modèle.
- Métaphore retenue pour l'IA : un **"literal-minded pair programmer"** — un collaborateur très capable, mais dont la fiabilité est strictement bornée par la précision de l'intention qu'on lui fournit (recoupe la métaphore "junior driver / senior navigator" déjà rencontrée chez Wasowski).
- Constat sur la maturité du débat : on ne débat plus de *si* écrire des specs avant de coder, mais d'une véritable **"course architecturale"** entre approches concurrentes pour construire de meilleurs systèmes de spec — la question a basculé du principe vers l'implémentation.

- Le goulot d'étranglement n'est plus l'écriture du code (l'IA le fait bien avec un prompt bien défini), mais **comprendre quoi construire** et **donner le bon contexte à l'IA**.
- Fonctionne pour le prototypage rapide ("vibe-coding") mais pas pour du logiciel de production qui évolue dans le temps, avec plusieurs auteurs et des besoins qui changent chaque semaine.
- Le vibe coding, c'est l'intention "exprimée conversationnellement et de façon jetable" — rapide au départ, mais qui crée trois problèmes concrets :
  - **Infidélité intentionnelle** : le code généré ne correspond pas à l'intention réelle (champs manquants, cas limites ignorés) car l'agent comble les vides par supposition.
  - **Dette cognitive** : les décisions ne vivent que dans la mémoire humaine et l'historique de chat — rien n'est écrit ailleurs.
  - **Perte de contexte** : fermer la session efface le contexte ; un nouvel agent ne peut pas reprendre où le précédent s'est arrêté.
  - *"Speed without a spec is just a faster way to build the wrong thing."*
- Aujourd'hui, les exigences sont dispersées (têtes des PM, Jira, Confluence, Notion, réunions) et le contexte technique vit dans la tête des ingénieurs seniors et d'anciennes PR — d'où une perte de temps en "archéologie des exigences".
- Une spec capture exigences, contraintes et contexte pertinent en Markdown — un format que le LLM consomme nativement.
- Les specs résolvent des problèmes d'alignement PM-développeur que le code seul ne peut pas résoudre : le code est une **projection avec perte** de l'intention (pourquoi une fonctionnalité existe, ce qui a été exclu, quelles contraintes ont façonné la conception).
- Éliminent deux modes d'échec :
  - **Tickets Jira obsolètes** qui se contredisent avec le temps.
  - **Débat bug vs fonctionnalité** : si le système ne correspond pas à la spec → bug ; si le comportement n'est pas dans la spec → demande de fonctionnalité.
- Avec une spec, l'IA dispose de la vue complète : **Goals**, **Non-goals**, **Constraints**, **Acceptance criteria** — elle ne devine plus les limites, elle les lit.
- Simplifie la reprise de tâches par un tiers (junior, autre équipe, IA) : "c'est dans /specs/reporting.md, prends-le en main."
- Formule qui recoupe l'idée de "spec comme document de gouvernance" : *"raw speed without precision is not an asset; it is a liability"* — sans méthodologie disciplinée pour communiquer les exigences à l'agent, le cycle prompt → sortie → correction d'erreurs → répétition se dégrade à mesure que la complexité augmente (Chandrayan).

### Les cinq macro-tendances de mi-2026 (Papalini)

Suite directe de la sous-section précédente, une fois le PDF intégral de l'article "Next Trends in the Evolution of Spec-Driven Development" (Papalini, 7 juin 2026) fourni par l'utilisateur — la limitation de paywall précédemment signalée est résolue. L'auteur y décrit une transition de la génération de code linéaire et heuristique vers un développement agentique multi-dimensionnel, constitutionnel et neuro-symbolique, structurée en cinq tendances :

1. **De la "prose comme artefact" à la "donnée structurée comme source de vérité" (le paradigme de la projection)** : inversion architecturale — les fichiers Markdown écrits à la main (`DECISIONS.md`, `KNOWLEDGE.md`) cessent d'être la source de vérité primaire dans les frameworks avancés ; la source de référence devient un magasin de mémoire et de décisions centralisé et durable, et les fichiers Markdown sur disque ne sont plus que des **projections éphémères en lecture seule** générées à partir de ce magasin. Permet requêtage profond, dédoublonnage automatisé et pondération de pertinence par décroissance temporelle, au niveau de traçabilité attendu des systèmes d'entreprise.
2. **Intake pré-spec et routage d'intention** : avant qu'une seule ligne de spécification formelle ne soit écrite, une phase de **"Discovery"** ingère des données non structurées (fils Slack, transcriptions de réunions, tickets JIRA bruts) via des routines spécialisées (ex. `/kiro-discovery`, distillation "bmad-spec") et les distille en un **"noyau d'intention"** standardisé à cinq champs (*Problem, Capabilities, Constraints, Non-goals, Success signal*) — alimente directement la génération de spec en aval, prévenant la dérive de périmètre et les suppositions non énoncées avant qu'elles n'atteignent une porte de qualité.
3. **Orchestration "Mission Control" et délégation à des sous-agents** : le paradigme "un seul prompt fait tout" est mort. Les architectures SDD modernes reposent sur un modèle d'orchestrateur parent ("Mission Control") qui coordonne des sous-agents spécialistes (recherche, implémentation, vérification, revue de code, chacun indépendamment) plutôt que de tout exécuter dans une seule fenêtre de contexte massive — en dépêchant un sous-agent neuf à contexte isolé et propre pour chaque tâche, les frameworks éliminent le "context rot" et accélèrent nettement la vitesse de développement.
4. **Durcissement de la transmission via des "contrats de fichiers scellés"** : la couche de traduction produit/design/ingénierie, historiquement source majeure de friction, est scellée par un contrat à deux piliers dans les workspaces frontend : `DESIGN.md` (tokens visuels, systèmes de thème) et `EXPERIENCE.md` (flux, états interactifs, accessibilité, comportement) — le document comportemental référence les tokens de design via une syntaxe explicite (ex. `{path.to.token}`), garantissant que l'agent d'implémentation traduit l'intention visuelle en code fonctionnel avec une fidélité absolue.
5. **Hygiène des paquets/dépendances et audit des artefacts non gérés** : à mesure que les agents gagnent en autonomie, il faut les empêcher d'importer silencieusement des dépendances tierces non épinglées, non revues ou malveillantes. De nouvelles commandes ré-indexent les fichiers sur disque vers leur paquet source d'origine, font échouer la build CI ("fail-closed") en cas de paquets de marketplace non épinglés, et auditent les répertoires pour signaler tout script ou compétence non géré n'ayant pas suivi le processus d'installation formel via registre.

Conclusion de l'auteur — une **"échelle de maturité"** : du simple pilotage de prompt par Markdown (le `CLAUDE.md` originel), aux spécifications vivantes, jusqu'aux harnais de vérification formels, neuro-symboliques et pilotés par sous-agents ; l'objectif étant de capturer la vitesse "10x" de l'IA sans sacrifier la qualité, la sécurité ou la stabilité du code. *(L'article se présente comme une version condensée d'un livre de l'auteur, "Non-Deterministic Spec-Driven Development: Enterprise Edition" — livre lui-même non consulté, seul cet article condensé l'a été.)*

Les nouveaux frameworks nommés dans la "course architecturale" évoquée plus haut (Superpowers, Don Cheli, MUSUBIX, cc-sdd, JDS) sont détaillés dans la section [Frameworks](#frameworks) ci-dessous, avec le tableau comparatif mis à jour.

### Vigilance dormante : le vrai coût cognitif du vibe coding (Wasowski, PDF complet fourni par l'utilisateur)

Angle complémentaire (Wasowski) sur pourquoi le "vibe coding" échoue à constituer un vrai pair programming avec l'IA — article intégralement récupéré via PDF fourni par l'utilisateur, qui permet de documenter le raisonnement complet, pas seulement son amorce.

- Constat de départ : utiliser un assistant IA (Copilot, Cursor...) ne fait pas automatiquement du "pair programming" — *"la plupart d'entre nous se contentent de prompter au feeling et d'accepter le code qui apparaît, souvent sans le lire jusqu'au bout."* Le vrai goulot d'étranglement n'est plus l'écriture du code (générée en quelques secondes) mais sa vérification — lecture, test, détection de ce qui "a l'air correct sans l'être".
- **Vibe coding = "prompt and pray"** : travailler avec l'IA via des prompts informels, sans vérification systématique ni exigences structurées. Terme forgé par Karpathy en février 2025, qui précisait lui-même viser des "projets jetables de weekend", pas du code de production ; coût du mode : dette technique et "entropie de contexte" (les exigences vivent éparpillées dans des fenêtres de chat et se perdent vite).
- **Vigilance dormante ("dormant vigilance")** : phénomène cognitif où, après avoir accepté plusieurs blocs de code générés par l'IA, "le cerveau bascule du mode création vers un mode de revue passive" — des erreurs de logique subtiles passent alors inaperçues en une fraction de seconde, faute de modélisation active des conséquences.
- **Quatre modes de conversation avec l'IA**, souvent confondus à tort dans un même sac : (1) Autocomplete — l'IA prédit les lignes suivantes, l'humain garde 100 % du contrôle ; (2) Vibe coding — abandon complet aux "vibes", aucune spécification ; (3) SDD pairing — la spec devient l'artefact partagé, source de vérité ; (4) Pair programming humain-humain classique. Ils diffèrent sur la structure de l'input, l'horizon de planification, qui définit le "quoi" vs le "comment", et la répartition des responsabilités.
- **Chiffres de productivité contradictoires selon le contexte**, à ne pas attribuer arbitrairement à la spécification (aucune des deux études ne mesure le SDD, seulement l'usage général de l'IA) : le pair programming classique coûtait ~15 % de temps en plus à l'écriture (Williams, 2000, étude sur des étudiants) — argument qui disparaît à l'ère de l'IA puisque le "driver" a un coût marginal nul. En greenfield pur (serveur HTTP JavaScript écrit de zéro), le groupe assisté par IA a terminé 55,8 % plus vite (Peng, 2023, n=95, freelances Upwork, ~35 personnes ayant complété la tâche) — le plus grand gain allant aux développeurs les moins expérimentés. À l'inverse, des développeurs expérimentés travaillant dans leurs propres dépôts matures ont été 19 % plus lents avec l'IA (METR, 2025, n=16), passant plus de temps à lire et vérifier les propositions qu'à écrire eux-mêmes — un résultat non rétracté en février 2026 malgré une tentative de mise à jour de l'étude jugée biaisée par METR elle-même (les développeurs les plus enthousiastes envers l'IA refusant de participer sans elle).
- Le SDD propose une métaphore de pair programming inversée : l'IA comme **"junior driver"** (elle tape le code vite et avec assurance, mais sans intuition architecturale ni conscience de la sécurité globale du système), l'humain comme **"senior navigator"** responsable de la vérification — il fixe le contrat, définit les cas limites, relit chaque changement — plutôt que deux pairs interchangeables, une répartition explicite des responsabilités de contrôle.
- **Boucle SDD en 4 temps** : Specify → Plan → Implement → Validate (simplification personnelle de l'auteur, à ne pas confondre avec les noms de commandes littéraux d'un outil précis — Spec Kit utilise `specify → plan → tasks → implement`, avec les portes de cohérence `/speckit.analyze`/`/speckit.checklist` exécutées avant l'implémentation). Chaque phase se clôt par un artefact Markdown vérifiable, référençable par la phase suivante. `Constitution.md` chapeaute la structure ("policy as code", règles non négociables validées avant toute proposition de solution) ; discipline d'exécution clé : une tâche = une fenêtre de contexte, pour éviter le **context drift** (perte progressive du contexte d'origine du modèle sur une session longue), contré par des critères d'acceptation explicites lisibles par l'humain et l'agent.
- **La métaphore du pair programming a ses limites**, assumées par l'auteur : des chercheurs de Microsoft Research (Sarkar et al., 2022) jugent l'analogie "relativement superficielle" — travailler avec un assistant serait plus proche de la recherche ou de la compilation que d'un vrai pair collégial (pas de verbalisation, pas de partenaire qui prévient d'un piège déjà rencontré, pas de responsabilité mutuelle) ; Simon Willison la qualifie carrément d'"assistant de rédaction", pas de pair de programmation. Position de l'auteur : les deux camps ont raison sur des aspects différents — ce n'est pas du pairing classique, mais un partenariat d'un autre type, fondé sur un contrat vérifiable plutôt qu'une conversation entre deux êtres conscients.
- **Trois règles de bonne gestion d'un "junior IA"** (comparé à du mentorat de junior humain, à ceci près que ce junior ne développera jamais d'intuition — la supervision n'est donc jamais transitoire) : (1) équilibrer le niveau de détail — un paradoxe de sur/sous-spécification, une spec trop détaillée devenant du pseudocode qui fait maintenir deux implémentations en parallèle ; (2) calibrer la rigueur à l'enjeu — un script local tolère une instruction lâche, un service financier exige des limites strictes et une vérification méticuleuse ; (3) décomposer et insérer une porte humaine avant génération de code ("d'abord planifier, approuver, seulement ensuite coder" — ce seul changement aurait éliminé la majorité des cycles de retouche dans les projets de l'auteur). Même une structuration minimale du prompt (objectif clair, limites, vérification) réduit les erreurs liées au contexte manquant, avant même d'adopter le SDD complet.
- **Six anti-patterns récurrents** où la discipline de vérification est abandonnée après coup ("l'illusion du contrôle") : sur-spécification (document gonflé à la taille de pseudocode, l'IA le traite comme du code plutôt que comme de l'intention, on maintient deux implémentations) ; spec monolithique (un fichier unique dépasse la fenêtre de contexte et devient inmaintenable) ; absence de mise à jour (la spec devient un mensonge que plus personne ne croit) ; fichier de règles surchargé (dilution de l'attention : le modèle cesse d'y prêter attention) ; revue par un agent au lieu d'un humain (les éléments critiques exigent toujours une revue humaine) ; SDD appliqué à une tâche triviale (ajouter un champ à une API ne nécessite pas un contrat à huit fichiers).
- **Zones de non-délégation** : multi-tenancy, contrôle d'accès, politiques de mémoire — des règles d'isolation que l'IA sous-spécifie systématiquement si elles ne sont pas explicitées, et qu'on ne peut jamais confier à une génération purement conversationnelle. Le travail réel de l'ingénieur se déplace de l'écriture de code répétitif vers la définition et l'application de ces contraintes.
- **Trois niveaux de rigueur à choisir délibérément selon l'enjeu** (reprend la typologie spec-first/spec-anchored/spec-as-source de Böckeler, confirmée indépendamment par Wasowski) : spec-first pour un prototype jetable après coup ; spec-anchored, le point d'équilibre recommandé en production, avec une spec vivante maintenue aux côtés du code ; spec-as-source, le niveau le plus rigoureux, où la spec est l'unique source et le code un artefact généré qu'un humain ne touche jamais, exigeant une confiance totale dans le modèle.
- Citation de Karpathy reprise par l'auteur : on peut confier la réflexion (*"thinking"*) à une machine, mais pas la compréhension (*"understanding"*) — on délègue à l'IA ce qu'on peut vérifier, pas seulement ce qu'on peut décrire ; c'est cette "vérifiabilité comme critère de délégation", plus qu'un meilleur prompt, qui distingue le partenariat du "prompt and pray".
- Aveu personnel de conclusion de l'auteur, présenté explicitement comme une observation de terrain non validée par une étude contrôlée (une comparaison SDD vs vibe coding contrôlée resterait à faire) : *"une fois que j'ai commencé à partir d'un contrat plutôt que d'un prompt, j'ai arrêté de déboguer ce que l'IA avait deviné au hasard."*

### SDD, MDD et Information Engineering : l'histoire se répète-t-elle ? (Wasowski)

Angle critique et historique (Wasowski) : le SDD ne serait pas une idée nouvelle mais la **troisième itération** d'un même modèle d'abstraction déjà tenté deux fois et deux fois retombé :

1. **Information Engineering** (années 1980-90) : méthodologie de modélisation formelle comme source de vérité. Échec emblématique : le programme **Tax Systems Modernization** de l'IRS américain (lancé en 1986), dont l'échec est admis publiquement en 1997 après environ 4 milliards de dollars dépensés sans système utilisable *(cf. Timeline)*.
2. **Model-Driven Architecture / Development (MDA/MDD)**, formalisée par l'OMG en 2001 : même principe (le modèle comme source de vérité, le code généré automatiquement), une génération plus tard — mêmes obstacles rencontrés.
3. **Spec-Driven Development** aujourd'hui : la spec (souvent en langage naturel) comme nouvelle source de vérité, le code généré par un LLM.
- Thèse centrale : *"Describe the system as a model and let the tool generate the rest carries a hidden cost"* — le coût caché reste le même à travers les trois vagues, seul l'outil de génération change.
- Ce que l'IA aurait changé : elle lèverait deux des trois obstacles historiques qui ont fait échouer l'adoption de la MDD (nature exacte des deux obstacles non récupérable, article paywallé) — mais introduirait un obstacle inédit et propre aux LLM : le **non-déterminisme** de la génération à partir de spécifications, absent des générateurs MDA classiques (basés sur des transformations de modèles déterministes).
- Lecture utile en contrepoint des sections plus optimistes de ce document : un rappel que la promesse "la spec suffit, l'outil fait le reste" a déjà été formulée deux fois à grande échelle et a échoué les deux fois — la vigilance sur ce que le SDD résout *réellement* (l'alignement d'intention) par rapport à ce qu'il ne résout pas (le déterminisme de la génération) reste de mise.
- *(Article très majoritairement paywallé — seuls l'argument historique général et la citation-clé ont pu être récupérés malgré plusieurs tentatives ; le détail des "trois obstacles" à la MDD et de la comparaison point par point n'est pas accessible.)*

## Ce qu'est réellement une spec

- Un fichier Markdown décrivant, en langage clair, ce que le système doit faire pour les utilisateurs.
- Le dossier `/specs` complet constitue un enregistrement exhaustif, versionné et **toujours à jour** du comportement produit.
- Principe central : **le code devient dérivé de la spec ; la spec devient le contrat.** (Inversion par rapport à l'approche classique où le code est la source de vérité et la doc devient vite obsolète.)
- Ce qui dérive de la spec : code source, tests, tâches, documentation. Un changement de spec propage un changement dans tout ce qui en dépend.

### Il n'existe pas "un" SDD : trois niveaux, la plupart des équipes bloquées au niveau 1 (Wasowski)

Thèse centrale : le terme "Spec-Driven Development" recouvre en réalité **trois pratiques distinctes** sous une même étiquette, ce qui produit des désalignements dès que deux personnes en discutent en pensant parler de la même chose. La citation d'ouverture de l'article (attribuée à Confucius) donne le ton : *"Le début de la sagesse, c'est d'appeler les choses par leur nom."*

- Les trois niveaux identifiés, par ordre croissant d'engagement :
  1. **Spec-first** — la spec est écrite avant le code, mais reste un document de départ ; rien ne garantit qu'elle continue à refléter le système une fois l'implémentation lancée.
  2. **Spec-anchored** — la spec sert de point d'ancrage vérifié en continu pendant le développement (proche, dans ce document, du pattern Constitution + specs par fonctionnalité ou de la boucle Plan → Implement → Verify).
  3. **Spec-as-source** — la spec devient la véritable source de vérité dont le code est entièrement dérivé et régénérable (proche, dans ce document, de l'esprit d'OpenSpec ou du principe "le diff est le contrat").
- Constat central : la plupart des équipes opèrent au niveau 1 (spec-first) tout en supportant, sans le savoir, une partie des coûts des niveaux supérieurs — sans en retirer les bénéfices correspondants.
- Recommandation de l'auteur : avant de vouloir "adopter le SDD", une équipe devrait d'abord identifier à quel niveau elle se situe réellement, puis calculer le coût d'un passage au niveau supérieur, plutôt que de traiter le SDD comme un choix binaire adopté/non adopté.
- *(Article "Member-only story" très majoritairement paywallé — les définitions précises de chaque niveau telles que formulées par l'auteur, l'analyse des "trois outils réels" citée en apport de preuve, et le détail chiffré n'ont pas pu être récupérés malgré plusieurs tentatives ; les rapprochements avec les patterns déjà traités dans ce document ci-dessus sont une lecture personnelle, pas une citation de l'auteur.)*

**Confirmation par une source primaire (Böckeler, Martin Fowler, 15 octobre 2025)** : un article distinct de Birgitta Böckeler (Distinguished Engineer chez Thoughtworks) sur martinfowler.com, entièrement accessible, définit très exactement la même typologie à trois niveaux — ce qui suggère que Wasowski reprend ou fait écho à ce cadre plutôt que d'en être l'origine (l'antériorité exacte n'a pas pu être établie) :
  - **Spec-first** : la spec est écrite avant le code, puis en pratique abandonnée/supprimée une fois l'implémentation lancée.
  - **Spec-anchored** : la spec est conservée dans la durée comme référence pour l'évolution et la maintenance du système.
  - **Spec-as-source** : la spec devient l'artefact principal ; le code généré est marqué comme non-éditable directement (ex. commentaire `// GENERATED FROM SPEC — DO NOT EDIT`) et les humains ne touchent en théorie jamais au code.
  - Définition de la "spec" retenue par l'auteure : *"structured, behavior-oriented artifact written in natural language expressing software functionality as guidance to AI coding agents"* — à distinguer du **memory bank** (contexte général et permanent du projet) qui n'est pas propre à une tâche donnée.

### Les limites du "SDD structuré" : le point de vue critique d'une praticienne (Böckeler, Thoughtworks)

À partir d'un test comparatif de trois outils (Kiro, GitHub Spec-Kit, Tessl — détaillés en section Frameworks), Böckeler formule plusieurs réserves qui nuancent l'enthousiasme général des autres sources de ce document :

- **Décalage d'échelle** : les workflows de type spec-first/spec-anchored imposent un même formalisme lourd quel que soit la taille du problème — un bug trivial peut se retrouver avec 16 critères d'acceptation dans Kiro, ce qui décourage l'usage sur les petites tâches.
- **Surcharge de revue** : les artefacts multiples (requirements, design, tasks, constitution...) déplacent la charge de relecture du code vers une pile de fichiers Markdown à réviser — *"[je préférerais] revoir le code plutôt que tous ces fichiers Markdown"*.
- **Faux sentiment de contrôle** : même avec un contexte large et des documents détaillés, les agents ignorent régulièrement les instructions données — la structure documentaire ne garantit pas l'alignement effectif du résultat.
- **Confusion fonctionnel/technique** : séparer proprement le "quoi" (spec) du "comment" (implémentation) reste difficile en pratique, y compris dans les outils qui prétendent l'imposer.
- **Public cible flou** : les outils ne tranchent pas clairement si les specs s'adressent aux product owners, aux développeurs, ou aux deux — avec des implications différentes sur le niveau de détail attendu.
- **Parallèle explicite avec le Model-Driven Development** : risque de reproduire les erreurs historiques de la MDD (rigidité des modèles), aggravé ici par le non-déterminisme propre aux LLM — recoupe directement l'analyse de Wasowski sur SDD/MDD/Information Engineering (voir section "Pourquoi le Spec-Driven Development").
- Conclusion nuancée de l'auteure : le principe spec-first reste valide dans beaucoup de situations, mais le terme "spec-driven development" est déjà sémantiquement diffus (certains l'utilisent simplement pour dire "prompt très détaillé"), et certains outils actuels amplifient des problèmes existants plutôt que de les résoudre — elle emprunte le mot allemand **"Verschlimmbesserung"** (une "amélioration" qui aggrave en réalité la situation) pour résumer son scepticisme sur l'usage de ces outils en conditions réelles, notamment brownfield.

### Spec vs ticket Jira vs PRD

| Artefact | Forme | Horizon temporel |
|---|---|---|
| PRD | Livrable formel définissant ce que le produit *sera* | Instantané — écrit une fois au lancement |
| Ticket Jira | Unité de travail scopée pour le sprint | Instantané — figé dès l'approbation QA |
| Spec | Description vivante de ce que le produit *fait et doit faire* actuellement | Continu — mis à jour à chaque changement d'exigence |

- Les specs ne remplacent pas forcément Jira : par défaut elles coexistent (Jira = suivi de tâches/sprints/reporting ; spec = enregistrement exhaustif du comportement).
- Certaines équipes abandonnent totalement Jira une fois que les specs deviennent la surface d'alignement principale (y compris les PM).

### Specs vs documentation technique

- Spec produit = **quoi et pourquoi** (critères d'acceptation, workflows utilisateurs, contraintes métier, non-goals) — lisible par un non-technicien.
- Documentation technique = **comment** (architecture, contrats d'API, modèles de données, déploiement) — vit séparément (`docs/`, ADR, wiki).
- Test pratique : si la spec mentionne un endpoint API, un schéma de base de données ou un choix de framework, elle a dérivé vers le territoire technique.

### Documentation automatisée : la spec comme source de vérité (Wasowski)

- Statistiques citées pour cadrer le problème : environ **deux tiers de la documentation technique d'entreprise** ne serait plus touchée passé six mois, et **trois quarts des API en production** dévieraient de leur spécification publiée.
- Recadrage central : la documentation obsolète est un **problème architectural, pas un problème de discipline d'équipe** — la solution "plus de rigueur/plus de discipline" est essayée depuis trente ans sans succès démontré.
- Proposition de l'auteur : au lieu de compter sur la discipline humaine pour maintenir la doc à jour, positionner physiquement la documentation comme **dérivée de la spec** plutôt que comme un artefact séparé maintenu en parallèle — reprend et prolonge le principe déjà énoncé plus haut ("le code devient dérivé de la spec ; la spec devient le contrat") en l'appliquant spécifiquement à la documentation générée automatiquement.
- L'auteur signale explicitement des limites à cette promesse (où l'approche "spec comme source de la doc" cesse de fonctionner), sans que le détail de ces limites ait pu être récupéré.
- *(Article "Member-only story" très majoritairement paywallé — seuls le cadrage statistique et la thèse centrale ont pu être récupérés malgré plusieurs tentatives ; le détail des limites reconnues par l'auteur reste inaccessible.)*

### Structure du dossier `/specs`

```
/specs
├── README.md          # Index + carte de couverture
├── _template.md        # Template pour nouvelles specs
├── user-authentication.md
├── notifications.md
├── reports/             # Regrouper quand un domaine a plusieurs specs
│   ├── overview.md
│   ├── scheduling.md
│   └── export.md
├── payments/
│   ├── checkout-flow.md
│   └── refunds.md
└── archive/             # Specs remplacées (ne pas supprimer)
    └── old-feature.md
```

Règles pratiques :
- Un fichier spec par **workflow utilisateur**, pas par ticket ni par composant technique.
- Rester sous ~30 critères d'acceptation par spec ; scinder si ça grossit trop.
- Chaque exigence vit dans **une seule** spec (principe MECE : mutuellement exclusif, collectivement exhaustif). Le domaine propriétaire des données l'emporte ; les autres specs y font référence.
- Maintenir une **carte de couverture** dans le README (matrice rôles × workflows) avec des lignes **GAP** explicites pour ce qui manque.

### Formats de specs pour agents IA : deux familles, une vérité inconfortable

Complément important (Wasowski) : au-delà de la spec produit décrite ci-dessus, il existe toute une famille de **fichiers d'instructions pour agents** (`CLAUDE.md`, `AGENTS.md`, `DESIGN.md`, Spec Kit...) que beaucoup traitent, à tort selon l'auteur, comme s'ils étaient équivalents et fiables comme de la configuration.

- Thèse centrale : ces six formats ne sont pas six variantes d'une même chose — ce sont *"deux familles plus DESIGN.md"*, chacune avec un principe de fonctionnement et un usage différents ; les présenter comme des alternatives concurrentes dans un classement unique masque leurs finalités réellement distinctes.
- **La vérité inconfortable** : un fichier d'instructions n'est *"que du texte collé au prompt — et le modèle peut l'ignorer."* Ce n'est pas de la configuration au sens logiciel du terme (pas de garantie d'application).
- Preuve documentée n°1 : un cas réel de `CLAUDE.md` consommant plus de 42 000 tokens par tour de conversation à cause d'un contenu excessif — un fichier trop chargé peut devenir contre-productif.
- Preuve documentée n°2 : une étude de l'ETH Zurich montre que des fichiers de contexte **générés automatiquement** augmentent les coûts de plus de 20 % **sans améliorer l'efficacité**, alors que des fichiers **minimaux et écrits à la main** obtiennent de meilleurs résultats.
- Formats cités : `DESIGN.md`, `AGENTS.md`, `CLAUDE.md`, Spec Kit (les deux formats restants n'ont pas pu être identifiés — voir Limite de la source).
- Implication pratique : la taille et l'origine (généré vs écrit à la main) d'un fichier d'instructions comptent au moins autant que le format choisi ; cela concerne directement quiconque fait tourner des agents IA quotidiennement sur des dépôts en production (coûts opérationnels, efficacité réelle).
- *Limite de la source* : article partiellement accessible — la répartition précise des six formats en deux familles, ainsi que la matrice de recommandation annoncée par l'auteur ("quoi adopter dans son propre dépôt"), n'ont pas pu être récupérées (paywall). À compléter si l'article devient accessible.

## Ce qui va dans une spec (et ce qui n'y va pas)

Test décisif : **les contraintes réduisent l'espace de solutions ; les solutions le remplissent.**
- Spec produit = contraintes. Spec technique = solutions.
- Exemple : "Le manager doit approuver toute facture > 5000$" (spec produit) vs "Service de file d'approbation avec routage par rôle" (spec technique/ADR).

### Template minimal de spec

```markdown
# [Nom de la fonctionnalité]
**Status:** Draft | In Review | Approved | Superseded
**Owner:** [Nom / Équipe]
**Last Updated:** [YYYY-MM-DD]

## Problem
Une histoire précise montrant pourquoi le statu quo ne fonctionne pas. Nommer l'utilisateur.

## Users
| User | Role | Context |

## Goals
- [Résultat que cette fonctionnalité sert]

## Non-Goals
- [Ce qu'on ne fait délibérément pas — évite le scope creep]

## Acceptance Criteria
- **AC-1:** [Comportement concret, testable, en langage clair]

## Constraints
| Constraint | Source | Impact |

## Risks & Open Questions
- [ ] [Décision encore à trancher]
```

- Les sections **Problem** et **Users** sont souvent négligées mais essentielles : elles forcent à nommer la personne affectée avant de foncer dans les exigences.
- **Non-Goals** empêche le scope creep en rendant les exclusions explicites.
- Chaque critère d'acceptation a un ID stable (`AC-1`, `AC-2`...) référençable depuis commits, tickets, tests.
- Un critère déprécié est barré plutôt que supprimé : `~~AC-3: ...~~ [DEPRECATED: raison]` — l'historique a de la valeur.

## Ce qui fait une bonne spec

- **Pas de doublons** : chaque exigence vit dans une seule spec (principe MECE).
- **Langage clair, testable** : chaque AC doit être assez précis pour qu'un QA écrive un test dessus, sans jargon d'implémentation. Les AC vagues ("doit bien fonctionner") sont à bannir.
- **Pas de détails d'implémentation** : endpoint API, schéma BD, choix de framework → à déplacer vers un TDD ou ADR.
- **Les questions ouvertes sont une qualité, pas un défaut** : une spec sans questions ouvertes n'a probablement pas été confrontée à la réalité.
- Une spec correcte à 70% et mise à jour chaque semaine bat une spec correcte à 95% qui devient obsolète en deux mois. Itérer.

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

## Un modèle en couches : Constitution et specs par fonctionnalité

Une architecture concrète et minimaliste, en deux couches de fichiers Markdown, plus une boucle répétée à chaque fonctionnalité.

### La boucle Plan → Implement → Verify

- Cœur de la méthode, répétée pour chaque fonctionnalité.
- L'humain reste dans la boucle : il approuve le plan avant que l'agent ne code, puis vérifie le résultat après.
- *"The agent does the typing; you own the judgement."*

### Couche 1 — La Constitution (à l'échelle du projet)

Trois documents stables, écrits une fois puis mis à jour au fil des phases :

- **`mission.md`** — le *pourquoi* du projet : principes (ex. "privacy-first", "simple over clever", "fast to log") et hors-champ explicite (ex. pas de multi-utilisateur, pas d'intégration bancaire, pas d'app mobile).
- **`tech-stack.md`** — le *comment* technique : langages, frameworks, base de données, validation, tests (ex. TypeScript, Node.js, Hono, SQLite via Drizzle ORM, Zod, Vitest). Élimine les suppositions de l'agent sur les bibliothèques à utiliser.
- **`roadmap.md`** — le séquençage du travail en phases ordonnées (ex. Phase 1 : enregistrer/lister les dépenses (MVP) ; Phase 2 : catégories et résumé mensuel ; Phase 3 : rapports et export).

Recommandation pratique : rédiger la Constitution **avec** l'agent plutôt que seul — il peut interviewer l'utilisateur, proposer une structure, affiner la formulation.

### Couche 2 — Specs par fonctionnalité

Pour chaque unité de travail, trois fichiers :

- **`requirements.md`** — en langage utilisateur : user stories + contraintes (ex. "montants positifs à deux décimales", "date par défaut = aujourd'hui", "description requise").
- **`plan.md`** — l'approche technique, à **relire avant** de coder : étapes séquencées, fichiers à modifier (ex. créer la table `expenses`, définir un client DB typé, ajouter les endpoints `POST`/`GET`).
- **`validation.md`** — critères de succès mesurables sous forme de checklist testable (ex. "POST valide retourne 201", "montant négatif retourne 400", "date manquante par défaut à aujourd'hui"). Convertit un "ça a l'air fini" en "c'est fini" — chaque case non cochée après implémentation est un bug à corriger immédiatement.

### Exemple de bout en bout (tracker de dépenses)

1. Écrire la Constitution avec l'agent.
2. Spécifier la première fonctionnalité "Record & List Expenses" : requirements (user stories + contraintes), plan (5 étapes), validation (5 critères testables).
3. Implémenter : pointer l'agent vers `plan.md`, satisfaire tous les requirements, ne rien ajouter hors-plan.
4. Vérifier : parcourir `validation.md` ligne par ligne.
5. **Replanifier entre les phases** : pause délibérée après chaque fonctionnalité pour mettre à jour Constitution et roadmap, intégrer les apprentissages, corriger les décisions à la lumière du code réel (ex. Phase 1 révèle le besoin d'une liste de catégories partagées).
6. Accumulation de plusieurs phases = MVP fonctionnel — pas de prompt "chanceux", un processus répétable.

### Application aux codebases legacy

Workflow inversé pour un projet existant sans specs :
1. Pointer l'agent vers le code existant et la documentation fragmentaire.
2. Lui demander de **générer les spécifications à partir du code existant**.
3. Reconstruire la mission, inférer la tech stack, écrire les requirements implicites.
4. Relire et corriger la Constitution générée jusqu'à ce qu'elle corresponde à la réalité.
5. Ajouter les nouvelles fonctionnalités via la boucle Plan → Implement → Verify habituelle.

### Portabilité : Agent Skills et remplaçabilité de l'agent

- **Agent Skills** : empaqueter des procédures répétables dans des fichiers d'instructions réutilisables (ex. skill `feature-spec` qui capture comment écrire une spec ; skill `changelog` qui standardise la documentation).
- **Remplaçabilité de l'agent** — propriété durable et clé : l'intention vit dans le repository (specs + skills), pas dans la mémoire d'un agent particulier. Aucun verrouillage sur un outil unique : changer d'agent de codage réutilise la même Constitution, les mêmes skills, le travail continue sans rupture.
- *"Specs are the durable asset. The agent is just the worker that happens to be on shift."*

### Synthèse : trois problèmes, trois solutions

| Problème | Vibe coding | Spec-Driven Development |
|---|---|---|
| **Fidélité de l'intention** | L'intention vague laisse l'agent combler les vides | La spec écrite élimine les suppositions |
| **Dette cognitive** | Décisions en tête et dans le chat seulement | Mémoire déchargée sur des fichiers |
| **Perte de contexte** | Contexte vidé à la fermeture de session | Fichiers persistants, tout agent peut reprendre |

## Spec-first API : le cas OpenSpec + Claude Code

Un cas concret qui applique le SDD à un périmètre plus étroit et très technique : le **contrat d'API**. Ici la spec est la spécification **OpenAPI** (ex-Swagger, en YAML/JSON) elle-même, écrite *avant* l'implémentation — traitée comme "l'unique source de vérité" plutôt que comme documentation générée après coup, pour éliminer les malentendus chroniques entre équipes (frontend, backend, mobile) sur les contours d'une API.

- *"The spec isn't documentation you generate after the fact. It's the contract you design upfront."*
- Avantages : développement parallèle authentique une fois la spec verrouillée, détection précoce des problèmes de conception (ressources, pagination, conventions d'erreurs) avant la complexité de l'implémentation, génération quasi-automatique de tests/validations, onboarding simplifié (Swagger UI, Redoc générés automatiquement).
- *"Much cheaper to rename a field in a YAML file than to refactor a controller, its tests, and three downstream consumers."*

### OpenSpec : le moteur de workflow, cinq commandes

OpenSpec s'intègre à Claude Code et structure le cycle de vie de la spec API :

- **`openspec new`** — crée une spécification OpenAPI structurée à partir d'une description en langage naturel (ex. *"Bookstore API with CRUD operations on books and authors, UUID-based IDs, genre filtering, and pagination"*). Peut aussi être utilisé de façon granulaire pour une seule fonctionnalité, à fusionner plus tard.
- **`openspec explore`** — interface conversationnelle pour interroger la spec ("What endpoints exist for books?", "Show me all the schemas that reference the Book component") : utile pour l'onboarding et pour vérifier des hypothèses sans parcourir des centaines de lignes de YAML.
- **`openspec ff`** (fast-forward) — génère l'application depuis la spec : DTOs avec décorateurs de validation, contrôleurs correspondant exactement à la spec, stubs de services prêts pour la logique métier. Le code généré reflète les conventions existantes du projet (Claude Code analyse le codebase) plutôt que de sortir d'un template générique. *"Fast-forward gets you to a compilable, structurally correct starting point in seconds."*
- **`openspec apply`** — propage une modification de la spec dans un codebase existant par des **diffs chirurgicaux** (pas une régénération complète). Ex. : ajouter un champ ISBN met à jour automatiquement le schéma, les DTOs, les validations du contrôleur et les fixtures de tests. Sans cette commande, la propagation manuelle créerait assez de friction pour que les équipes abandonnent le spec-first.
- **`openspec archive`** — déclasse une spec terminée ou dépriorisée (ex. `openspec archive bookstore-reviews-v1`) sans la supprimer — elle reste référençable. Maintient la clarté de l'espace de travail actif.

### Claude Code comme infrastructure sous-jacente

- Installation : `npm install -g @anthropic-ai/claude-code`, puis `claude` pour une session interactive, ou `claude "prompt"` pour une tâche ponctuelle (ex. `claude "review my openapi.yaml and check if current NestJS implementation matches"`).
- Commandes utiles : `claude -r` (reprendre la dernière conversation), `claude config`, `claude mcp` (protocoles MCP) ; commandes slash : `/init` (initialise `CLAUDE.md`), `/memory` (édite `CLAUDE.md`), `/compact`, `/clear`, `/cost`, `/doctor`, `/review`.
- **`CLAUDE.md`** — fichier de conventions du projet, lu automatiquement par l'agent. Exemple de structure : section *API Development* (la spec OpenAPI comme source unique de vérité, toujours la mettre à jour *avant* de toucher aux contrôleurs/DTOs/services, utiliser `openspec apply` pour propager — interdiction d'éditer manuellement les couches générées, linting via `@stoplight/spectral-cli`) + section *Conventions NestJS* (décorateurs `class-validator` obligatoires, `ParseUUIDPipe` pour les UUID, réponses `DELETE` en 204 sans corps, services qui retournent `null`/`false` pour les cas non trouvés, contrôleurs qui lèvent `NotFoundException`).

### Une journée type de spec-first API

1. **Matin — requête produit** : "fonctionnalité reviews sur les livres" → `openspec new "Book reviews feature — POST /books/:bookId/reviews..."`.
2. **Revue de la spec** : lecture du YAML généré, `openspec explore` pour vérifier les schémas, partage avec l'équipe frontend, ajustement (ex. ajout d'un champ `averageRating`).
3. **Implémentation** : une fois la spec validée, `openspec ff` génère contrôleur, DTOs, stubs de service ; le développeur ne code que la logique métier.
4. **Une semaine plus tard — évolution du besoin** : nouveau champ optionnel `title` sur les reviews → édition directe de `openapi.yaml` puis `openspec apply` : DTO mis à jour avec les bons décorateurs, contrôleur inchangé, fixtures de tests actualisées automatiquement — une seule commande suffit.
5. **Fin de sprint** : la fonctionnalité reviews est livrée ; une spec exploratoire abandonnée ("moteur de recommandations") est archivée via `openspec archive`.

### Validation à l'exécution (runtime)

- Middleware `express-openapi-validator`, configuré avec `validateRequests: true` et `validateResponses: true` dans `main.ts`.
- Effet : toute réponse qui inclut des champs non spécifiés ou omet des champs requis génère une erreur immédiatement en développement, plutôt que trois semaines plus tard quand l'équipe mobile signale un bug.

### Limites et frictions

1. **Coût initial perçu comme "cérémonie"** — tension entre "concevons ça proprement" et "livrons et apprenons", surtout en petite équipe ou en prototypage exploratoire. Position pragmatique : le spec-first API convient aux APIs à consommateurs multiples ou nécessitant de la stabilité ; approche plus souple pour l'exploratoire. Les commandes `new`/`ff` réduisent drastiquement ce coût.
2. **La maintenance de la spec est un vrai travail** — une spec qui n'est plus synchronisée avec la réalité devient pire que pas de spec du tout : elle **ment**. *"If your team treats [the spec] as a one-time artifact that nobody updates, you end up with something worse than no spec — you have a lying spec."* Nécessite des validations CI qui font échouer le build en cas de dérive ; `openspec apply` rend la propagation assez bon marché pour que l'équipe le fasse réellement.
3. **L'outillage a des aspérités** — écosystème OpenAPI large mais inégal (générateurs parfois maladroits, validateurs avec des quirks, fonctionnalités avancées comme `oneOf`/`discriminator`/auth complexe qui créent de la friction). Claude Code comme couche de génération lisse une partie de ces aspérités en produisant du code qui ressemble à du travail humain plutôt qu'une sortie de template-engine.

### Conseils pratiques

1. **Revue de conception d'abord** — traiter les PR de spec comme des PR de code, impliquer frontend/backend/product avant l'implémentation ; `openspec explore` rend la revue accessible aux stakeholders non-techniques.
2. **Linter la spec** (ex. Spectral) — conventions de nommage, descriptions obligatoires sur tous les endpoints, détection de patterns anti-SDD.
3. **Versionner la spec dans le même repo que le code** — pas dans un wiki ou un repo séparé, pour que les deux côtés passent en revue ensemble.
4. **`ff` pour le scaffolding, pas comme béquille** — la spec définit le *quoi* ; l'implémentation détermine le *comment*.
5. **`/review` avant chaque PR** — plus rapide qu'une revue manuelle, détecte des écarts que des humains ratent (ex. champ de réponse `required` dans la spec mais `optional` dans le DTO).
6. **Archiver agressivement** — une spec morte est pire que pas de spec.

### Conclusion : pas une solution miracle

Le SDD appliqué à l'API n'est pas approprié à tous les projets — idéal pour les APIs consommées par plusieurs équipes ou nécessitant une stabilité à long terme. La combinaison OpenSpec + Claude Code change l'économie du SDD en réduisant les coûts mécaniques (écriture du YAML, génération du boilerplate, synchronisation, nettoyage), rendant le workflow "quelque chose qu'on peut réellement soutenir dans la durée".

- *"The spec is the product. Everything else is an implementation detail."*
- *"Agree on what you're building before you build it, write that agreement down in machine-readable format, and then use tooling to make sure you actually built what you said you would."*

## Outils du terrain : GitHub Spec-Kit et SDD-Skill

Un autre cas concret, cette fois généraliste plutôt que spécifique à l'API : **GitHub Spec-Kit** comme socle méthodologique open-source du SDD, emballé par **SDD-Skill** (Spillwave Solutions, open-source, v2.1.0) en une "compétence d'agent" portable, compatible avec 14+ assistants IA (Claude Code, GitHub Copilot, Cursor, OpenCode, Gemini, Codex...).

- Problème adressé : "les invitations vagues aboutissent à des résultats imprévisibles" — SDD-Skill propose une alternative structurée et traçable.
- Promesse centrale : *"Spec-Driven Development fait des spécifications des artefacts exécutables pilotant directement la génération de code"*, plutôt que de les reléguer à de simples documents. *"SDD-Skill represents a shift toward truly AI-native development."*

### Installation

```
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

Gestionnaire de compétences (skilz) :
```
pip install skilz
skilz install https://github.com/SpillwaveSolutions/sdd-skill
```

### Workflow Greenfield (nouveau projet) — 6 étapes

1. `specify init` — initialisation.
2. `/speckit.constitution` — définition des principes du projet *(cf. Constitution, section ci-dessus)*.
3. `/speckit.specify` — spécification des exigences.
4. `/speckit.plan` — plan technique.
5. `/speckit.tasks` — décomposition en tâches.
6. `/speckit.implement` — implémentation.

Commandes optionnelles : `/speckit.clarify`, `/speckit.analyze`, `/speckit.checklist`.

### Workflow Brownfield (code existant) — 7 étapes

1. `/speckit.brownfield` — analyse du code existant.
2. Initialisation du SDD dans le répertoire.
3. Génération d'une **constitution reflétant les patterns actuels** du code (plutôt qu'imposée depuis un vide).
4. Choix d'une stratégie de rétro-ingénierie.
5. Documentation facultative des fonctionnalités existantes.
6. Spécification de la nouvelle fonctionnalité.
7. Implémentation consciente de l'intégration avec l'existant.

### Pilotage en langage naturel

- Commandes conversationnelles directes : "Ajouter des notifications par email", "Déplacer user-notifications avant profile-management", "Qu'est-ce qui bloque le tableau de bord admin ?", "De quoi dépend user-authentication ?"
- Réponses sous forme de tableaux de bord, arbres de dépendances, barres de progression — suivi automatique du statut des fonctionnalités (ex. 20 % → 100 %) et détection des blocages.

### Transparence : résumés en 10 points

- Après chaque commande majeure : un résumé en 10 points expliquant décisions, artefacts produits, éléments à revoir, risques, prochaines étapes. Objectif explicite : éliminer la "boîte noire" habituelle des agents IA.

### Écosystème d'intégrations (Spillwave Solutions)

- **Notion Uploader/Downloader** — synchronisation Markdown/images.
- **Intégration Confluence** — documentation d'entreprise.
- **Intégration JIRA** — création/lecture de tickets (écho direct au "fossé outillage" et à la Jira Sync Skill vus plus haut).
- **Agent Skill Viewer** — évaluation de sécurité des compétences installées.

### Avantages revendiqués

- **Prévisibilité** : élimine l'imprévisibilité des prompts vagues.
- **Qualité accrue** : code plus maintenable et robuste.
- **Flexibilité** : l'agent aide à "rétablir les specs" en cas de déviation.
- **Scalabilité multi-projets** : gestion de fonctionnalités complexes sans suivi manuel.
- **Apprentissage facilité** : rampe d'accès douce vers le SDD complet.
- **Compatibilité multi-agents** : fonctionne au-delà de Claude Code.

### Limites reconnues par l'auteur

- Fonctionne "légèrement mieux avec Claude Code" — biais potentiel d'implémentation, performance inégale selon les agents (ex. OpenCode "fonctionne bien" mais pas au même niveau).
- Outil jeune : *"C'était l'une de mes premières compétences écrites. Elle pourrait utiliser de l'amour et du polish."*
- N'élimine pas le besoin d'apprentissage approfondi du framework GitHub Spec-Kit sous-jacent.

### Structure du projet et échelle de l'écosystème (documentation officielle GitHub)

D'après la documentation officielle du projet (github.github.com/spec-kit, dernière mise à jour au 16 juillet 2026) :

- Structure de fichiers générée dans le repo : `.specify/` regroupe les templates, scripts utilitaires et la **"mémoire"** du projet (y compris la constitution) ; `.github/prompts/` contient les fichiers de prompt qui apparaissent comme commandes slash dans Copilot Chat ; `.github/copilot-instructions.md` (optionnel mais recommandé) porte les règles de dépôt que l'agent doit respecter.
- Les commandes suivent un **ordre de dépendance strict de gauche à droite** : impossible de planifier avant de spécifier, impossible d'implémenter avant d'avoir des tâches — la séquence `/speckit.constitution → /speckit.specify → /speckit.plan → /speckit.tasks → /speckit.implement` n'est pas une simple convention mais une contrainte de l'outil.
- Principes fondateurs mis en avant par GitHub : développement piloté par l'intention ("intent-driven"), flexibilité du processus (utilisable étape par étape ou en workflow automatisé), spécification avant implémentation, qualité intégrée via templates et checklists.
- Échelle de l'écosystème (chiffres officiels) : plus de 121 000 étoiles GitHub, plus de 240 contributeurs, 35 intégrations d'agents IA documentées (au-delà des 30+ mentionnés par SDD-Skill), 138 extensions communautaires (70+ auteurs), 25 préréglages ("presets"), support explicite des environnements hors-ligne et "air-gapped".
- Installation confirmée identique à celle décrite par SDD-Skill (`uv tool install specify-cli --from git+https://github.com/github/spec-kit.git`, puis `specify init <project> --ai <agent>`).

### Synthèse

GitHub Spec-Kit fournit le socle méthodologique open-source du SDD (constitution → specify → plan → tasks → implement) ; SDD-Skill l'emballe en compétence d'agent portable, ajoutant la transparence (résumés en 10 points), le pilotage en langage naturel, et un chemin explicite pour le brownfield — un chaînon souvent négligé par les frameworks purement greenfield.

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

## SAGE : combiner SDD, BDD et Harness Engineering

Gustavo Barbosa (ingénieur Android senior) part d'un problème concret : copier des tickets Jira dans Claude produisait du code massivement à réécrire (conventions désalignées, mauvais patterns, comportements erronés) — la cause racine étant de sauter l'étape de réflexion pour aller directement à la génération. Sa réponse : combiner cinq pratiques existantes en un workflow nommé **SAGE** (Spec, Assert, Generate, Export), pour traiter l'IA comme un "partenaire de réflexion" plutôt qu'un autocomplete.

- *"Vague tickets became vague prompts, which became vague code, which became a back-and-forth I should have avoided with 10 minutes."*
- *"Front-load the thinking, back-load the generation."*

### Les cinq pratiques combinées

- **Spec-Driven Development (SDD)** — source unique de vérité des exigences ; ce qui n'est pas dans la spec n'est pas construit.
- **Behavior-Driven Development (BDD)** — exigences exprimées en scénarios Given/When/Then, lisibles par devs, QA, PM et parties prenantes.
- **Harness Engineering** — fournir à l'IA un contexte structuré (stack, conventions, anti-patterns) avant génération, pour un code qui adopte le "dialecte" du projet plutôt qu'un code générique. *"A good prompt gets you code. Good context gets you the right code."*
- **Test-Driven Development (TDD)** — reprend le principe (définir le comportement attendu avant l'implémentation), pas le cycle Red/Green/Refactor.
- **Architecture Decision Records (ADR)** — les décisions comportementales de l'étape Assert sont capturées avec leur justification, puis exportées vers `pr.md` et `doc.md`, créant une piste de décision versionnée aux côtés du code.

### Le workflow SAGE en 4 étapes

1. **Spec — résoudre l'ambiguïté** : l'IA interviewe le développeur avec des questions ciblées avant de rédiger la spec (~5 minutes de Q&A), puis génère `spec.md` comme source unique de vérité.
2. **Assert — confirmation comportementale** : l'IA produit `behavior.md` avec deux sections obligatoires (Questions ouvertes, Cas de test au format BDD) ; porte d'ambiguïté — les questions doivent être résolues avant la génération de code. Recadre le rôle de l'IA en "reviewer d'exigences" plutôt que générateur : *"Most developers use it as a code generator. SAGE uses it first as a requirements reviewer."*
3. **Generate — le code satisfait le contrat** : génération à partir du harness + spec + contrat comportemental ; porte dure — refus de générer si des questions ouvertes subsistent ; la revue de code devient pilotée par la spec (checklist contre la spec).
4. **Export — auto-documentation** : `pr.md` (description de PR prête à coller) et `doc.md` (référence comportementale pour l'équipe, publiable vers Confluence/Notion/Obsidian).

### Le Harness : la couche d'infrastructure

- Mis en place une fois, partagé par l'équipe via le contrôle de version : description de la stack, conventions de nommage, patterns architecturaux à adopter/éviter (ex. projet Android avec Jetpack Compose, MVI).
- Structure d'artefacts : `.sage/harness.md` + `.sage/features/<nom-fonctionnalité>/{spec.md, behavior.md}`.

### Lecture multi-disciplines des artefacts

- **Développeurs iOS** : réutilisent le même contrat comportemental pour l'implémentation spécifique à la plateforme, sans réunion de spec dupliquée.
- **Équipes backend** : extraient les scénarios de gestion d'erreurs et les exigences d'API sans deviner le contrat.
- **QA** : utilise directement les scénarios Given/When/Then comme plans de test.
- **Product Manager** : lit le journal des questions résolues comme piste d'audit des décisions, sans lire le code.

### Intégrations optionnelles

- **MCP** — récupère la documentation à jour des bibliothèques (évite les usages d'API obsolètes).
- **Connecteurs Jira/Linear/Asana/Trello** — importe automatiquement titres, descriptions, critères d'acceptation des tickets.
- **GitHub CLI** — ouvre des PR programmatiquement.
- **MCP Confluence/Notion/Obsidian** — publie `doc.md` en externe.
- Compatible avec Claude, Cursor, GitHub Copilot, ChatGPT ou tout IA suivant des instructions — aucune installation requise. Prompts disponibles dans le dépôt du projet.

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

## Specs et gestion de projet

Deux modèles valables, selon l'équipe :

| Facteur | Specs + Jira | Specs + dossier `/tasks` |
|---|---|---|
| Idéal quand | L'organisation a besoin de Jira pour reporting/audit/time tracking | Petite/moyenne équipe qui optimise la vitesse |
| Exigences | `/specs` (source de vérité) | `/specs` (source de vérité) |
| Suivi de tâches | Epics/stories Jira | Dossier `/tasks` de fichiers Markdown |
| Piste d'audit | Historique Jira + Git | Historique Git + revues de PR |

- La plupart des projets d'entreprise combinent Specs + Jira, chaque outil faisant ce qu'il fait de mieux.
- Une skill de synchronisation Jira peut pousser les critères d'acceptation des specs vers Jira comme epics/stories.

## Le fossé outillage : synchroniser specs et outils PM

Le spec-driven development, excellent pour la productivité individuelle, reste **invisible à l'organisation** s'il ne se connecte pas aux outils que l'équipe utilise réellement (Jira, Azure DevOps). Approfondissement de la "Jira Sync Skill" évoquée plus haut : concevoir cette synchronisation bidirectionnelle est un problème d'ingénierie à part entière, avec ses propres pièges.

### Le problème des deux mondes

- **Monde inférieur** : specs Markdown dans le repo — idéales pour développeurs et agents IA. **Monde supérieur** : outils PM où vivent sprints, assignations, story points.
- Sans pont entre les deux, quelqu'un retape manuellement les tâches d'un monde vers l'autre — les deux systèmes divergent en quelques semaines. Exemple vécu : un ticket Jira promettait "export CSV", la spec disait "CSV ou JSON" — l'écart n'a été détecté qu'au retour d'un client.
- "Choisir un seul outil" ne résout rien : le Markdown apporte versioning (la spec au commit X décrit le système exact à ce commit), lisibilité native pour les agents IA, branchement (deux visions en deux branches, review en PR), co-review (specs et code dans le même diff) — mais ne fournit ni capacité de sprint, ni gestion de dépendances, ni rollups exécutifs, ni workflow auditable pour la direction.

### Principe fondateur : "Specs are truth, tools are the view"

Trois règles immuables pour faire coexister les deux mondes sans qu'ils divergent :

1. **Autorité du contenu** — titre, description, critères d'acceptation, décomposition en tâches : authoritaires en Markdown, dans le repo. Source de vérité du *quoi*.
2. **Autorité de l'exécution** — assigné, sprint, statut, story points, suivi du temps : authoritaires dans l'outil PM. Source de vérité du *comment*.
3. **Identifiant stable** — un seul ID existe dans les deux systèmes et ne change jamais après création. Sans cette règle : échec garanti (des identifiants basés sur des chemins de fichiers ou des titres de heading se cassent au premier renommage/suppression).

### Concevoir le moteur de synchronisation bidirectionnel

- **Trigger repo → PM** : GitHub Action / pipeline ADO déclenché au merge. Parse les specs, diffère contre le dernier snapshot connu, pousse le contenu vers l'outil PM.
- **Trigger PM → repo** : endpoint HTTP persistant (Azure Function, Cloudflare Worker) qui accepte les webhooks PM et met à jour le frontmatter des fichiers spec. (GitHub Actions ne peut pas recevoir de webhooks externes — un endpoint permanent est nécessaire.)
- Règle de sécurité du moteur : **contenu et état sont strictement séparés** ; chaque trigger ne peut écrire que dans son propre domaine d'autorité, jamais écraser les champs de l'autre côté. Ceci prévient les destructions accidentelles de données.

### Le contrat d'identifiant

Format frontmatter d'une tâche :
```yaml
---
id: TASK-042
work_item_id:   # vide au départ, rempli par le moteur
# autres champs d'état : assigné, sprint, statut
---
[Contenu markdown authoritaire : titre, description, critères...]
```

- Le bloc "état" (assigné, sprint, statut) est auto-généré par le moteur et éditable seulement côté outil PM.
- Le contenu (titre, description, critères) est édité dans le repo ; toute édition faite directement dans l'outil PM est **réécrite** au prochain cycle de synchronisation.
- Astuce pratique : ajouter un bandeau "last synced from repo — edit in spec.md" dans le ticket PM pour limiter la confusion (n'empêche pas tout le monde, mais le moteur regagne toujours la main au cycle suivant).

### Cartographie de la hiérarchie

- Chaque outil nomme différemment ses niveaux (Spec/Plan/Story/Task vs Epic/Feature/Story/Task...). Solution : fichier de config `.spec-sync.yml` à la racine du repo, avec un bloc par provider :
```yaml
hierarchy:
  spec: Epic (Jira) / Feature (ADO)
  plan: Story
  story: Task
  task: Sub-task
```
- Même moteur, configs différentes → support de nouveaux outils (Linear, GitHub Issues...) par ajout d'un bloc provider, pas par réécriture du code.
- Point de friction fréquent en entreprise : les champs personnalisés nécessaires (`Custom.SpecId`, `Custom.SpecUrl`) demandent un accès admin/template — souvent le premier blocage, avant même d'écrire du code.

### Prévisualisation de la synchronisation dans la PR (dry-run)

- Fonctionnalité jugée la plus utile par l'auteur : avant le merge, un dry-run affiche "Merger ceci créera 3 work items, en mettra à jour 5, en fermera 1."
- Élimine l'anxiété de la synchronisation et révèle immédiatement les bugs (ex : mauvais work item fermé par erreur).
- Limite : Jira/ADO n'offrent pas de vrai dry-run côté API — il faut simuler côté client (validateurs de champs, transitions de workflow, permissions), avec le risque que la simulation diverge de la réalité. Une réconciliation post-merge reste nécessaire pour détecter les écarts.

### Cas limites à gérer explicitement

- **PM crée une story directement dans l'outil** (urgence, habitude) : au cycle suivant, le moteur détecte l'orphelin et ouvre une PR ajoutant un stub Markdown avec l'ID pré-rempli, à charge du dev de l'étoffer. `main` n'est jamais sans spec correspondante.
- **Suppression d'une tâche côté repo** : ne jamais supprimer silencieusement le work item côté PM (un audit qui cherche un ticket supprimé sans trace = incident). À la place : transition vers un statut `Removed`/`Won't Do` avec historique conservé ; une vraie suppression nécessite un champ explicite `deleted: true` en frontmatter, visible en diff de PR, avec approbation humaine.
- Principe général : **aucun des deux systèmes ne peut détruire silencieusement les données de l'autre**.

### Ce qui reste non résolu

Un inventaire honnête des lacunes, à connaître avant de se lancer dans la construction d'un tel moteur :

1. **Conditions de course** — merge d'une spec pendant qu'un PM édite l'assigné : pas d'ordre naturel entre les deux événements. Palliatif actuel : "dernier écrivain gagne" + file de réconciliation (fonctionne la plupart du temps, pas toujours).
2. **Collisions d'ID sur branches parallèles** — deux devs sur deux branches génèrent le même `TASK-042` avant merge. Palliatif : réservation de plages d'ID par branche (peu élégant) ; les UUID réglent le problème mais sacrifient la lisibilité.
3. **Le "read-only" côté outil PM reste aspirationnel** — ni Jira ni ADO n'offrent un vrai verrou en lecture seule par champ pour les non-bots ; on le simule via règles de workflow, field configs, screen schemes — combat permanent avec l'admin de l'outil.
4. **Migration d'un backlog existant** — le design suppose un projet greenfield ; rétropopuler des milliers d'items Jira existants en stubs Markdown est un problème différent, non résolu ici.
5. **Travail non-code** — designs, runbooks ops, tâches marketing : une part importante du vrai backlog ne provient pas du repo ; l'hypothèse "le repo est l'origine de tout" casse dès que des équipes non-ingénierie partagent le même board.
6. **Rebases et force-push** — la logique "diff contre le dernier snapshot" suppose un historique stable ; une réécriture de `main` produit un diff fantôme géant, sans réponse propre au-delà de "ne pas faire ça".
7. **Coût réel** — une version MVP prend quelques semaines à un bon ingénieur ; une version qui survit à tous les points ci-dessus représente plutôt un trimestre complet, plus une maintenance continue.
8. **Auth et secrets** — le moteur a besoin de credentials des deux côtés (PAT, GitHub App, service principal) ; leur stockage, rotation, révocation au départ d'un employé sont des questions que les revues d'entreprise poseront dès le premier jour.

L'auteur anticipe que cette classe d'outillage finira par être résolue comme produit par quelqu'un qui la construit correctement une fois, et la vend — plutôt que réinventée en interne par chaque équipe.

### Impact observé quand la synchronisation fonctionne

- Le PM arrête de maintenir un backlog fantôme en parallèle des specs.
- Les sprint reviews accélèrent : mêmes items en revue que ceux qui pilotent le code.
- Quand un agent IA travaille sur `TASK-042`, le work item passe automatiquement "in progress" sans intervention manuelle dans Jira.
- La piste d'audit exigence → commit devient une requête plutôt qu'une chasse au trésor.
- Changement de perception : le spec-driven development cesse d'être une "habitude privée isolée" pour devenir "la façon dont l'équipe travaille."

## Mise en pratique

**Règle unique du workflow quotidien : toujours mettre à jour la spec avant d'écrire du code.**

Boucle en 4 étapes :
1. **Les exigences arrivent** (peu importe le canal : appel, ticket, email, transcript).
2. **Le développeur (ou le PM) met à jour la spec**, avec l'aide de l'IA pour structurer l'input brut selon le template.
3. **Le PM relit** le changement de spec (diff de PR ou aperçu Markdown). Le diff *est* le contrat.
4. **Le développeur implémente avec l'IA**, en la pointant vers la spec mise à jour et le `git diff`.

### Aller plus loin : la commande `/spec`

Chez Tecknoworks (>15 équipes de dev, 5-6 utilisant SDD), une seule commande slash `/spec` route vers trois skills spécialisées selon l'intention exprimée en langage naturel :

1. **Spec Manager Skill** — bootstrap, création, mise à jour, revue, archivage des specs. Applique les conventions (template, nommage, MECE). Le mode le plus délicat est le **bootstrap depuis un document technique** : l'IA a tendance à reproduire des détails techniques verbatim (produisant des specs qui ressemblent à des TDD repackagés). Contre-mesure : une étape d'**abstraction ascendante** — pour chaque énoncé technique, se demander "qu'est-ce que l'utilisateur essaie d'accomplir ?" et écrire cela à la place. Test en 3 questions pour savoir si quelque chose relève d'une spec produit :
   1. Un utilisateur dépend-il du résultat ?
   2. Peut-on le décrire sans protocole ni implémentation ?
   3. Un stakeholder non-technique aurait-il besoin de le valider ?

2. **Spec Implementer Skill** — transforme les changements de spec en code fonctionnel. Boucle : charger la spec complète → détecter les changements via `git diff` → explorer le code pour les patterns existants → planifier → implémenter incrémentalement → vérifier chaque AC avant de commit. Règle clé : **ne jamais dévier silencieusement de la spec** — en cas de conflit, le signaler comme "Risk & Open Question" pour décision humaine plutôt que de deviner.

3. **Jira Sync Skill** (optionnelle) — 3 modes : Specs → Jira (push des AC en stories), Jira → Specs (bootstrap depuis un backlog existant), et **Drift Check** (rapport d'écart entre les deux). Règles anti-échec : ne jamais créer de doublons, ne jamais écraser les métadonnées Jira (assigné, sprint, statut, points), ne jamais réécrire silencieusement le texte d'une story. (Voir la section *Le fossé outillage* ci-dessous pour une conception détaillée de ce type de moteur de synchronisation.)

### Exemple de bout en bout (`/spec`)

Cas illustratif : file de revue de factures (Maya en AP re-saisit 80-120 PDF/jour, approbation double pour >5000$ par Tariq, intégration ERP sous 24h).
1. `/spec generate from these requirements: [...]` → crée `/specs/invoice-review.md` avec Problem, Users, Goals, Non-Goals, AC, Constraints, Open Questions.
2. Relecture/validation développeur + PM via diff de PR.
3. `/spec implement` → génère le code (service d'extraction, UI de revue, pipeline de confiance, approbation à deux niveaux, sync ERP...), vérifiant chaque AC.
4. `/spec sync to Jira` (optionnel) → pousse la spec en epic + 8 stories, labellisées pour traçabilité.

## Au-delà du code

Les gains apportés par l'IA au code s'appliquent à tout ce qui dépend de la spec.

### Génération de cas de test QA

- Les critères d'acceptation étant déjà structurés dans la spec, l'IA génère les cas de test (scénarios Given/When/Then) en quelques secondes, y compris des cas limites oubliés.
- Le rôle du QA passe de la **rédaction** à la **validation, l'expansion et l'exécution** des tests.
- Si les cas de test sont versionnés avec la spec, ils restent synchronisés avec les exigences — plus de dérive.

### Gestion des tâches avec un dossier `/tasks`

- Même logique que pour les specs : un dossier `/tasks` de fichiers Markdown versionnés aux côtés de `/specs` et du code.
- Un fichier de tâches par fonctionnalité/domaine, chaque entrée référence un AC ID, avec statut (Not Started / In Progress / Done) et questions ouvertes inline.
- Avantages : un seul modèle mental (tout est Markdown/diffable), pas de dérive (lien direct AC ↔ tâche), revue sans friction (spec + tâches + implémentation dans un seul diff de PR).
- Pour les organisations ayant besoin de Jira (reporting, audit, compliance), ce pattern ne le remplace pas.

## Par où commencer

Message clé : **arrêtez de jeter vos prompts.** Le prompt *est* votre spec — capturez-le une fois, versionnez-le, laissez l'IA régénérer le code au fil de l'évolution de la spec.

Plan concret pour la semaine :
1. Choisir une petite fonctionnalité (nouvelle ou en cours de changement actif).
2. Écrire ou bootstrapper sa spec avec le template (workflow utilisateur, AC, contraintes, non-goals).
3. Obtenir la validation du PM — le diff est le contrat.
4. Pointer l'IA vers la spec pour l'implémentation (nouvelle fonctionnalité : génération directe ; fonctionnalité existante : mettre à jour la spec d'abord, puis implémenter à partir du diff).
5. Pour chaque nouveau changement, toujours mettre à jour la spec en premier.

## Adopter le SDD en équipe : conduite du changement (6 à 8 semaines)

Jusqu'ici, les articles traités décrivent surtout la pratique individuelle ou les outils du SDD. Celui-ci change d'angle : comment une **équipe entière** adopte le SDD sans perdre en vélocité — un problème de conduite du changement, pas seulement de méthode ou d'outillage.

### Le vrai obstacle : culturel, pas technique

- Argument central : des méthodologies qui ont pourtant fait leurs preuves échouent à l'adoption pour des raisons culturelles et séquentielles, pas techniques — *"the barrier has never been evidential. It's cultural and sequential."*
- Parallèle frappant avec le Test-Driven Development (TDD) : adoption réelle mesurée à 1-8 % (données IDE) contre 25 % d'auto-déclaration, alors que le TDD réduit les défauts de 40 à 90 % selon les études citées — écart révélateur entre l'adhésion affichée et la pratique réelle.
- Les transformations d'équipe échouent dans 47 à 85 % des cas ; un ralentissement transitoire de vélocité de 15 à 35 % est comparable à la période de friction déjà connue pour le TDD.
- Le SDD n'invente pas ce problème, il vise à le résoudre : le Standish CHAOS Report chiffre depuis des décennies à environ 37 % la part des échecs de projets IT liée aux exigences/spécifications (déficit d'engagement utilisateur, exigences incomplètes, exigences changeantes — ~36,9 % combinés selon le rapport CHAOS classique).
- Échecs d'implémentation typiques identifiés : pilotes qui déraillent, résistance des développeurs seniors qui perçoivent les specs comme de la bureaucratie, chute de vélocité sous le regard scrutateur de la direction pendant la transition.
- Trois causes réelles d'échec, sans rapport avec le choix de l'outil : absence de diagnostic préalable (acheter un framework avant de savoir où l'intention se perd), approche "big-bang" plutôt qu'un pilote, et la spec comme "théâtre de documentation" — un fichier bien formaté que rien n'impose. Une quatrième cause, la plus insidieuse, tient à la **courbe du changement de Satir** : après l'introduction d'une nouvelle pratique, la vélocité chute temporairement avant de rebondir ; un dirigeant qui panique dans cette phase de "chaos" et annule l'implémentation confond une baisse normale et transitoire avec un signal d'échec.

### Les sept étapes du runbook (PDF complet fourni par l'utilisateur)

Titre complet de l'article : *"Team Transition to SDD in 6–8 Weeks Without Velocity Loss — 7 Steps"*. Chaque étape associe une action, un artefact et une métrique de succès.

1. **Diagnostic — trouver où l'intention se perd** : audit rétrospectif des cinq derniers déploiements, comptant les cycles de retouche ("rework") causés par des lacunes d'exigences et les bugs d'intégration nés de suppositions non confirmées entre équipes — c'est la baseline "avant". Distingue deux types d'écarts : l'**écart intention→spec** (un cas oublié lors du cadrage, problème de conversation) et l'**écart spec→implémentation** (le code dévie d'une spec pourtant claire, problème d'application). Nomme le phénomène **spec drift** : le code évolue sous la pression des correctifs rapides pendant que la spec reste figée, jusqu'à ce que la documentation ne décrive plus ce que le système fait réellement. Artefact : `audit-drift.md`. Métrique : le **taux de retouche (rework rate)**.
2. **Sélection de l'outil selon le profil d'équipe, pas selon le battage médiatique** : pour une équipe existante en brownfield, les outils légers et orientés **delta spec** (décrivant uniquement le changement — ajouté/modifié/supprimé — plutôt que tout le système) l'emportent sur les systèmes multi-agents lourds, sources de surcoût de coordination sans valeur ajoutée. Grille de décision rapide citée : Claude Code → outillage SDD léger avec compétences terminal dédiées ; Cursor → Plan Mode + spec via la couche MCP ; contexte AWS → outillage natif AWS avec intégration IDE ; besoin d'absence de lock-in → outillage open-source léger à delta specs. Artefact : `constitution.md` (règles non négociables : architecture, sécurité, conventions de nommage, standards de test). Métrique : temps d'onboarding d'un nouveau développeur sous 1 heure.
3. **Bootcamp d'écriture de specs en une journée** : la compétence à plus fort effet de levier de toute l'implémentation, plus déterminante que le choix de l'outil — séparer clairement le "quoi" du "comment" réduit drastiquement l'incertitude du modèle. Enseigne trois types de specs (fonctionnelle, technique, comportementale) et la notation **EARS** en cinq gabarits : Ubiquitous (*"The system SHALL..."*), Event-driven (*"WHEN... THE system SHALL..."*), State-driven (*"WHILE... THE system SHALL..."*), Unwanted (*"IF... THEN THE system SHALL..."*), Optional (*"WHERE... THE system SHALL..."*). Artefacts : gabarits `spec.md`/`plan.md`/`tasks.md`. Métrique : le **test Zero-Readiness** — un agent doit pouvoir accomplir la tâche à partir de la seule documentation, sans poser de question ; s'il doit demander une clarification, la spec n'est pas prête.
4. **Pilote sur une fonctionnalité qui prouve la valeur** : jamais de "big-bang" — la littérature sur le scaling agile est unanime, les transformations descendantes en un coup échouent bien plus souvent que les preuves de concept incrémentales. Le pilote est autant une démonstration politique (preuve sociale pour les sceptiques) qu'un exercice technique. Critères d'un bon pilote : complexité moyenne, 2 à 4 semaines, couverture de tests existante, 3 à 5 volontaires enthousiastes ; jamais le cœur critique d'un monolithe. Risque du "faux pilote" dans les deux sens : trop trivial, il ne prouve rien ; trop risqué, chaque incident est imputé à la méthode plutôt qu'au projet. Artefact : branche isolée avec delta spec, code et tests. Métrique : réduction d'au moins 30 % du délai de livraison de la fonctionnalité par rapport à la moyenne de l'équipe (seuil minimal recommandé par l'auteur, pas un benchmark publié).
5. **Documentation vivante : la spec qui vit dans le repo** : une spec hors du repo (Notion, Confluence) dérive dès la première pression de deadline, exactement comme la documentation obsolète diagnostiquée à l'étape 1. Trois niveaux de durabilité (retrouvant la typologie de Böckeler) : *spec-first* (échafaudage jetable après génération), *spec-anchored* (la spec vit avec le code tout au long du cycle de vie — cible recommandée pour une équipe en cours d'adoption) et *spec-as-source* (la spec devient le seul fichier édité par un humain — objectif à long terme une fois l'adoption installée). Piège nommé **"markdown monster"** : générer des milliers de lignes de Markdown pour quelques centaines de lignes de code — la spec doit réduire l'ambiguïté, pas produire du volume ; si la relire prend plus de temps que de relire le code, quelque chose s'est mal passé. Artefact : dossier `specs/` organisé par capacité, avec un état delta (proposition → application → archivage).
6. **Porte CI/CD : la spec qui casse le build** : le moment clé du runbook — la frontière entre SDD et "théâtre de documentation" est l'application forcée : un document consultatif dérive, un contrat appliqué ne dérive pas. Mécanisme : un **CI/CD gate** bloque automatiquement une fusion dès que le code diverge de la spec, via un **contract test** (test automatisé vérifiant que l'implémentation respecte le contrat) ou un validateur de schéma en CI ; la revue de spec devient un check obligatoire en protection de branche. Principe clé : **"indicator-first, gate-later"** — activer d'abord la règle en mode dry-run pendant au moins deux sprints pour construire la confiance sans provoquer de révolte, puis la durcir en blocage réel. Enjeu spécifique à l'ère de l'IA : sans porte de contrôle, le taux de vulnérabilités de sécurité dans du code généré par IA atteindrait jusqu'à 45 % des tâches de codage en conditions de test (Veracode, 2025) — la discipline de spec transforme une génération de code rapide en génération de code sûre. Artefact : script de conformité OpenAPI/AsyncAPI exécuté sur chaque PR. Métrique : un **Contract Drift Rate** de zéro en production.
7. **Mise à l'échelle et métriques qui ne mentent pas** : ne mettre à l'échelle qu'un processus déjà prouvé — étendre un pattern établi plutôt que rejouer un pilote depuis zéro, avec un réseau de "champions" à raison d'environ un champion pour 5 à 8 développeurs (ratio recommandé par l'auteur, pas un benchmark publié). Indicateurs crédibles à suivre : taux de retouche et délai de livraison (baseline avant/après des étapes 1 et 4), **taux d'évasion de défauts (defect escape rate)** — pourcentage de défauts ayant franchi la QA jusqu'en production, sous 5 % étant bon et sous 2 % excellent —, et pourcentage de fonctionnalités avec spec approuvée avant le code, avec un seuil de 70 % d'adoption avant toute expansion supplémentaire. À écarter : les métriques de vanité (nombre de specs écrites, longueur en lignes, couverture de code sans lien avec les défauts réels) qui ne disent rien de la qualité.

### Cinq pièges qui font échouer l'implémentation

- **SpecFall** : installer la cérémonie du SDD sans changer la culture de travail — équivalent du "Scrumerfall" ; la spec devient une surcharge administrative cochée en formulaire plutôt qu'un exercice de conception. Antidote : une spec écrite comme de l'ingénierie, relue comme du code.
- **Markdown monster** : cf. étape 5 — le volume de Markdown déguisé en rigueur.
- **Surcharge sur les petites tâches** : appliquer le SDD complet à un correctif mineur revient à "enfoncer un clou avec une enclume" — réserver le formalisme complet aux fonctionnalités multi-modules et au code legacy à forte ambiguïté.
- **Résistance des développeurs seniors** : la source n'est pas le changement lui-même mais ce qu'il représente — perte d'autonomie, identité menacée ("c'est moi qui maintiens ce système en vie"), et **aversion à la perte** (une peur de perdre ce qui est familier plus forte que le désir de gagner quelque chose de nouveau). Un mandat descendant échoue presque systématiquement ici. Ce qui fonctionne : l'influence par les pairs, la co-écriture, et le **pattern "champion-sceptique"** — inviter le développeur senior le plus sceptique comme "sceptique officiel" et utiliser ses critiques pour améliorer le déploiement. Adapter l'argument au profil : au développeur senior, dire que la spec est de l'architecture ; au PM débordé, dire qu'elle réduit les disputes sur la définition de "terminé" ; à la QA, dire qu'elle réduit les défauts en production.
- **Panique du dirigeant en phase de chaos** : la baisse de vélocité en semaine 2-3 est la courbe de Satir, pas un signal d'échec — le dirigeant qui comprend cela renforce le soutien plutôt que d'annuler l'implémentation à quelques jours du rebond.

### Checklist de préparation

Cinq points à cocher avant de démarrer : diagnostic avant outillage (un chiffre, pas une impression) ; pilote plutôt que big-bang ; spec appliquée en CI/CD en mode "indicator-first, gate-later" ; métriques qui ne mentent pas (retouche, délai, taux d'évasion de défauts — jamais le nombre de specs) ; une carte de résistance de l'équipe et un argument par profil pour l'étape la plus difficile, humaine plutôt que technique.

Citation de conclusion de l'auteur, après dix ans à observer des pratiques d'ingénierie réussir ou échouer : *"an implementation doesn't fall apart on the tool — it falls apart on the sequence and on the moment the leader loses their nerve."*

---

## Glossaire

Section créée lors du traitement des articles AgentSpec (Uriel) et Next Trends (Papalini), puis complétée par une relecture intégrale du document couvrant l'ensemble des articles traités — à compléter au fil des prochains articles traités (voir CLAUDE.md, "Section Glossaire").

- **ADR (Architecture Decision Record)** : document court capturant une décision d'architecture, son contexte et ses conséquences ; utilisé par SAGE aux côtés du SDD/BDD, produit systématiquement en phase DESIGN par AgentSpec.
- **Agent Skill (Skill)** : procédure ou compétence d'agent IA empaquetée dans un fichier d'instructions réutilisable et versionné (ex. skill `feature-spec`, `changelog`) ; rend l'intention portable d'un agent à l'autre plutôt que dépendante de la mémoire d'un outil particulier (pattern Constitution + couches, AgentSpec, SDD-Skill).
- **AI-DLC (AI-Driven Development Life Cycle)** : méthodologie officielle AWS (Raja SP, 31 juillet 2025) qui remplace l'intégralité du cycle de vie logiciel (SDLC) par une exécution pilotée par l'IA sous supervision humaine ("AI proposes, human approves"), en trois phases : Inception, Construction, Operations.
- **Atomic Slices** : découpage d'une spec massive en plusieurs specs indépendantes et testables selon le framework INVEST (Independent, Negotiable, Valuable, Estimable, Small, Testable) — réduit les hallucinations liées à la saturation de la fenêtre de contexte (pilier 5 des "10 piliers du SDD", Visrow).
- **BDD (Behavior-Driven Development)** : pratique de développement pilotée par le comportement (scénarios Given/When/Then), combinée au SDD dans SAGE.
- **Bolt** : dans AI-DLC, cycle de travail court et intense (mesuré en heures/jours) qui remplace le sprint agile classique.
- **Brownfield / Greenfield** : projet existant à faire évoluer (brownfield) vs projet nouveau démarré de zéro (greenfield) ; distinction structurante de plusieurs frameworks SDD (workflows brownfield/greenfield de SDD-Skill, positionnement brownfield d'OpenSpec selon MarkTechPost).
- **CI/CD (Continuous Integration / Continuous Delivery, intégration/livraison continue)** : chaîne d'automatisation de build/test/déploiement ; sert de porte de qualité dans les runbooks de transition SDD et dans les 6 portes de qualité de Don Cheli.
- **CI/CD gate (porte CI/CD)** : mécanisme automatisé qui bloque une fusion de code dès que celui-ci diverge de la spec (via un contract test ou un validateur de schéma) ; étape 6 du runbook de transition de Wasowski, appliquée selon le principe "indicator-first, gate-later".
- **Cognitive contract (contrat cognitif)** : ensemble de règles de comportement imposées aux agents d'un framework SDD ; dans AgentSpec, quatre principes — KB-first (vérifier la base de connaissance locale avant une source externe), Confidence-scored (calculer un score de confiance à partir des preuves plutôt que s'auto-affirmer), Escalation-aware (transmettre la main à un autre agent hors de son domaine) et Quality-gated (checklist de pré-vol avant de répondre).
- **Constitution** : fichier Markdown de règles immuables appliqué à chaque changement/session par un agent IA ; concept central de GitHub Spec-Kit, repris de façon indépendante dans le pattern "Constitution + specs par fonctionnalité".
- **Contract Drift Rate** : métrique de succès visée à zéro en production dans le runbook de transition de Wasowski — taux de divergence constatée entre un contrat/spec et son implémentation malgré la porte CI/CD.
- **Contract test** : test automatisé vérifiant que l'implémentation respecte le contrat/la spec ; mécanisme central de la porte CI/CD (étape 6 du runbook de Wasowski).
- **Context drift** : perte progressive, par le modèle, du contexte/de l'intention d'origine au fil d'une session de travail longue ou d'un changement portant sur trop de fichiers à la fois ; contré par la discipline "une tâche = une fenêtre de contexte" et des critères d'acceptation explicites (Wasowski). À distinguer du "context rot" (dégradation cumulative par petites hallucinations), phénomène voisin mais nommé indépendamment par Papalini.
- **Context rot** : dégradation progressive de la mémoire conversationnelle d'un LLM au fil d'une session non contrainte — de petites hallucinations s'accumulent jusqu'à faire contredire à l'IA ses propres décisions architecturales antérieures (terme forgé par Papalini).
- **Courbe de Satir (Satir change curve)** : modèle de conduite du changement selon lequel l'introduction d'une nouvelle pratique provoque une chute temporaire de performance ("chaos") avant un rebond ; utilisé par Wasowski pour expliquer pourquoi un dirigeant qui panique pendant cette phase et annule l'implémentation confond une baisse normale et transitoire avec un signal d'échec.
- **Defect escape rate (taux d'évasion de défauts)** : pourcentage de défauts ayant franchi la QA jusqu'en production ; métrique de succès du runbook de Wasowski (sous 5 % bon, sous 2 % excellent).
- **Delta spec** : spec décrivant uniquement le changement (ajouté/modifié/supprimé) plutôt que l'intégralité du système ; recommandée par Wasowski pour l'outillage léger en contexte brownfield.
- **Dry-run** : exécution ou prévisualisation à blanc d'un processus (ex. synchronisation specs ↔ outil PM) avant application réelle, généralement affichée dans une pull request pour validation humaine préalable (Kishan).
- **EARS (Easy Approach to Requirements Syntax)** : format d'écriture de critères d'acceptation quasi standard de facto (ex. `WHEN [condition] THEN the system SHALL [comportement]`), utilisé par Kiro et par MUSUBIX pour la traçabilité exigences → code.
- **Exit gate (porte de sortie)** : mécanisme verrouillant le passage à la phase suivante d'un workflow SDD tant que les critères de la phase courante ne sont pas explicitement validés (AgentSpec, phase par phase).
- **Fail-closed** : stratégie de sécurité par défaut qui bloque (fait échouer) un build ou un processus en cas de doute plutôt que de le laisser passer — appliquée à l'hygiène des paquets/dépendances (tendance 5, Papalini).
- **Harness Engineering** : pratique consistant à construire un harnais de vérification/contexte partagé autour du développement piloté par l'IA (SAGE combine SDD, BDD et Harness Engineering).
- **Information Engineering** : méthodologie de modélisation formelle des années 1980-90 où un modèle sert de source de vérité pour générer le système ; échec emblématique du programme Tax Systems Modernization de l'IRS (1986-1997, ~4 Md$) ; citée par Wasowski comme première vague historique du même principe que le SDD.
- **Intent kernel (noyau d'intention)** : structure standardisée à cinq champs (Problem, Capabilities, Constraints, Non-goals, Success signal) produite par une phase de "Discovery" pré-spec, qui distille des données non structurées avant génération de spec (tendance 2, Papalini).
- **Junior driver / Senior navigator** : métaphore de pair programming inversée pour le SDD (Wasowski) — l'IA comme "junior driver" qui tape le code vite et avec assurance mais sans intuition architecturale, l'humain comme "senior navigator" qui fixe le contrat, définit les cas limites et relit chaque changement ; recoupe le "literal-minded pair programmer" de Papalini.
- **KB (Knowledge Base, base de connaissances)** : ensemble de domaines de connaissance métier consultés par les agents spécialisés d'un framework SDD (ex. 23-24 domaines dans AgentSpec : dbt, Spark, Airflow, lakehouse, cloud...).
- **Literal-minded pair programmer** : métaphore de Papalini pour l'IA en SDD — un collaborateur très capable, mais dont la fiabilité est strictement bornée par la précision de l'intention qu'on lui fournit.
- **Living Documentation** : documentation dérivée directement d'artefacts exécutables (specs OpenAPI/Swagger, schémas Zod) plutôt que rédigée et maintenue séparément — garantit l'alignement implémentation/design par construction (pilier 8 des "10 piliers du SDD").
- **Lost in the Middle** : phénomène par lequel un modèle IA perd ou ignore des détails situés au milieu de documents très longs ; contre-mesure : délégation à des sous-agents sur des fragments de spec plus petits (pilier 10 des "10 piliers du SDD").
- **Markdown monster** : dérive consistant à générer un volume disproportionné de Markdown (des milliers de lignes de spec pour quelques centaines de lignes de code) qui déguise le volume en rigueur au lieu de réduire l'ambiguïté (Wasowski, étape 5 du runbook de transition).
- **MCP (Model Context Protocol)** : protocole standard permettant à un agent IA de se connecter à des sources de contexte ou outils externes (ex. Context7 MCP pour étendre AgentSpec, private-journal-mcp pour Superpowers, Tessl doublant de serveur MCP).
- **MDA (Model-Driven Architecture)** : formalisation par l'OMG en 2001 du principe "le modèle comme source de vérité, le code généré automatiquement" ; deuxième vague historique du même modèle d'abstraction que le SDD, après l'Information Engineering et avant le SDD lui-même (Wasowski).
- **MDD (Model-Driven Development)** : approche antérieure au SDD générant du code depuis des modèles formels ; comparée au SDD par Wasowski pour ses échecs historiques (complexité, rigidité des outils).
- **MECE (Mutually Exclusive, Collectively Exhaustive)** : principe voulant que chaque exigence ne vive que dans une seule spec, sans doublon ni trou ; règle structurante de l'organisation du dossier `/specs`.
- **Memory bank** : contexte général et permanent d'un projet, distinct des specs propres à chaque tâche ; concept de "steering" chez Kiro (AWS), défini également par Böckeler.
- **Mission Control** : modèle d'orchestration où un agent parent coordonne des sous-agents spécialistes (recherche, implémentation, vérification, revue) plutôt que de tout exécuter dans une seule fenêtre de contexte (tendance 3, Papalini).
- **Mob Elaboration / Mob Construction** : rituels des phases Inception et Construction d'AI-DLC, qui reprennent l'esprit du mob programming agile mais appliqué à la collaboration humain-IA plutôt qu'humain-humain.
- **Non-delegation zones (zones de non-délégation)** : domaines (multi-tenancy, contrôle d'accès, politiques de mémoire) que l'IA sous-spécifie systématiquement si les règles d'isolation ne sont pas explicitées, et qu'on ne peut donc jamais confier à une génération purement conversationnelle (Wasowski).
- **Non-déterminisme (Non-determinism)** : caractéristique de la génération de code par LLM qui peut produire des résultats différents à partir d'une même spec — obstacle inédit du SDD par rapport aux générateurs MDA classiques, basés sur des transformations de modèles déterministes (Wasowski, Böckeler).
- **OWASP Top 10** : liste de référence des dix risques de sécurité applicative les plus critiques ; utilisée comme porte de qualité obligatoire par Don Cheli.
- **OWL 2 RL (Web Ontology Language 2, profil RL)** : langage/moteur d'inférence pour raisonnement logique sur ontologies, utilisé par MUSUBIX pour valider le code contre des contraintes symboliques avant génération.
- **Pattern champion-sceptique (champion-skeptic pattern)** : technique de conduite du changement consistant à inviter le développeur senior le plus sceptique d'une équipe comme "sceptique officiel" et à utiliser ses critiques pour améliorer le déploiement, plutôt que de l'ignorer (Wasowski).
- **Plan Mode / Act Mode** : séparation en deux temps du travail d'un agent IA — un mode de planification où l'agent rédige un plan/brouillon d'approche technique relu par un humain, suivi d'un mode d'exécution qui ne s'active qu'après validation (pilier 3 des "10 piliers du SDD" ; fonctionnalité native de Cursor).
- **PM / PO (Product Manager / Product Owner)** : rôles de définition et priorisation du produit ; voir section Rôles & Responsabilités.
- **Prompt and pray** : expression désignant le vibe coding sans vérification systématique ni exigences structurées (Wasowski).
- **Quality Gates** : contrôle qualité formalisé à plusieurs moments du cycle de développement (pré-implémentation, mid-implémentation, post-implémentation chez Visrow) ; 6 portes de qualité strictes, incluant un audit OWASP, obligatoires avant fusion chez Don Cheli.
- **Readiness assessment** : évaluation de la maturité et de la disponibilité d'une équipe avant tout déploiement à grande échelle d'une transition méthodologique, destinée à limiter l'échec ou la perte de vélocité (Wasowski).
- **RED-GREEN-REFACTOR** : cycle strict de TDD (écrire un test qui échoue → le faire passer → refactoriser) ; appliqué de façon stricte par Superpowers, qui va jusqu'à auto-supprimer le code écrit avant l'établissement d'un test en échec.
- **Rework rate (taux de retouche)** : proportion de cycles de retouche causés par des lacunes d'exigences ou des suppositions non confirmées entre équipes ; métrique de baseline et de succès du runbook de transition de Wasowski (étapes 1 et 7).
- **Rubber duck review** : revue obligatoire où l'agent explique sa logique d'implémentation étape par étape à un pair virtuel avant de continuer (JDS).
- **SDD (Spec-Driven Development, développement piloté par les spécifications)** : approche de développement logiciel où une spécification structurée, lisible par l'humain et la machine, précède et gouverne la génération de code par un agent IA — sujet central de ce document.
- **SDLC (Software Development Life Cycle, cycle de vie du développement logiciel)** : ensemble des phases d'un projet logiciel (conception, développement, test, déploiement...) ; bmad-method sépare explicitement les rôles du SDLC entre agents, AI-DLC remplace le SDLC dans son ensemble.
- **Spec-anchored / spec-first / spec-as-source** : trois niveaux d'engagement du SDD selon la typologie de Böckeler (confirmée indépendamment chez Wasowski) — la spec comme simple point de départ abandonné après coup, comme référence vérifiée en continu, ou comme unique source de vérité générant un code non éditable.
- **spec drift** : phénomène par lequel le code évolue sous la pression de correctifs rapides pendant que la spec reste figée, jusqu'à ce que la documentation ne décrive plus ce que le système fait réellement (Wasowski, étape 1 du runbook de transition).
- **SpecFall** : dérive consistant à adopter la cérémonie du SDD (rédaction de specs) sans changer la culture de travail sous-jacente — écho au "Scrumerfall" ; la spec devient une surcharge administrative cochée en formulaire plutôt qu'un exercice de conception (Wasowski).
- **Steering** : mémoire persistante de contexte général de projet chez Kiro (AWS), distincte des specs propres à chaque tâche ; équivalent du "memory bank" (Böckeler).
- **Subagent-Driven Development** : pratique consistant à dépêcher un sous-agent neuf, à contexte isolé et propre, pour chaque micro-tâche, afin de combattre le "context rot" (Superpowers).
- **System-First (modèle)** : organisation d'une spec autour des réalités systémiques (Data, Capabilities, Events, Constraints) plutôt que des user stories classiques, pour réduire l'ambiguïté (pilier 6 des "10 piliers du SDD").
- **TDD (Test-Driven Development)** : pratique consistant à écrire les tests avant le code ; traitée comme "loi de fer incontournable" par Don Cheli et appliquée en cycle strict par Superpowers.
- **Translation loss** : perte de sens cumulative entre besoin métier et code lorsqu'aucun artefact partagé (la spec) ne sert de pont — concept de Microsoft (Apoorv Gupta), en quatre points de perte (besoin → exigences → architecture → implémentation → validation).
- **Unit of Work** : dans AI-DLC, unité de planification qui remplace l'epic, produite par l'IA à partir de l'intention métier pendant l'Inception et validée collectivement par l'équipe en temps réel.
- **Verschlimmbesserung** : mot allemand ("amélioration" qui aggrave en réalité la situation) emprunté par Böckeler pour résumer son scepticisme sur l'usage en conditions réelles de certains outils de SDD structuré.
- **Vibe coding** : pratique consistant à générer du code par prompts conversationnels informels, sans spécification structurée ni vérification systématique — popularisée comme terme en février 2025, déclarée "morte" par Papalini pour un usage à grande échelle.
- **Vigilance dormante ("dormant vigilance")** : phénomène cognitif où, après avoir accepté plusieurs blocs de code générés par l'IA sans relecture complète, le cerveau bascule du mode création vers un mode de revue passive, laissant passer inaperçues des erreurs de logique subtiles (Wasowski).
- **Zero code ombragé (zéro code ombragé)** : principe interdisant tout hotfix appliqué au code sans mise à jour immédiate et synchrone de la spec correspondante (pilier 7 des "10 piliers du SDD", Visrow).
- **Zero-Readiness test** : métrique selon laquelle un agent doit pouvoir accomplir une tâche à partir de la seule documentation, sans poser de question de clarification ; si une clarification est nécessaire, la spec n'est pas prête (Wasowski, étape 3 du runbook de transition).

---

## Sources

### Spec-Driven Development: A Practical Guide for AI-Accelerated Teams

- **Auteur / date** : Evgeni Rusev, Medium, 10 mai 2026.
- **Lien** : https://medium.com/@evgeni.n.rusev/spec-driven-development-a-practical-guide-for-ai-accelerated-teams-d32f209144e7
- **Résumé** : Guide pratique définissant ce qu'est une spec, la structure du dossier `/specs`, un template minimal, et un workflow quotidien pour intégrer l'IA au cycle de développement produit.
- **Points positifs** : très concret (templates, structure de dossiers, exemple de bout en bout via la commande `/spec`) ; équilibre bien le conceptuel et le pratique ; aborde la coexistence avec Jira sans dogmatisme.
- **Points négatifs** : vision ancrée dans un seul contexte d'entreprise (Tecknoworks), pas forcément généralisable ; peu de discussion des risques/limites de l'approche ; aucun chiffre de gain de productivité pour étayer les affirmations.
- *(Traité le 2026-07-17, PDF archivé dans `inputs/done/`)*

### The Missing Half of Spec-Driven Development

- **Auteur / date** : Kishan, Towards AI, 2026 (date exacte non confirmée).
- **Lien** : https://pub.towardsai.net/the-missing-half-of-spec-driven-development-bc3a1eca0fbe
- **Résumé** : Identifie l'angle mort du SDD — la synchronisation avec les outils de gestion de projet (Jira/ADO) — et propose une architecture technique détaillée (moteur bidirectionnel, contrat d'ID, dry-run) pour le résoudre.
- **Points positifs** : très honnête sur les limites (section dédiée aux 8 problèmes non résolus) ; exemples concrets vécus (ex. écart CSV/JSON détecté par un client) ; architecture technique détaillée et actionnable.
- **Points négatifs** : article long et technique, moins accessible aux profils non-développeurs ; suppose un contexte d'entreprise avec accès admin aux outils PM ; aucun retour d'expérience chiffré sur le ROI de cette architecture.
- *(Traité le 2026-07-17)*

### Spec-Driven Development (SDD) with Coding Agents

- **Auteur / date** : Santhoopa Jayawardhana, Medium, 3 juillet 2026.
- **Lien** : https://medium.com/@santhoopajayawardhana/spec-driven-development-sdd-with-coding-agents-99a5b22d5465
- **Résumé** : Propose un framework en deux couches (Constitution projet + specs par fonctionnalité) et une boucle Plan → Implement → Verify, illustrés par l'exemple filé d'un tracker de dépenses.
- **Points positifs** : exemple de bout en bout très pédagogique ; structure de fichiers claire et immédiatement applicable ; bonne synthèse des trois problèmes du vibe coding (fidélité, dette cognitive, perte de contexte).
- **Points négatifs** : exemple jouet (tracker de dépenses personnel) qui ne montre pas la complexité d'un vrai projet d'entreprise ; peu de détails sur la gestion multi-équipe ou multi-repo.
- *(Traité le 2026-07-17)*

### Spec-Driven Development with OpenSpec and Claude Code

- **Auteur / date** : Rajan Raj, Medium, 27 février 2026.
- **Lien** : https://medium.com/@rajanonly98/spec-driven-development-with-openspec-and-claude-code-c289c4882541
- **Résumé** : Applique le SDD au contrat d'API (spec OpenAPI écrite avant le code) et présente OpenSpec, un outil en 5 commandes (`new`/`explore`/`ff`/`apply`/`archive`) qui l'orchestre avec Claude Code pour générer, faire évoluer et archiver le code depuis la spec.
- **Points positifs** : très outillé et actionnable (commandes précises, exemples NestJS complets, exemple filé "journée type") ; honnête sur les limites (coût perçu, maintenance, aspérités de l'outillage) ; propose une solution concrète à la dérive spec/code via la validation runtime (`express-openapi-validator`) et `openspec apply`.
- **Points négatifs** : périmètre étroit (spec technique d'API, pas la spec produit au sens des articles précédents — à ne pas confondre) ; fortement couplé à un écosystème spécifique (OpenAPI, NestJS, Claude Code, OpenSpec) ; article à visée promotionnelle pour un outil précis, moins généralisable que les approches "format Markdown libre" vues plus haut.
- *(Traité le 2026-07-17)*

### Top 10 Things to Master in Specification-Driven Development (SDD) for the AI Coding Age

- **Auteur / date** : Vishal Mysore (Visrow), Medium, 3 avril 2026.
- **Lien** : https://medium.com/@visrow/top-10-things-to-master-in-specification-driven-development-sdd-for-the-ai-coding-age-accf6c3257b2
- **Résumé** : Liste de 10 bonnes pratiques concrètes pour écrire des specs efficaces à l'ère des agents IA (règle des 5 minutes, Plan/Act mode, atomic slices, modèle System-First, quality gates...).
- **Points positifs** : format check-list directement actionnable ; couvre des angles peu traités ailleurs (lost-in-the-middle, quality gates, living documentation) ; bonne synthèse finale en 3 principes.
- **Points négatifs** : certains points recoupent des principes déjà connus sans grand approfondissement (non-goals, constitution) ; aucune source ou étude citée pour étayer des affirmations comme la "règle des 5 minutes".
- *(Traité le 2026-07-17)*

### Unlocking AI-Native Development: Spec-Driven Development for Dummies

- **Auteur / date** : Rick Hightower, Spillwave Solutions (Medium), 17 janvier 2026.
- **Lien** : https://pub.spillwave.com/unlocking-ai-native-development-spec-driven-development-for-dummies-84e1eb0c25f3
- **Résumé** : Présente SDD-Skill, une compétence d'agent open-source bâtie sur GitHub Spec-Kit, qui structure le SDD en commandes slash (`/speckit.constitution`, `.specify`, `.plan`, `.tasks`, `.implement`) pour le greenfield et le brownfield, avec pilotage en langage naturel et résumés de transparence.
- **Points positifs** : workflows greenfield ET brownfield tous deux détaillés (le brownfield est souvent le parent pauvre des autres articles) ; compatibilité revendiquée avec 14+ agents IA, pas seulement Claude ; honnêteté rare sur les limites de son propre outil ("pourrait utiliser de l'amour et du polish").
- **Points négatifs** : article à visée promotionnelle pour l'outil de l'auteur (SDD-Skill/Spillwave) ; l'auteur admet lui-même un biais de performance en faveur de Claude Code, ce qui nuance la promesse d'agnosticisme ; peu de recul (outil jeune, retours d'usage limités).
- *(Traité le 2026-07-17)*

### My Workflow with Claude: Spec-Driven Development with AgentSpec

- **Auteur / date** : Lorenzo Uriel, Medium, 17 juin 2026.
- **Lien** : https://medium.com/@lorenzouriel/my-workflow-with-claude-spec-driven-development-with-agentspec-82e9003f8445
- **Résumé** : Présente AgentSpec, une déclinaison du SDD spécialisée pour l'ingénierie de données (58 agents/8 catégories, 31 commandes, workflow en 5 phases + itération), avec un principe fondateur : l'humain garde le quoi/pourquoi, l'IA prend en charge le comment. Décrit en détail le workflow personnel réel de l'auteur : les 5 phases avec leurs commandes exactes, les artefacts Markdown nommés produits par chacune, le "contrat cognitif" des agents, et l'extension du framework via Context7 MCP pour des domaines non couverts nativement.
- **Points positifs** : angle original et peu couvert ailleurs (SDD appliqué spécifiquement à la donnée) ; cadre cognitif des agents (KB-first, Confidence-scored, Escalation-aware, Quality-gated) apporte un vocabulaire précis et transférable à d'autres domaines ; intégration Claude Code documentée (marketplace + surcharge locale par agent) ; **PDF complet fourni par l'utilisateur (2026-07-18)**, ce qui a permis de récupérer intégralement la section personnelle sur le workflow de l'auteur, jusqu'alors inaccessible derrière le paywall Medium — révèle en particulier le mécanisme de "vagues"/artefacts vivants et la citation directe de l'auteur sur la disparition de la documentation obsolète.
- **Points négatifs** : deux chiffres divergent légèrement entre cette source (5 skills, 23 domaines KB) et la documentation publique du dépôt GitHub consultée précédemment (19 skills, 24 domaines KB) — écart non résolu, signalé dans le texte plutôt que tranché arbitrairement ; outil très jeune, aucun recul d'usage en production mentionné dans l'article.
- *(Traité le 2026-07-17, complété le 2026-07-18 via PDF intégral fourni par l'utilisateur, archivé dans `inputs/done/`)*

### Team Transition to SDD in 6-8 Weeks Without Velocity Loss (7 Steps)

- **Auteur / date** : Jaroslaw Wasowski, Level Up Coding (Medium), 8 juin 2026.
- **Lien** : https://levelup.gitconnected.com/team-transition-to-sdd-in-6-8-weeks-without-velocity-loss-7-steps-755c467294d9
- **Résumé** : Aborde le SDD sous l'angle de la conduite du changement d'équipe plutôt que de l'outillage : pourquoi les transitions méthodologiques échouent culturellement (parallèle chiffré avec l'adoption réelle du TDD), et un runbook en 7 étapes (Diagnostic, Sélection de l'outil, Bootcamp EARS, Pilote, Documentation vivante, Porte CI/CD, Mise à l'échelle) pour transitionner en 6-8 semaines sans perte de vélocité, chaque étape étant associée à une action, un artefact et une métrique.
- **Points positifs** : angle rare et complémentaire aux autres articles (aucun autre traité jusqu'ici ne parle explicitement de conduite du changement à l'échelle de l'équipe) ; chiffres concrets et sourcés sur l'écart adoption réelle/déclarée des méthodologies ; identifie une tension organisationnelle fine (le contrôle de la direction pendant la transition aggrave la baisse de vélocité qu'il cherche à corriger, via la courbe de Satir) ; **PDF complet fourni par l'utilisateur (2026-07-18)**, ce qui a permis de récupérer intégralement le runbook en 7 étapes, les 5 pièges d'implémentation (SpecFall, markdown monster, surcharge sur les petites tâches, résistance des seniors, panique du dirigeant) et la checklist de préparation, jusqu'alors inaccessibles derrière le paywall.
- **Points négatifs** : les statistiques d'adoption/échec citées (taux de transformation échouées 47-85 %, adoption réelle du TDD 1-8 %) ne sont pas sourcées avec précision bibliographique dans l'article ; certains seuils numériques (réduction de délai de 30 %, ratio d'un champion pour 5-8 développeurs) sont présentés par l'auteur comme des recommandations personnelles plutôt que des benchmarks publiés.
- *(Traité le 2026-07-17, complété le 2026-07-18 via PDF intégral fourni par l'utilisateur, archivé dans `inputs/done/`)*

### Vibe Coding vs SDD: AI Pair Programming and Spec-Driven Development in Practice

- **Auteur / date** : Jaroslaw Wasowski, Level Up Coding (Medium), 9 juillet 2026.
- **Lien** : https://levelup.gitconnected.com/vibe-coding-vs-sdd-ai-pair-programming-and-spec-driven-development-in-practice-fef0eb439f4b
- **Résumé** : Démontre que l'usage informel d'un assistant IA (vibe coding, "prompt and pray") n'équivaut pas à du vrai pair programming, à cause d'un phénomène cognitif — la "vigilance dormante" — qui fait basculer le développeur en mode revue passive ; propose la métaphore SDD du "junior driver" (IA) et du "senior navigator" (humain), détaille les quatre modes de conversation avec l'IA, la boucle Specify → Plan → Implement → Validate, six anti-patterns de dérive et trois niveaux de rigueur (spec-first/anchored/as-source) pour calibrer la vérification à l'enjeu.
- **Points positifs** : angle cognitif/psychologique original, absent des autres articles traités (le "pourquoi" humain de l'échec du vibe coding plutôt que ses seuls symptômes techniques) ; métaphore driver/navigator facile à retenir et à enseigner ; complète utilement la section "Pourquoi le Spec-Driven Development" déjà construite à partir d'autres sources ; nuance honnêtement des chiffres de productivité IA contradictoires selon le contexte (greenfield vs dépôt mature) sans les attribuer arbitrairement au SDD ; **PDF complet fourni par l'utilisateur (2026-07-18)**, ce qui a permis de récupérer l'intégralité du raisonnement, jusqu'alors limité à l'introduction et un titre de section.
- **Points négatifs** : l'auteur admet lui-même en conclusion qu'aucune étude contrôlée ne compare directement SDD et vibe coding — son observation finale reste anecdotique, pas un fait établi ; les chiffres de productivité cités (Peng 2023, METR 2025) mesurent l'usage général de l'IA, pas spécifiquement le SDD, ce que l'auteur signale honnêtement mais qui limite la portée probante de l'article.
- *(Traité le 2026-07-17, complété le 2026-07-18 via PDF intégral fourni par l'utilisateur, archivé dans `inputs/done/`)*

### AI Coding Workflow: Harness Engineering, SDD and BDD in Practice

- **Auteur / date** : Gustavo Barbosa, Medium, 15 juin 2026.
- **Lien** : https://medium.com/@gustavobarbosab/ai-coding-workflow-harness-engineering-sdd-and-bdd-in-practice-bcd8aefb1646
- **Résumé** : Présente SAGE (Spec, Assert, Generate, Export), un workflow personnel combinant SDD, BDD, Harness Engineering, le principe du TDD et les ADR en 4 étapes, avec des artefacts versionnés (`spec.md`, `behavior.md`, `pr.md`, `doc.md`) lisibles par devs multi-plateformes, QA et PM.
- **Points positifs** : article intégralement accessible et très concret (structure de fichiers réelle, exemples Android, citations précises) ; combine plusieurs pratiques déjà vues séparément (SDD, BDD, ADR) en un workflow cohérent et actionnable sans outil à installer ; bonne couverture multi-disciplines (iOS, backend, QA, PM) rare dans les articles à dominante mobile.
- **Points négatifs** : vécu et exemples ancrés dans un seul contexte (développement Android par un ingénieur senior), généralisabilité à d'autres stacks non démontrée ; aucun chiffre de gain autre que l'anecdote personnelle de l'auteur ; le nom "SAGE" recoupe des pratiques déjà nommées ailleurs (SDD, BDD, Harness Engineering) sans revendiquer d'innovation propre au-delà de leur combinaison.
- *(Traité le 2026-07-17)*

### 6 AI Spec Formats, 2 Families, 1 Uncomfortable Truth

- **Auteur / date** : Jaroslaw Wasowski, Medium, juillet 2026 (date exacte non confirmée).
- **Lien** : https://medium.com/@wasowski.jarek/6-ai-spec-formats-2-families-1-uncomfortable-truth-efb10bd5cb9b
- **Résumé** : Critique la manière dont l'industrie traite les fichiers d'instructions pour agents (`CLAUDE.md`, `AGENTS.md`, `DESIGN.md`, Spec Kit...) comme des alternatives interchangeables et fiables comme de la configuration, alors qu'ils ne sont que du texte injecté au prompt, potentiellement ignoré par le modèle ; appuie l'argument sur un cas documenté de fichier `CLAUDE.md` à 42 000+ tokens/tour et une étude ETH Zurich montrant un surcoût de 20%+ pour les fichiers générés automatiquement sans gain d'efficacité.
- **Points positifs** : angle rare et concret (taxonomie des formats de spec pour agents, pas seulement la spec produit) ; preuves chiffrées et sourcées (étude ETH Zurich, cas réel documenté) plutôt que des affirmations non étayées ; remet utilement en question un excès d'enthousiasme non critique envers ces fichiers, en cohérence avec l'esprit "MECE"/"pas de bloat" déjà rencontré dans d'autres articles.
- **Points négatifs** : article majoritairement paywallé — la répartition précise des 6 formats en 2 familles ainsi que la matrice de recommandation finale n'ont pas pu être récupérées malgré plusieurs tentatives ; 2 des 6 formats cités n'ont même pas pu être identifiés par leur nom.
- *(Traité le 2026-07-17)*

### What is the AI-Driven Development Life Cycle (AI-DLC)

- **Auteur / date** : Dhaval Thakur, Medium, 17 mai 2026.
- **Lien** : https://dhavalthakur.medium.com/what-is-the-ai-driven-development-life-cycle-ai-dlc-fe14b1fe4c61
- **Résumé** : Vulgarisation grand public de l'AI-Driven Development Life Cycle (AI-DLC), méthodologie officielle d'AWS en 3 phases (Inception/Mob Elaboration, Construction/Mob Construction, Operations) qui remplace le SDLC traditionnel par une exécution pilotée par l'IA sous supervision humaine ("AI proposes, human approves"), avec sprints devenant "bolts" et epics devenant "Units of Work".
- **Points positifs** : accessible et court, bon point d'entrée sur un sujet peu couvert ailleurs dans les sources traitées (remplacement du cycle de vie complet plutôt que simple ajout de spec) ; a permis de retrouver et vérifier la source primaire AWS (billet de Raja SP du 31 juillet 2025, session re:Invent 2025 DVT214) qui documente bien mieux le sujet.
- **Points négatifs** : article court d'un blogueur tiers, pas la source primaire — ne mentionne ni AWS ni Raja SP comme origine, ni dates précises, ni le dépôt open-source `awslabs/aidlc-workflows` ; les chiffres de gains de productivité (3-10x, jusqu'à 10-15x) proviennent de communications AWS non vérifiées indépendamment.
- *(Traité le 2026-07-17)*

### Spec-Driven Development with AI Coding Agents: The Definitive Guide

- **Auteur / date** : Pramod Chandrayan, Predict (Medium), 3 mai 2026.
- **Lien** : https://medium.com/predict/spec-driven-development-with-ai-coding-agents-the-definitive-guide-453fba1baf39
- **Résumé** : Présente le SDD comme document de gouvernance faisant des spécifications structurées le livrable premier du développement logiciel, en réaction à l'échec du "vibe coding" (cycle prompt → sortie → correction qui se dégrade avec la complexité) avec les agents modernes (Claude Code, Copilot, Cursor, Windsurf).
- **Points positifs** : bonne formule de synthèse ("raw speed without precision is not an asset; it is a liability") qui recoupe et renforce les constats déjà documentés (Rusev, Wasowski) sur les limites du vibe coding en contexte de production.
- **Points négatifs** : article "Member-only story" quasi intégralement paywallé — seuls l'introduction et le titre de la première sous-section ("The Failure Mode of Vibe Coding") ont pu être récupérés malgré plusieurs tentatives ; le contenu annoncé de 17 minutes de lecture (guide "définitif") reste très largement inaccessible, aucune méthodologie ni framework propre n'a pu être vérifié.
- *(Traité le 2026-07-17)*

### SDD vs. Model-Driven Development: Why History Is Repeating Itself

- **Auteur / date** : Jaroslaw Wasowski, Level Up Coding (Medium), 9 juillet 2026.
- **Lien** : https://levelup.gitconnected.com/sdd-vs-model-driven-development-why-history-is-repeating-itself-948ce89a6b50
- **Résumé** : Situe le SDD comme la troisième itération d'un même modèle d'abstraction déjà tenté et déjà retombé deux fois : l'Information Engineering (échec du programme IRS Tax Systems Modernization, admis en 1997, ~4 milliards de dollars) puis la Model-Driven Architecture/Development (OMG, 2001) ; l'IA aurait levé deux des trois obstacles historiques à l'adoption de la MDD, mais introduit un obstacle inédit : le non-déterminisme de la génération par LLM.
- **Points positifs** : angle historique rare et bien documenté (précédents vérifiables et datés) qui remet utilement en perspective l'enthousiasme du reste du corpus ; recherche complémentaire a permis de confirmer et dater précisément le précédent IRS/Information Engineering (1986-1997, ~4 Md$) et la formalisation MDA par l'OMG (2001).
- **Points négatifs** : article très majoritairement paywallé — la nature précise des "trois obstacles" à la MDD (dont deux auraient été levés par l'IA) et la comparaison point par point SDD/MDD n'ont pas pu être récupérées malgré plusieurs tentatives.
- *(Traité le 2026-07-17)*

### There Is No Single SDD — Three Levels Exist, and Most Teams Are Stuck on Level One

- **Auteur / date** : Jaroslaw Wasowski, Level Up Coding (Medium), 2 juillet 2026.
- **Lien** : https://levelup.gitconnected.com/there-is-no-single-sdd-three-levels-exist-and-most-teams-are-stuck-on-level-one-afb4efb06734
- **Résumé** : Distingue trois niveaux d'engagement SDD sous une même étiquette — spec-first, spec-anchored, spec-as-source — et affirme que la plupart des équipes restent au niveau 1 tout en payant une partie des coûts des niveaux supérieurs sans en tirer les bénéfices.
- **Points positifs** : taxonomie utile et directement actionnable (permet de situer les patterns déjà rencontrés dans ce document sur une échelle de maturité commune) ; recadre utilement le SDD comme un continuum plutôt qu'un choix binaire adopté/non adopté.
- **Points négatifs** : article "Member-only story" très majoritairement paywallé — les définitions précises de chaque niveau, l'analyse des "trois outils réels" citée en preuve et les chiffres associés n'ont pas pu être récupérés malgré plusieurs tentatives ; les définitions données dans ce document sont en partie une reconstruction contextuelle, pas une citation directe de l'auteur.
- *(Traité le 2026-07-17)*

### Spec-Driven Development in Open Source: A Different Dynamic Than in a Company

- **Auteur / date** : Jaroslaw Wasowski, Level Up Coding (Medium), 6 juillet 2026.
- **Lien** : https://levelup.gitconnected.com/spec-driven-development-in-open-source-a-different-dynamic-than-in-a-company-a6fae3c46555
- **Résumé** : Contraste la dynamique de gouvernance du SDD en entreprise (spec comme mandat descendant appuyé sur un contrat de travail) et en open source (spec comme outil de négociation légitimé par consensus entre volontaires), avec l'exemple d'un outil d'orchestration de données ayant coordonné 50+ traducteurs volontaires sur 20+ langues via une spec formelle.
- **Points positifs** : angle rare (gouvernance comparée entreprise/open source), directement complémentaire de la section Gouvernance de ce document ; exemple chiffré concret plutôt qu'une affirmation abstraite.
- **Points négatifs** : article "Member-only story" très majoritairement paywallé — seuls l'argument central et l'exemple chiffré ont pu être récupérés malgré plusieurs tentatives ; le détail de l'exemple et les autres illustrations citées par l'auteur restent inaccessibles.
- *(Traité le 2026-07-17)*

### SDD and Automated Documentation Generation: When the Spec Becomes the Source of Truth

- **Auteur / date** : Jaroslaw Wasowski, Level Up Coding (Medium), 10 juillet 2026.
- **Lien** : https://levelup.gitconnected.com/sdd-and-automated-documentation-generation-when-the-spec-becomes-the-source-of-truth-290c380daaac
- **Résumé** : Recadre la documentation obsolète comme un problème architectural plutôt que de discipline (2/3 de la doc d'entreprise non retouchée après 6 mois, 3/4 des API en production divergentes de leur spec publiée), et propose de dériver automatiquement la documentation de la spec plutôt que de compter sur la rigueur humaine pour la maintenir à jour.
- **Points positifs** : statistiques chiffrées frappantes qui cadrent bien le problème ; prolonge logiquement le principe déjà établi ailleurs dans ce document ("la spec devient le contrat, le code en dérive") en l'appliquant spécifiquement à la documentation.
- **Points négatifs** : article "Member-only story" très majoritairement paywallé — seuls le cadrage statistique et la thèse centrale ont pu être récupérés malgré plusieurs tentatives ; le détail des limites de l'approche, explicitement signalées par l'auteur, reste inaccessible.
- *(Traité le 2026-07-17)*

### The Evolution of Spec-Driven Development: Architectures, Methodologies, and Frameworks in AI-Assisted Engineering

- **Auteur / date** : Enrico Papalini, Medium, 16 mai 2026.
- **Lien** : https://medium.com/@enrico.papalini/the-evolution-of-spec-driven-development-c3b5efebb69a
- **Résumé** : Article de fond (34 min annoncées) qui ouvre sur le rapport CodeRabbit de décembre 2025 (470 PRs GitHub analysées) chiffrant la moindre qualité du code co-écrit par IA (~1,7x plus d'incidents majeurs, jusqu'à 2,74x plus de vulnérabilités de sécurité), puis introduit le concept de "context rot" pour expliquer pourquoi le vibe coding se dégrade avec le temps, avant de proposer le SDD comme réponse.
- **Points positifs** : seule source du corpus à citer une étude quantitative externe et vérifiable (CodeRabbit) plutôt que des affirmations non chiffrées ; introduit un concept technique nouveau ("context rot") non rencontré ailleurs dans les articles traités.
- **Points négatifs** : article "Member-only story" quasi intégralement paywallé — seul le résumé/abstract a pu être récupéré malgré plusieurs tentatives ; les stades historiques annoncés de l'évolution du SDD, les frameworks nommés et l'essentiel des 34 minutes de contenu restent inaccessibles ; référence un livre du même auteur ("Non-Deterministic Spec-Driven Development: Enterprise Edition") non consulté.
- *(Traité le 2026-07-17)*

### Next Trends in the Evolution of Spec-Driven Development

- **Auteur / date** : Enrico Papalini, Medium, 7 juin 2026 (sous-titre : "The Maturation of Spec-Driven Development in the Era of Agentic Orchestration").
- **Lien** : https://medium.com/@enrico.papalini/next-trends-in-the-evolution-of-spec-driven-development-2c2c6a89c56f
- **Résumé** : Suite de l'article précédent du même auteur ; annonce que "vibe coding is over", prolonge le concept de "context rot" et propose d'externaliser la mémoire dans des specs-contrats exécutables ; note que le débat a basculé du principe ("faut-il des specs ?") vers une "course architecturale" entre implémentations concurrentes. Détaille cinq macro-tendances de mi-2026 (projection Markdown/source de vérité centralisée, intake pré-spec et routage d'intention, orchestration "Mission Control" et sous-agents, contrats de fichiers scellés design/expérience, hygiène des paquets/dépendances) et présente sept frameworks de nouvelle génération (Superpowers, Don Cheli, MUSUBIX, cc-sdd, sdd-skill, JDS, plus une matrice comparative).
- **Points positifs** : bonne synthèse de maturation du champ en quelques semaines ; métaphore utile ("literal-minded pair programmer") qui recoupe et renforce le "junior driver / senior navigator" de Wasowski par une formulation indépendante ; panorama dense et concret de frameworks de nouvelle génération, avec une matrice comparative à quatre dimensions (philosophie, modèle de vérification, différenciateur, cas d'usage idéal).
- **Points négatifs** : les chiffres avancés pour certains frameworks (ex. 219 000 étoiles GitHub pour Superpowers, 88+ commandes pour Don Cheli) n'ont pas pu être vérifiés indépendamment auprès des dépôts sources ; l'article reste une présentation condensée et promotionnelle (renvoie vers le livre de l'auteur) plutôt qu'une évaluation critique indépendante des frameworks cités.
- *(Traité le 2026-07-17, complété le 2026-07-18 via PDF intégral fourni par l'utilisateur, archivé dans `inputs/done/`)*

### Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl

- **Auteur / date** : Birgitta Böckeler (Distinguished Engineer, Thoughtworks), martinfowler.com, 15 octobre 2025.
- **Lien** : https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- **Résumé** : Comparaison pratique de trois outils de SDD (Kiro, GitHub Spec-Kit, Tessl) représentant chacun l'un des trois niveaux d'engagement du SDD (spec-first, spec-anchored, spec-as-source) ; l'auteure formule six réserves critiques sur l'usage réel de ces outils (décalage d'échelle, surcharge de revue, faux sentiment de contrôle, confusion fonctionnel/technique, public cible flou, parallèle avec les échecs historiques de la MDD) et conclut par une note de scepticisme mesuré ("Verschlimmbesserung").
- **Points positifs** : source primaire, intégralement accessible (pas de paywall) ; auteure reconnue (Thoughtworks, co-autrice du Technology Radar) testant réellement les trois outils plutôt que de les décrire de seconde main ; apporte un contrepoint critique bienvenu et argumenté face à l'enthousiasme dominant des autres sources du corpus ; confirme et précise, avec des citations directes, la typologie à trois niveaux précédemment reconstruite de façon partielle depuis un article paywallé de Wasowski.
- **Points négatifs** : aucune limite d'accès identifiée ; Tessl étant encore en beta privée au moment de l'article, l'évaluation de ce troisième outil reste la plus superficielle des trois.
- *(Traité le 2026-07-18)*

### Spec Kit Documentation (site officiel GitHub)

- **Auteur / date** : GitHub / Microsoft, documentation officielle, dernière mise à jour au 16 juillet 2026.
- **Lien** : https://github.github.com/spec-kit/
- **Résumé** : Documentation officielle du toolkit Spec Kit — structure de fichiers générée (`.specify/`, `.github/prompts/`), principes fondateurs (intent-driven, spécification avant implémentation), ordre de dépendance strict des commandes slash, et chiffres d'échelle de l'écosystème (121K+ étoiles, 240+ contributeurs, 35 intégrations d'agents, 138 extensions communautaires).
- **Points positifs** : source primaire officielle, intégralement accessible ; confirme et précise avec des chiffres à jour le contenu déjà documenté via SDD-Skill (source secondaire) ; clarifie la structure exacte des fichiers générés dans un repo.
- **Points négatifs** : documentation produit orientée installation/référence plutôt qu'analyse critique ; peu de détail sur les commandes slash elles-mêmes sur cette page d'accueil (complété via une recherche complémentaire ciblée sur `/speckit.constitution` et les autres commandes, déjà largement recoupé avec l'article SDD-Skill traité précédemment) ; aucune date de sortie initiale du projet trouvée sur cette page (déjà connue par ailleurs : 2 septembre 2025).
- *(Traité le 2026-07-18)*

### Kiro Specs — Best Practices (documentation officielle AWS)

- **Auteur / date** : AWS / équipe Kiro, documentation officielle (kiro.dev), date de dernière mise à jour non indiquée.
- **Lien** : https://kiro.dev/docs/specs/best-practices/ (complété par https://kiro.dev/docs/specs/ pour la structure générale)
- **Résumé** : Documentation officielle des bonnes pratiques pour les specs Kiro — distinction Feature Specs / Bugfix Specs, choix figé entre workflow Requirements-First et Design-First, structure en trois fichiers (`requirements.md`, `design.md`, `tasks.md`), exécution parallélisée des tâches indépendantes par "vagues", boucle d'itération outillée (Refine, Sync Files).
- **Points positifs** : source primaire officielle, intégralement accessible ; révèle un mécanisme non documenté ailleurs dans le corpus (parallélisation des tâches par vagues de dépendances) ; précise utilement le format EARS appliqué spécifiquement aux bugfix (`SHALL CONTINUE TO`).
- **Points négatifs** : documentation orientée procédure plutôt que pédagogie — aucun exemple concret de requirements/design/tasks fourni malgré le titre "best practices" ; pas d'indication sur la granularité recommandée des tâches ni sur la taille idéale d'une spec ; le concept de "steering"/memory bank (mentionné par Böckeler) n'apparaît pas sur ces pages, seulement dans une source secondaire.
- *(Traité le 2026-07-18)*

### Spec-Driven Development: A Spec-First Approach to AI-Native Engineering (Microsoft for Developers)

- **Auteur / date** : Apoorv Gupta (Principal Software Engineer, Microsoft), developer.microsoft.com, 10 juin 2026.
- **Lien** : https://developer.microsoft.com/blog/spec-driven-development-ai-native-engineering/
- **Résumé** : Article officiel Microsoft cadrant le SDD autour du concept de "translation loss" (quatre points de perte de sens entre besoin métier et code sans artefact partagé), décrit une version étendue à 7 étapes du workflow GitHub Spec Kit (avec Clarify et Validate), et propose des recommandations d'adoption en organisation appuyées par deux études de cas chiffrées.
- **Points positifs** : source primaire officielle, intégralement accessible ; introduit un concept structurant nouveau ("translation loss") complémentaire aux analyses déjà présentes (context rot, MDD) ; rares chiffres concrets d'impact organisationnel (2-3 semaines réduites à quelques jours) dans un corpus où la plupart des gains restent qualitatifs ; recoupe et renforce indépendamment la mise en garde de Böckeler contre la sur-spécification.
- **Points négatifs** : les deux études de cas chiffrées ne précisent ni méthodologie ni échantillon, donc invérifiables en l'état ; la version à 7 étapes du workflow Spec-Kit entre en léger désaccord avec les versions à 4-6 étapes documentées par d'autres sources du corpus (SDD-Skill, Böckeler) sans que l'article n'explique cet écart.
- *(Traité le 2026-07-18)*

### 9 Best AI Tools for Spec-Driven Development in 2026: Kiro, BMAD, GSD, and More Compare

- **Auteur / date** : Asif Razzaq (CEO, Marktechpost Media Inc.), MarkTechPost, 8 mai 2026.
- **Lien** : https://www.marktechpost.com/2026/05/08/9-best-ai-tools-for-spec-driven-development-in-2026-kiro-bmad-gsd-and-more-compare/
- **Résumé** : Panorama comparatif de 9 outils de SDD (Kiro, GitHub Spec Kit, bmad-method, Augment Code, Claude Code, GSD, Cursor Plan Mode, OpenSpec, Tessl), chacun présenté par différentiateur technique, forces et limites, sans matrice de notation quantifiée mais avec des chiffres de communauté (étoiles GitHub) et de performance (SWE-bench).
- **Points positifs** : intégralement accessible ; article le plus large en couverture d'outils du corpus, avec trois frameworks totalement nouveaux (bmad-method enfin détaillé après une simple mention, GSD, Augment Code, Cursor Plan Mode) ; chiffres de communauté datés et comparables aux autres sources déjà traitées (croissance de Spec-Kit de 93k à 121k+ étoiles entre mai et juillet 2026).
- **Points négatifs** : absence de méthodologie explicite pour le choix des 9 outils (pourquoi ceux-là et pas d'autres) ni de critères de notation formels malgré le titre "9 Best" ; décrit OpenSpec sous un angle (brownfield, marqueurs delta ADDED/MODIFIED) sensiblement différent de l'article Fission-AI déjà traité (spec-first API/OpenAPI), sans que l'article n'explicite s'il s'agit d'une évolution du même outil ou d'une lecture différente — signalé dans le texte plutôt que tranché.
- *(Traité le 2026-07-18)*
