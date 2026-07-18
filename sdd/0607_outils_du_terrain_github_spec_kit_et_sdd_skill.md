## Outils du terrain : GitHub Spec-Kit et SDD-Skill

Un autre cas concret, cette fois généraliste plutôt que spécifique à l'API : **GitHub Spec-Kit** comme socle méthodologique open-source du SDD, emballé par **SDD-Skill** (Spillwave Solutions, open-source, v2.1.0) en une "compétence d'agent" portable, compatible avec 14+ assistants IA (Claude Code, GitHub Copilot, Cursor, OpenCode, Gemini, Codex...).

- Problème adressé : "les invitations vagues aboutissent à des résultats imprévisibles" — SDD-Skill propose une alternative structurée et traçable.
- Promesse centrale : *"Spec-Driven Development fait des spécifications des artefacts exécutables pilotant directement la génération de code"*, plutôt que de les reléguer à de simples documents. *"SDD-Skill represents a shift toward truly AI-native development."*

### Installation

```
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
```

Gestionnaire de compétences (skilz) :
```
pip install skilz
skilz install https://github.com/SpillwaveSolutions/sdd-skill
```

### Workflow Greenfield (nouveau projet) — 6 étapes

1. `specify init` — initialisation.
2. `/speckit.constitution` — définition des principes du projet *(cf. Constitution, section ci-dessus)*.
3. `/speckit.specify` — spécification des exigences.
4. `/speckit.plan` — plan technique.
5. `/speckit.tasks` — décomposition en tâches.
6. `/speckit.implement` — implémentation.

Commandes optionnelles : `/speckit.clarify`, `/speckit.analyze`, `/speckit.checklist`.

### Workflow Brownfield (code existant) — 7 étapes

1. `/speckit.brownfield` — analyse du code existant.
2. Initialisation du SDD dans le répertoire.
3. Génération d'une **constitution reflétant les patterns actuels** du code (plutôt qu'imposée depuis un vide).
4. Choix d'une stratégie de rétro-ingénierie.
5. Documentation facultative des fonctionnalités existantes.
6. Spécification de la nouvelle fonctionnalité.
7. Implémentation consciente de l'intégration avec l'existant.

### Pilotage en langage naturel

- Commandes conversationnelles directes : "Ajouter des notifications par email", "Déplacer user-notifications avant profile-management", "Qu'est-ce qui bloque le tableau de bord admin ?", "De quoi dépend user-authentication ?"
- Réponses sous forme de tableaux de bord, arbres de dépendances, barres de progression — suivi automatique du statut des fonctionnalités (ex. 20 % → 100 %) et détection des blocages.

### Transparence : résumés en 10 points

- Après chaque commande majeure : un résumé en 10 points expliquant décisions, artefacts produits, éléments à revoir, risques, prochaines étapes. Objectif explicite : éliminer la "boîte noire" habituelle des agents IA.

### Écosystème d'intégrations (Spillwave Solutions)

- **Notion Uploader/Downloader** — synchronisation Markdown/images.
- **Intégration Confluence** — documentation d'entreprise.
- **Intégration JIRA** — création/lecture de tickets (écho direct au "fossé outillage" et à la Jira Sync Skill vus plus haut).
- **Agent Skill Viewer** — évaluation de sécurité des compétences installées.

### Avantages revendiqués

- **Prévisibilité** : élimine l'imprévisibilité des prompts vagues.
- **Qualité accrue** : code plus maintenable et robuste.
- **Flexibilité** : l'agent aide à "rétablir les specs" en cas de déviation.
- **Scalabilité multi-projets** : gestion de fonctionnalités complexes sans suivi manuel.
- **Apprentissage facilité** : rampe d'accès douce vers le SDD complet.
- **Compatibilité multi-agents** : fonctionne au-delà de Claude Code.

### Limites reconnues par l'auteur

- Fonctionne "légèrement mieux avec Claude Code" — biais potentiel d'implémentation, performance inégale selon les agents (ex. OpenCode "fonctionne bien" mais pas au même niveau).
- Outil jeune : *"C'était l'une de mes premières compétences écrites. Elle pourrait utiliser de l'amour et du polish."*
- N'élimine pas le besoin d'apprentissage approfondi du framework GitHub Spec-Kit sous-jacent.

### Structure du projet et échelle de l'écosystème (documentation officielle GitHub)

D'après la documentation officielle du projet (github.github.com/spec-kit, dernière mise à jour au 16 juillet 2026) :

- Structure de fichiers générée dans le repo : `.specify/` regroupe les templates, scripts utilitaires et la **"mémoire"** du projet (y compris la constitution) ; `.github/prompts/` contient les fichiers de prompt qui apparaissent comme commandes slash dans Copilot Chat ; `.github/copilot-instructions.md` (optionnel mais recommandé) porte les règles de dépôt que l'agent doit respecter.
- Les commandes suivent un **ordre de dépendance strict de gauche à droite** : impossible de planifier avant de spécifier, impossible d'implémenter avant d'avoir des tâches — la séquence `/speckit.constitution → /speckit.specify → /speckit.plan → /speckit.tasks → /speckit.implement` n'est pas une simple convention mais une contrainte de l'outil.
- Principes fondateurs mis en avant par GitHub : développement piloté par l'intention ("intent-driven"), flexibilité du processus (utilisable étape par étape ou en workflow automatisé), spécification avant implémentation, qualité intégrée via templates et checklists.
- Échelle de l'écosystème (chiffres officiels) : plus de 121 000 étoiles GitHub, plus de 240 contributeurs, 35 intégrations d'agents IA documentées (au-delà des 30+ mentionnés par SDD-Skill), 138 extensions communautaires (70+ auteurs), 25 préréglages ("presets"), support explicite des environnements hors-ligne et "air-gapped".
- Installation confirmée identique à celle décrite par SDD-Skill (`uv tool install specify-cli --from git+https://github.com/github/spec-kit.git`, puis `specify init <project> --ai <agent>`).

### Synthèse

GitHub Spec-Kit fournit le socle méthodologique open-source du SDD (constitution → specify → plan → tasks → implement) ; SDD-Skill l'emballe en compétence d'agent portable, ajoutant la transparence (résumés en 10 points), le pilotage en langage naturel, et un chemin explicite pour le brownfield — un chaînon souvent négligé par les frameworks purement greenfield.

