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

**Convergence exacte à signaler (Dr. Leon Eversberg, PDF complet fourni par l'utilisateur)** : un cours DeepLearning.AI/JetBrains ("Spec-Driven Development with Coding Agents", instructeur Paul Everitt) décrit très exactement la même architecture à deux couches, avec les **mêmes noms de fichiers** — Constitution en trois fichiers `mission.md`/`tech-stack.md`/`roadmap.md`, puis specs par fonctionnalité en trois fichiers `plan.md`/`requirements.md`/`validation.md`. Concordance si précise (jusqu'aux noms de fichiers) qu'il s'agit très probablement de la même source pédagogique ou d'un même lignage, plutôt qu'une invention indépendante deux fois de suite — l'antériorité exacte entre le cours JetBrains et le pattern documenté sous le nom de Santhoopa Jayawardhana n'a pas pu être établie. Détail supplémentaire apporté par cette source : il est recommandé d'effacer le contexte de l'agent et de repartir à neuf entre deux phases de fonctionnalité, en ne gardant que les spécifications courantes dans la fenêtre de contexte.

### Exemple de bout en bout (tracker de dépenses)

1. Écrire la Constitution avec l'agent.
2. Spécifier la première fonctionnalité "Record & List Expenses" : requirements (user stories + contraintes), plan (5 étapes), validation (5 critères testables).
3. Implémenter : pointer l'agent vers `plan.md`, satisfaire tous les requirements, ne rien ajouter hors-plan.
4. Vérifier : parcourir `validation.md` ligne par ligne.
5. **Replanifier entre les phases** : pause délibérée après chaque fonctionnalité pour mettre à jour Constitution et roadmap, intégrer les apprentissages, corriger les décisions à la lumière du code réel (ex. Phase 1 révèle le besoin d'une liste de catégories partagées).
6. Accumulation de plusieurs phases = MVP fonctionnel — pas de prompt "chanceux", un processus répétable.

### Application aux codebases legacy

Workflow inversé pour un projet existant sans specs (Santhoopa Jayawardhana) :
1. Pointer l'agent vers le code existant et la documentation fragmentaire.
2. Lui demander de **générer les spécifications à partir du code existant**.
3. Reconstruire la mission, inférer la tech stack, écrire les requirements implicites.
4. Relire et corriger la Constitution générée jusqu'à ce qu'elle corresponde à la réalité.
5. Ajouter les nouvelles fonctionnalités via la boucle Plan → Implement → Verify habituelle.

**Débats & Nuances : reverse-engineering complet en amont, ou specs incrémentales par changement ?** (Hari Krishnan, "Intent Driven Dev", mars 2026)

Un article distinct s'oppose explicitement à l'étape 2-3 ci-dessus (générer les specs depuis tout le code existant en amont) plutôt que de la compléter :
- **Contre le reverse-engineering complet en amont**, deux raisons données : (1) problème de précision — les specs générées par IA depuis du code manquent souvent l'intention originale du développeur et les nuances implicites, créant un désalignement entre la spec et la réalité ; (2) problème d'impraticabilité — cette approche reproduit l'inefficacité que les praticiens du TDD évitent déjà sur du code legacy, via les **"characterization tests"** de Michael Feathers (documenter le comportement actuel de façon incrémentale, pas exhaustive en amont).
- **Approche alternative recommandée** : écrire des spécifications uniquement pour les changements individuels à venir, plutôt que pour tout le système. Cela borne le périmètre et maintient la précision contextuelle, construit progressivement la couverture de spec dans les zones fréquemment modifiées, et transforme naturellement les sections brownfield en "zones greenfield" au fil du temps.
- **Mise en œuvre pratique avec OpenSpec** : `/opsx:explore` pour comprendre le code existant, puis `/opsx:continue` pour progresser artefact par artefact ; le serveur **Repomix MCP** pour transmettre le contexte du code existant à l'agent, ancrant son analyse dans la réalité du système plutôt que dans des suppositions.
- **Nuance plutôt que contradiction frontale** : les deux articles s'accordent sur le diagnostic (le brownfield est plus difficile que le greenfield, cf. la réserve déjà documentée chez Wasowski dans "Il n'existe pas 'un' SDD") mais divergent sur la tactique — reconstruction complète en amont (Santhoopa) vs construction incrémentale changement par changement (Krishnan). Le second semble mieux aligné avec le principe déjà établi ailleurs dans ce corpus ("appliquer le minimum de rigueur qui élimine l'ambiguïté pour le contexte, pas une once de plus"), mais aucun des deux articles ne teste empiriquement l'autre approche pour trancher.

### Portabilité : Agent Skills et remplaçabilité de l'agent

- **Agent Skills** : empaqueter des procédures répétables dans des fichiers d'instructions réutilisables (ex. skill `feature-spec` qui capture comment écrire une spec ; skill `changelog` qui standardise la documentation).
- **Remplaçabilité de l'agent** — propriété durable et clé : l'intention vit dans le repository (specs + skills), pas dans la mémoire d'un agent particulier. Aucun verrouillage sur un outil unique : changer d'agent de codage réutilise la même Constitution, les mêmes skills, le travail continue sans rupture.
- *"Specs are the durable asset. The agent is just the worker that happens to be on shift."*

### Le modèle en quatre phases avec portes humaines (Chandrayan, PDF complet fourni par l'utilisateur)

Variante indépendante de la même boucle Plan → Implement → Verify, avec un nom pour le mécanisme de contrôle humain à chaque étape : le **Human Intervention Point (HIP)**, présenté explicitement comme un point de précision qui prévient la propagation d'erreurs en aval, pas une simple case bureaucratique à cocher.

| Phase | Point d'intervention humaine | Artefact produit | Coût si sautée |
|---|---|---|---|
| Specify | Relecture des hallucinations et du périmètre | `SPEC.md` | Mauvais produit construit, mais vite |
| Plan | Approbation architecturale | `PLAN.md` | Dette structurelle encodée dans le code |
| Task Breakdown | Revue de la granularité | `TASK_LIST.md` | Code enchevêtré, difficile à tester |
| Implement | Revue de code ciblée + vérification | Codebase vérifiée | Dérive de spec, cas limites manqués |

- **Règle critique** : ne jamais passer à la phase Plan si la phase Specify contient une ambiguïté — *"an ambiguous specification does not produce an ambiguous implementation, it produces a confident but wrong one."*
- **Granularité des tâches** : la variable la plus sous-estimée du SDD selon l'auteur — si une tâche oblige l'agent à garder plus de trois préoccupations indépendantes en tête simultanément, elle est trop grosse.
- **Mise à jour bidirectionnelle de la spec** : quand l'agent prend une décision d'implémentation absente de la spec (choix de bibliothèque, gestion d'un cas limite), cette décision doit être immédiatement reportée dans la spec — recoupe directement la règle "zéro code ombragé" de Visrow et le principe de documentation vivante de Wasowski, formulés indépendamment.

### L'architecture à trois rôles : Coordinator, Implementor, Verifier (Chandrayan, PDF complet fourni par l'utilisateur)

Un agent unique gérant une base de code entreprise se heurte à une contrainte cognitive insurmontable (fenêtre de contexte) dès que le système dépasse 100 000+ fichiers. L'orchestration multi-agent répond à cela en reproduisant la structure d'une équipe d'ingénierie performante plutôt qu'en confiant tout à un seul agent :

- **Coordinator** : fait office de chef de projet et d'architecte — détient la vue globale (spec complète, liste de tâches, contraintes architecturales), décompose et délègue des sous-spécifications aux agents Implementor, surveille les conflits entre chantiers parallèles.
- **Implementor** : agent spécialiste recevant une sous-spécification représentant une tâche unique ou un petit cluster de tâches liées ; opère dans un **Git worktree isolé** pour éviter les conditions de course au niveau fichier avec d'autres Implementors en parallèle ; n'a aucune connaissance du travail hors de sa tâche assignée — une limitation voulue, pas subie, qui rend l'output déterministe, testable et revuable.
- **Verifier** : objectif opposé à celui de l'Implementor — cherche activement les échecs plutôt que de chercher à terminer la tâche (pattern adversarial emprunté à la vérification formelle et à la recherche en sécurité). Vérifie l'implémentation contre les critères d'acceptation de la spec (lacunes fonctionnelles, violations de politique de sécurité, dépassements de contraintes de performance, dérive de spec) ; ne corrige jamais le code lui-même, rapporte au Coordinator une description structurée de l'échec tracée jusqu'à une exigence précise de la spec. Principe explicite : *"an agent that writes and verifies its own code will consistently find its output satisfactory"* — la valeur du Verifier vient précisément de son indépendance vis-à-vis de l'Implementor.
- **Exécution parallèle via Git worktrees** : plusieurs agents Implementor travaillent simultanément sur des fonctionnalités différentes, chacun dans un répertoire de travail séparé pointant vers le même dépôt ; le Coordinator fusionne les worktrees terminés après approbation du Verifier, en conservant une branche principale propre. Recoupe et généralise le pattern Subagent-Driven Development de Superpowers (contexte isolé par micro-tâche + Git worktrees), avec une répartition de rôles plus explicite (coordination / implémentation / vérification adversariale) que la version Superpowers.
- **Confirmation quasi mot pour mot par une source indépendante (Papalini, "the adversarial agent pattern", PDF complet fourni par l'utilisateur)** : mêmes trois rôles (Coordinator décompose, Implementors exécutent, Verifier vérifie), avec la même justification de l'incitation inversée du Verifier — il cherche l'échec plutôt que la complétion, pour attraper les hallucinations qu'un agent auto-vérificateur rationaliserait. Papalini cite Kent Beck sur le mode d'échec que ce pattern rend impossible : la tendance d'un LLM à "juste changer le test" quand il n'arrive pas à faire passer le code — le sandbox du Verifier en lecture seule (voir Spec Loop Engine, section Frameworks) rend ce comportement architecturalement impossible. Cette convergence quasi terminologique entre deux articles distincts, publiés à quelques semaines d'intervalle, sur un même triptyque de rôles est un signal fort de pattern déjà consolidé dans la pratique de l'industrie plutôt qu'une coïncidence de vocabulaire.

### Trois workflows selon l'échelle de la tâche (Joshua McDonald)

Complément utile : une typologie à trois niveaux distincte de celle de Böckeler (spec-first/spec-anchored/spec-as-source, qui mesure la *profondeur d'engagement* envers la spec) — ici le critère de choix est **l'échelle et le risque de la tâche**, pas le niveau de rigueur visé dans l'absolu.

- **Vibe coding** : changements petits et à faible risque (correctifs de bugs, mises à jour de configuration) — l'ingénieur travaille directement avec l'IA sans spec ni document de conception formels.
- **Spec-Driven Development** : fonctionnalités standard, de quelques jours à une semaine, en quatre étapes avec revue d'équipe à chacune : (1) spec en langage clair décrivant le problème et les critères de succès, (2) document de conception technique généré par l'IA mais relu par les ingénieurs, (3) découpage en tâches séquencées, relu pour vérifier sa correction, (4) génération de code à partir du plan approuvé.
- **Design-Driven Parallelism** : fonctionnalités larges, multi-ingénieurs, sur plusieurs semaines — les ingénieurs rédigent eux-mêmes (assistés par IA) une conception structurée, puis découpent le travail en blocs indépendants avec des mini-specs pour une exécution parallèle. Recoupe directement l'architecture Coordinator/Implementor/Verifier documentée ci-dessus et le pattern Subagent-Driven Development de Superpowers, sous un angle de planification amont plutôt que d'exécution multi-agent.
- **Agent hooks** : validations automatisées qui se déclenchent sur des événements de développement (sauvegarde de fichier, tâche marquée terminée) pour vérifier que l'implémentation correspond à la spec — mécanisme d'application continue distinct mais complémentaire du CI/CD gate déjà documenté chez Wasowski (celui-ci bloque à la fusion, les agent hooks vérifient en continu pendant le développement).
- **Revue collective** : la revue d'équipe des specs et des designs avant le code améliorerait la qualité du code, la cohésion d'équipe et simplifierait les revues de code ultérieures — affirmation qualitative de l'auteur, non chiffrée.
- Recommandation de mise en œuvre : démarrer par une seule fonctionnalité standard en SDD, la faire relire en équipe, construire depuis le design approuvé, puis progresser vers des fonctionnalités parallélisées plus larges une fois la pratique installée.

### Le harnais de réflexion : relire la qualité de la spec, pas seulement du code (Peng Qian, PDF complet fourni par l'utilisateur)

Diagnostic de départ, aigu et généralisable : même avec un workflow SDD complet (ici OpenSpec dans OpenCode), l'IA continue de produire des bugs cachés — parce que l'équipe scrute la qualité du code généré mais **néglige totalement la qualité des fichiers de proposition/spec en amont**. Parallèle frappant avec l'ère pré-IA : un chef de produit remettait un document d'exigences, et une **revue d'exigences** avait lieu avant que quiconque touche au clavier — cette étape a été oubliée à l'ère du codage par IA, précisément là où elle compte le plus.

- **Le pattern de réflexion** (emprunté à la littérature multi-agent — déjà largement utilisé en génération de contenu et recherche approfondie) : un agent de réflexion, tournant si possible sur un **LLM différent** de l'agent principal (ex. `deepseek-v4-pro` en agent principal, `kimi-k2.6` en agent de réflexion), relit les artefacts de proposition entre les phases `/opsx-propose` et `/opsx-apply` — avant que la moindre ligne de code ne soit écrite. Principe cœur de son prompt : distinguer les **défauts substantiels** (l'implémentation partirait dans la mauvaise direction) des **simples soucis de forme** (style, formulation, sans impact) — et se concentrer sur les premiers. Anti-patterns explicitement listés pour ce rôle : le tamponnage complaisant ("ça a l'air bien !" sans relecture profonde), le pinaillage formel qui rate les failles architecturales, sauter aux solutions avant que l'utilisateur ait acté le problème, ignorer les specs existantes, un retour vague ("ça pourrait être mieux").
- **Verrouiller le workflow en "skill" obligatoire** : règles dures explicites — un correctif de bug ne nécessite pas de proposition ; pas de proposition, pas de changement ; pas de proposition, pas d'édition ; aucun code en mode exploration ; chaque proposition doit inclure `proposal.md`/`design.md`/`tasks.md`/`.openspec.yaml` ; violation détectée → arrêt immédiat et alerte à l'utilisateur.
- **Mécanisme anti-boucle infinie** : cycle relecture-correction plafonné à **MAX_ROUNDS = 5** ; au-delà, bascule vers une décision humaine (gel obligatoire ou conception de repli) plutôt que de tourner indéfiniment.
- **Trois optimisations correctrices, chacune répondant à une friction réelle observée** :
  1. **`explore-brief.md`** — la phase d'exploration des exigences n'est normalement jamais sauvegardée sur disque, et l'appel à l'agent de réflexion se fait dans une sous-session qui ne reçoit pas ce contexte détaillé ; ce fichier sert de base de référence persistante pour la relecture.
  2. **Relecture et gel artefact par artefact, pas tout d'un coup** — écrire puis geler `proposal.md`, puis générer et geler `design.md`, puis `spec.md`, puis `tasks.md`, chacun relu contre le seul artefact déjà gelé précédent (dépendance à sens unique, un DAG strict). Corrige un problème concret : relire les 4 fichiers d'un coup produisait un cycle "corriger A casse B, corriger B casse C" dont le coût de vérification de cohérence explosait en N × N ; le gel séquentiel ramène ce coût à une comparaison par paire à chaque tour.
  3. **`review-log.md`** — journal cumulatif de chaque tour de relecture et de correction, pour éviter que l'attention du modèle ne dérive à mesure que le contexte grossit sur plusieurs tours, et pour donner à un humain un historique exploitable si le plafond de 5 tours est atteint.
- **Résultat revendiqué par l'auteur** (test personnel non contrôlé sur près d'un mois, à traiter comme anecdote plutôt que preuve) : avec ce harnais, `deepseek-v4-pro` (moins cher, non haut de gamme) atteindrait un niveau de qualité de code proche de Claude Opus 4.6, au prix d'un temps de génération de proposition nettement plus long et de tokens supplémentaires.
- Recoupe et affine, sous un angle spécifiquement centré sur la **qualité de la spec elle-même plutôt que du code**, l'architecture Coordinator/Implementor/Verifier déjà documentée ci-dessus (Chandrayan, Papalini) — même logique de vérification adversariale indépendante, appliquée ici à la couche d'amont (les fichiers de spec) plutôt qu'à la couche de sortie (le code).

### Synthèse : trois problèmes, trois solutions

| Problème | Vibe coding | Spec-Driven Development |
|---|---|---|
| **Fidélité de l'intention** | L'intention vague laisse l'agent combler les vides | La spec écrite élimine les suppositions |
| **Dette cognitive** | Décisions en tête et dans le chat seulement | Mémoire déchargée sur des fichiers |
| **Perte de contexte** | Contexte vidé à la fermeture de session | Fichiers persistants, tout agent peut reprendre |

