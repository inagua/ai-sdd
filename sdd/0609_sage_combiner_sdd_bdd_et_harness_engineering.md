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

