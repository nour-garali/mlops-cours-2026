# Rapport Lab 7 : observabilité

## 1. Architecture déployée
API de scoring (KServe) -> Prometheus (PodMonitor) -> Grafana et Alertmanager -> webhook.site.
Logs : Alloy -> Loki. Drift : CronJob Evidently (15 min) lit Loki et la référence DVC sur S3,
publie dans le Pushgateway et dépose un rapport HTML sur S3.

## 2. Instrumentation et dashboard
Dashboard scoring-overview. En charge normale : 100 % de succès, latence P99 sous 25 ms,
environ 58 % de refus. Pendant le drift : environ 68 % de refus, 2 variables en dérive.

| Métrique | Type | Labels | Question à laquelle elle répond |
|---|---|---|---|
| http_requests_total | counter | isvc, handler, code | Quelle part des requêtes /predict échoue en 5xx ? |
| ml_inference_latency_seconds | histogram | isvc | Le P95 de latence respecte-t-il le SLO de 200 ms ? |
| ml_predictions_total | counter | isvc, outcome | Quel est le taux de décisions positives (refus) ? |
| ml_drift_score | gauge | model, feature | Quel est le PSI de chaque variable ? |
| ml_drift_detected | gauge | model, feature | La variable dépasse-t-elle le seuil de 0,25 ? |
| ml_drift_share | gauge | model | Quelle part des variables est en dérive ? |

![Dashboard en trafic normal](m7/dashboard-normal.png)

![Dashboard pendant le drift](m7/dashboard-drift.png)

## 3. Alertes
| Alerte | Condition (PromQL) | Sévérité | Runbook |
|---|---|---|---|
| ScoringHighLatency | scoring:latency_p95:5m > 0.2, pendant 5 min | warning | monitoring/runbooks.md#scoringhighlatency |
| ScoringErrorBudgetBurn | ratio d'erreurs 5xx > 14,4 x 0,005 sur 1 h et 5 min, ou > 6 x 0,005 sur 6 h et 30 min | critical | monitoring/runbooks.md#scoringerrorbudgetburn |
| ScoringDataDrift | ml_drift_detected == 1, pendant 5 min (PSI > 0,25) | warning | monitoring/runbooks.md#scoringdatadrift |
| ScoringPositiveRateShift | écart absolu entre le taux de refus sur 5 min et sur 6 h > 0,10, avec trafic > 0,1 req/s | warning | monitoring/runbooks.md#scoringpositiverateshift |
| ScoringNoReplicaAvailable | somme des replicas disponibles < 1, pendant 2 min | critical | monitoring/runbooks.md#scoringnoreplicaavailable |
| ScoringDriftJobStale | time() - push_time_seconds du job scoring-drift > 2700 s | warning | monitoring/runbooks.md#scoringdriftjobstale |

Pourquoi une alerte de burn rate plutôt qu'un seuil brut sur le taux d'erreur ? Un seuil brut
se déclenche sur un pic bref et sans conséquence, ou reste silencieux face à une fuite lente qui
consomme tout le budget d'erreur. Le burn rate mesure la vitesse à laquelle le budget (0,5 %
pour un SLO de 99,5 %) est consommé, sur deux fenêtres : une longue pour confirmer que le
problème est durable, une courte pour confirmer qu'il dure encore. Il réagit vite aux pannes
graves (14,4 fois trop vite sur 1 h) et détecte aussi les dégradations lentes (6 fois sur 6 h).

## 4. Démo drift (21/12/2026)
Avant : 0/20 variables en dérive.
Pendant : âge x0,6 et montant x2,5 ; 22 858 demandes, 0 erreur.
18:08 : age PSI 0,884 et credit_amount PSI 0,333, soit 2/20.
18:14:44 : notification ScoringDataDrift reçue.
ScoringPositiveRateShift est resté inactif (écart proche du seuil de 10 points).
Ré-entraînement (second essai, après remise en route de Kubeflow) : 7 002 demandes
dérivées (1 erreur), age PSI 4,180 et credit_amount PSI 1,421, webhook CT HTTP 202.
Run KFP 10bae8ba-748f-4d38-a436-9a18fbe3f610 : SUCCEEDED, nouveau @champion : version 17.
Pas de mise en production automatique (CT_AUTO_RELEASE=0) ; canary GitOps ensuite (section 5).

## 5. Analyse du canary
Exercice manuel : synchronisation Argo CD de scoring-prod suspendue puis rétablie. La révision
canary utilise la même image 2.1.5, avec une variable de test (CANARY_TEST), à 10 % du trafic.
Stable 00011 : 3042 requêtes ; canary 00012 : 332 requêtes. Erreurs 5xx : 0 % des deux côtés.
P95 : 4,8 ms des deux côtés. PSI des scores : 0,099. Refus : 55,6 % (canary) contre 59,1 %.
Décision : CONTINUE (tous les contrôles PASS). Promotion non appliquée.
Détail de cet exercice manuel : voir la PR #9.

### Canary GitOps du modèle v17
Image 2.1.6 (modèle v17) construite par la CI, déployée en staging puis à 10 % en production.
Stable 00013 : 3585 requêtes ; canary 00014 : 349 requêtes. Erreurs 5xx : 0 %. P95 : 4,8 ms.
Refus : 63,6 % (canary) contre 59,1 %. PSI des scores : 0,364 (max 0,25), FAIL.
Décision : ROLLBACK, appliqué par GitOps (@champion revenu à la v16).
Production remise ensuite sur l'image 2.1.5 (modèle v15) à 100 %.
Commits : 5b646ed, d1c2533, 328fde3, 10b1005. Détail : reports/m7/canary-analysis.md.

## 6. Améliorations
Ajuster les fenêtres de burn rate, automatiser le ré-entraînement, intégrer les labels réels
retardés, créer des dashboards par équipe.

## 7. Limites
Après le rollback, le commit du modèle v17 (5b646ed) a été annulé (73e5578) : le staging sert
l'image 2.1.7 avec le modèle v15, comme la production (2.1.5). Dans MLflow, @champion reste la
v16. Image Grafana changée à la main (13.2.3 au lieu de la variante distroless).
make check-m7 : 15/15.
