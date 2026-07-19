### Superpowers (Jesse Vincent / Prime Radiant)
- Présenté par Papalini (juin 2026) comme le "poids lourd méthodologique" de l'écosystème SDD à mi-2026 : plus de 219 000 étoiles GitHub — à comparer aux 166 000 étoiles rapportées par Wasowski deux mois plus tôt (avril 2026), écart cohérent avec une croissance continue plutôt qu'une contradiction entre les deux sources.
- Méthodologie professionnelle en 7 phases : **Socratic Brainstorming → Isolated Git Worktrees → Detailed Planning → Subagent-Driven Development → Test-Driven Development (TDD) → Systematic Code Review → Branch Completion**.
- Combat le "context rot" via le **Subagent-Driven Development** : un sous-agent neuf est dépêché avec un contexte isolé et propre pour chaque micro-tâche (module "smallest-agent" + Git worktrees).
- TDD appliqué en cycle strict **RED-GREEN-REFACTOR**, jusqu'à auto-supprimer le code écrit avant qu'un test en échec n'ait été établi.
- Aide cognitive intégrée : `private-journal-mcp`, un serveur MCP léger offrant à l'IA un espace de journalisation privé pour résoudre des contraintes architecturales complexes avant de produire le code final.

