## Par où commencer

Message clé : **arrêtez de jeter vos prompts.** Le prompt *est* votre spec — capturez-le une fois, versionnez-le, laissez l'IA régénérer le code au fil de l'évolution de la spec.

Plan concret pour la semaine :
1. Choisir une petite fonctionnalité (nouvelle ou en cours de changement actif).
2. Écrire ou bootstrapper sa spec avec le template (workflow utilisateur, AC, contraintes, non-goals).
3. Obtenir la validation du PM — le diff est le contrat.
4. Pointer l'IA vers la spec pour l'implémentation (nouvelle fonctionnalité : génération directe ; fonctionnalité existante : mettre à jour la spec d'abord, puis implémenter à partir du diff).
5. Pour chaque nouveau changement, toujours mettre à jour la spec en premier.

### Quand utiliser le SDD (et quand ne pas s'y précipiter) — Cian Clarke et Alfonso Graziano, Nearform

Complément pratique du "par où commencer" ci-dessus, du point de vue d'un cabinet de conseil en ingénierie (Nearform), sur **quand** engager le SDD plutôt que **comment** l'engager.

- **Scénarios les mieux adaptés** : projets greenfield avec objectifs clairs et parties prenantes disponibles ; fonctionnalités de taille moyenne et bien délimitées dans un système brownfield dont les points d'intégration sont connus (nouveaux workflows, surfaces d'API, modules de reporting) ; domaines régulés ou à haut risque (santé, services financiers), où la revue humaine à chaque étape et des pistes d'audit robustes maintiennent qualité et traçabilité.
- **Limite explicite** : un code legacy sans frontières architecturales claires exige un travail préparatoire (documentation de projet pour créer ces frontières) avant qu'une spec ait un sens.
- **Avant de figer une spec** : les équipes peuvent d'abord mener des expérimentations et des "spikes" techniques pour tester des suppositions, puis cristalliser les apprentissages dans une spec prête pour la production — plutôt que d'imposer le SDD dès la première hypothèse non testée.
- **Étude de cas chiffrée** : Nearform, en ingénierie IA-native avec SDD sur une plateforme de reporting legacy pour un cabinet de conseil en direction d'entreprise, a livré un périmètre de six mois en un peu plus de huit semaines — quatre fois plus vite que l'estimation d'un concurrent — et réduit la génération de rapports de plusieurs jours à quelques heures.
- **Compétences développeur requises et avertissement organisationnel** : au-delà de la rigueur technique, le SDD exige communication forte, esprit critique et un état d'esprit produit (bascule du codage ligne par ligne vers l'orchestration d'agents et la définition d'intention) — *"engineers become the architects of business logic."* Mise en garde retenue : *"hierarchical organisations that treat developers as merely assembly line workers will ultimately struggle to leverage AI effectively"* — recoupe directement les thèses déjà documentées sur le changement de rôle du développeur (Context Engineering, "middle loop").
- Citation de clôture retenue : *"running on vibes is fun… until it isn't. SDD brings the clarity that teams secretly crave, and the pace they didn't know they could hit."*
- **Nuance sur le paradoxe greenfield/brownfield (Wasowski, "SDD in Greenfield vs Brownfield", récupération partielle par paywall)** : contrairement à l'intuition selon laquelle le greenfield serait le terrain le plus facile pour l'IA, l'auteur avance que le risque y serait en réalité plus grand — un agent livré à un dépôt vide "invente une architecture que personne n'a commandée" (sessions, chiffrement, gestion d'erreur tranchés de façon probabiliste sans validation des parties prenantes), tandis qu'en brownfield le même agent risque plutôt de casser silencieusement des dépendances existantes. Thèse encore à valider sur le reste de l'article (paywall), mais cohérente avec la mise en garde déjà établie ici sur le legacy sans frontières claires.

### Un cadre de décision plus granulaire, par durée de tâche (Rost Glukhov, PDF complet fourni par l'utilisateur)

Complète le "quand utiliser le SDD" de Nearform ci-dessus avec des seuils concrets par durée de tâche plutôt que par contexte organisationnel — question posée : pas "SDD ou vibe coding ?" mais "combien de spec cette tâche précise exige-t-elle ?"

- **Vibe coding** : tâche de moins d'une journée ; exploration ou apprentissage ; artefact jetable ou à faible enjeu ; seul développeur concerné ; la vitesse de feedback compte plus que la correction.
- **SDD léger** : tâche de deux jours ou plus ; plusieurs fichiers affectés ; exigences de sécurité ou de correction explicites ; un autre développeur ou agent va poursuivre le travail ; besoin d'écrire des tests qui correspondent aux exigences.
- **SDD complet** : la fonctionnalité touche une interface publique ou un contrat de données ; plusieurs agents ou membres d'équipe sont impliqués ; l'organisation exige une revue de conception avant implémentation ; conformité ou piste d'audit requise.
- **L'erreur la plus commune, dans les deux sens** : appliquer le SDD complet à des tâches qui ne nécessitent qu'un SDD léger, et n'appliquer aucune spec à des tâches qui en nécessiteraient au moins une légère. Formule de clôture retenue : *"Bad SDD is waterfall with markdown. Good SDD is controlled iteration with durable artifacts."*

### Une quatrième grille, la plus binaire (Is It Vritra)

Complète les grilles de Nearform (scénarios) et Glukhov (durée de tâche) avec une checklist "utiliser / ne jamais utiliser" plus tranchée, sans zone intermédiaire.

- **Utiliser le SDD** : équipes distribuées à forte surcharge de coordination ; systèmes de conformité en environnement réglementé ; startups en croissance rapide cherchant la cohérence sans faire croître l'effectif ; architectures microservices avec contrats d'API inter-équipes ; systèmes souffrant d'une douleur d'onboarding récurrente ; domaines stables et bien définis.
- **Ne jamais utiliser le SDD** : recherche exploratoire ou prototypage ; exigences changeant rapidement (startup en phase de pivot) ; recherche algorithmique ou ML sur territoire inconnu ; optimisation bas niveau critique en performance ; développeur solo ou équipe de deux ; UI/UX créative à critères de succès subjectifs.
- Quatrième source indépendante à converger vers l'idée qu'un mauvais usage du SDD (l'imposer là où il ne convient pas) est aussi dommageable que son absence — rejoint la mise en garde de Glukhov ci-dessus.

