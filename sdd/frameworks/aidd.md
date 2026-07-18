### AIDD : discipline autonome ancrée sur une vision (Papalini)

AIDD (AI-Driven Development) — **à ne pas confondre avec AI-DLC** (AI-Driven Development *Life Cycle*, méthodologie AWS documentée plus haut dans ce document) : deux acronymes proches désignant des projets entièrement différents, l'un un CLI open-source cité par Papalini, l'autre une méthodologie officielle AWS. Confusion facilitée par la proximité des noms, à surveiller.

- Workflow autonome "CLI-first" combinant un ancrage strict de l'intention et une ergonomie d'exécution légère.
- **Règle signature : précédence de la vision** — un fichier `vision.md` local au projet prime sur les prompts ad hoc et sert de vérification de conflit dure avant toute implémentation.
- Qualité comme propriété de CI : portes explicites (notamment vérifications de churn et d'évaluation), si bien que les régressions de qualité sont détectées comme des échecs de pipeline plutôt que comme des commentaires de revue a posteriori.
- Positionnement comparatif : un terrain intermédiaire utile — plus discipliné que les boucles autonomes minimalistes (Ralph Copilot), bien plus léger que les runtimes lourds à machine à états (GSD-2).
