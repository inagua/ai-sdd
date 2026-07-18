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

