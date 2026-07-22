# Spec-Driven Development (SDD) — Base de connaissances

Base de connaissances exhaustive sur le Spec-Driven Development, construite itérativement à partir de la lecture d'articles, de documentations officielles et de PDF fournis par l'utilisateur. Le contenu est rédigé et maintenu par un agent Claude Code suivant les règles décrites dans [CLAUDE.md](CLAUDE.md).

![](./sdd/artworks/picture.png)


## Contenu

Le cœur du projet est le répertoire [`sdd/`](sdd/0000_master.md), qui contient la base de connaissances découpée en un fichier par section. Point d'entrée : **[sdd/0000_master.md](sdd/0000_master.md)**, qui sert de table des matières avec des liens vers chaque fichier.

Structure :

- `sdd/0100_timeline.md`, `0200_actors.md`, `0300_roles_responsabilites.md`, `0500_gouvernance.md`, `0700_glossaire.md` — sections transverses, chacune en un fichier unique.
- `sdd/0400_frameworks.md` — panorama des frameworks, avec le détail de chaque framework dans [`sdd/frameworks/`](sdd/frameworks/).
- `sdd/0600_*.md` à `sdd/0616_*.md` — sections de fond construites au fil des articles (pourquoi le SDD, ce qu'est une spec, modèles de mise en œuvre, retours d'expérience, conduite du changement...), une section par fichier.
- [`sdd/sources/`](sdd/sources/) — une fiche par article traité (résumé, points positifs/négatifs), avec `sources.md` comme page d'entrée.


## Backlog

La liste des articles à traiter, en cours de traitement, partiellement récupérés ou en échec se trouve dans [BACKLOG.md](BACKLOG.md) (sections TODO / DONE / PARTIEL / FAILED).


## Fonctionnement

À chaque lancement, l'agent :
1. sélectionne le premier article du backlog (`TODO`) ou du répertoire `inputs/todo/` ;
2. l'analyse et intègre son contenu dans les fichiers pertinents de `sdd/` ;
3. met à jour le glossaire, les rôles, les frameworks et la gouvernance si l'article y contribue ;
4. déplace l'article traité vers `DONE`, `PARTIEL` ou `FAILED` selon le résultat de la récupération ;
5. commit les modifications.

Le détail complet des règles (structure, style, gestion des sources partielles, conventions par section) est dans [CLAUDE.md](CLAUDE.md).


## Prompt type

Pour lancer une itération de traitement, copier-coller simplement :

> Traite les (le prochain) articles de la section TODO de BACKLOG.md, ou à défaut le prochain PDF du répertoire `inputs/todo/articles` s'il y en a (et qui correspondent à la setion PARTIEL), en suivant le workflow décrit dans CLAUDE.md.



## Répertoires annexes

- `inputs/todo/` — PDF d'articles fournis par l'utilisateur en attente de traitement.
- `inputs/done/` — PDF déjà intégrés, archivés (répertoire ignoré par git, voir `.gitignore`).
