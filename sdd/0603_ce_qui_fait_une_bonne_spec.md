## Ce qui fait une bonne spec

- **Pas de doublons** : chaque exigence vit dans une seule spec (principe MECE).
- **Langage clair, testable** : chaque AC doit être assez précis pour qu'un QA écrive un test dessus, sans jargon d'implémentation. Les AC vagues ("doit bien fonctionner") sont à bannir.
- **Pas de détails d'implémentation** : endpoint API, schéma BD, choix de framework → à déplacer vers un TDD ou ADR.
- **Les questions ouvertes sont une qualité, pas un défaut** : une spec sans questions ouvertes n'a probablement pas été confrontée à la réalité.
- Une spec correcte à 70% et mise à jour chaque semaine bat une spec correcte à 95% qui devient obsolète en deux mois. Itérer.

