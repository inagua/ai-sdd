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

### Deuxième exemple de bout en bout : préférences de notification, AIDLC + SDD combinés (Mohan Krishna G)

Cadrage retenu : *"AIDLC is the process; SDD is the foundation."* AIDLC définit quand l'IA participe et comment l'humain relit sa sortie ; SDD définit sur quoi l'IA travaille — la spec qui ancre chaque étape de génération. Sans SDD, l'AIDLC devient fragile (chaque phase peut dériver de la précédente faute de source de vérité partagée) ; sans AIDLC, le SDD reste "juste de la bonne documentation". **Cinquième usage indépendant de l'acronyme "AIDLC/ADLC" à signaler dans ce corpus** (après AI-DLC/AWS, ADLC/Niar, "Inside the ADLC", ADLC/Srivastava) — quatre principes propres à cette version : l'IA comme collaborateur plutôt qu'autocomplétion, la continuité de contexte (base de code, décisions d'architecture, règles métier alimentées en continu, pas seulement au moment de la génération), une revue humaine à chaque porte, des résultats mesurables par phase (des artefacts vérifiables, pas seulement du code).

Fonctionnalité travaillée : préférences de notification (email/in-app/push par type d'événement) pour un outil SaaS de gestion de projet — sept phases :
1. **Élaboration des exigences** : le développeur fournit le contexte à l'IA (produit existant, rôles utilisateurs, comportement actuel, phrase du PM) ; l'IA remonte des questions de bord (comportement si le plan utilisateur n'a pas accès au push, propagation des préférences admin aux utilisateurs individuels, état par défaut d'un nouvel utilisateur) et génère des exigences numérotées et testables (REQ-01 à REQ-05).
2. **Rédaction de la spec (le cœur du SDD)**, présentée comme la phase la plus importante : modèle de données précis (champs, contraintes, ex. "impossible d'activer PUSH si `user.plan = FREE`"), contrat d'API (endpoints, codes d'erreur précis comme `PUSH_UNAVAILABLE_ON_FREE_PLAN`, codes 400/403/422), critères d'acceptation en Given/When/Then (AC-01 à AC-03).
3. **Architecture et conception** : l'IA propose une conception (table dédiée, fonction de service, composant React) à partir de la spec + un résumé d'architecture existante ; porte humaine — exemple donné où le développeur corrige une proposition de microservice séparé vers un module de service in-process, cohérent avec une architecture monolithique existante ; sortie : un ADR d'une page ajouté à la spec.
4. **Génération de code**, décomposée en tâches ancrées à la spec plutôt qu'un unique prompt massif : migration de base de données (contrainte unique et garde-fou de plan générés sans deviner), couche service, contrôleur API, composant frontend — l'exigence REQ-05 (état sauvegardé affiché, pas d'état optimiste) empêche explicitement l'IA d'implémenter par défaut une mise à jour optimiste. Chaque sortie de tâche est relue contre la spec avant de continuer.
5. **Génération de tests** : les critères d'acceptation deviennent des tests exécutables directement dérivés du même document que le code ; l'IA repère aussi des trous non couverts par les AC (ex. gestion d'une valeur `event_type` non répertoriée), qui déclenchent une mise à jour de la spec plutôt qu'une décision de test isolée — *"tests and spec stay in sync."*
6. **Revue et durcissement** : l'IA agit comme relectrice, pas comme génératrice — trois écarts concrets trouvés en confrontant implémentation et spec côte à côte (incohérence de code d'erreur entre implémentation et spec, index de performance manquant sur une colonne, un toggle UI qui ne se grise pas visuellement en violation de REQ-02) ; chaque écart déclenche soit un correctif de code, soit une mise à jour de spec — *"the spec remains the arbiter."*
7. **Documentation et déploiement** : le contrat d'API devient une documentation OpenAPI avec une traduction minimale, les AC deviennent des entrées de changelog, le modèle de données devient un diagramme entité-relation ; la configuration de déploiement (ordre de migration, feature flags, procédure de rollback) est dérivée de l'ADR.

**Bénéfices observés en pratique par l'équipe**, au-delà du coût initial perçu comme plus lourd que d'ouvrir un éditeur et prompter directement : un nouveau développeur arrivant en cours de fonctionnalité dispose d'une source de vérité complète ; un bug signalé deux mois plus tard se diagnostique contre la spec pour trancher défaut vs lacune d'exigence ; des fonctionnalités similaires réutiliseraient environ **60 % de la structure de spec**, générant d'autant plus vite ; un changement d'outil (nouveau modèle de code, nouveau générateur de tests) devient indolore car la spec reste agnostique de l'outil.

**Quatre pièges récurrents nommés** : (1) specs vagues — *"if the AC can be interpreted two ways, the AI will pick one and the developer will discover the choice at code review"* ; (2) sauter la mise à jour de la spec — *"the moment the code diverges from the spec and the spec isn't updated, the spec stops being the source of truth"* ; (3) traiter la sortie de l'IA comme définitive — sauter une porte de revue sous pression de deadline laisse passer des migrations avec contraintes manquantes ou des tests qui passent à vide ; (4) sur-spécifier en amont — la spec doit couvrir ce qui est connu et laisser de la place à la découverte, évoluant délibérément avec chaque changement enregistré plutôt que figée d'avance.

