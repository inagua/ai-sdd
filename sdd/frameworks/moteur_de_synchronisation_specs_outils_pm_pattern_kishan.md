### Moteur de synchronisation Specs ↔ outils PM (pattern, Kishan)
- Pattern architectural (non un outil packagé) proposé par Kishan pour combler "l'angle mort" du SDD : la synchronisation bidirectionnelle entre specs Markdown (repo) et outils PM (Jira/ADO), sur le principe *"Specs are truth, tools are the view"*.
- Composants clés : contrat d'identifiant stable (frontmatter `id`/`work_item_id`), triggers repo→PM et PM→repo séparés par domaine d'autorité, fichier de config `.spec-sync.yml` pour mapper les hiérarchies d'outils, dry-run de prévisualisation en PR.
- Assumé explicitement incomplet par son auteur (8 problèmes non résolus : conditions de course, collisions d'ID, migration de backlog existant, coût réel d'un trimestre de développement...).
- *(Détails complets : section "Le fossé outillage" plus bas.)*

