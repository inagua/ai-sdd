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

