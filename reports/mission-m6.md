# Mission autonome — Lab 6

## Problème
Un seuil de décision passé de 0,3182 à 0,9 n'était bloqué par aucun test.

## Démarche
Le test du modèle versionné acceptait tout seuil entre 0 et 1. Nous l'avons borné entre le seuil théorique du coût métier et 0,5.

## Preuve (pytest local)
- Avant le contrôle, seuil 0,9 : 37 passed (passe à tort).
- Après le contrôle, seuil 0,9 : 1 failed, 37 passed.
- Seuil rétabli à 0,3182 : 38 passed.

## Limites
Un seuil faux mais dans l'intervalle passe encore ; `DECISION_THRESHOLD` dans un manifest contourne le test.
