### From Prompt to Production: The Spec-Driven Workflow I Use With Claude Code

- **Auteur / date** : Mouez Yazidi (Senior Data Scientist, NLP Engineer, AI Engineer, certifications Microsoft AI-102 et DP-100), Towards AI (Medium), 14 juillet 2026 (10 min).
- **Lien** : https://medium.com/@mouez.yazidi2016/from-prompt-to-production-the-spec-driven-workflow-i-use-with-claude-code-2f6bc9907b94
- **Résumé** : Article payant, seule l'amorce est accessible. Ouvre sur une anecdote technique précise : un agent Claude Code chargé de construire un agent IA stateful (requête PostgreSQL, analyse, e-mail de synthèse) produit un code qui passe ses tests mais s'avère non prêt pour la production sur trois axes — absence de persistance d'état, absence de garde-fous d'idempotence (risque d'e-mails envoyés en double sur hallucination), absence de contrainte de ressources (boucles de raisonnement infinies, coûts incontrôlés).
- **Points positifs** : anecdote technique concrète et précise, plus fine que le principe général déjà documenté dans ce corpus ("le code passe les AC mais fait autre chose") — trois catégories de lacunes non fonctionnelles nommées et vérifiables (état, idempotence, ressources) directement transposables en checklist de spec pour du code agentique de production.
- **Points négatifs** : récupération très partielle — la méthodologie complète, les études de cas et le détail d'implémentation promis par le sous-titre ne sont pas accessibles.
- **Sur une possible écriture assistée ou générée par IA** : identité professionnelle vérifiable et détaillée (certifications nommées) — profil compatible avec une expertise technique réelle.
- *(Traité le 2026-07-21 — récupération partielle, paywall Medium)*
