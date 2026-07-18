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

