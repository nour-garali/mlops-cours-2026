# Rapport — Lab 6 : CI/CD/CT de bout en bout

Binôme : Nour Garali, Ghofrane Khadhar · Fork : `nour-garali/mlops-cours-2026` · Dataset : german-credit ·
Image en prod à la fin du lab : `localhost:5001/scoring-api:2.1.82` · `@champion` : v15

## 1. Architecture

```text
commit -> serveur Git du cluster <- Argo CD (applique staging et prod)
CI locale : docker build -> registry localhost:5001 -> tag de staging dans Git
Evidently -> webhook CT -> KFP ct-pipeline -> MLflow (@champion)
webhook CT -> commit du modèle -> CI locale -> staging -> canary -> 100 %
```

## 2. Temps du cycle

| Étape | Début | Fin | Durée |
|---|---|---|---|
| Dérive détectée → run KFP lancé | 12:25:47 | 12:25:53 | 0 min 06 s |
| Pipeline CT (ingest → gate) | 12:25:53 | 12:31:17 | 5 min 24 s |
| Commit du modèle → image publiée (CI locale) | 12:31:28 | 12:31:35 | 0 min 07 s |
| Image publiée → staging servi | 12:31:35 | 12:34:32 | 2 min 57 s |
| Canary 10 % → promotion 100 % | 12:34:32 | 12:36:23 | 1 min 51 s |
| **Cycle complet** | 12:25:47 | 12:36:23 | **10 min 36 s** |

Étape dominante : Pipeline CT (ingest → gate). Pour la raccourcir : précharger les images sur les nœuds et réduire le nombre de pods démarrés.

## 3. Gates et décisions

- Gate : version 15 promue. ROC AUC 0.8094, coût métier 108 ; champion précédent v14 : ROC AUC 0.8094, coût 108 (tags MLflow).
- Canary : 10 % du trafic, analyse naïve (50 prédictions, aucune erreur tolérée), puis promotion à 100 %.
- Refus observé : avec la dérive x 2, `validate-data` a bloqué le run (`duration` et `age` hors du contrat). La démo utilise x 1,5.

## 4. Points d'attention

- Webhook protégé par un jeton rangé dans `.env`, hors de Git ; il écoute sur 127.0.0.1.
- L'analyse du canary ne mesure ni la qualité des décisions ni l'équité.
- Retour arrière : `gitops canary 0` pour le trafic, `gitops rollback` pour `@champion` et Git.

## 5. Différences avec la prod et écarts au lab

- Lab réalisé en CI locale (étape 2.4) : GitHub Actions et GHCR non utilisés pour ce cycle.
- En prod : secrets managés, bot dans le cluster avec un jeton limité, validation humaine avant un changement de modèle.

## 6. Preuves

- `reports/captures/cluster.txt`
- `reports/captures/cycle-git.txt`
- `reports/captures/mission-1-avant.txt`
- `reports/captures/mission-2-bloque.txt`
- `reports/captures/mission-3-corrige.txt`
- `reports/captures/workflows.txt`
