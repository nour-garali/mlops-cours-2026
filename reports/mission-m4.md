# Mission autonome Lab 4 : une image plus légère

Binôme : Nour Garali et Ghofrane Khadhar

## 1. Le problème

L'image `scoring-api:optimized` pesait 535 321 173 octets, au-dessus de la limite de 500 Mo vérifiée par `make check-m4`. La couche `/deps` (dépendances Python) pesait 276 Mo, plus que les 206 Mo prévus.

## 2. La démarche

- Mesurer d'abord : `docker image inspect` pour la taille exacte et `docker history` pour le poids de chaque couche (la couche `COPY /deps` pesait 276 Mo, le reste est la base).
- Lister ce que le serveur importe vraiment (`serve.py` : numpy, onnxruntime, fastapi, pydantic ; `src/dataset_config.py` : pandas, yaml). Retirer pandas était impossible sans modifier du code partagé avec les autres labs : écarté.
- Deux leviers sans changement de comportement : passer de `uvicorn[standard]` à `uvicorn` (uvloop, httptools, watchfiles et websockets inutiles), et nettoyer `/deps` dans le même `RUN` que l'installation (`--no-compile`, suppression des dossiers de tests, du bytecode `__pycache__` et des fichiers `.pyi`).
- Avant de les appliquer, j'ai mesuré le gain sur un dossier d'installation de test : 206 Mo vers 161 Mo, et vérifié que tous les paquets s'importent encore.

## 3. La preuve

Taille : 535 321 173 octets avant, 399 246 404 octets après, soit 136 074 769 octets de moins (-25,4 %), sous la limite de 500 Mo.

Prédictions identiques sur `packaging/sample_request.py` : `0.5091253519058228` avant et après. L'utilisateur reste `uid=10001(ml)`, `/health` répond `{"status":"ok","model_loaded":true}` et l'état de santé du conteneur est `healthy`.

Sorties brutes, avant puis après :

```text
AVANT
taille octets: 535321173
0B   CMD ["python" "-m" "uvicorn" "app.serve:app"…
0B   LABEL org.opencontainers.image.title=scoring…
0B   ARG MODEL_VERSION=11
0B   ARG VERSION=1.0.0
0B   HEALTHCHECK {Test:[CMD python -c import urll…
0B   EXPOSE [8000/tcp]
0B   USER 10001:10001
32.8kB   COPY packaging/model/model.onnx packaging/mo…
28.7kB   COPY packaging/app/__init__.py packaging/app…
24.6kB   COPY src/__init__.py src/dataset_config.py s…
12.3kB   COPY dataset.yaml ./ # buildkit
0B   ENV PYTHONPATH=/deps PYTHONUNBUFFERED=1 PYTH…
276MB   COPY /deps /deps # buildkit
8.19kB   WORKDIR /app

APRES
taille octets: 399246404
0B   CMD ["python" "-m" "uvicorn" "app.serve:app"…
0B   LABEL org.opencontainers.image.title=scoring…
0B   ARG MODEL_VERSION=11
0B   ARG VERSION=1.0.0
0B   HEALTHCHECK {Test:[CMD python -c import urll…
0B   EXPOSE [8000/tcp]
0B   USER 10001:10001
32.8kB   COPY packaging/model/model.onnx packaging/mo…
28.7kB   COPY packaging/app/__init__.py packaging/app…
24.6kB   COPY src/__init__.py src/dataset_config.py s…
12.3kB   COPY dataset.yaml ./ # buildkit
0B   ENV PYTHONPATH=/deps PYTHONUNBUFFERED=1 PYTH…
168MB   COPY /deps /deps # buildkit
8.19kB   WORKDIR /app
```

## 4. Les limites

- Sans `uvicorn[standard]`, le serveur n'utilise plus uvloop : le débit HTTP peut être un peu plus faible. Le benchmark du lab compare les moteurs de prédiction et n'est pas concerné, mais un test de charge Locust serait nécessaire pour le mesurer.
- pandas reste dans l'image : `src/dataset_config.py` l'importe. Le retirer demanderait de modifier du code partagé entre les labs.
- La base `python:3.12-slim` pèse environ 259 Mo mesurés par notre Docker (stockage `containerd`) : c'est la plus grosse part restante et on ne l'a pas réduite.
- Les tailles dépendent de la façon dont Docker compte les couches (stockage `containerd`) : les chiffres peuvent différer sur un autre poste.
- Supprimer les dossiers `tests` suppose qu'aucun paquet n'en dépend à l'exécution : vérifié ici par les prédictions identiques, mais pas pour de futures dépendances.
