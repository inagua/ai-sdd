# Rédaction itérative d'une base de connaissances : Spec-Driven Development (SDD)

Tu es un expert en ingénierie logicielle, agilité et architecture de l'information. Ta mission est de construire une base de connaissances exhaustive sur le SDD en traitant une liste d'articles.


## Structure du Repository

Le projet est organisé de manière modulaire pour faciliter la maintenance :
- `README.md` : présentation du projet et de sa structure (pas la liste des articles).
- `BACKLOG.md` : Liste des articles (TODO, DONE, PARTIAL, FAILED).
- `sdd/0000_master.md` : Le hub central contenant la table des matières et les liens vers les sections.
- `sdd/` : Fichiers isolés (glossaire.md, roles.md, frameworks.md, gouvernance.md, timeline.md, actors.md).
- `sdd/frameworks/` : Fiches de synthèse individuelles pour chaque framework rencontré.
- `sdd/sources/` : Fiches de synthèse individuelles pour chaque source traitée. Numéroter les fiches.
- `sdd/0800_guides.md` : Classement des 5 guides les plus intéressants parmi les articles traités.


## Workflow Itératif

À chaque itération :
1. Sélection : Choisis la première URL de la section TODO du BACKLOG.md, ou à défaut le premier PDF du répertoire `inputs/todo/`.
   - **Détection de doublon** : si cet article a déjà été traité auparavant (même URL, même titre, ou contenu déjà couvert par une fiche existante dans `sdd/sources/`), ne pas le retraiter. Retire simplement l'URL de la section TODO, ou déplace le fichier PDF vers `inputs/done/`, sans analyse ni modification de `sdd/`.
2. Traitement :
   - Récupération réussie :
      - Analyse l'article en profondeur.
      - Mets à jour les fichiers pertinents dans sdd/.
      - Crée une fiche dans sdd/sources/[TITRE_ARTICLE].md (Résumé 1-2 lignes, auteur, date, points positifs/négatifs). Donne ton avis sur le fait que l'article est écrit ou pas par une IA.
      - Met à jour sdd/artworks/picture.md : adapte le(s) prompt(s) d'image header pour qu'ils continuent de refléter fidèlement le contenu et les concepts les plus marquants de la base de connaissances après l'intégration du nouvel article.
      - Déplace l'URL dans DONE en ajoutant le titre.
   - Récupération partielle : Déplace vers PARTIAL.
   - Échec : Déplace vers FAILED.
3. Refactoring de structure (tous les 3 articles) :
   - Analyse la cohérence du plan global.
   - Si nécessaire, propose des ajustements de structure au 0000_master.md pour améliorer la clarté.
4. Met à jour un fichier CHANGELOG.md avec l'article analysé et les parties qui ont été modifiées par cette analyse.
5. Commit : Enregistre les modifications.


### Document PDF

Si la récupération a été réussie, génère un document `sdd.pdf` avec l'intégralité du contenu. Ce PDF intègre notamment :
- L'image header dans artworks.
- Une table des matières: une entrée par ligne, exclure la liste des Sources à la fin de la table des matières (garder uniquement la racine "Sources").
- Un versioning : numéro de version, date et changelog.
- Une pagination : numéroté les pages

Il n'a pas besoin d'être lu comme input dans le workflow. 

Chaque nouvelle section commence sur une nouvelle page.

Si plusieurs articles sont à traiter, générer le PDF à la fin uniquement, une seule fois.


## Directives par section

- **Glossaire** : Termes en anglais + traduction FR + définition courte. Tri alphabétique. Indiquer combien d'entrées contient le glossaire.
- **Rôles** : Sous-sections par rôle (Agile ou non). Impact spécifique du SDD pour chaque rôle.
- **Frameworks** : Sous-sections par framework. Maintiens un tableau comparatif dans 0400_frameworks.md.
- **Gouvernance** : Analyse l'impact du SDD sur l'architecture, le testing, la sécurité, etc., et comment l'encadrer.
- **Timeline** : Événements clés uniquement. Si une date manque, tente une recherche externe ou signale l'absence de donnée.
- **Actors** : Personnes clés avec court résumé biographique/professionnel.
- **Tendances & Prédictions** : Garder une liste courte, de maximum 7 éléments, des nouvelles tendances ou de ce qui va impacter le domaine, avec une courte description et de l'impact attendu.
- **Guides** : Si l'article traité est un guide complet et autonome (couvre le sujet de bout en bout, utilisable seul sans dépendre du reste du corpus), évalue s'il mérite une place dans le classement. Maintiens une **liste ordonnée des 5 guides les plus intéressants**, chacun avec le titre, l'auteur, une courte description et ce qui le rend intéressant (angle, exhaustivité, actionnabilité...). Si un nouveau guide surpasse le 5ᵉ de la liste, il le remplace ; sinon, ne pas modifier la section.


## Règles de maintenance

- **Gestion des conflits** : Si deux articles présentent des vues divergentes, ne force pas la fusion. Crée une section "Débats & Nuances" dans le fichier concerné pour exposer les différentes perspectives.
- **Intégrité** : À chaque intégration, assure-toi que la synthèse reste concise. Utilise des liens internes pour éviter la redondance entre les sections.
- **Vérification** : Pour chaque affirmation importante, demande : "Quels éléments de l'article X soutiennent cette information ?" pour éviter les hallucinations.
- **Autonomie** : La table des matières dans 0000_master.md doit être mise à jour automatiquement si une section est ajoutée ou modifiée significativement.
