# Rapport — Lab 5 : serving avec KServe

Binôme : Ghof et Nour · Dataset : german-credit · Modèle : `scoring-model` v11 ·
Seuil de décision servi : 0.3182

## 1. Résumé

InferenceService `scoring-model` en mode Knative (namespace `scoring`), exposé par la passerelle
Kourier (NodePort 30080, routage par en-tête `Host`). L'image FastAPI + ONNX Runtime du Lab 4
tourne en autoscaling KPA sur le débit, avec scale-to-zero. À la fin du lab, la version en
production est l'image `scoring-api:2.0.0` (révision 00002, même modèle v11), promue à 100 %
après un canary 90/10.

## 2. Benchmark de latence

| Run | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
|---|---|---|---|---|---|---|
| run_100 | 46160 | 404.2 | 20 | 160 | 390 | 0.00 |
| run_500 | 81070 | 453.3 | 830 | 1300 | 1700 | 0.01 |
| run_1000 | 79787 | 447.2 | 1800 | 3400 | 9400 | 0.03 |

Point de saturation : le débit plafonne autour de 450 RPS dès 500 utilisateurs (404, puis 453,
puis 447 RPS) alors que la charge double puis quintuple. Le P99 passe de 390 ms à 1700 ms (500
utilisateurs) puis 9400 ms (1000 utilisateurs) : les requêtes attendent dans une file. Les
erreurs sont toutes des 502 (1, 9 et 23), moins de 0,03 %. Au run 100, le P99 (390 ms) dépasse
les < 100 ms attendus par l'énoncé.

Origine des mesures : ces trois runs Locust ont été faits sur mon ancien projet individuel, avant la reprise du Lab 5 sur l'image de Nour (FastAPI + ONNX Runtime, 399 Mo, modèle v11). Les routes et la taille de l'image sont les mêmes, donc les ordres de grandeur restent valables, mais les runs n'ont pas été relancés sur la nouvelle image (disque limité à environ 4 Go libres).

Le composant qui sature n'est pas identifié. Hypothèse, non prouvée : le port-forward `kubectl`
(un seul tunnel), Locust ou les 4 CPU de la VM, partagés entre Locust, le cluster et le
tunnel. Aucune mesure ne permet de trancher entre ces trois pistes.

## 3. Scale-up observé

| Run | Pods (max observé) | CPU moyen par pod | Temps pour atteindre ce nombre de pods |
|---|---|---|---|
| run_100 | 4 (compté juste après le run) | non mesuré | non mesuré |
| run_500 | 4 (compté en fin de run, maximum non mesuré) | non mesuré | non mesuré |
| run_1000 | non mesuré | non mesuré | non mesuré |

Scale-to-zero : observé (0 pod, raison `NoTraffic` sur les révisions 00001 et 00002), mais le
délai avant 0 pod n'a pas été chronométré · démarrage à froid : 9,26 s (appel chaud : 0,011 s).

## 4. Analyse canary

- Répartition observée sur 200 requêtes : 178 × 1.0.0 / 22 × 2.0.0 (89 % / 11 %).
- Le split est cohérent avec 90/10 : l'écart à la valeur attendue (180 / 20) est de 2 requêtes,
  soit moins d'un écart-type (environ 4,2 pour 200 tirages à 10 %).
- Décision : promotion à 100 %. Les adresses dédiées `latest-` et `prev-` ont répondu
  respectivement 2.0.0 et 1.0.0, la v2 embarque le même modèle (v11, même seuil), et 50
  requêtes de contrôle après la promotion ont toutes répondu 2.0.0. Limite : la décision est
  manuelle et sans surveillance automatique des erreurs ni de la latence. Le YAML dans Git
  (`canaryTrafficPercent: 10`) ne reflète plus l'état du cluster (100).

## 5. Points d'amélioration

- Identifier le goulot avant de toucher à l'autoscaler : relancer avec `--processes 4` côté
  Locust et sans `kubectl port-forward` (accès direct au NodePort).
- Mesurer le scale-up (nombre de pods et CPU toutes les 5 s pendant les runs) : ces données
  manquent ici.
- Tester la concurrence comme métrique de scaling à la place du débit, et ajuster la cible
  par pod.
- Plus de `maxReplicas` n'aidera pas si la VM (4 CPU) est déjà saturée.
- Plusieurs workers par pod et batching des requêtes (`BATCH_SIZE`) pour augmenter le
  nombre de prédictions par seconde.
- Réduire les 502 pendant les montées en charge (sonde de disponibilité, démarrage des pods).

## 6. (Optionnel) Comparatif des serveurs et bonus batch

Non réalisé. Triton demande environ 15 Go sur disque pour son image, pour environ 4 Go libres sur la
VM. BentoML (8.4) et le bonus batch n'ont pas été faits.
