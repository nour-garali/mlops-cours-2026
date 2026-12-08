# Rapport — Lab 4 : packaging du modèle

Binôme : Nour Garali et Ghofrane Khadhar · Dataset : german-credit · Modèle : `scoring-model` v11

## 1. Comparatif des tailles

| Image | Taille | CVE HIGH + CRITICAL |
|---|---|---|
| `scoring-api:naive` | 2,24 Go | 484 (478 HIGH, 6 CRITICAL) |
| `scoring-api:optimized` | 399 Mo | 54 (54 HIGH, 0 CRITICAL) |
| `scoring-api:bentoml` | 1,44 Go | 117 (116 HIGH, 1 CRITICAL) |

## 2. Comparatif des latences

1000 appels par backend après 10 appels de chauffe, x86_64, Python 3.12.16 (source : `reports/benchmark.md`).

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 6.139 | 9.248 | 10.994 |
| onnx_python | 0.101 | 0.267 | 0.414 |
| onnx_batch_100 | 0.411 | 0.841 | 1.160 |

ONNX est 60,8 fois plus rapide que scikit-learn sur une ligne (P50).

## 3. Interprétation

- L'image optimisée est plus petite pour trois raisons. Elle part de `python:3.12-slim` (87 paquets Debian) au lieu de `python:3.12` (469 paquets, avec compilateurs). Le build multi-stage ne copie dans l'image finale que le dossier `/deps` des dépendances, sans cache pip. Le `.dockerignore` en liste blanche n'envoie que les 8 fichiers utiles : la naïve copie tout le dépôt, y compris `.git`, les données et le `.env`. Elle n'installe aussi que fastapi, onnxruntime, numpy, pandas et pyyaml, sans MLflow ni scikit-learn.
- ONNX est plus rapide parce que le pipeline scikit-learn paie un surcoût fixe à chaque appel (validation du DataFrame, sélection des colonnes par nom, un appel Python par transformateur), alors qu'ONNX Runtime exécute un graphe déjà compilé en C++. Les probabilités sont identiques (écart maximal 8,7e-08 sur 200 lignes de test, mêmes décisions).
- Trivy : l'image optimisée a environ 9 fois moins de vulnérabilités HIGH et CRITICAL que la naïve, car elle contient moins de paquets. L'image BentoML en a 117 car sa base inclut des outils de build. ModelScan ne trouve rien dans l'ONNX (il ne le lit pas : le format est un graphe sans code) et détecte l'opérateur `system` du module `posix` dans le pickle piégé de démonstration. Le scan du fichier `.skops` du registre échoue à cause d'une incompatibilité de ModelScan 0.8.8 avec NumPy 2.5 : il n'est donc pas concluant.

## 4. Choix recommandé

L'image `scoring-api:optimized` (FastAPI et ONNX) pour la production. Elle est la plus petite (399 Mo), la moins vulnérable (54 CVE, aucune critique), non-root (UID 10001), avec un healthcheck, un schéma d'entrée généré depuis `dataset.yaml` et un refus propre des requêtes invalides (422). Elle contient un modèle ONNX sûr par construction et répond environ 60 fois plus vite que le pipeline scikit-learn. L'image naïve est à proscrire (root, `.env` lisible dans l'image). L'image BentoML est 3,6 fois plus lourde et répond 400 au lieu de 422, sans gain mesuré pour ce cas d'usage.

## 5. Pistes d'amélioration

- Retirer la dépendance à pandas côté serveur (`src/dataset_config.py` l'importe) : mesure à faire, la taille de l'image et l'identité des prédictions sur `sample_request.py`.
- Épingler la base `python:3.12-slim` par son empreinte et relancer Trivy dans la CI : mesure à faire, le nombre de CVE HIGH au fil des builds.
- Test de charge avec Locust (`packaging/locustfile.py`) pour mesurer la latence P95 sous charge et le nombre de workers uvicorn adapté.
