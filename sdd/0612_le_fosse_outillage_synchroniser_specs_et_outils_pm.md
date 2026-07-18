## Le fossé outillage : synchroniser specs et outils PM

Le spec-driven development, excellent pour la productivité individuelle, reste **invisible à l'organisation** s'il ne se connecte pas aux outils que l'équipe utilise réellement (Jira, Azure DevOps). Approfondissement de la "Jira Sync Skill" évoquée plus haut : concevoir cette synchronisation bidirectionnelle est un problème d'ingénierie à part entière, avec ses propres pièges.

### Le problème des deux mondes

- **Monde inférieur** : specs Markdown dans le repo — idéales pour développeurs et agents IA. **Monde supérieur** : outils PM où vivent sprints, assignations, story points.
- Sans pont entre les deux, quelqu'un retape manuellement les tâches d'un monde vers l'autre — les deux systèmes divergent en quelques semaines. Exemple vécu : un ticket Jira promettait "export CSV", la spec disait "CSV ou JSON" — l'écart n'a été détecté qu'au retour d'un client.
- "Choisir un seul outil" ne résout rien : le Markdown apporte versioning (la spec au commit X décrit le système exact à ce commit), lisibilité native pour les agents IA, branchement (deux visions en deux branches, review en PR), co-review (specs et code dans le même diff) — mais ne fournit ni capacité de sprint, ni gestion de dépendances, ni rollups exécutifs, ni workflow auditable pour la direction.

### Principe fondateur : "Specs are truth, tools are the view"

Trois règles immuables pour faire coexister les deux mondes sans qu'ils divergent :

1. **Autorité du contenu** — titre, description, critères d'acceptation, décomposition en tâches : authoritaires en Markdown, dans le repo. Source de vérité du *quoi*.
2. **Autorité de l'exécution** — assigné, sprint, statut, story points, suivi du temps : authoritaires dans l'outil PM. Source de vérité du *comment*.
3. **Identifiant stable** — un seul ID existe dans les deux systèmes et ne change jamais après création. Sans cette règle : échec garanti (des identifiants basés sur des chemins de fichiers ou des titres de heading se cassent au premier renommage/suppression).

### Concevoir le moteur de synchronisation bidirectionnel

- **Trigger repo → PM** : GitHub Action / pipeline ADO déclenché au merge. Parse les specs, diffère contre le dernier snapshot connu, pousse le contenu vers l'outil PM.
- **Trigger PM → repo** : endpoint HTTP persistant (Azure Function, Cloudflare Worker) qui accepte les webhooks PM et met à jour le frontmatter des fichiers spec. (GitHub Actions ne peut pas recevoir de webhooks externes — un endpoint permanent est nécessaire.)
- Règle de sécurité du moteur : **contenu et état sont strictement séparés** ; chaque trigger ne peut écrire que dans son propre domaine d'autorité, jamais écraser les champs de l'autre côté. Ceci prévient les destructions accidentelles de données.

### Le contrat d'identifiant

Format frontmatter d'une tâche :
```yaml
---
id: TASK-042
work_item_id:   # vide au départ, rempli par le moteur
# autres champs d'état : assigné, sprint, statut
---
[Contenu markdown authoritaire : titre, description, critères...]
```

- Le bloc "état" (assigné, sprint, statut) est auto-généré par le moteur et éditable seulement côté outil PM.
- Le contenu (titre, description, critères) est édité dans le repo ; toute édition faite directement dans l'outil PM est **réécrite** au prochain cycle de synchronisation.
- Astuce pratique : ajouter un bandeau "last synced from repo — edit in spec.md" dans le ticket PM pour limiter la confusion (n'empêche pas tout le monde, mais le moteur regagne toujours la main au cycle suivant).

### Cartographie de la hiérarchie

- Chaque outil nomme différemment ses niveaux (Spec/Plan/Story/Task vs Epic/Feature/Story/Task...). Solution : fichier de config `.spec-sync.yml` à la racine du repo, avec un bloc par provider :
```yaml
hierarchy:
  spec: Epic (Jira) / Feature (ADO)
  plan: Story
  story: Task
  task: Sub-task
```
- Même moteur, configs différentes → support de nouveaux outils (Linear, GitHub Issues...) par ajout d'un bloc provider, pas par réécriture du code.
- Point de friction fréquent en entreprise : les champs personnalisés nécessaires (`Custom.SpecId`, `Custom.SpecUrl`) demandent un accès admin/template — souvent le premier blocage, avant même d'écrire du code.

### Prévisualisation de la synchronisation dans la PR (dry-run)

- Fonctionnalité jugée la plus utile par l'auteur : avant le merge, un dry-run affiche "Merger ceci créera 3 work items, en mettra à jour 5, en fermera 1."
- Élimine l'anxiété de la synchronisation et révèle immédiatement les bugs (ex : mauvais work item fermé par erreur).
- Limite : Jira/ADO n'offrent pas de vrai dry-run côté API — il faut simuler côté client (validateurs de champs, transitions de workflow, permissions), avec le risque que la simulation diverge de la réalité. Une réconciliation post-merge reste nécessaire pour détecter les écarts.

### Cas limites à gérer explicitement

- **PM crée une story directement dans l'outil** (urgence, habitude) : au cycle suivant, le moteur détecte l'orphelin et ouvre une PR ajoutant un stub Markdown avec l'ID pré-rempli, à charge du dev de l'étoffer. `main` n'est jamais sans spec correspondante.
- **Suppression d'une tâche côté repo** : ne jamais supprimer silencieusement le work item côté PM (un audit qui cherche un ticket supprimé sans trace = incident). À la place : transition vers un statut `Removed`/`Won't Do` avec historique conservé ; une vraie suppression nécessite un champ explicite `deleted: true` en frontmatter, visible en diff de PR, avec approbation humaine.
- Principe général : **aucun des deux systèmes ne peut détruire silencieusement les données de l'autre**.

### Ce qui reste non résolu

Un inventaire honnête des lacunes, à connaître avant de se lancer dans la construction d'un tel moteur :

1. **Conditions de course** — merge d'une spec pendant qu'un PM édite l'assigné : pas d'ordre naturel entre les deux événements. Palliatif actuel : "dernier écrivain gagne" + file de réconciliation (fonctionne la plupart du temps, pas toujours).
2. **Collisions d'ID sur branches parallèles** — deux devs sur deux branches génèrent le même `TASK-042` avant merge. Palliatif : réservation de plages d'ID par branche (peu élégant) ; les UUID réglent le problème mais sacrifient la lisibilité.
3. **Le "read-only" côté outil PM reste aspirationnel** — ni Jira ni ADO n'offrent un vrai verrou en lecture seule par champ pour les non-bots ; on le simule via règles de workflow, field configs, screen schemes — combat permanent avec l'admin de l'outil.
4. **Migration d'un backlog existant** — le design suppose un projet greenfield ; rétropopuler des milliers d'items Jira existants en stubs Markdown est un problème différent, non résolu ici.
5. **Travail non-code** — designs, runbooks ops, tâches marketing : une part importante du vrai backlog ne provient pas du repo ; l'hypothèse "le repo est l'origine de tout" casse dès que des équipes non-ingénierie partagent le même board.
6. **Rebases et force-push** — la logique "diff contre le dernier snapshot" suppose un historique stable ; une réécriture de `main` produit un diff fantôme géant, sans réponse propre au-delà de "ne pas faire ça".
7. **Coût réel** — une version MVP prend quelques semaines à un bon ingénieur ; une version qui survit à tous les points ci-dessus représente plutôt un trimestre complet, plus une maintenance continue.
8. **Auth et secrets** — le moteur a besoin de credentials des deux côtés (PAT, GitHub App, service principal) ; leur stockage, rotation, révocation au départ d'un employé sont des questions que les revues d'entreprise poseront dès le premier jour.

L'auteur anticipe que cette classe d'outillage finira par être résolue comme produit par quelqu'un qui la construit correctement une fois, et la vend — plutôt que réinventée en interne par chaque équipe.

### Impact observé quand la synchronisation fonctionne

- Le PM arrête de maintenir un backlog fantôme en parallèle des specs.
- Les sprint reviews accélèrent : mêmes items en revue que ceux qui pilotent le code.
- Quand un agent IA travaille sur `TASK-042`, le work item passe automatiquement "in progress" sans intervention manuelle dans Jira.
- La piste d'audit exigence → commit devient une requête plutôt qu'une chasse au trésor.
- Changement de perception : le spec-driven development cesse d'être une "habitude privée isolée" pour devenir "la façon dont l'équipe travaille."

