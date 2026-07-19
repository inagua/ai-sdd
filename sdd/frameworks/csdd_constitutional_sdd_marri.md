### CSDD — Constitutional Spec-Driven Development (S. R. Marri, académique)
- Formalisation académique (arXiv:2602.02584, 2026) du **Constitution Pattern** — apparu en pratique dans Spec-Kit au second semestre 2025, ici théorisé et testé empiriquement. Classé **Spec-as-Source (niveau 3)** dans la taxonomie à trois niveaux de Piskala (2026), aux côtés de Tessl — les deux seuls représentants de ce niveau dans le panorama de 15 frameworks (Wasowski, avril 2026).
- Principe central : la **sécurité par construction** (security-by-construction) — une règle violée **rejette** le code plutôt que d'être auditée après coup. Chaque règle porte un identifiant `SEC-NNN`, une correspondance CWE (Common Weakness Enumeration), un niveau MUST/SHOULD/MAY, un pattern d'implémentation et une entrée dans une **Compliance Traceability Matrix** reliant la règle à des lignes de code précises. Exemple verbatim cité :
  ```
  ## SEC-001 (CWE-89) — SQL Injection Prevention
  Level: MUST
  All database queries MUST use parameterized queries or ORM.
  Direct string concatenation in SQL is PROHIBITED.
  Enforcement: Static analysis (semgrep rule: sql-injection)
  Violation: Reject implementation, require rewrite.
  ```
- **Résultat empirique chiffré** : sur des microservices bancaires, une réduction de **73 % des défauts de sécurité** par rapport à une génération IA non contrainte, sans dégradation mesurable de la vélocité d'équipe — un chiffre jugé directement lisible par un RSSI ou un auditeur sans explication supplémentaire.
- Recommandation d'adoption de Wasowski : démarrer la conversation CSDD dès le premier projet pour des clients fintech ; ne pas envisager le Spec-as-Source avant fin 2027 pour des clients e-commerce — le niveau 3 reste à observer, pas à déployer par défaut en 2026.
- Combiné à MUSUBI et au OWASP Security Skill, CSDD forme la recommandation de référence de l'auteur pour le contexte "sécurité-critique" (fintech, santé, automobile embarqué) — voir [Glossaire](../0700_glossaire.md) pour le Constitution Pattern et [Ce qu'est réellement une spec](../0601_ce_qu_est_reellement_une_spec.md) pour la taxonomie à trois niveaux.
