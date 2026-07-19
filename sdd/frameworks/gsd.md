### GSD v1 (Get Shit Done)
- Framework de "meta-prompting" léger, jeune (moins de 5 mois d'existence au moment de la source MarkTechPost) mais déjà à 61 000 étoiles GitHub.
- Différentiateurs : parallélisation des agents, conception "model-agnostique" (indépendante d'un fournisseur de LLM précis), fenêtres de contexte gérées jusqu'à 200K tokens.
- Limite signalée : projet jeune, stabilité moindre que les frameworks plus établis.
- **Détail confirmé et enrichi (Papalini)** : système de context-engineering orienté développeur solo, orchestrant 33 agents spécialisés via 85 commandes et 83 workflows sur 14 runtimes supportés. Pattern d'**orchestrateur mince** : plutôt que d'accumuler l'historique dans un seul fil, dépêche des sous-agents neufs pour chaque tâche, chacun recevant une fenêtre vierge de 200K tokens — implémentation directe de la recommandation anti-context-rot de l'étude Chroma (voir section "Pourquoi le SDD").
- **Innovation signature : convergence cross-IA** — les plans sont revus par un second modèle (souvent d'un fournisseur différent) et itérés jusqu'à résolution de toutes les préoccupations de sévérité élevée ; aucun autre framework du panorama Papalini n'offre ce mécanisme.
- Contrôle opérationnel distinctif : budget de taille d'agent appliqué en CI (limites de lignes par palier : XL=1600, Large=1000, Défaut=500), empêchant le gonflement des fichiers d'agent dans le temps. SDK TypeScript (`@gsd-build/sdk`) avec 90+ gestionnaires de requêtes. Innovations secondaires : pipelines spike/sketch pour l'expérimentation de faisabilité en pré-phase, variantes de maquettes HTML.
- *Distinct de GSD-2 (section suivante), réécriture architecturalement différente du même projet.*
- **Chiffre plus récent (Wasowski, avril 2026)** : ~48 000 étoiles GitHub — cohérent avec les 61 000 déjà documentées via MarkTechPost à une date ultérieure. Classé Spec-First (niveau 1) dans la taxonomie à trois niveaux de Piskala (2026).

