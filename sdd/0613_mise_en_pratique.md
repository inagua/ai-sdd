## Mise en pratique

**Règle unique du workflow quotidien : toujours mettre à jour la spec avant d'écrire du code.**

Boucle en 4 étapes :
1. **Les exigences arrivent** (peu importe le canal : appel, ticket, email, transcript).
2. **Le développeur (ou le PM) met à jour la spec**, avec l'aide de l'IA pour structurer l'input brut selon le template.
3. **Le PM relit** le changement de spec (diff de PR ou aperçu Markdown). Le diff *est* le contrat.
4. **Le développeur implémente avec l'IA**, en la pointant vers la spec mise à jour et le `git diff`.

### Aller plus loin : la commande `/spec`

Chez Tecknoworks (>15 équipes de dev, 5-6 utilisant SDD), une seule commande slash `/spec` route vers trois skills spécialisées selon l'intention exprimée en langage naturel :

1. **Spec Manager Skill** — bootstrap, création, mise à jour, revue, archivage des specs. Applique les conventions (template, nommage, MECE). Le mode le plus délicat est le **bootstrap depuis un document technique** : l'IA a tendance à reproduire des détails techniques verbatim (produisant des specs qui ressemblent à des TDD repackagés). Contre-mesure : une étape d'**abstraction ascendante** — pour chaque énoncé technique, se demander "qu'est-ce que l'utilisateur essaie d'accomplir ?" et écrire cela à la place. Test en 3 questions pour savoir si quelque chose relève d'une spec produit :
   1. Un utilisateur dépend-il du résultat ?
   2. Peut-on le décrire sans protocole ni implémentation ?
   3. Un stakeholder non-technique aurait-il besoin de le valider ?

2. **Spec Implementer Skill** — transforme les changements de spec en code fonctionnel. Boucle : charger la spec complète → détecter les changements via `git diff` → explorer le code pour les patterns existants → planifier → implémenter incrémentalement → vérifier chaque AC avant de commit. Règle clé : **ne jamais dévier silencieusement de la spec** — en cas de conflit, le signaler comme "Risk & Open Question" pour décision humaine plutôt que de deviner.

3. **Jira Sync Skill** (optionnelle) — 3 modes : Specs → Jira (push des AC en stories), Jira → Specs (bootstrap depuis un backlog existant), et **Drift Check** (rapport d'écart entre les deux). Règles anti-échec : ne jamais créer de doublons, ne jamais écraser les métadonnées Jira (assigné, sprint, statut, points), ne jamais réécrire silencieusement le texte d'une story. (Voir la section *Le fossé outillage* ci-dessous pour une conception détaillée de ce type de moteur de synchronisation.)

### Exemple de bout en bout (`/spec`)

Cas illustratif : file de revue de factures (Maya en AP re-saisit 80-120 PDF/jour, approbation double pour >5000$ par Tariq, intégration ERP sous 24h).
1. `/spec generate from these requirements: [...]` → crée `/specs/invoice-review.md` avec Problem, Users, Goals, Non-Goals, AC, Constraints, Open Questions.
2. Relecture/validation développeur + PM via diff de PR.
3. `/spec implement` → génère le code (service d'extraction, UI de revue, pipeline de confiance, approbation à deux niveaux, sync ERP...), vérifiant chaque AC.
4. `/spec sync to Jira` (optionnel) → pousse la spec en epic + 8 stories, labellisées pour traçabilité.

