# Changelog

Historique des articles traités et des fichiers modifiés à chaque itération du workflow décrit dans [CLAUDE.md](CLAUDE.md).

## 2026-07-22 — Régénère sdd.pdf (version 44)

Régénération de fin de lot, même mise en page que v41/v42/v43 (appréciée par l'utilisateur) — clôture de la complétion des 3 derniers PDFs PARTIEL (Wasowski). 289 pages, 168 sections. BACKLOG.md TODO et PARTIEL sont désormais tous deux vides.


## 2026-07-22 — Complète Specification Becomes the Product (Wasowski)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Troisième et dernier des trois PDFs correspondant à une entrée PARTIEL du BACKLOG — la section PARTIEL est désormais vide.

- `sdd/0601_ce_qu_est_reellement_une_spec.md` : nouvelle sous-section substantielle (distinction documentation/spécification, tableau d'amplification DORA, trois ADN organisationnels, AI Productivity Paradox, proto-spécifications ADR/Google Design Docs).
- `sdd/0700_glossaire.md` : enrichit l'entrée "ADR" (historique Nygard 2011/Thoughtworks 2017, cross-référence Google Design Docs).
- Fiche Sources réécrite (récupération intégrale), signalant la convergence exacte avec les chiffres Faros AI déjà documentés.
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE ; la section PARTIEL est maintenant vide.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-22 — Complète SDD in Greenfield vs Brownfield (Wasowski)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Deuxième des trois PDFs correspondant à une entrée PARTIEL du BACKLOG.

- `sdd/0615_par_ou_commencer.md` : nouvelle sous-section substantielle (paradoxe greenfield/brownfield, redéfinition du legacy via Feathers, phase-gating vs Delta-Spec/Strangler Fig, essaim de rétro-ingénierie, trois preuves empiriques lues comme carte de conditions, trois règles de décision, trois anti-patterns).
- `sdd/0700_glossaire.md` : deux nouvelles entrées ("Strangler Fig", "Reverse-engineering swarm").
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-22 — Complète Agentic Engineering Is Just Product Management (Wasowski)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Premier des trois PDFs correspondant à une entrée PARTIEL du BACKLOG.

- `sdd/0300_roles_responsabilites.md` : nouvelle sous-section sur le débat Karpathy/Gothelf (traduction produit de la liste de tâches, précédent DevOps, données de rémunération Bridgewater/ZipRecruiter/SignalFire, squeeze junior/senior).
- `sdd/0700_glossaire.md` : nouvelle entrée "Jagged intelligence" ; enrichit "Skill pipeline problem" avec l'identification précise de la source déjà citée ("Canaries in the Coal Mine", Stanford Digital Economy Lab, novembre 2025).
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-22 — Régénère sdd.pdf (version 43)

Régénération de fin de lot, même mise en page que v41/v42 (appréciée par l'utilisateur) — clôture du lot des 10 articles TODO ajoutés le 22/07/26 (8 complétés, 2 partiels par paywall). 286 pages, 168 sections. BACKLOG.md TODO est désormais vide.


## 2026-07-22 — Traite Semantic-First Development (Lukas Welsch)

Dernier des 10 articles ajoutés le 22/07/26 — BACKLOG.md TODO est désormais vide. Propose de remplacer la spec Markdown par une base de faits typés interrogeable (le "Fact Store"), en empruntant aux graphes de connaissances et à l'ingénierie de la donnée.

- `sdd/frameworks/semantic_first_development_welsch.md` : nouvelle fiche framework.
- `sdd/frameworks/tableau_comparatif.md` : nouvelle ligne.
- `sdd/sources/semantic_first_development_welsch.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute les deux fiches à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE ; TODO est maintenant vide.

## 2026-07-22 — Traite Claude 4 — Spec Driven Development (SDD) (Abhishek Jain)

Introduction tutorielle générique au SDD (six composants de spec, processus en sept étapes), recoupant largement des gabarits déjà documentés dans ce corpus, sans donnée chiffrée ni cas client.

- `sdd/sources/claude_4_spec_driven_development_sdd_jain.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Traite Specification Becomes the Product (Wasowski)

Récupération partielle (paywall Medium, seule l'introduction accessible) : thèse de la documentation comme produit primaire, avec un chiffre nouveau de répartition du temps développeur (16 % code / 84 % reste, 52 min/jour, 250 000+ développeurs, source primaire non identifiée).

- `sdd/sources/specification_becomes_the_product_wasowski.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.

## 2026-07-22 — Traite SDD vs TDD in the Age of AI (Vishal Mysore)

Second article du même auteur que la fiche ZeeSpec déjà documentée — recadrage TDD/SDD, nouveau workflow en trois étapes, modes d'échec reconnus honnêtement.

- `sdd/frameworks/zeespec_visrow.md` : enrichit la fiche existante (prolongement) plutôt que de dupliquer, avec le workflow en trois étapes et les modes d'échec.
- `sdd/sources/sdd_vs_tdd_in_the_age_of_ai_mysore.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Traite Same Patterns, New Hype (Brandon Kindred)

Reformulation rhétorique (Chat du Cheshire, citation de Moltke) de la thèse déjà bien établie "le SDD n'est pas nouveau", sans donnée chiffrée ni cas client.

- `sdd/sources/same_patterns_new_hype_spec_driven_development_kindred.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Traite C4 Model + Interfaces + Flows (Slava Vedernikov)

Article tangentiel au SDD (outillage de modélisation d'architecture C4/Structurizr, ne mentionne jamais le SDD) — traité par cohérence avec le BACKLOG mais sans intégration au corpus au-delà de la fiche Sources.

- `sdd/sources/c4_model_interfaces_flows_vedernikov.md` : nouvelle fiche Sources, signalant le caractère tangentiel.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Traite SDD in Greenfield vs Brownfield (Wasowski)

Récupération partielle (paywall Medium, seule l'introduction accessible) : paradoxe selon lequel le greenfield serait plus risqué que le brownfield pour un agent IA (invention d'architecture non validée vs bris silencieux de dépendances).

- `sdd/0615_par_ou_commencer.md` : ajoute une nuance sur ce paradoxe greenfield/brownfield, en complément de la grille Nearform déjà documentée.
- `sdd/sources/sdd_in_greenfield_vs_brownfield_wasowski.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.

## 2026-07-22 — Traite The Great Refactor (Ragi George)

Application de l'AI-DLC à la fonction QA/test — le rôle senior/lead devient un "Risk Manager".

- `sdd/0300_roles_responsabilites.md` : enrichit la section QA/Testeur (planification de test 2j→1h, maintenance 40 %→10 %, 50 vs 5 cas limites, chain-of-thought + mutation testing + HITL).
- `sdd/sources/the_great_refactor_why_engineering_leads_are_trading_sdlc_for_george.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Traite From Prompt to Product (Nina Braunger, OTTO Tech)

Cinquième exemple de bout en bout de ce corpus : MVP frontend construit par OTTO sans code manuel sur deux semaines.

- `sdd/0613_mise_en_pratique.md` : nouvelle section "Cinquième exemple de bout en bout" (workflow Story→Plan→Implement→Review, trois enseignements).
- `sdd/0700_glossaire.md` : entrée **Context rot** enrichie d'un second seuil praticien (~70 % de remplissage de contexte, distinct de la "Dumb Zone" ~40 %).
- `sdd/sources/from_prompt_to_product_sdd_with_agent_workflows_braunger.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Traite Agentic Engineering Is Just Product Management (Wasowski)

Récupération partielle (paywall Medium, seule l'introduction accessible) : le débat de nommage Karpathy vs Gothelf sur l'"agentic engineering", présenté comme un enjeu de classification d'emploi et de rémunération.

- `sdd/sources/agentic_engineering_is_just_product_management_wasowski.md` : nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.

## 2026-07-22 — Régénère sdd.pdf (version 42)

Régénération de fin de lot (règle CLAUDE.md), même mise en page que la version 41 (appréciée par l'utilisateur) — clôture du lot des 4 articles TODO complétés après nettoyage de doublons (ELEKS/Bataiev, Sharma, Shivanandhan, Bennison). 275 pages, 158 sections. BACKLOG.md TODO est désormais vide.

## 2026-07-22 — Traite Is It Time to Quit Software Engineering (Bennison J)

Réflexion personnelle sur la carrière d'ingénieur logiciel face à l'automatisation IA, tangentielle au SDD. La section TODO de BACKLOG.md est désormais vide.

- `sdd/sources/is_it_time_to_quit_software_engineering_bennison.md` : nouvelle fiche Sources, signalant le caractère tangentiel et l'absence de donnée chiffrée vérifiable au-delà d'une estimation personnelle.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE ; TODO est maintenant vide.

## 2026-07-22 — Traite The Agentic SDLC: How AI Is Transforming Software Development (Manish Shivanandhan)

Article généraliste sans chiffre ni cas concret, recoupant sans nouveauté structurelle les frameworks ADLC/AI-DLC/AIDD déjà documentés en profondeur dans ce corpus.

- `sdd/sources/the_agentic_sdlc_how_ai_is_transforming_software_development_shivanandhan.md` : nouvelle fiche Sources, signalant l'absence de données chiffrées et le recoupement avec des frameworks déjà établis.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Traite AI-DLC: Making AI Coding Useful For Real Enterprise Work (Chanderkant Sharma)

- `sdd/frameworks/kiro_aws.md` : ajoute trois détails d'intégration entreprise (fournisseur d'identité, mode supervisé/autopilot, disponibilité AWS GovCloud).
- `sdd/sources/ai_dlc_making_ai_coding_useful_for_real_enterprise_work_sharma.md` : nouvelle fiche Sources, signalant que l'essentiel de l'article reprend l'AI-DLC d'AWS déjà documenté sans y ajouter de matériau structurel nouveau.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Traite Navigating the AI-SDLC Maturity Model (Sergii Bataiev, ELEKS)

- `sdd/frameworks/ai_sdlc_maturity_model_eleks_bataiev.md` : nouvelle fiche framework — modèle de maturité à 5 niveaux (SDLC traditionnel → AI-supported → AI-assisted → AI-native → AI-autonomous), troisième modèle de maturité indépendant du corpus.
- `sdd/frameworks/tableau_comparatif.md` : nouvelle ligne pour ce modèle.
- `sdd/0000_master.md` : ajoute la fiche framework et la fiche Sources à la table des matières.
- `sdd/0600_pourquoi_le_spec_driven_development.md` : ajoute un septième chiffre de vulnérabilité de code IA (39,33 %, analyse ACM citée par l'auteur), sans fusionner avec les six déjà recensés ; ajoute deux nouvelles statistiques (duplication de code 8,3 %→12,3 %, 46 % du code moyen désormais écrit par l'IA).
- `sdd/sources/navigating_the_ai_sdlc_maturity_model_eleks_bataiev.md` : nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-22 — Nettoyage de doublons dans BACKLOG.md TODO

Détection de doublon (règle CLAUDE.md) : 7 des 11 URLs de la section TODO correspondaient à des URLs déjà présentes dans des fiches `sdd/sources/` existantes (mêmes URLs, articles déjà traités). Retirées de TODO sans analyse ni modification de `sdd/`, conformément à la règle : Inside Spec-Driven Development (isitvritra, 223023d938a2), There Is No Single SDD (Wasowski, afb4efb06734), Spec-Driven Development: A Practical Guide (Rusev, d32f209144e7), Next Trends in the Evolution of SDD (Papalini, 2c2c6a89c56f), SDD and Automated Documentation Generation (Wasowski, 290c380daaac), Top 10 Things to Master in SDD (Visrow, accf6c3257b2), SDD in Open Source (Wasowski, a6fae3c46555). Les 4 URLs restantes (elekssoftware, chanderkant-sharma, manishmshiva, bennisondevadoss) sont de nouveaux articles à traiter.

## 2026-07-22 — Régénère sdd.pdf (version 41)

Régénération de fin de lot, conformément à la règle CLAUDE.md (un seul PDF généré à la fin d'un batch de plusieurs articles) — clôture du lot des 8 PDFs PARTIEL complétés cette itération (Ahuja, Wasowski "Living Spec", Yazidi, Chandrayan, Is It Vritra Part 1 et Part 2, plus la correction de bookkeeping Mohan Krishna G / Bao). 270 pages, 153 sections (une par fiche framework/source, chacune démarrant une nouvelle page), table des matières à une entrée par ligne (liste des sources individuelles exclue, racine "Sources" conservée), image header intégrée, pagination et versioning sur la page de couverture.

## 2026-07-22 — Complète Inside Spec-Driven Development | Part-2: Where SDD Actually Breaks! (Is It Vritra)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Huitième et dernier des huit PDFs correspondant à une entrée PARTIEL du BACKLOG — la section PARTIEL est désormais vide.

- `sdd/0700_glossaire.md` : nouvelle entrée "Specification Paradox" (troisième formulation indépendante, avec Ahuja/IDSD et le SDD Triangle de Breunig, du même phénomène : l'implémentation révèle des exigences que la spec ne pouvait anticiper) ; entrée "SpecFall" enrichie d'une note de convergence terminologique (Wasowski et Is It Vritra emploient le même terme, indépendamment, avec une définition quasi identique).
- `sdd/0615_par_ou_commencer.md` : ajoute une quatrième grille de décision "utiliser / ne jamais utiliser le SDD" (checklist binaire, complète les grilles Nearform et Glukhov déjà documentées).
- `sdd/0616_adopter_le_sdd_en_equipe_conduite_du_changement_6_a_8_semain.md` : ajoute la stratégie d'adoption en trois phases (Pilote contrôlé avec métriques de référence et objet `sddMetrics`, Réseau de champions volontaires, Expansion sélective avec zones explicitement hors périmètre SDD), le recadrage "infrastructure de confiance" et la citation DORA (2026) non vérifiable.
- Fiche Sources réécrite (récupération intégrale), signalant que trois des quatre "modes d'échec" recoupent des concepts déjà documentés ailleurs dans ce corpus sans y ajouter de matériau structurellement nouveau.
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE ; la section PARTIEL est maintenant vide.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.
- `sdd/artworks/picture.md` non modifié (contenu consolidant, ne change pas les thèmes visuels déjà couverts).

## 2026-07-22 — Complète Inside Spec-Driven Development (Is It Vritra)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Septième des huit PDFs correspondant à une entrée PARTIEL du BACKLOG.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : deux nouvelles statistiques de qualité de code IA (42 % taux max de vulnérabilité, 110 000+ problèmes IA survivant en production) portant le compte à six études distinctes ; ajoute une déclaration ThoughtWorks de décembre 2025 sur le débat waterfall, antérieure à la retraite de février 2026 déjà documentée.
- `sdd/0100_timeline.md` : nouveau jalon (décembre 2025).
- Fiche Sources réécrite (récupération intégrale), signalant les graphiques explicitement générés par IA d'image.
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-22 — Complète I Built a Real Feature Using SDD Across Three Tools (Chandrayan)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Sixième des huit PDFs correspondant à une entrée PARTIEL du BACKLOG. Vérification de cohérence structurelle : structure toujours cohérente.

- `sdd/0613_mise_en_pratique.md` : quatrième exemple de bout en bout — même fonctionnalité (rate-limiting Express) testée sur trois outils (Claude Code natif, GitHub Spec Kit, BMAD-METHOD), deux violations réelles documentées et corrigées, innovation du "spec verifier" (script déterministe bloquant le build), convergence indépendante avec Yazidi sur la porte d'approbation Plan→Implement.
- `sdd/0700_glossaire.md` : nouvelle entrée "Spec verifier", cross-référencée avec Drift gate et Fitness function.
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-22 — Complète From Prompt to Production (Mouez Yazidi)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Troisième des huit PDFs correspondant à une entrée PARTIEL du BACKLOG.

- `sdd/0613_mise_en_pratique.md` : troisième exemple de bout en bout — orchestrateur d'agent stateful en huit étapes reproductibles (Explore → Specify → Clarify → Plan → Tasks → Implement par tranches → Verify avec rapport de traçabilité → revue par sous-agent indépendant), script de quality gate avec tests de chaos.
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-22 — Complète Living Spec vs Ghost Document (Wasowski)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Deuxième des huit PDFs correspondant à une entrée PARTIEL du BACKLOG.

- `sdd/0500_gouvernance.md` : nouvelle sous-section substantielle — trois modèles de versioning (Flow-back/Flow-forward/Living specification), régimes mutable/immuable et SemVerDoc, versions datées, docs-as-code complet (propriété d'équipe, freshness dates), outillage de détection de dérive en CI, sourcing canonique de l'ADR (Nygard 2011), règle de triage (Martraire).
- `sdd/0700_glossaire.md` : enrichit ADR et Living Documentation, ajoute trois nouvelles entrées (Flow-back/Flow-forward/Living specification, Freshness dates, SemVerDoc).
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-22 — Complète Spec-Driven Development Is Headed Toward Its Death (Ahuja)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Premier des huit PDFs correspondant à une entrée PARTIEL du BACKLOG.

- `sdd/frameworks/idsd_substrate_stack_ahuja.md` : enrichissement conséquent — lecture complète de la conférence de Drew Breunig (bibliothèque sans code, "SDD Triangle", l'outil Plum), le chiffre du compilateur C en Rust (16 instances Claude, ~20 000 $, non convergé), l'estimation de dérive de spec de l'auteur (30-40 %), auto-critique honnête, flottement terminologique signalé (Intent-Driven Software vs Spec Development).
- `sdd/0700_glossaire.md` : deux nouvelles entrées (Plum, SDD Triangle).
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : **correctif** — déplace vers DONE deux entrées (Mohan Krishna G/AIDLC, Bao/Temporary Scaffolding) déjà intégralement traitées lors de la session précédente mais laissées par erreur sous l'en-tête PARTIEL ; déplace aussi cette entrée (Ahuja) vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-22 — From Temporary Scaffolding to Core Asset (JingJing "Chris" Bao)

Récupération intégrale et réussie (après résolution de deux redirections). Douzième et dernier article du nouveau batch — section TODO du BACKLOG désormais vide.

- `sdd/frameworks/github_spec_kit.md` : ajoute un détail d'implémentation concret côté GitHub Copilot (structure `.github/prompts/` et `.github/agents/`, mécanisme `handoffs`, mapping agent↔rôle organisationnel).
- Nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL. Section TODO désormais vide.

## 2026-07-21 — AIDLC and SDD: How Two Emerging Methodologies Work Together (Mohan Krishna G)

Récupération intégrale et réussie. Onzième article du nouveau batch.

- `sdd/0613_mise_en_pratique.md` : nouveau deuxième exemple de bout en bout — préférences de notification SaaS, sept phases (exigences → spec → architecture → code → tests → revue → documentation/déploiement), quatre pièges nommés.
- `sdd/0700_glossaire.md` : ajoute la cinquième version indépendante de l'acronyme "ADLC/AIDLC" documentée dans ce corpus, met à jour le décompte de la collision.
- Nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-21 — I Built a Real Feature Using SDD Across Three Tools (Chandrayan)

Récupération partielle (paywall Medium). Dixième article du nouveau batch — même auteur que le concept HIP déjà documenté dans ce corpus.

- `sdd/0700_glossaire.md` : enrichit l'entrée HIP avec une étude de cas concrète (fonctionnalité de rate-limiting, deux violations de spec documentées par l'agent sur trois outils).
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-21 — Inside Spec-Driven Development | Part-2: Where SDD Actually Breaks! (Is It Vritra)

Récupération partielle (paywall Medium). Neuvième article du nouveau batch. Vérification de cohérence structurelle (tous les 3 articles) : structure toujours cohérente.

- Nouvelle fiche Sources, notant la confirmation indépendante (par un second auteur, exemple de synchronisation temps réel) de la thèse déjà bien documentée d'Ahuja (IDSD).
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-21 — Inside Spec-Driven Development (Is It Vritra)

Récupération partielle, contenu par ailleurs entièrement générique et déjà couvert ailleurs dans ce corpus avec plus de détail. Huitième article du nouveau batch — aucune intégration forcée dans `sdd/`, mise à jour minimale et honnête.

- Nouvelle fiche Sources, notant explicitement la faible nouveauté.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-21 — From Prompt to Production: The Spec-Driven Workflow I Use With Claude Code (Yazidi)

Récupération partielle (paywall Medium, seule l'amorce accessible malgré résolution de trois redirections). Septième article du nouveau batch.

- `sdd/0500_gouvernance.md` : ajoute une anecdote technique précise dans Testing/Qualité — trois lacunes de "production-readiness" invisibles aux tests classiques pour du code agentique (état, idempotence, contrainte de ressources).
- Nouvelle fiche Sources notant la limitation de paywall.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-21 — Spec Driven Development: How I Ship Side Projects Faster with AI (Macy So)

Récupération intégrale et réussie. Sixième article du nouveau batch. Vérification de cohérence structurelle (tous les 3 articles) : structure toujours cohérente.

- `sdd/frameworks/github_spec_kit.md` : ajoute deux sites de production réels et publiquement vérifiables (mauvenco.com, pmready.online), quatrième confirmation indépendante des cadres de décision "quand utiliser le SDD" déjà documentés.
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-21 — Living Spec vs Ghost Document: Five Models That Keep It Alive (Wasowski)

Récupération partielle (paywall Medium, seule l'amorce accessible malgré résolution de deux redirections). Cinquième article du nouveau batch.

- `sdd/0700_glossaire.md` : enrichit l'entrée "spec drift" avec trois statistiques chiffrées (dette de documentation ~30 %, étude Fraunhofer IESE, Standish Group CHAOS Report).
- Nouvelle fiche Sources notant la limitation de paywall.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-21 — Fitness Functions: Automating Your Architecture Decisions (Lukas Niessen)

Récupération intégrale et réussie (après résolution d'une redirection). Quatrième article du nouveau batch.

- `sdd/0500_gouvernance.md` : nouvelle sous-section conséquente dans Architecture — définition, outillage (ArchUnit/ArchUnitTS), extension au data mesh, LLM comme juges de critères flous, trois patterns d'implémentation (tableau de bord, rigueur progressive, exemption tracée).
- `sdd/0700_glossaire.md` : nouvelle entrée "Fitness function", cross-référencée avec "Drift gate".
- Nouvelle fiche Sources.
- `sdd/0000_master.md` : **correctif** — ajoute cette fiche Sources et celle de l'article SAID précédent (oubliée par erreur lors du commit précédent) à la table des matières.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-21 — From Vibe to Specs: Reclaiming the Design Process with SAID Framework (Darren Yeo)

Récupération intégrale et réussie (après résolution de deux redirections). Troisième article du nouveau batch. Vérification de cohérence structurelle (tous les 3 articles) : structure toujours cohérente.

- Nouvelle fiche framework `sdd/frameworks/said_framework_darren_yeo.md` : premier framework de ce corpus construit depuis la discipline design plutôt que l'ingénierie — 4D AI Fluency Framework (Anthropic), cinq archétypes opérationnels (Cherny), boucle SAID en 8 phases.
- `sdd/frameworks/tableau_comparatif.md` : ajoute la ligne SAID.
- `sdd/0700_glossaire.md` : deux nouvelles entrées (4D AI Fluency Framework, Five Operational Archetypes).
- Nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche framework et la fiche Sources à la table des matières.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-21 — Spec-Driven Development in Action with GitHub Speckit (Kishan)

Récupération intégrale et réussie (après résolution de deux redirections). Deuxième article du nouveau batch.

- `sdd/frameworks/github_spec_kit.md` : ajoute l'exemple travaillé (flux de paiement) et la huitième étape explicite "faire évoluer la spec" après implémentation initiale.
- Nouvelle fiche Sources, notant le disclaimer d'assistance IA explicite de l'auteur.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-21 — Spec-Driven Development Is Headed Toward Its Death, and I Watched the Best Defense of It (Ahuja)

Récupération partielle (paywall Medium, seule l'amorce accessible). Premier article d'un nouveau batch de 12 URLs ajoutées au BACKLOG.

- `sdd/frameworks/idsd_substrate_stack_ahuja.md` : ajoute un prolongement de la thèse (anecdote personnelle répétée) et référence une source non encore documentée (conférence de Drew Breunig sur le "Spec-Driven Development Triangle").
- Nouvelle fiche Sources notant la limitation de paywall.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-21 — Complète Token Economics of Spec-Driven Development (Wasowski)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Sixième et dernier des PDFs correspondant à une entrée PARTIEL du BACKLOG — le lot est désormais entièrement traité.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section substantielle — le "mensonge des 2 %", trois catégories de coût invisibles (revue/retouche, taxe de raisonnement, ambiguïté), le paradoxe de la compression, mécanique de mise en cache (jusqu'à 90 % de réduction) et de routage de modèle, seuil de rentabilité à cinq conditions — troisième cadre de décision "SDD ou pas" du corpus, complémentaire à Nearform et Glukhov.
- `sdd/0700_glossaire.md` : enrichit "Token economics du SDD" et ajoute trois nouvelles entrées (Compression paradox, Exploration tax, Reasoning tax).
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : **correctif** — déplace effectivement les six entrées PARTIEL désormais complétées vers la section DONE (elles avaient été laissées par erreur sous l'en-tête PARTIEL lors des cinq complétions précédentes de cette session, avec seulement une note "complété" ajoutée en place) ; la section PARTIEL est maintenant vide.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-21 — Complète Spec-Driven Development 2026–2030: Forecasts, Trends, and Two Scenarios (Wasowski)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Cinquième des six PDFs correspondant à une entrée PARTIEL du BACKLOG. Vérification de cohérence structurelle (tous les 3 articles) : structure toujours cohérente.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section substantielle — deux moteurs falsifiables (coût des tokens, maturité des agents), trois tendances, trois 2030 différents selon l'échelle, réconciliation greenfield/brownfield de la tension METR/Peng (recoupe Farrag/PRP), risques mesurés (atrophie de compétence, verrouillage Builder.ai), quatre compétences résilientes, deux scénarios (Intent Interface / New Bureaucracy).
- `sdd/0700_glossaire.md` : trois nouvelles entrées (Builder.ai, Productive struggle, Transpile loop).
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-21 — Complète How to Evolve a Spec-Driven Development Framework (Papalini)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Quatrième des six PDFs correspondant à une entrée PARTIEL du BACKLOG.

- `sdd/frameworks/enterprise_sdd_papalini.md` : enrichissement conséquent — boucle d'évolution en 5 étapes, neuf contraintes inviolables, pattern "récolter la capacité, refuser le mécanisme" (avec la tension repérée face à l'article "Next Trends" du même auteur), rotation de 10 thèmes sur 27 vagues, checklist de référence mi-2026, playbook en 8 étapes.
- `sdd/0700_glossaire.md` : deux nouvelles entrées (Generation-to-review ratio, "Harvest the capability, reject the mechanism").
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-21 — Complète Spec-Driven Development vs Vibe Coding: Waterfall? (Glukhov)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Troisième des six PDFs correspondant à une entrée PARTIEL du BACKLOG.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : remplace la confirmation "Waterfall Strikes Back" par la nuance complète ("aimed at bad SDD, not SDD itself") et le "juste milieu" opérationnel (specs sur un écran, tâches courtes, implémentation précoce).
- `sdd/0615_par_ou_commencer.md` : nouvelle sous-section "Un cadre de décision plus granulaire, par durée de tâche" — trois paliers (vibe coding/SDD léger/SDD complet) à seuils concrets.
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-21 — Complète Spec-Driven Development Isn't Broken. It Will Collapse. (Ahuja)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Deuxième des six PDFs correspondant à une entrée PARTIEL du BACKLOG.

- Nouvelle fiche framework `sdd/frameworks/idsd_substrate_stack_ahuja.md` : schéma à trois couches (Intent/Spec/Implementation), Quatre Métiers, Substrate Stack à cinq niveaux, benchmark Symphony, confessions de praticien.
- `sdd/0600_pourquoi_le_spec_driven_development.md` : remplace le stub partiel par une sous-section substantielle présentant la thèse centrale et son positionnement.
- `sdd/frameworks/kiro_aws.md` : ajoute la confirmation croisée Fowler sur les "16 critères d'acceptation".
- `sdd/frameworks/tableau_comparatif.md` : ajoute la ligne IDSD.
- `sdd/0700_glossaire.md` : quatre nouvelles entrées (Dark Factory, Four Crafts, IDSD, Substrate Stack).
- Fiche Sources réécrite (récupération intégrale).
- `sdd/0000_master.md` : ajoute la fiche framework à la table des matières.
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-21 — Complète The Spec-Driven Development Won. Now Comes the Hard Part. (Papalini)

Récupération intégrale et réussie via PDF fourni par l'utilisateur, résolvant la limite de paywall précédemment signalée. Premier des six PDFs fournis correspondant chacun à une entrée PARTIEL du BACKLOG.

- `sdd/0100_timeline.md` : remplace le jalon placeholder par le détail complet, ajoute quatre nouveaux jalons datés (Antigravity 2.0, prédiction Gartner, facturation Copilot à l'usage, position SDD de Microsoft).
- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section substantielle — adoption chiffrée (Pragmatic Engineer), SDD comme doctrine fournisseur, trois objections de sceptiques prises au sérieux, SDD comme sous-ensemble du Context Engineering, chiffrage économique du context rot.
- `sdd/0300_roles_responsabilites.md` : nouvelle sous-section "Structure d'équipe SDD : Leader, Analyst, Engineer" — deux perspectives de spec, cadence de revue bihebdomadaire → un jour sur deux, discipline de délégation, "liquid staffing".
- `sdd/0500_gouvernance.md` : enrichit Sécurité avec les chiffres de gouvernance à l'échelle marché (91 % d'adoption, code dupliqué x4, 48 % de vulnérabilités, bascule tarifaire Copilot).
- `sdd/0700_glossaire.md` : deux nouvelles entrées (Context Engineering, Liquid staffing / surge staffing).
- Fiche Sources réécrite (récupération intégrale).
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-21 — Token Economics of Spec-Driven Development: Caching, Routing and Break-Even (Wasowski)

Récupération partielle (paywall Medium, seule l'amorce accessible malgré résolution de deux redirections). Treizième et dernier article de la liste TODO — le batch complet des 13 URLs ajoutées au BACKLOG est désormais traité, section TODO vide.

- `sdd/0700_glossaire.md` : nouvelle entrée "Token economics du SDD" (2-4 % des tokens du cycle de vie consommés par la spec elle-même).
- Nouvelle fiche Sources notant la limitation de paywall.
- `BACKLOG.md` : déplace l'URL vers PARTIEL. Section TODO désormais vide.

## 2026-07-20 — ADLC — The Fundamental Shift in Software Development is Coming! (Amit Srivastava)

Récupération intégrale et réussie. Douzième article de la liste TODO — quatrième usage indépendant de l'acronyme "ADLC" documenté dans ce corpus.

- `sdd/0700_glossaire.md` : ajoute la version Srivastava à l'entrée ADLC (architecture à deux boucles imbriquées expérimentation/runtime, convergence avec le "middle loop" ThoughtWorks, absorption du program management), met à jour le décompte de la collision d'acronyme (quatrième, pas troisième).
- Nouvelle fiche Sources, signalant les statistiques d'adoption non sourcées à traiter avec prudence.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-20 — A CTO's Guide to Spec-Driven Development (SDD) (Nearform)

Récupération intégrale et réussie. Onzième article de la liste TODO. Vérification de cohérence structurelle (tous les 3 articles) : structure toujours cohérente.

- `sdd/0615_par_ou_commencer.md` : nouvelle sous-section "Quand utiliser le SDD" — scénarios les mieux adaptés, limite explicite (legacy sans frontières), étude de cas chiffrée (Nearform, 4x plus vite, jours→heures), compétences développeur et avertissement organisationnel.
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-20 — Why I Created ZeeSpec: Spec-Driven Development for the AI Era (Vishal Mysore / visrow)

Récupération intégrale et réussie. Dixième article de la liste TODO — même auteur que le Zachman Framework déjà documenté dans ce corpus.

- Nouvelle fiche framework `sdd/frameworks/zeespec_visrow.md` : récit d'origine, définition système en 5W1H, insight des "intersections"/contraintes, détection de lacune bloquante.
- `sdd/frameworks/tableau_comparatif.md` : ajoute la ligne ZeeSpec.
- `sdd/0700_glossaire.md` : enrichit l'entrée Zachman Framework avec un pointeur vers l'implémentation concrète ZeeSpec.
- Nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche framework et la fiche Sources à la table des matières.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-20 — Specification-Driven Development Makes Sense. I Have Questions. (Reiniertl)

Récupération intégrale et réussie. Neuvième article de la liste TODO. Vérification de cohérence structurelle (tous les 3 articles) : structure toujours cohérente, aucun ajustement nécessaire.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section — distinction génération (résolue) vs. gouvernance (non résolue) de la spec ; problème de la validation circulaire (même LLM auteur/implémenteur/validateur) ; asymétrie humain/LLM face à un document obsolète ; trois suppositions implicites du SDD confrontées à la réalité.
- `sdd/0700_glossaire.md` : nouvelle entrée "Validation circulaire".
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-20 — Spec-Driven Development 2026–2030: Forecasts, Trends, and Two Scenarios (Wasowski)

Récupération partielle (paywall Medium, seule l'amorce accessible malgré résolution de deux redirections). Huitième article de la liste TODO.

- Nouvelle fiche Sources notant la limitation de paywall et le contenu déjà largement recoupé ailleurs dans ce corpus (même auteur).
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-20 — Spec-Driven Development is the Wrong Answer to the Right Question (Trey Bigsby)

Récupération intégrale et réussie. Septième article de la liste TODO.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section — ni Plan Mode ni SDD ne résolvent la "compréhension partagée" ; alternative concrète des "grill-me skills" (Matt Pocock) qui inversent le flux (l'agent questionne avant de planifier).
- `sdd/0700_glossaire.md` : nouvelle entrée "Grill-me skills".
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-20 — How to Evolve a Spec-Driven Development Framework (Papalini)

Récupération partielle (paywall Medium, seule l'amorce accessible). Sixième article de la liste TODO. Vérification de cohérence structurelle (tous les 3 articles) : structure toujours cohérente, aucun ajustement nécessaire.

- `sdd/frameworks/enterprise_sdd_papalini.md` : ajoute la méthode d'évolution en 27 vagues et la mise en garde "junk drawer" contre l'absorption indisciplinée de nouveautés.
- Nouvelle fiche Sources notant la limitation de paywall.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-20 — Spec-Driven Development vs Vibe Coding: Waterfall? (Rost Glukhov)

Récupération partielle (paywall Medium, seule l'amorce accessible). Cinquième article de la liste TODO.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : ajoute une confirmation communautaire indépendante ("Waterfall Strikes Back", Hacker News) à la critique déjà documentée via Alvis Ng.
- Nouvelle fiche Sources notant la limitation de paywall.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-20 — Running a Small Team on a Big Project: Spec-Driven Development with Claude Code (Joshua McDonald)

Récupération intégrale et réussie. Quatrième article de la liste TODO — le plus opérationnellement détaillé traité à ce jour pour un pattern d'équipe unique.

- Nouvelle fiche framework `sdd/frameworks/spec_driven_parallelism_claude_code_mcdonald.md` : 5 skills en chaîne, 5 hooks déterministes, revue à 4 couches, sous-agents Implementer/Integrator, exemple travaillé chiffré, modes d'échec et mitigations.
- `sdd/frameworks/tableau_comparatif.md` : ajoute la ligne "Spec-Driven Parallelism (McDonald)".
- `sdd/0700_glossaire.md` : enrichit "Agent hooks" avec l'exemple concret des 5 hooks nommés ; ajoute 2 nouvelles entrées (Data contracts, Mini spec).
- Nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche framework et la fiche Sources à la table des matières.
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-20 — What is Spec-Driven Development and How to Implement It with Kiro (Carlos Biagolini)

Récupération intégrale et réussie (après résolution d'une redirection Medium). Troisième article de la liste TODO.

- `sdd/frameworks/kiro_aws.md` : enrichissement conséquent — trois piliers Specs/Steering/Hooks détaillés, séquence de démarrage sur projet existant, deux cas d'usage chiffrés (agent pharma 3 semaines/95% de code généré, MVP fitness <2h), bonnes pratiques de gestion de specs à l'échelle équipe, mise en garde de clôture sur les limites du SDD.
- Nouvelle fiche Sources (non éligible au classement Guides — article centré sur un seul outil).
- `BACKLOG.md` : ajoute directement en DONE avec l'URL.

## 2026-07-20 — Spec-Driven Development Isn't Broken. It Will Collapse. (Kapil Viren Ahuja)

Récupération partielle (paywall Medium, seule l'amorce accessible). Deuxième article de la liste TODO.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section critique — la spec peut être parfaitement respectée et pourtant s'effondrer face à un changement de contexte d'infrastructure non anticipé (anecdote Vercel→GCP) ; mention de la méthode alternative IDSD non détaillée.
- Nouvelle fiche Sources notant la limitation de paywall.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-20 — The Spec-Driven Development Won. Now Comes the Hard Part. (Papalini)

Récupération partielle (paywall Medium member-only, seule l'amorce accessible). Premier article traité de la nouvelle liste TODO (13 URLs ajoutées au BACKLOG).

- `sdd/0100_timeline.md` : ajoute un jalon (11 juin 2026) pour la déclaration de clôture du débat "SDD oui/non" par Papalini, avec les trois thèmes annoncés (doctrine fournisseur, IDE optionnel, gouvernance comme goulot).
- Nouvelle fiche Sources, notant explicitement la limitation de paywall.
- `BACKLOG.md` : déplace l'URL vers PARTIEL.

## 2026-07-20 — The Future of Software Engineering — Retreat Findings (ThoughtWorks)

Récupération intégrale et réussie d'un rapport de synthèse de retraite de praticiens seniors (Chatham House Rule, février 2026, PDF fourni par l'utilisateur). Neuvième et dernier PDF traité dans `inputs/todo/papers/` (répertoire désormais vide), sans correspondance PARTIEL. Contribution la plus directement recoupante avec la thèse centrale de ce corpus.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section "Où va la rigueur ? Cinq destinations" (revue de spec en amont, tests comme artefacts de premier rang/TDD comme prompt engineering, systèmes de types et contraintes, cartographie des risques/blast radius, compréhension continue) + cadrage "code review unbundling".
- `sdd/0300_roles_responsabilites.md` : trois nouvelles sous-sections (le "middle loop", Staff Engineer/friction killer, juniors plus précieux) + enrichissement Product Manager (convergence PM/développeur, objets frontière).
- `sdd/0500_gouvernance.md` : enrichissement Sécurité (retard sécurité agent, exemple accès email) + nouvelle sous-section "Organisation multi-agents" (topologies d'agent/loi de Conway, auto-réparation, subconscient d'agent, incident commander, risques de coordination, système d'exploitation agentique/work ledger, essaims/patrol workers, agile et régression de taille de batch DORA).
- `sdd/0700_glossaire.md` : dix nouvelles entrées (Agent experience, Agent subconscious, Agent topologies, Blast radius, Boundary objects, Cognitive debt, Code review unbundling, Middle loop, Patrol workers on loops, Work ledger).
- Nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche Sources à la table des matières.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF fourni par l'utilisateur).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.
- `sdd/artworks/picture.md` non modifié cette itération (concepts nouveaux nombreux mais abstraits/organisationnels, pas de métaphore visuelle unique assez forte pour justifier une refonte du prompt déjà dense).

## 2026-07-20 — FSAIM: Spec-Driven AI as a Governance Layer for Empirical Research (Grzegorz Wojarnik)

Récupération intégrale et réussie d'une note de position académique (SSRN, mai 2026, PDF fourni par l'utilisateur). Huitième PDF traité dans `inputs/todo/papers/`, sans correspondance PARTIEL. Deuxième extension de domaine du SDD documentée dans ce corpus (après le matériel via Wasowski) : ici vers la gouvernance de la recherche scientifique empirique plutôt que la génération de code.

- Nouvelle fiche framework `sdd/frameworks/fsaim_wojarnik.md` : moteur (funnel A0-A8, architecture de survie L0/L1/L2, 14 exigences R-1 à R-14), delta de nouveauté, tableau de positionnement contre ARIA/SHAPR/HLER/programme du scientifique autonome, première instance empirique (AID) avec défauts honnêtement divulgués, statut provisoire.
- `sdd/frameworks/tableau_comparatif.md` : ajoute la ligne FSAIM.
- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section "Le SDD comme couche de gouvernance de la recherche scientifique, pas de code" — thèse centrale, convergence architecturale avec le pattern Constitution/Papalini, débat gouvernance vs. automatisation (programme du scientifique autonome).
- `sdd/0700_glossaire.md` : trois nouvelles entrées (AI bill of materials, FSAIM, No-look-ahead).
- Nouvelle fiche Sources.
- `sdd/0000_master.md` : ajoute la fiche framework et la fiche Sources à la table des matières.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF fourni par l'utilisateur).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.
- `sdd/artworks/picture.md` non modifié cette itération (extension académique de niche, aucun concept visuel central à ajuster).

## 2026-07-20 — GitHub Spec Kit: A Guide to Spec-Driven AI Development (IntuitionLabs.ai)

Récupération intégrale et réussie d'un article de vulgarisation générique (cabinet de conseil IA pharma/biotech, hors sujet, contenu possiblement généré par IA d'après son propre disclaimer). Septième PDF traité dans `inputs/todo/papers/`, sans correspondance PARTIEL. Apport factuel limité à deux détails : tarification Kiro et mention de `iac-spec-kit` (IBM).

- `sdd/frameworks/kiro_aws.md` : ajoute les paliers tarifaires de Kiro (gratuit à 50 interactions/mois, Pro+ à 39 $/mois) et la confirmation du modèle Claude Sonnet 4.5.
- `sdd/0700_glossaire.md` : nouvelle entrée `iac-spec-kit` (IBM).
- Nouvelle fiche Sources, notant explicitement la faible nouveauté et la nature probablement SEO/générée par IA du contenu.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF fourni par l'utilisateur).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.
- `sdd/artworks/picture.md` non modifié cette itération (aucun concept visuel nouveau).

## 2026-07-20 — Formal Specification Driven Development (Titus Dohnfon Fofung)

Récupération intégrale et réussie (thèse de M.S. académique fournie par l'utilisateur, Southern Polytechnic State University, août 2015, pré-IA). Sixième PDF traité dans `inputs/todo/papers/`, sans correspondance PARTIEL. Révèle une troisième lignée académique indépendante du terme "spec-driven", antérieure à l'ère des LLM.

- `sdd/0100_timeline.md` : ajoute deux jalons (2013, thèse de Rutledge proposant le FSDD ; août 2015, étude quantitative de Fofung).
- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section "Une troisième lignée académique pré-IA : FSDD, TDD+BDD+méthodes formelles" — protocole expérimental, résultats chiffrés (MI/CCP/DOI/CC/LOC), limites de validité, distinction explicite avec les quatre études de qualité déjà recensées pour l'ère IA.
- `sdd/0700_glossaire.md` : nouvelle entrée FSDD (Formal Specification-Driven Development).
- `sdd/artworks/picture.md` : ajoute un quatrième fantôme "FSDD '13" au tapis roulant historique du prompt d'image header.
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF académique).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.

## 2026-07-20 — From Document to Code (Nagib Sabbag Filho)

Récupération intégrale et réussie (PDF académique fourni par l'utilisateur, revue de faible visibilité). Cinquième PDF traité dans `inputs/todo/papers/`, sans correspondance PARTIEL. Article court, apport factuel limité — mise à jour minimale et honnête plutôt que forcée.

- `sdd/0700_glossaire.md` : enrichit l'entrée TDD avec la racine académique pré-IA Baumeister (2004) et l'exemple cross-langage (C#/Go).
- Nouvelle fiche Sources, notant explicitement la faible nouveauté par rapport au reste du corpus.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF académique).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.

## 2026-07-20 — Spec-Driven Development Using Coding Agents (Arun Gupta, JetBrains)

Récupération intégrale et réussie (diaporama PDF fourni par l'utilisateur, pas d'URL). Quatrième PDF traité dans `inputs/todo/papers/`, sans correspondance PARTIEL.

- `sdd/0100_timeline.md` : confirme indépendamment l'existence de l'Agentic AI Foundation, signale une incohérence avec l'attribution Linux Foundation d'`AGENTS.md` déjà documentée.
- `sdd/0601_ce_qu_est_reellement_une_spec.md` : ajoute l'analogie du chantier de jardin, le SDLC Research/Standardize/Define/Loop, les sept critères de spec réutilisable, citations DORA 2025 et Karpathy.
- `sdd/0602_ce_qui_va_dans_une_spec_et_ce_qui_n_y_va_pas.md` : ajoute la technique "langage mou → impératifs mesurables" et un exemple réel de dérive d'agent.
- `sdd/frameworks/agent_skills.md` : enrichit avec l'initiative agentskills.io et le workflow concret en 8 étapes.
- `sdd/0700_glossaire.md` : ajoute AntiGravity, enrichit DESIGN.md (workflow Figma→ui-spec.md) et Closest-file-wins (incohérence Agentic AI Foundation/Linux Foundation).
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, diaporama fourni par l'utilisateur).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.

## 2026-07-20 — Citation Discipline in Spec-Driven Development (Panda, arXiv:2606.30689)

Récupération intégrale et réussie (PDF académique fourni par l'utilisateur). Troisième PDF traité dans `inputs/todo/papers/`, sans correspondance PARTIEL.

- Nouvelle fiche framework `sdd/frameworks/tracesdd_panda.md` (traceSDD, citations REQ-XXX.Y.Z obligatoires, orphan-REQ check).
- `sdd/frameworks/tableau_comparatif.md` : ajoute une ligne pour traceSDD.
- `sdd/0500_gouvernance.md` : nouvelle sous-section sur le compromis déterminisme/détection (LSS, TDR, FPR, analyse en sous-groupes, recommandation à trois paliers), premier chiffrage empirique de ce corpus comparant Spec Kit et OpenSpec sur un protocole contrôlé identique.
- `sdd/0700_glossaire.md` : ajoute LSS, Orphan-REQ check, TDR.
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF académique).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.

## 2026-07-20 — The Spec Growth Engine (Grabowski, arXiv:2606.27045)

Récupération intégrale et réussie (PDF académique fourni par l'utilisateur). Deuxième PDF traité dans `inputs/todo/papers/`, sans correspondance PARTIEL.

- Nouvelle fiche framework `sdd/frameworks/spec_growth_engine_grabowski.md` (Spec Graph, Spine, tranches verticales hardest-first, porte de dérive, gouvernance HARD/SOFT/AUTO, Capability Registry).
- `sdd/frameworks/tableau_comparatif.md` : ajoute une ligne pour Spec Growth Engine.
- `sdd/0601_ce_qu_est_reellement_une_spec.md` : sixième confirmation indépendante de la typologie de Böckeler, positionnement Kiro/Spec Kit/Tessl/Spec Growth Engine.
- `sdd/0700_glossaire.md` : enrichit "Drift gate" (mécanisme Intent Graph vs Evidence Graph) et "Context rot" (chiffre LongCodeBench 29%→3%, heuristique "Dumb Zone").
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF académique).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.

## 2026-07-20 — The Productivity-Reliability Paradox (Farrag, arXiv:2605.01160)

Récupération intégrale et réussie (PDF académique fourni par l'utilisateur). Premier PDF traité dans `inputs/todo/papers/`, sans correspondance PARTIEL — mise à jour la plus dense de ce corpus après celle de Wasowski sur les 15 frameworks.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : deux nouvelles sous-sections majeures — le Productivity-Reliability Paradox (définition, trois variables modératrices, dimension sécurité, contrainte de fenêtre de contexte, goulot d'étranglement de la revue de code, courbe en J) et l'AI-Augmented Methodology Taxonomy (transformation de six méthodologies sous trois paliers d'IA).
- `sdd/0500_gouvernance.md` : nouvelle sous-section sur le Specification Governance Model (fondement TCE, quatre mécanismes de gouvernance, guide de décision pratique, étude pilote illustrative).
- Nouvelle fiche framework `sdd/frameworks/tdad_rehan.md` (TDAD).
- `sdd/frameworks/tableau_comparatif.md` : ajoute une ligne pour TDAD.
- `sdd/0300_roles_responsabilites.md` : ajoute le "skill pipeline problem" (données marché du travail) au rôle Développeur.
- `sdd/0700_glossaire.md` : ajoute AAMT, Code review bottleneck, Context window constraint, J-Curve, PRP, SGM, Skill pipeline problem, Verification tax ; enrichit TDD avec un renvoi à TDAD.
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF académique).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.

## 2026-07-19 — Stop vibe coding. Start spec-driven development. (Product Managers Club) — complété via PDF

Récupération intégrale via PDF fourni par l'utilisateur — la limite de paywall précédemment signalée (fiche PARTIEL) est résolue. Dernier PDF d'`inputs/todo/articles/` correspondant à une entrée PARTIEL — la section PARTIEL de BACKLOG.md est maintenant vide, comme la section TODO.

- `sdd/0300_roles_responsabilites.md` : ajoute les trois étapes de préparation PM (test de clarté "nouvel ingénieur", contexte comme checklist de pré-vol, alignement des parties prenantes avant rédaction) et les trois critères d'une bonne spec.
- `sdd/0600_pourquoi_le_spec_driven_development.md` : ajoute une sixième confirmation indépendante du tableau comparatif vibe coding/SDD (six dimensions).
- Fiche Sources mise à jour (récupération intégrale au lieu de partielle).
- `BACKLOG.md` : déplace l'URL de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-19 — Spec-Driven Development in Regulated Industries (Wasowski) — complété via PDF

Récupération intégrale via PDF fourni par l'utilisateur — la limite de paywall précédemment signalée (fiche PARTIEL) est résolue. Mise à jour dense.

- `sdd/0500_gouvernance.md` : remplace le bullet partiel par une sous-section complète — squelette commun à onze régimes (ajoute IEC 61508, DORA, SOX, GDPR, 21 CFR Part 11), paliers de rigueur (DAL/ASIL/classe de sécurité), dead code, spec descriptive vs prescriptive, Git comme piste d'audit, comparaison chiffrée CSDD (73%) vs Veracode (45%/72%), spec vivante vs artefact immuable (cas assureur britannique), signature non délégable par secteur, GDPR Art.22/SCHUFA, EU AI Act Article 14, traçabilité à double modèle et heuristique du "jour X", PCCP.
- `sdd/0600_pourquoi_le_spec_driven_development.md` : ajoute le rapport Veracode comme quatrième étude empirique distincte sur la qualité du code IA.
- `sdd/0700_glossaire.md` : ajoute "Dead code (secteur régulé)", "Descriptive vs prescriptive (spec)", "Dual-model traceability / heuristique du jour X", "PCCP".
- Fiche Sources mise à jour (récupération intégrale au lieu de partielle).
- `BACKLOG.md` : déplace l'URL de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-19 — Spec-Driven Development Workflow: From Requirements to Code (Glukhov) — complété via PDF

Récupération intégrale via PDF fourni par l'utilisateur — la limite de paywall précédemment signalée (fiche PARTIEL) est résolue.

- `sdd/0602_ce_qui_va_dans_une_spec_et_ce_qui_n_y_va_pas.md` : ajoute la chaîne de quatre artefacts (Requirements/Design/Tasks/Validation) alternative au template minimal unique, la règle de dimensionnement des tâches, le piège des listes de tâches qui explosent, le "spec-to-code diff", et six erreurs courantes.
- `sdd/0700_glossaire.md` : enrichit "Spec theater/documentation theater" avec la définition complète, ajoute l'entrée "Spec-to-code diff".
- Fiche Sources mise à jour (récupération intégrale au lieu de partielle).
- `BACKLOG.md` : déplace l'URL de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-19 — Spec-Driven Development: From Code to Contract (Piskala, arXiv:2602.00180)

Récupération intégrale et réussie (PDF académique fourni par l'utilisateur). Ce papier n'a pas de correspondance dans les entrées PARTIEL du BACKLOG — traité en tant que nouvel article DONE sur demande explicite, car déjà cité de seconde main dans ce corpus via Wasowski (source primaire de la typologie à trois niveaux).

- `sdd/0800_guides.md` : remplace "The SDD Bootcamp Without Illusions" (Wasowski) à la 5ᵉ place du classement des guides.
- `sdd/0601_ce_qu_est_reellement_une_spec.md` : confirme la typologie via la source primaire, ajoute l'arbre de décision à 4 questions, la distinction SDD/documents traditionnels, trois études de cas chiffrées.
- `sdd/0600_pourquoi_le_spec_driven_development.md` : signale une convergence non commentée avec le workflow en 4 temps de Wasowski, ajoute la critique de Bryan Finster ("just BDD with branding"), un chiffre empirique distinct (jusqu'à 50% de réduction d'erreur), et deux pièges supplémentaires (spec comme bureaucratie, fausse confiance).
- `sdd/0500_gouvernance.md` : ajoute l'étude de cas chiffrée (contract testing, microservices financiers, -75% de temps de cycle d'intégration).
- `sdd/0700_glossaire.md` : enrichit "Contract test" avec Specmatic/Pact.
- Nouvelle fiche Sources.
- `BACKLOG.md` : ajoute directement en DONE (pas d'URL, PDF académique).
- PDF déplacé de `inputs/todo/papers/` vers `inputs/done/`.

## 2026-07-19 — Comparing 15 SDD Frameworks (Wasowski) — complété via PDF

Récupération intégrale via PDF fourni par l'utilisateur — la limite de paywall précédemment signalée (fiche PARTIEL) est résolue. Article très dense, mise à jour la plus large de ce corpus depuis plusieurs itérations.

- `sdd/frameworks/superpowers_jesse_vincent_prime_radiant.md` : ajoute le détail des 4 vagues, le HARD-GATE verbatim, la citation de Kent Beck, la critique HackerNews.
- `sdd/frameworks/musubix_nahisaho_musubix.md` : ajoute l'origine EARS (Rolls-Royce), la matrice de traçabilité détaillée, les niveaux de criticité des 9 articles, le mode brownfield ; signale une incohérence de nommage MUSUBI vs MUSUBIX.
- `sdd/frameworks/tessl_framework.md` : ajoute la syntaxe `.spec.md`, le Spec Registry (citation Podjarny), le Split Manifest System, l'Eval Framework.
- `sdd/frameworks/github_spec_kit.md` : ajoute les 9 articles constitutionnels verbatim, signale une troisième mesure discordante du surcoût Spec-Kit (33,5min/8min qualifié à tort de "10x" par l'auteur lui-même) et la trajectoire de croissance des étoiles GitHub.
- `sdd/frameworks/openspec_fission_ai.md`, `gsd.md`, `bmad_method.md`, `cc_sdd_gotalab_cc_sdd.md`, `don_cheli_doncheli_don_cheli_sdd.md` : ajoutent des chiffres d'étoiles GitHub plus récents et le positionnement dans la taxonomie de Piskala.
- Nouvelles fiches framework : `csdd_constitutional_sdd_marri.md`, `intent_augment_code.md`, `frameworks_mineurs_panorama_wasowski.md` (SpecSwarm, OWASP Security Skill, Agent OS v3, Shotgun CLI, WordPress SDD Constitution).
- `sdd/frameworks/tableau_comparatif.md` : ajoute 5 nouvelles lignes.
- `sdd/0601_ce_qu_est_reellement_une_spec.md` : cinquième confirmation indépendante de la typologie à trois niveaux (Piskala, arXiv:2602.00180).
- `sdd/0700_glossaire.md` : enrichit EARS (origine Rolls-Royce), MCP (gouvernance Linux Foundation), AGENTS.md/Closest-file-wins (adoption), Constitution (formalisation CSDD).
- Fiche Sources mise à jour (récupération intégrale au lieu de partielle).
- `BACKLOG.md` : déplace l'URL de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-19 — ADLC in 3 Moves (Niar) — complété via PDF

Récupération intégrale via PDF fourni par l'utilisateur — la limite de paywall précédemment signalée (fiche PARTIEL) est résolue. Premier PDF traité parmi ceux d'`inputs/todo/articles/` correspondant à des entrées PARTIEL de BACKLOG.md.

- `sdd/0700_glossaire.md` : enrichit l'entrée ADLC (version Niar) avec les huit phases complètes, les trois "moves" et les scores objectifs (confidence/risk/stability) ; signale que quatre organisations externes (EPAM, Arthur.ai, Salesforce, Wakapi) utilisent déjà indépendamment "Agentic Development Lifecycle".
- Nouvelle fiche framework `sdd/frameworks/adlc_niar.md`.
- `sdd/frameworks/tableau_comparatif.md` : ajoute une ligne pour ce framework.
- Fiche Sources mise à jour (récupération intégrale au lieu de partielle).
- `BACKLOG.md` : déplace l'URL de PARTIEL vers DONE.
- PDF déplacé de `inputs/todo/articles/` vers `inputs/done/`.

## 2026-07-19 — Spec-Driven Development Is Also Breaking the Iron Triangle (codetodeploy)

Récupération intégrale et réussie. Dernier article de la vague de 11 URLs ajoutées à BACKLOG.md TODO — la section TODO est maintenant vide.

- `sdd/0611_specs_et_gestion_de_projet.md` : nouvelle sous-section sur le triangle de fer (scope/coût/temps) et le risque qu'une spec détaillée retarde la clarification de l'intention plutôt que de l'accélérer.
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.
- Génère `sdd.pdf` (dernier article de la vague — un seul PDF pour l'ensemble, conformément à la règle CLAUDE.md).

## 2026-07-19 — Spec-Driven Development: When Intent Becomes the Source Code (Data Science Collective)

Récupération intégrale et réussie. Article de synthèse, sans apport factuel nouveau.

- `sdd/0601_ce_qu_est_reellement_une_spec.md` : ajoute une reformulation convergente de la typologie à trois niveaux avec citations mémorables ("Intent is the new source code").
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — Inside the ADLC (Towards AI)

Récupération intégrale et réussie. Troisième variante distincte de l'acronyme "ADLC" documentée dans ce corpus.

- `sdd/0700_glossaire.md` : restructure l'entrée ADLC en deux versions (Niar vs "Inside the ADLC"), signale la collision d'acronyme comme la troisième de ce type dans le corpus.
- Nouvelle fiche framework `sdd/frameworks/adlc_inside_the_adlc.md` (pipeline à 9 phases, 16 agents, paliers de modèles).
- `sdd/frameworks/tableau_comparatif.md` : ajoute une ligne pour ce framework.
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — Spec-Driven Development in Regulated Industries (Wasowski)

Récupération partielle (paywall, seule l'introduction accessible, ~10% du contenu).

- `sdd/0500_gouvernance.md` : ajoute la chaîne exigence→code→test comme obligation légale dans plusieurs régimes (DO-178C, ISO 26262, IEC 62304, MiFID II, EU AI Act avec échéances précises) et le principe "authorship can be machine-generated; responsibility never can".
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.

## 2026-07-19 — Spec-Driven Development Is Waterfall in Markdown (Alvis Ng)

Récupération intégrale et réussie. Critique la plus frontale du corpus contre le SDD.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section "SDD est du waterfall en markdown" ; signale une discordance chiffrée avec le test Scott Logic déjà documenté (37min/32min vs "10x plus lent" ici).
- `sdd/frameworks/tessl_framework.md` : ajoute le financement de 125 M$ cité par l'auteur.
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — AI Won't Replace Product Managers (Shailesh Sharma)

Récupération intégrale et réussie.

- `sdd/0300_roles_responsabilites.md` : enrichit la section Product Manager/Product Owner avec la dissociation jugement/artefact et les cinq compétences à haute valeur identifiées par l'auteur.
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — Spec-Driven Development Must Change in 2026 — Let's Use Zachman Framework (visrow)

Récupération intégrale et réussie.

- `sdd/0602_ce_qui_va_dans_une_spec_et_ce_qui_n_y_va_pas.md` : ajoute une section "Alternative structurelle" présentant le Zachman Framework (What/How/Where/Who/When/Why + Integrations) appliqué aux specs.
- `sdd/0700_glossaire.md` : ajoute l'entrée "Zachman Framework (appliqué à la spec)".
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — Spec Kit vs. OpenSpec: I Built the Same App Twice to Find Out (Londner)

Récupération intégrale et réussie. Première comparaison empirique chiffrée (tokens, coûts API) entre deux frameworks SDD sur une tâche identique.

- `sdd/frameworks/github_spec_kit.md` : ajoute les résultats de la confrontation (8,4M tokens, 103 000 étoiles GitHub à la date de l'article, avantage clarification séquentielle/audit trail).
- `sdd/frameworks/openspec_fission_ai.md` : ajoute les résultats symétriques (5,8M tokens, ~30% plus économe, 49 200 étoiles, friction sur la clarification en bloc).
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — ADLC in 3 Moves (Niar)

Récupération partielle (paywall, seule l'introduction et le premier des trois "moves" annoncés accessibles).

- `sdd/0700_glossaire.md` : ajoute l'entrée ADLC (Agentic Development Life Cycle, Niar), distincte d'AI-DLC (AWS) — risque de confusion signalé, comme déjà fait pour AIDD vs AI-DLC.
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.

## 2026-07-19 — Spec-Driven Development Workflow: From Requirements to Code (Glukhov)

Récupération partielle (paywall, seule l'introduction accessible).

- `sdd/0700_glossaire.md` : enrichit l'entrée "Spec theater" avec le synonyme "documentation theater" (Glukhov) — troisième nom indépendant pour la même dérive (avec SpecFall).
- Nouvelle fiche Sources.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.

## 2026-07-19 — The Book I Didn't Plan to Write (Papalini)

Récupération intégrale et réussie. Premier article d'une nouvelle vague de 11 URLs ajoutées à BACKLOG.md TODO. Article très majoritairement promotionnel (annonce d'un livre compagnon).

- `sdd/0100_timeline.md` : ajoute l'annonce de l'"Agentic AI Foundation" (décembre 2025), non recoupée indépendamment.
- `sdd/0603_ce_qui_fait_une_bonne_spec.md` : ajoute les cinq principes (vision-first, structure professionnelle, modularité, garde-fous, itération continue).
- Nouvelle fiche Sources — conflit d'intérêt relevé (même profil promotionnel que "The Evolution of Spec-Driven Development" déjà traité).
- `sdd/artworks/picture.md` non modifié.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — Stop vibe coding. Start spec-driven development. (Product Managers Club)

Récupération partielle (paywall, seule l'introduction/le diagnostic accessible). Dernier article de la vague ajoutée à BACKLOG.md TODO — la section TODO est maintenant vide.

- `sdd/0300_roles_responsabilites.md` : ajoute la formule "engineers aren't the bottleneck anymore, your specs are" au rôle Product Manager/Product Owner.
- Nouvelle fiche Sources avec avis sur une possible écriture assistée par IA.
- `sdd/artworks/picture.md` non modifié.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.
- Génère `sdd.pdf` (dernier article de la vague — un seul PDF pour l'ensemble, conformément à la règle CLAUDE.md).

## 2026-07-19 — Spec-driven development with GitHub Copilot (Bermudez)

Récupération intégrale et réussie.

- `sdd/0601_ce_qu_est_reellement_une_spec.md` : ajoute le répertoire `.github/agents/` (Copilot) à la section sur les formats de specs pour agents IA.
- `sdd/0300_roles_responsabilites.md` : ajoute l'ARD (Architecture Requirements Document) au rôle Architecte.
- `sdd/0700_glossaire.md` : ajoute ARD et `.github/agents/`.
- Nouvelle fiche Sources avec avis sur une possible écriture assistée par IA.
- `sdd/artworks/picture.md` non modifié.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — Exploring Spec Driven Development (SDD): A Practical Guide with GitHub SpecKit and Copilot (Bao)

Récupération intégrale et réussie, mais contenu généraliste sans angle nouveau par rapport au reste du corpus.

- Nouvelle fiche Sources uniquement.
- `sdd/artworks/picture.md` non modifié.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — Comparing 15 Spec-Driven Development Frameworks, Artifacts, and Decision Paths (Wasowski)

Récupération partielle (paywall, seule l'introduction accessible). Premier article de la nouvelle vague ajoutée à BACKLOG.md TODO.

- `sdd/frameworks/musubix_nahisaho_musubix.md` : ajoute le chiffre de 28 étoiles GitHub et le contraste avec Superpowers.
- `sdd/frameworks/superpowers_jesse_vincent_prime_radiant.md` : ajoute le chiffre de 166 000 étoiles (avril 2026), cohérent avec la croissance vers 219 000+ (juin 2026, Papalini).
- Nouvelle fiche Sources.
- `sdd/artworks/picture.md` non modifié.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.

## 2026-07-19 — Spec-Driven Development in Hardware (Wasowski) — complété

Article déjà partiellement intégré (seule l'introduction était accessible) ; retraité intégralement à partir du PDF complet fourni dans `inputs/todo/` (4/4 du lot, dernier article). `inputs/todo/` et la section PARTIEL de BACKLOG.md sont maintenant vides.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : réécriture complète de la sous-section "Le SDD dans le matériel" (cinq disciplines identifiées, métaphore de la table à cinq pieds/product context layer, traçabilité verticale vs horizontale, asymétrie de coût matériel réelle vs "leprechaun" logiciel de Bossavit, exemple chiffré du faisceau de câblage d'avion 530 km, modèle en V et MBSE, SysML v2, débat hardware-as-code non tranché).
- `sdd/0700_glossaire.md` : ajoute 6 nouvelles entrées (BOM, ECAD/MCAD, Horizontal traceability, LRU, MBSE, Product Context Layer).
- `sdd/sources/spec_driven_development_in_hardware_software_is_one_of_five_d.md` : fiche Sources entièrement réécrite.
- Déplace le PDF de `inputs/todo/` vers `inputs/done/` — `inputs/todo/` est maintenant vide.
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE — la section PARTIEL est maintenant vide.
- Génère `sdd.pdf` (dernier article du lot de 4 PDF PARTIEL — un seul PDF pour l'ensemble, conformément à la règle CLAUDE.md).

## 2026-07-19 — Reflection SDD (Qian) — complété

Article déjà partiellement intégré (contenu jugé insuffisant à partir de la seule intro) ; retraité intégralement à partir du PDF complet fourni dans `inputs/todo/` (3/4 du lot). S'avère être l'un des articles les plus techniquement denses du corpus.

- `sdd/0605_un_modele_en_couches_constitution_et_specs_par_fonctionnalit.md` : nouvelle sous-section "Le harnais de réflexion" (diagnostic de la revue d'exigences oubliée, agent de réflexion sur LLM différent, verrouillage en skill obligatoire avec règles dures, plafond anti-boucle MAX_ROUNDS=5, mécanisme de gel séquentiel artefact par artefact réduisant le coût de cohérence de N×N à des paires, explore-brief.md et review-log.md).
- `sdd/0700_glossaire.md` : ajoute Reflection harness.
- `sdd/sources/reflection_sdd_use_a_reflection_harness_to_level_up_your_open.md` : fiche Sources entièrement réécrite.
- Déplace le PDF de `inputs/todo/` vers `inputs/done/`.
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- `sdd.pdf` non régénéré cette itération (3/4 du lot).

## 2026-07-19 — Beyond Vibe Coding (Eversberg) — complété

Article déjà partiellement intégré (seule l'introduction était accessible, jugée sans angle nouveau) ; retraité intégralement à partir du PDF complet fourni dans `inputs/todo/` (2/4 du lot). En réalité riche en contenu pratique non anticipé.

- `sdd/0605_un_modele_en_couches_constitution_et_specs_par_fonctionnalit.md` : ajoute une convergence exacte (mêmes noms de fichiers) entre le pattern Constitution déjà documenté (Santhoopa Jayawardhana) et un cours DeepLearning.AI/JetBrains cité par cette source.
- `sdd/frameworks/openspec_fission_ai.md` : ajoute le tutoriel pratique complet (installation, structure proposal.md/design.md/tasks.md, scénarios Gherkin, retour d'expérience avec frictions réelles, conclusion personnelle de l'auteur préférant AGENTS.md).
- `sdd/sources/beyond_vibe_coding_a_guide_to_spec_driven_development_with_ai.md` : fiche Sources entièrement réécrite.
- Déplace le PDF de `inputs/todo/` vers `inputs/done/`.
- `BACKLOG.md` : déplace l'entrée de PARTIEL vers DONE.
- `sdd.pdf` non régénéré cette itération (2/4 du lot).

## 2026-07-19 — The SDD Bootcamp Without Illusions (Wasowski) — complété

Article déjà partiellement intégré (seule l'introduction était accessible) ; retraité intégralement à partir du PDF complet fourni dans `inputs/todo/` (lot de 4 PDF correspondant aux 4 articles PARTIEL).

- `sdd/0616_adopter_le_sdd_en_equipe_conduite_du_changement_6_a_8_semain.md` : réécriture complète (modèle de Dreyfus appliqué au SDD, 4 semaines détaillées avec artefacts et pièges, convergence triple sur les six éléments d'une spec, variante Coordinator/Realizer/Verifier, plan de mesure complet, étude Microsoft Research 4 867 développeurs en contrepoint de METR).
- `sdd/0700_glossaire.md` : ajoute 5 nouvelles entrées (Activation Gap, Dreyfus model, Share Test, Spec theater) et enrichit Coordinator/Implementor/Verifier.
- `sdd/sources/the_sdd_bootcamp_without_illusions_a_four_week_program_certif.md` : fiche Sources réécrite.
- Déplace le PDF de `inputs/todo/` vers `inputs/done/`.
- `BACKLOG.md` : retire l'entrée de la section PARTIEL.
- `sdd.pdf` non régénéré cette itération (un seul PDF à la fin du lot de 4).

## 2026-07-19 — Using Speckit for Spec-driven Development (Hupare)

Récupération intégrale et réussie. Dernier article du lot ajouté à BACKLOG.md TODO — la section TODO est maintenant vide.

- `sdd/frameworks/github_spec_kit.md` : ajoute une troisième version du nombre de phases de Spec Kit (jusqu'à 9, numérotées depuis 0), révélant deux phases inédites (Analyze, Checklist) non documentées par les sources précédentes (qui en comptaient 4 puis 7) ; ajoute les prérequis d'installation concrets.
- Nouvelle fiche Sources avec avis sur une possible écriture assistée par IA.
- `sdd/artworks/picture.md` non modifié.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE — la section TODO est maintenant vide.
- Génère `sdd.pdf` (récupération réussie, dernier article du lot — un seul PDF pour tout le lot, conformément à la règle CLAUDE.md).

## 2026-07-19 — Spec-Driven Development in Hardware: Software Is One of Five Disciplines (Wasowski)

Récupération partielle (paywall), mais contenu jugé assez distinctif (premier angle matériel/hardware de ce corpus) pour justifier une courte intégration.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section "Le SDD dans le matériel : le logiciel n'est qu'une discipline parmi cinq" (anecdote "first article", thèse de la couche de contexte au-dessus des cinq disciplines).
- `sdd/0700_glossaire.md` : ajoute First article (manufacturing).
- Nouvelle fiche Sources avec avis sur une possible écriture assistée par IA.
- `sdd/artworks/picture.md` non modifié.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.
- `sdd.pdf` non régénéré (récupération partielle).

## 2026-07-19 — Reflection SDD: Use a Reflection Harness to Level Up Your OpenSpec Workflow (Qian)

Récupération partielle (paywall, seule l'introduction accessible). Contenu insuffisant pour intégration dans `sdd/` au-delà de la fiche Sources.

- Nouvelle fiche Sources uniquement.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.
- `sdd.pdf` non régénéré.

## 2026-07-19 — Beyond Vibe Coding: A Guide to Spec-Driven Development with AI Agents (Eversberg)

Récupération partielle (paywall, seule l'introduction accessible). Aucun contenu nouveau à intégrer dans `sdd/` — tout ce qui est accessible est déjà largement documenté ailleurs dans ce corpus.

- Nouvelle fiche Sources uniquement.
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.
- `sdd.pdf` non régénéré (récupération partielle).

## 2026-07-19 — Spec-Driven Development and Managing Software Projects in 2026 Using AI Development Tools (McDonald)

Récupération intégrale et réussie.

- `sdd/0605_un_modele_en_couches_constitution_et_specs_par_fonctionnalit.md` : nouvelle sous-section "Trois workflows selon l'échelle de la tâche" (vibe coding / SDD en 4 étapes / Design-Driven Parallelism, distincte de la typologie de Böckeler ; agent hooks, revue collective).
- `sdd/0700_glossaire.md` : ajoute Agent hooks.
- Nouvelle fiche Sources avec avis sur une possible écriture assistée par IA.
- `sdd/artworks/picture.md` non modifié.
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.
- `sdd.pdf` non régénéré cette itération (nouvelle règle CLAUDE.md : un seul PDF généré à la fin d'un lot de plusieurs articles).

## 2026-07-19 — The SDD Bootcamp Without Illusions (Wasowski)

Premier article de la nouvelle vague ajoutée à la section TODO de BACKLOG.md. Récupération partielle (article "Member-only story", seule l'introduction accessible).

- `sdd/0616_adopter_le_sdd_en_equipe_conduite_du_changement_6_a_8_semain.md` : nouvelle sous-section "Le bootcamp de quatre semaines ne suffit pas" (familiarité vs maîtrise, anecdote de régression au vibe coding 3 mois après formation, recoupement avec l'étude METR déjà citée).
- `sdd/sources/the_sdd_bootcamp_without_illusions_a_four_week_program_certif.md` : nouvelle fiche Sources (résumé, points positifs/négatifs, avis sur une possible écriture assistée par IA).
- `sdd/artworks/picture.md` non modifié (contenu trop mince pour justifier un nouvel élément visuel).
- `BACKLOG.md` : déplace l'URL de TODO vers PARTIEL.

## 2026-07-19 — Spec-Driven Development with Brownfield Projects (Krishnan)

Récupération intégrale et réussie.

- `sdd/0605_un_modele_en_couches_constitution_et_specs_par_fonctionnalit.md` : nouvelle section "Débats & Nuances" opposant le reverse-engineering complet en amont (Santhoopa) à l'approche incrémentale changement par changement (Krishnan, characterization tests de Michael Feathers, OpenSpec `/opsx:explore`/`/opsx:continue`, Repomix MCP).
- `sdd/frameworks/openspec_fission_ai.md` : ajoute le détail de l'usage brownfield incrémental.
- `sdd/0200_actors.md` : ajoute Michael Feathers.
- `sdd/0700_glossaire.md` : ajoute Characterization test, Repomix MCP.
- Nouvelle fiche Sources avec avis sur une possible écriture assistée par IA.
- `sdd/artworks/picture.md` non modifié (pas d'élément visuel nouveau évident pour ce contenu).
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-19 — Vibe Coding vs Spec-Driven Development (Kishan)

Récupération intégrale et réussie.

- `sdd/0601_ce_qu_est_reellement_une_spec.md` : nouvelle sous-section courte "Vibe coding vs SDD : l'exemple du workflow de paiement" (illustration concrète, contenu à faible nouveauté conceptuelle, cross-référencé plutôt que dupliqué).
- Nouvelle fiche Sources avec avis sur une possible écriture assistée par IA.
- `sdd/artworks/picture.md` non modifié (contenu généraliste, pas de nouvel élément visuel).
- `BACKLOG.md` : déplace l'URL de TODO vers DONE.

## 2026-07-18 — There Is No Single SDD — Three Levels Exist, and Most Teams Are Stuck on Level One (Wasowski)

Article déjà partiellement intégré (définitions précises des niveaux, analyse des "trois outils réels" et chiffres associés tous inaccessibles derrière le paywall) ; retraité intégralement à la demande de l'utilisateur à partir du PDF complet fourni dans `inputs/todo/`, malgré la règle de détection de doublon. Dernier article de la section PARTIEL — le backlog n'a plus d'article partiellement traité en attente.

- `sdd/0601_ce_qu_est_reellement_une_spec.md` : réécriture complète de la sous-section "Il n'existe pas 'un' SDD" (les deux questions qui distinguent les niveaux, test de diagnostic unique, outils par niveau, coût/bénéfice détaillé par niveau — spec drift, spec rot, non-déterminisme + ombre MDD —, trois chiffres de productivité expliqués, cas de production Attractor/StrongDM, piège du saut 1→2, grille de décision par risque système, modèle "on-the-loop").
- `sdd/0700_glossaire.md` : ajoute 3 nouvelles entrées (Attractor/StrongDM, On-the-loop, spec rot).
- `sdd/sources/there_is_no_single_sdd_three_levels_exist_and_most_teams_are.md` : fiche Sources réécrite (résumé, points positifs/négatifs, avis sur une possible écriture assistée par IA).
- `sdd/artworks/picture.md` : enrichit le prompt d'image header — les portes de passage de l'autoroute "SPEC-DRIVEN" sont désormais labellisées LVL1/LVL2/LVL3 pour illustrer la thèse des trois niveaux.
- Déplace le PDF de `inputs/todo/` vers `inputs/done/` (`inputs/todo/` est maintenant vide).
- `BACKLOG.md` : retire l'entrée correspondante — la section PARTIEL est maintenant vide.
- **Commit différé à la demande de l'utilisateur** : `picture.md` ayant été modifié, en attente de la génération de la nouvelle image header avant de committer.

## 2026-07-18 — SDD and Automated Documentation Generation: When the Spec Becomes the Source of Truth (Wasowski)

Article déjà partiellement intégré (seuls le cadrage statistique et la thèse centrale étaient accessibles derrière le paywall) ; retraité intégralement à la demande de l'utilisateur à partir du PDF complet fourni dans `inputs/todo/`, malgré la règle de détection de doublon.

- `sdd/0601_ce_qu_est_reellement_une_spec.md` : réécriture complète de la sous-section "Documentation automatisée" (renversement de dépendance, trois niveaux de rigueur appliqués à la doc, trois patterns de génération, triangle synchronisation/ownership/porte CI, contract tests, études Stapleton et al./119 dépôts open source, recommandation graduée).
- `sdd/0700_glossaire.md` : ajoute **Docs-as-code** ; enrichit **Living Documentation** avec la distinction "living document".
- `sdd/sources/sdd_and_automated_documentation_generation_when_the_spec_bec.md` : fiche Sources réécrite (résumé, points positifs/négatifs mis à jour, avis sur une possible écriture assistée par IA ajouté).
- `BACKLOG.md` : retire l'entrée correspondante de la section PARTIEL.
- Déplace le PDF de `inputs/todo/` vers `inputs/done/`.

## 2026-07-18 — Spec-Driven Development in Open Source: A Different Dynamic Than in a Company (Wasowski)

Article déjà partiellement intégré (seuls l'argument central et l'exemple chiffré du projet de traduction étaient accessibles derrière le paywall) ; retraité intégralement à la demande de l'utilisateur à partir du PDF complet fourni dans `inputs/todo/`, malgré la règle de détection de doublon.

- `sdd/0500_gouvernance.md` : réécriture complète de la sous-section "Gouvernance en open source vs en entreprise" (trois modèles de gouvernance BDFL/méritocratie/fondation, consensus paresseux, trois cas chiffrés Airflow/CPython/PHP, crise curl liée à l'AI slop, limites de l'IA pour la revue, séquence d'adoption issue-first → ownership → specs lourdes, spectre des réactions 2026, mise en garde finale sur l'absence de preuve solide que la spec réduit les défauts).
- `sdd/0700_glossaire.md` : ajoute 8 nouvelles entrées (AI slop, BDFL, Edge verification, KEP, Lazy consensus, PEP, Review bandwidth, Synthetic senior).
- `sdd/sources/spec_driven_development_in_open_source_a_different_dynamic_t.md` : fiche Sources réécrite (résumé, points positifs/négatifs mis à jour, avis sur une possible écriture assistée par IA ajouté).
- `BACKLOG.md` : retire l'entrée correspondante de la section PARTIEL.
- Déplace le PDF de `inputs/todo/` vers `inputs/done/`.
- `sdd/artworks/picture.md` non modifié cette itération (le contenu ajouté — gouvernance open source — ne change pas les concepts visuels centraux du prompt existant).
- **Commit différé à la demande de l'utilisateur** : en attente de la génération de la nouvelle image header avant de committer.

## 2026-07-18 — SDD vs. Model-Driven Development: Why History Is Repeating Itself (Wasowski)

Article déjà partiellement intégré (seul l'argument historique général et la citation-clé Böckeler étaient accessibles derrière le paywall) ; retraité intégralement à la demande de l'utilisateur à partir du PDF complet fourni dans `inputs/todo/`, malgré la règle de détection de doublon.

- `sdd/0600_pourquoi_le_spec_driven_development.md` : réécriture complète de la sous-section "SDD, MDD et Information Engineering" (architecture MDA en 3 couches CIM/PIM/PSM, 4 pièges historiques de la MDD, étude Hutchinson/Whittle/Rouncefield, tableau comparatif MDD/SDD, 2 obstacles retirés par l'IA + 1 ajouté, hybrides drift gate/iEcoreGen, leçon organisationnelle, incohérence texte/schéma sur 3 vs 5 vagues historiques).
- `sdd/0700_glossaire.md` : ajoute 6 nouvelles entrées (4GL / CASE / Low-Code, CIM / PIM / PSM, Drift gate, iEcoreGen, Model drift, Round-trip engineering).
- `sdd/sources/sdd_vs_model_driven_development_why_history_is_repeating_its.md` : fiche Sources réécrite (résumé, points positifs/négatifs mis à jour, avis sur une possible écriture assistée par IA ajouté).
- `sdd/artworks/picture.md` : enrichit le prompt d'image header avec un clin d'œil visuel à la thèse "l'histoire se répète" (trois fantômes 4GL/CASE/MDA sur un tapis roulant en arrière-plan).
- `BACKLOG.md` : retire l'entrée correspondante de la section PARTIEL.
- Déplace le PDF de `inputs/todo/` vers `inputs/done/`.

## 2026-07-18 — The Evolution of Spec-Driven Development: Architectures, Methodologies, and Frameworks in AI-Assisted Engineering (Papalini)

Article déjà partiellement intégré (seuls le rapport CodeRabbit et la thèse centrale sur le context rot étaient accessibles derrière le paywall) ; retraité intégralement à la demande de l'utilisateur à partir du PDF complet fourni dans `inputs/todo/`, malgré la règle de détection de doublon. Le plus riche article traité à ce jour (34 min, onze frameworks comparés sur 14 dimensions).

- `sdd/0600_pourquoi_le_spec_driven_development.md` : nouvelle sous-section "Les limites cognitives des agents IA et la menace du context rot" (naissance du vibe coding par Karpathy, mur des trois mois d'Osmani, non-déterminisme de Fowler, étude Chroma détaillée, Lost in the Middle de Stanford, budget d'attention d'Anthropic, context compounding).
- `sdd/0601_ce_qu_est_reellement_une_spec.md` : ajoute une note de convergence frappante entre les six éléments d'une spec de Chandrayan et ceux d'Osmani/Papalini (quasi identiques, sources indépendantes) ; ajoute une quatrième confirmation de la typologie à trois niveaux (Fowler/Thoughtworks) ; nouvelle sous-section SDD vs TDD/BDD/MDD avec la citation de Rebecca Parsons sur les hallucinations comme fonctionnalité.
- `sdd/0605_un_modele_en_couches...md` : ajoute la confirmation quasi mot pour mot du pattern Coordinator/Implementor/Verifier par une source indépendante (Papalini, "the adversarial agent pattern").
- **Correction factuelle importante** : le glossaire attribuait par erreur le terme "context rot" à Papalini (faute d'accès complet à l'article) — corrigé : le terme a été formalisé par une équipe de recherche Chroma (Hong, Troynikov, Huber, juillet 2025).
- `sdd/frameworks/` : ajoute 8 nouveaux frameworks (Karpathy Skills, Agent Skills, AI-RPI Protocol, GSD-2, Ralph Copilot, Spec Loop Engine, AIDD, Enterprise SDD) et une synthèse cross-framework à 3 Magic Quadrants ; enrichit GSD (renommé GSD v1), Spec Kit, OpenSpec et bmad-method avec des détails supplémentaires ; met à jour le tableau comparatif et la table des matières.
- `sdd/0700_glossaire.md` : ajoute 8 nouvelles entrées (Attention budget, Context compounding, Anti-rationalization table, Four-layer reference architecture, Magic Quadrant (SDD), Vision precedence) et enrichit 3 entrées existantes (Context rot, Lost in the Middle, Coordinator/Implementor/Verifier).
- `sdd/sources/the_evolution_of_spec_driven_development_architectures_metho.md` : fiche Sources réécrite (résumé, points positifs/négatifs, avis sur une possible écriture assistée par IA — indices marqués : conflit d'intérêt via l'auto-promotion du livre et du framework personnel de l'auteur, gabarit rhétorique répété d'un article à l'autre).
- `sdd/artworks/picture.md` non modifié cette itération (le panorama de frameworks ne change pas les thèmes visuels déjà couverts).
- Déplace le PDF de `inputs/todo/` vers `inputs/done/`.
- `BACKLOG.md` : retire l'entrée correspondante de la section PARTIEL.
