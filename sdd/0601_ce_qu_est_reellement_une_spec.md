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

