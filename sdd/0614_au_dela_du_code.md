## Au-delà du code

Les gains apportés par l'IA au code s'appliquent à tout ce qui dépend de la spec.

### Génération de cas de test QA

- Les critères d'acceptation étant déjà structurés dans la spec, l'IA génère les cas de test (scénarios Given/When/Then) en quelques secondes, y compris des cas limites oubliés.
- Le rôle du QA passe de la **rédaction** à la **validation, l'expansion et l'exécution** des tests.
- Si les cas de test sont versionnés avec la spec, ils restent synchronisés avec les exigences — plus de dérive.

### Gestion des tâches avec un dossier `/tasks`

- Même logique que pour les specs : un dossier `/tasks` de fichiers Markdown versionnés aux côtés de `/specs` et du code.
- Un fichier de tâches par fonctionnalité/domaine, chaque entrée référence un AC ID, avec statut (Not Started / In Progress / Done) et questions ouvertes inline.
- Avantages : un seul modèle mental (tout est Markdown/diffable), pas de dérive (lien direct AC ↔ tâche), revue sans friction (spec + tâches + implémentation dans un seul diff de PR).
- Pour les organisations ayant besoin de Jira (reporting, audit, compliance), ce pattern ne le remplace pas.

