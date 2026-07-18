## Ce qu'est réellement une spec

- Un fichier Markdown décrivant, en langage clair, ce que le système doit faire pour les utilisateurs.
- Le dossier `/specs` complet constitue un enregistrement exhaustif, versionné et **toujours à jour** du comportement produit.
- Principe central : **le code devient dérivé de la spec ; la spec devient le contrat.** (Inversion par rapport à l'approche classique où le code est la source de vérité et la doc devient vite obsolète.)
- Ce qui dérive de la spec : code source, tests, tâches, documentation. Un changement de spec propage un changement dans tout ce qui en dépend.

### Les six éléments d'une spec lisible par une machine (Chandrayan, PDF complet fourni par l'utilisateur)

Une spec pensée pour un agent doit dépasser l'ambiguïté du langage naturel. Six éléments sont nécessaires pour empêcher l'agent de faire des suppositions non désirées :

| Élément | Ce qu'il définit | Ce qui casse en son absence |
|---|---|---|
| Outcomes | L'état comportemental final : parcours utilisateurs, pas des noms de fonctionnalités | L'agent optimise pour la complétion de la fonctionnalité, pas l'expérience utilisateur |
| Scope Boundaries | Ce qui est explicitement dans et hors périmètre | L'agent étend le périmètre de lui-même (ex. ajoute OAuth alors que seul un login email était demandé) |
| Constraints & Assumptions | Stack technique, limites d'API, exigences de performance, choix de bibliothèques | L'agent fait ses propres choix de dépendances et d'architecture |
| Decisions Already Made | Schémas de base de données, standards de chiffrement, patterns architecturaux déjà en place | L'agent écrase ou contredit l'architecture existante |
| Task Breakdown | Sous-tâches discrètes, vérifiables indépendamment | L'agent tente trop en un seul cycle de génération, produit du code enchevêtré |
| Verification Criteria | Tests d'acceptation, cas limites, conditions pass/fail | L'agent considère la tâche terminée quand des tests existent, pas quand le comportement est correct |

**Convergence frappante à signaler (Papalini, citant Addy Osmani, PDF complet fourni par l'utilisateur)** : un article indépendant décrit très exactement les six mêmes éléments sous les noms Outcomes, Scope boundaries, Constraints, Prior decisions, Task breakdown, Verification criteria — quasi identiques en substance et en formulation à la liste de Chandrayan ci-dessus, alors que les deux sources sont distinctes. Osmani encadre la même idée par une formule complémentaire : rédiger comme un PRD assure le contexte centré utilisateur ("le pourquoi de chaque fonctionnalité"), tandis qu'étoffer comme une SRS (Software Requirements Specification) fixe les détails dont l'IA a besoin pour générer du code correct — une spec traditionnelle est écrite pour des humains qui peuvent inférer le contexte manquant ; un agent IA comble les vides avec des hallucinations statistiquement plausibles à la place. Cette convergence, entre deux auteurs distincts sur une liste à six items formulée presque à l'identique, est un signal fort d'un consensus déjà cristallisé dans la pratique plutôt qu'une coïncidence.

### SDD vs TDD, BDD, MDD : distinctions méthodologiques (Papalini, PDF complet fourni par l'utilisateur)

- Principe central retenu d'Addy Osmani, en écho direct au principe déjà documenté ailleurs dans ce corpus ("le code devient dérivé de la spec") : *"write a structured specification before writing any code. The spec is the shared source of truth between you and the human engineer — it defines what we're building, why, and how we'll know it's done."*
- **Table de distinction** : TDD (Beck) — préoccupation première : correction fonctionnelle au niveau unitaire ; relation au SDD : complémentaire, les tests protègent le code généré par IA contre les régressions. BDD — préoccupation première : scénarios comportementaux lisibles par l'humain ; relation au SDD : complémentaire, vocabulaire partagé avec les parties prenantes. MDD — préoccupation première : modèles abstraits (UML, DSL) ; relation au SDD : prédécesseur historique, le SDD utilise le langage naturel plutôt qu'un DSL rigide (recoupe l'analyse SDD/MDD déjà développée par Wasowski plus haut dans ce document). SDD — préoccupation première : contrat de niveau système pour agents IA ; englobe les contraintes architecturales, de sécurité et de contrat d'API que les tests unitaires ne couvrent pas.
- Citation de Rebecca Parsons (ex-CTO de Thoughtworks, relayée par Fowler) sur l'implication la plus profonde : les hallucinations ne sont pas un bug des LLM mais **la** fonctionnalité — tout ce qu'un LLM produit est une hallucination, certaines se trouvant être utiles. Le SDD serait la discipline qui filtre les hallucinations utiles des nuisibles.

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

**Troisième confirmation indépendante (Chandrayan, PDF complet fourni par l'utilisateur)** : la même typologie à trois niveaux réapparaît sous les noms Spec-First / Spec-Anchored / Spec-as-Source, avec des chiffres et recommandations propres à l'auteur :
  - **Level 1 (Spec-First)** : spec écrite pour une tâche précise, traitée comme artefact temporaire une fois l'implémentation vérifiée. Capturerait *"approximately 60% of SDD's value at a fraction of its overhead"* — point de départ recommandé pour une équipe novice. À utiliser pour une fonctionnalité au périmètre borné, sans dépendance cross-service, livrable en jours.
  - **Level 2 (Spec-Anchored)** : la spec est un partenaire à égalité avec le code tout au long du cycle de vie, activement maintenue des deux côtés — **niveau par défaut recommandé** pour tout système en production ou projet d'équipe, "baseline de l'ingénierie IA responsable" selon l'auteur ; la "double maintenance" apparente réduit en pratique le coût total de maintenance.
  - **Level 3 (Spec-as-Source)** : la spec est l'unique artefact primaire, le code un output compilé régénéré à la demande, jamais modifié manuellement. Problème non résolu identifié explicitement par l'auteur : le **non-déterminisme** — des specs identiques peuvent produire un code syntaxiquement différent (bien que fonctionnellement équivalent) d'une génération à l'autre, ce qui complique diffs, debug et revue de code ; réservé aux projets greenfield avec gouvernance IA forte, non recommandé en production critique en 2026.
  - Trois sources indépendantes (Böckeler, Wasowski, Chandrayan) convergent donc vers la même typologie à trois niveaux avec des noms quasi identiques — signe d'un cadre déjà consolidé dans la pratique plutôt qu'une invention isolée d'un seul auteur.

**Quatrième confirmation (Papalini, attribuée à "Fowler et ses collègues de Thoughtworks", PDF complet fourni par l'utilisateur)** : Tier 1 (Spec-First, la spec devient obsolète une fois le code généré), Tier 2 (Spec-Anchored, synchronisation bidirectionnelle spec/code), Tier 3 (Spec-as-Source, la spec est le seul artefact touché par un humain, le code entièrement dérivé et régénéré — les outils de ce niveau, ex. Tessl déjà documenté ailleurs, insèrent des en-têtes avertissant explicitement de ne pas éditer les fichiers). Cette quatrième citation renforce plutôt qu'elle ne diversifie la confirmation précédente, puisque Böckeler elle-même est Distinguished Engineer chez Thoughtworks — les quatre sources se ramènent donc à deux origines indépendantes (l'équipe Thoughtworks d'un côté, Wasowski et Chandrayan de l'autre), pas quatre.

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

### Documentation automatisée : la spec comme source de vérité (Wasowski, PDF complet fourni par l'utilisateur)

Article intégralement récupéré via PDF fourni par l'utilisateur — la limite de paywall précédemment signalée (seuls le cadrage statistique et la thèse centrale étaient accessibles) est résolue.

- Statistiques citées pour cadrer le problème : environ **deux tiers de la documentation technique d'entreprise** ne serait plus touchée passé six mois, et **trois quarts des API en production** dévieraient de leur spécification publiée ; la doc devient "suspecte" après ~6 mois et "activement trompeuse" après un an.
- Recadrage central : la documentation obsolète est un **problème architectural, pas un problème de discipline d'équipe** — la solution "plus de rigueur/plus de discipline" est essayée depuis trente ans sans succès démontré ; le problème ne vit pas dans les gens mais dans **où la documentation se situe physiquement par rapport au code**.
- Métaphore retenue : un chantier où un ouvrier "corrige" quelque chose sans le reporter sur le plan — l'équipe suivante travaille sur un plan obsolète et met la structure en danger ; la dérive documentaire est l'équivalent logiciel d'un plan de construction périmé.
- Coût spécifique à l'ère des LLM : le code n'est plus lu que par des humains mais aussi par des modèles de langage — une documentation obsolète ne devient pas seulement inutile, elle **nuit activement au résultat**, alors qu'une absence totale de documentation fait beaucoup moins de dégâts.
- **Renversement de la direction de dépendance** : dans le modèle classique, la documentation dépend du code et dérive derrière lui. Quand le code et la documentation dépendent tous deux d'une spécification partagée, la dérive devient structurellement plus difficile — il n'y a plus deux artefacts maintenus indépendamment. Citation retenue (Deepak Babu Piskala, arXiv 2026) : *"the code is an implementation detail of the specification, not the other way around."*
- **Trois niveaux de rigueur, même typologie que Böckeler** (spec-first / spec-anchored / spec-as-source, cf. plus haut dans cette section) — appliquée ici spécifiquement à la fraîcheur documentaire : plus on monte les niveaux, moins la dérive est structurellement possible. Le **point d'équilibre pour la plupart des équipes en production est spec-anchored** : fraîcheur documentaire sans le risque radical d'une génération de code intégrale.
- Distinction terminologique utile : la **"living documentation"** (terme popularisé par Cyrille Martraire en 2019) change au même rythme que le code parce qu'elle naît d'artefacts déjà présents dans le système — une propriété de l'architecture. Un **"living document"** est un fichier que quelqu'un pourrait en théorie garder à jour, mais qu'en pratique personne ne maintient — un vœu pieux, pas une propriété structurelle.
- **Trois patterns de génération**, selon la stack technique : (1) spec → documentation (un fichier OpenAPI/AsyncAPI alimente un générateur comme Swagger UI/ReDoc) ; (2) code → spec → documentation (des frameworks comme FastAPI génèrent la spec directement depuis les types du code — la dérive devient structurellement impossible puisqu'il n'y a plus de document séparé à laisser périmer) ; (3) spec comme source de la chaîne entière (SDD complet, code et documentation tous deux générés depuis la spec, flux à sens unique).
- **Trente ans d'antériorité** : Javadoc générait déjà de la documentation HTML depuis les commentaires du code en 1996 ; Swagger (rebaptisé OpenAPI en 2015) a apporté un contrat d'API lisible par machine ; AsyncAPI a étendu l'idée aux architectures événementielles — les outils IA-natifs actuels ne sont qu'un barreau de plus sur la même échelle.
- Résultat concret rapporté (sans battage marketing) : des équipes ayant déplacé leur documentation dans le dépôt et branchée sur la CI rapportent un délai de mise à jour réduit de plusieurs mois à quelques heures, avec une hausse multiple du nombre de contributeurs volontaires — le principe **docs-as-code** (documentation maintenue avec les mêmes outils que le code : Git, PR, CI, linting).
- **Limite concrète n°1** : la synchronisation automatique ne fonctionne que pour les frameworks à décorateurs/types explicites — avec Express nu ou du PHP legacy, on revient à une maintenance manuelle.
- **Limite concrète n°2, plus profonde (sémantique)** : la spec décrit le contrat, pas l'intention — même le meilleur modèle se trompe sur l'intention dans environ un commentaire généré sur cinq, exactement la couche qu'on ne confie pas à une machine sans porte humaine.
- **Le triangle de la fraîcheur documentaire réelle** — retirer un seul sommet et la documentation "vit" mais cesse d'être vérifiée contre la réalité : **synchronisation** (générée depuis la spec, pas réécrite à la main), **ownership** (un artefact dont personne n'est responsable pourrit), **porte CI** — sous forme de **contract tests** qui comparent la réponse réelle de l'API à ce que la spec promet et bloquent la fusion en cas d'écart.
- Cas documentés : Stripe a intégré la qualité documentaire à son échelle de carrière d'ingénieur (owner + gate en un) ; un cas chiffré (Specmatic, éditeur d'outillage de contract-testing, auto-rapporté) réduit un cycle d'intégration de 129 à 32 jours en associant OpenAPI et contract tests. Contre-exemple cité : une panne de production sérieuse dont le post-mortem a nommé la "dérive documentaire" comme cause — l'ingénieur suivait une description qui ne correspondait plus à la réalité depuis longtemps ; parallèle explicite avec l'échec du Model-Driven Development en applications métier (mais pas en systèmes embarqués/critiques) pour des raisons de coût de maintenance.
- **Où l'automatisation s'arrête et où l'humain commence** — deux résultats de recherche présentés comme non contradictoires car mesurant des surfaces différentes : une comparaison 2024 de LLM montre que presque tous surpassent la documentation originale sur la fraîcheur et la couverture ; à l'inverse, une étude contrôlée (Stapleton et al., ICPC 2020, n=45, étudiants + professionnels, code Java) montre que les humains comprennent significativement mieux une description écrite par un humain qu'une description générée par machine (p=0,029), et que les métriques de qualité automatisées ne prédisent pas du tout l'utilité perçue par un humain.
- **Nuance chiffrée à ne pas sur-interpréter** : une étude sur 119 dépôts open source ne confirme pas que les spécifications réduisent le nombre de défauts — elle suggère au contraire une légère corrélation avec un taux de défauts plus élevé et un taux de retouche nettement plus élevé. Concerne les défauts et la retouche, pas la fraîcheur documentaire, et la présence de spec y est probablement un indicateur de complexité de tâche plutôt qu'une cause — ne réfute pas la thèse centrale, mais tempère l'idée que "la spec résout tout".
- **Recommandation graduée, pas binaire** : docs-as-code + contract tests comme minimum pour toute équipe ; documentation vivante spec-anchored comme objectif raisonnable pour la plupart ; spec-as-source réservé aux domaines étroits où la génération est réellement digne de confiance (stubs OpenAPI, modèles d'exécution bien bornés).
- Trois questions pratiques suggérées pour une revue d'architecture : la documentation est-elle générée ou seulement maintenue ? la spec a-t-elle un propriétaire ? la CI bloque-t-elle tout écart entre spec et code ?
- Citations de clôture : Alfred Korzybski (*"la carte n'est pas le territoire"*, déjà rencontrée dans la section sur les formats de specs pour agents) et Abraham Maslow (*"si le seul outil qu'on a est un marteau, tout ressemble à un clou"*) — l'automatisation garantit la fraîcheur, pas la compréhension ; la couche d'intention et de décisions reste le travail de l'humain.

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

### Formats de specs pour agents IA : deux familles, une vérité inconfortable (Wasowski, PDF complet fourni par l'utilisateur)

Complément important (Wasowski) : au-delà de la spec produit décrite ci-dessus, il existe toute une famille de **fichiers d'instructions pour agents** (`CLAUDE.md`, `AGENTS.md`, `DESIGN.md`, Spec Kit, Kiro, OpenSpec, Tessl) que beaucoup traitent, à tort selon l'auteur, comme s'ils étaient six variantes concurrentes d'une même chose, fiables comme de la configuration.

- **La vérité inconfortable** : un fichier d'instructions n'est *"que du texte collé au prompt — et le modèle peut l'ignorer."* Ce n'est pas de la configuration au sens logiciel du terme (pas de garantie d'application) — c'est un classeur d'onboarding pour un stagiaire qui se présente cent fois par jour et se réveille chaque matin sans mémoire de la veille, pas un verrou sur une porte. Le blocage d'action dur relève d'un hook comme `PreToolUse`, pas d'une ligne en Markdown.
- **Deux familles, pas six variantes** :
  - **Mémoire et instruction** (`CLAUDE.md`, `AGENTS.md`) : contexte permanent, texte statique ajouté à chaque conversation. `CLAUDE.md` sert de mémoire par projet et par utilisateur dans Claude Code ; `AGENTS.md` est devenu un socle commun cross-outils, lu par plus de 20 outils, désormais gouverné par la Linux Foundation. Les deux sont fondamentalement de l'*"injection de prompt avec des règles"* : du texte interprété heuristiquement par le modèle, pas une configuration déterministe analysée par un compilateur.
  - **Workflow / SDD** (Spec Kit, Kiro, OpenSpec, Tessl) : pipelines à portes (requirements → design → tasks → code) qui produisent des artefacts durables sur disque (dossier `specs/`, `tasks.md`, deltas de changement) plutôt que de se coller au prompt à chaque tour. C'est un processus de revue, pas un post-it sur le frigo.
  - **`DESIGN.md`** : catégorie perpendiculaire aux deux familles — un contrat de design system (tokens YAML de couleurs/typographie/espacement + prose expliquant leur raison d'être). Résumé de l'auteur : *"README.md explique le code aux humains, DESIGN.md explique le design system aux agents."* Format le plus récent de la liste (Google Labs, open-sourcé en 2026, déjà des dizaines de milliers d'étoiles).
- **Échelle** : `AGENTS.md` dépasse 60 000 dépôts ; Spec Kit dépasse 119 000 étoiles — ces formats ne sont pas des niches.
- **Les règles de préséance, seul critère vraiment durable** (contrairement à une liste de fonctionnalités qui se périme à chaque release) :
  - `AGENTS.md` applique une règle **"closest-file-wins"** : le fichier le plus proche dans l'arborescence l'emporte intégralement, sans fusion avec les fichiers plus haut.
  - `CLAUDE.md` fonctionne différemment : il charge les fichiers dans l'ordre (politique gérée → utilisateur → projet → local) — une concaténation de contexte, pas un override forcé — et ajoute des `@-import` récursifs et des règles scopées par glob ; en pratique, le fichier le plus proche capte le plus l'attention du modèle en cas de conflit.
  - Codex (qui lit `AGENTS.md`) ajoute un troisième mécanisme : une fusion en couches sur toute la chaîne avec fichiers d'override — piège signalé : au-delà de la limite par défaut de 32 KiB, le contenu est **tronqué silencieusement**, sans avertissement, invisible dans un diff.
  - Règle universelle au-dessus de tout : un prompt utilisateur explicite l'emporte toujours sur n'importe quel fichier.
  - Recommandation pratique : avant de copier le `CLAUDE.md` d'un tiers dans un dépôt qui a déjà un `AGENTS.md`, vérifier les règles de préséance de l'outil — sinon risque de troncature silencieuse ou d'override inattendu. Signalé au passage : Claude Code ne lit toujours pas nativement `AGENTS.md` malgré une demande de fonctionnalité à des milliers de votes, sans engagement de roadmap.
- **La mécanique du coût** : la fenêtre de contexte se comporte comme un bureau de taille fixe — plus on empile de papier, moins il reste de place pour réfléchir. Le monolithe à 42 000+ tokens/tour cité plus haut en est l'illustration ; découper ce type de monolithe en un socle universel plus des "skills" chargées à la demande peut diviser la consommation par un ordre de grandeur (jusqu'à quelques milliers de tokens). L'estimation communautaire de *"~70 % de taux de respect"* des instructions est à prendre comme illustration, pas comme mesure établie — mais la direction est claire : le fichier conseille, il n'impose pas.
- **L'étude ETH Zurich, en détail** (arXiv:2602.11988) : trois conditions testées — aucun fichier, fichier généré par un modèle, fichier écrit à la main — sur 138 tâches Python du nouveau jeu de données AGENTbench, et seulement les deux premières conditions sur 300 tâches populaires de SWE-bench Lite.
  - Fichiers **auto-générés** : efficacité légèrement réduite (-1 point) et coût d'inférence en hausse de plus de 20 %.
  - Fichiers **écrits à la main et minimaux** : efficacité améliorée d'environ 4 points de pourcentage, mais uniquement sur AGENTbench (pas sur SWE-bench Lite) — et le coût d'inférence augmente lui aussi, jusqu'à ~19 %.
  - Ce ne sont pas des résultats contradictoires : ce sont des conditions différentes donnant des résultats différents. Réserve de l'auteur lui-même : une seule étude, sur Python et des PR de petite taille — pas un verdict universel valable pour tous les langages et toutes les tailles de tâche.
  - Principe qui en découle, convergeant avec une règle affûtée par les praticiens : *"si l'agent peut l'inférer en lisant le code, retire-le du fichier."* Le fichier doit être une carte (un pointeur vers une documentation plus profonde), pas le territoire entier compressé dans la fenêtre de contexte.
- **Le spectre SDD confirmé indépendamment** : l'article reprend la même typologie à trois niveaux que Böckeler (voir sections dédiées plus haut dans ce document) — spec-first, spec-anchored, spec-as-source — et l'associe explicitement aux outils : Spec Kit (chaîne constitution → specify → plan → tasks → implement) et Kiro (requirements en notation EARS → design → tasks, avec un mode "Quick Plan" allégé où les portes entre phases deviennent optionnelles) au niveau spec-first ; OpenSpec (deltas ADDED/MODIFIED/REMOVED, philosophie *"fluide, pas rigide, pas de portes de phase"*, délibérément pensé brownfield-first — au prix d'une dérive de spec documentée par les praticiens) au niveau spec-anchored ; Tessl (code généré depuis la spec, estampillé `GENERATED FROM SPEC — DO NOT EDIT`, tests verrouillés comme ancre de stabilité, encore en beta fermée) au niveau spec-as-source.
  - Chiffres de coût cités : Spec Kit peut ajouter 20-40 % au coût d'API (l'agent relit la spec, le plan et les tâches à chaque tour) — *"un pied-de-biche pour casser une noisette"* pour un simple correctif de bug ; Kiro a une tarification séparée pour les requêtes de type spec (plus chères que les requêtes normales) et un historique de bug de comptage ayant vidé des quotas.
  - Le débat *"le SDD est du waterfall qui revient"* contre *"boucles de feedback plus courtes"* n'est pas tranché, au point qu'un radar technologique indépendant classe le SDD en anneau *"assess"*, pas *"hold"*.
- **La matrice de décision** ("quoi adopter dans son propre dépôt") — par défaut, moins vaut mieux :
  - Outil unique (ex. Claude Code seul) → `CLAUDE.md` (jeu de fonctionnalités le plus riche : imports, règles glob, hiérarchie de couches).
  - Outils multiples ou équipe hétérogène → `AGENTS.md` comme dénominateur commun, plus un `CLAUDE.md` minimal avec un import `@AGENTS.md` pour que Claude Code le voie aussi.
  - Travail UI / design system → `DESIGN.md`, en complément des autres, pas à leur place.
  - Fonctionnalité complexe multi-module nécessitant une piste d'audit → Spec Kit (constitution et gouvernance) ou Kiro (natif AWS, portes imposées).
  - Brownfield, agent perso, léger → OpenSpec.
  - Expérimentation spec-as-source → Tessl, en connaissance de cause (encore en beta).
  - Correctif d'une ligne ou coquille → aucun de ces outils (retour au pied-de-biche/noisette).
- Citations de clôture de l'auteur : Alfred Korzybski (*"la carte n'est pas le territoire"*) pour la section sur la vérité inconfortable, et Antoine de Saint-Exupéry (*"la perfection est atteinte non quand il n'y a plus rien à ajouter, mais quand il n'y a plus rien à retirer"*) comme règle de clôture de l'article.
- Implication pratique : la taille et l'origine (généré vs écrit à la main) d'un fichier d'instructions comptent au moins autant que le format choisi ; cela concerne directement quiconque fait tourner des agents IA quotidiennement sur des dépôts en production (coûts opérationnels, efficacité réelle). Trois gestes concrets recommandés : auditer son propre `CLAUDE.md`/`AGENTS.md` pour couper tout ce que l'agent peut inférer du code ; vérifier les règles de préséance avant de fusionner des fichiers de différents outils ; faire correspondre le niveau de rigueur SDD à la complexité réelle de la tâche plutôt que de déployer l'outil le plus lourd "par précaution".

**Complément (Chandrayan, PDF complet fourni par l'utilisateur) — trois artefacts de persistance distincts plutôt qu'un seul fichier d'instructions.** Sans mécanisme de persistance formel, chaque session d'un agent repart d'une page blanche : il ignore les standards de sécurité, conventions de nommage, bibliothèques prohibées ou décisions d'architecture déjà prises. La "Project Constitution" qui répond à ce problème se décompose en trois rôles distincts, souvent confondus :
- **`AGENTS.md` / `CLAUDE.md`** — le manuel opérationnel : détails non-inférables (commandes de build exactes, invocations de test runner, variables d'environnement), conventions de nommage/structure, et une **hiérarchie de sévérité** à trois niveaux pour les actions de l'agent — *Always perform* (lint, tests affectés, conventions de nommage), *Ask before performing* (changements de schéma DB, ajout de dépendance, modification de contrat d'API), *Never perform* (committer des secrets, modifier `.env`, changer la logique d'authentification sans revue).
- **`SPEC.md`** — la spécification vivante : description faisant autorité de ce que le système est censé faire, incluant toutes les décisions prises en implémentation ; mise à jour immédiatement en cas de divergence.
- **`PLAN.md`** — le registre d'architecture technique : répond à *"pourquoi a-t-on construit ça ainsi ?"*, empêchant de défaire par erreur des décisions mûrement réfléchies.
- **Fichiers de configuration spécifiques à l'outil** : le format `.mdc` de Cursor combine Markdown et frontmatter YAML pour scoper des règles à des motifs de fichiers précis (règles backend actives seulement sur les fichiers backend) ; `.windsurf/rules` chez Windsurf fonctionne par instructions de flux basées sur la mémoire ; `AGENTS.md` reste le standard opérationnel cross-outils à la compatibilité la plus large (générique/Codex).
- Règle non négociable rattachée à `SPEC.md` : *"if the implementation diverges from the specification, update the specification. Not tomorrow. Not in the next sprint. Now."* — la dette de spécification composerait plus vite que la dette technique car elle corrompt l'intrant de chaque cycle de génération futur.

### Diagrammes comme code : penser la structure avant l'implémentation (Chandrayan, PDF complet fourni par l'utilisateur)

- Principe : dans le SDD, les diagrammes d'architecture (Mermaid, D2) sont des artefacts amont produits **avec** la spec et le plan, avant l'implémentation — pas des artefacts de documentation produits après coup une fois le code déjà écrit.
- Justification diagnostique : demander à un agent de produire un diagramme Mermaid valide à partir d'une spec le force à raisonner explicitement sur les relations structurelles (flux de données, dépendances de services, transitions d'état) avant d'écrire la moindre ligne de code — un diagramme confus ou incohérent à ce stade signale fiablement une spec ambiguë ou structurellement problématique, un ordre de grandeur moins cher à corriger qu'un défaut découvert en code déployé.
- Formats texte (Mermaid, D2) préférés aux images binaires car versionnables, diffables et directement lisibles par un agent IA — usages types : flowchart (logique métier), diagramme de séquence (flux API/services), modèle entité-relation (schéma de base de données), C4 Context/Container (architecture système multi-niveaux, format Structurizr DSL), machine à états (transitions de workflow/statut), graphe de dépendances (détection précoce de dépendances circulaires).

