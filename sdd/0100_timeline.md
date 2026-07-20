## Timeline

Jalons historiques importants du SDD (les dates de publication des articles traités n'apparaissent plus ici — voir la section **Sources** pour cela) :

| Date | Événement |
|---|---|
| 1997 | L'IRS (fisc américain) admet publiquement l'échec de son programme **Tax Systems Modernization** (lancé en 1986, basé sur l'approche "Information Engineering") : environ 4 milliards de dollars dépensés sans système utilisable, le projet est abandonné et redémarré à zéro — cité par Wasowski comme premier échec historique du principe "décrire le système comme un modèle et laisser l'outil générer le reste". |
| 2001 | L'OMG (Object Management Group) formalise la **Model-Driven Architecture (MDA)**, deuxième vague historique de la même idée (le modèle comme source de vérité, le code généré automatiquement) — citée par Wasowski comme précédent direct du SDD. |
| 2004 | Première occurrence académique documentée du terme : *"Agile Specification-Driven Development"*, article de Jonathan Ostroff, Richard Paige et David Makalsky présenté à la conférence XP2004. |
| 2013 | Richard Rutledge (Southern Polytechnic State University, Géorgie) propose le **FSDD (Formal Specification-Driven Development)** dans sa thèse de M.S. — combinaison de TDD, BDD et méthodes formelles (JML/Z) ; troisième lignée académique pré-IA du réflexe "spec pilote le code", indépendante de la MDA (2001) et de l'"Agile Specification-Driven Development" d'Ostroff et coll. (2004) — aucun lien établi entre les trois. |
| Août 2015 | Titus Dohnfon Fofung (même université) publie la première étude quantitative contrôlée comparant FSDD et SDLC/Waterfall sur un projet capstone réel — thèse de M.S., résultats significatifs en faveur de FSDD sur la complexité, le couplage et la taille du code, mais limitée à un seul binôme d'équipes par condition (n=1), non généralisable en l'état. |
| 2016 | Sam Hatoum commence à employer industriellement l'expression "spec-driven development" — sans en revendiquer l'invention, le terme existant déjà académiquement depuis 2004. |
| 2020 | Sam Hatoum achète le nom de domaine specdriven.com. |
| 2025 | Sean Grove donne la conférence *"The New Code"* à l'AI Engineer World's Fair — l'événement le plus souvent cité comme déclencheur de l'adoption grand public du terme par l'industrie de l'IA. |
| 14 juillet 2025 | AWS lance en preview publique **Kiro**, IDE agentique organisé autour du spec-driven development (annoncé par Nikhil Swaminathan et Deepak Singh). |
| 31 juillet 2025 | AWS publie l'**AI-Driven Development Life Cycle (AI-DLC)**, méthodologie AI-native en 3 phases (Inception/Mob Elaboration, Construction/Mob Construction, Operations), sur le blog AWS DevOps & Developer Productivity (Raja SP). |
| 2 septembre 2025 | GitHub annonce **Spec Kit**, toolkit open-source pour le spec-driven development. |
| 14 novembre 2025 | Première release taguée de GitHub Spec Kit (v0.0.81). |
| Novembre 2025 | AWS open-source les règles de workflow AI-DLC (dépôt `awslabs/aidlc-workflows`). |
| 1-5 décembre 2025 | AWS re:Invent 2025 — session dédiée à l'AI-DLC (DVT214, Anupam Mishra et Raja SP), avec des gains de productivité revendiqués de 3-10x (jusqu'à 10-15x sur certains engagements clients, ex. Wipro). |
| Décembre 2025 | Annonce de l'**Agentic AI Foundation**, avec soutien de plusieurs fournisseurs (Papalini) — existence désormais confirmée indépendamment (logo affiché sur la diapositive `AGENTS.md` d'une présentation JetBrains, Arun Gupta, VP Developer Experience), mais la date précise reste non recoupée. **Incohérence à signaler** : cette source associe visuellement l'Agentic AI Foundation à la gouvernance d'`AGENTS.md`, alors qu'une autre source de ce corpus (Farrag, arXiv:2605.01160, citant Wasowski) attribue cette même gouvernance à la **Linux Foundation** — soit deux instances distinctes coexistent, soit l'une des deux sources est imprécise ; la relation exacte n'a pas pu être établie avec certitude. |
| Mars 2026 | Kiro devient disponible en accès général (après une phase réservée aux startups). |
| 11 juin 2026 | Papalini déclare le débat "SDD oui ou non" clos dans la troisième entrée de sa série "Non-Deterministic Software Engineering" — *"the debate...is over. The remaining argument is about how to do SDD"* — et identifie trois évolutions en cours : le SDD comme "doctrine fournisseur", l'IDE qui devient optionnel, la gouvernance comme nouveau goulot d'étranglement (article accessible seulement en extrait, payant — voir fiche Sources pour le détail de la limitation). |
| 16 juin 2026 | GitHub Spec Kit atteint la v0.11.0, avec intégration de 30+ agents de codage IA (Copilot, Claude Code, Cursor, Gemini CLI, Codex CLI...). |

Le terme ne connaît pas d'adoption large avant la vague IA de 2025 : sa cristallisation est progressive plutôt que ponctuelle, mais Spec Kit (GitHub) et Kiro (AWS) en restent les deux catalyseurs d'outillage les plus cités.

