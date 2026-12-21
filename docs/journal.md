# Journal de bord du binôme

<!--
Mode d'emploi (à garder en tête du fichier) :
- Une entrée par séance (et par session de travail importante hors séance), la plus récente en bas.
- 3 à 5 lignes : qui a piloté, ce qui a été fait, ce qui a bloqué ou ce qui a été appris,
  la prochaine étape. Pas de roman : c'est un outil de pilotage, pas un rapport.
- Titre d'entrée au format exact « ## S<n> — AAAA-MM-JJ — <sujet> » (date réelle) :
  le pré-contrôle de rendu (make check-m10) compte les entrées datées.
- Liez les PR, issues et ADR (#12, docs/adr/0003-...). Les problèmes non résolus restent
  visibles : c'est précisément ce qui aide l'enseignant à vous débloquer.
- L'entrée d'exemple ci-dessous (date AAAA-MM-JJ) n'est pas comptée ; supprimez-la
  quand vous aurez écrit la vôtre.
-->

**Binôme :** [À compléter : @pseudo-github-1 (Prénom Nom), @pseudo-github-2 (Prénom Nom)]
**Repo :** [À compléter : https://github.com/VOTRE_USER/mlops-cours-2026]
**Dataset :** [À compléter : german-credit (fil rouge) ou nom du dataset validé + lien de l'issue]
**Extensions :** [À compléter au plus tard en fin de S5 : @pseudo-1 → ext/<nom> · @pseudo-2 → ext/<nom>]

## S0 — AAAA-MM-JJ — Exemple d'entrée (à supprimer)

- **Pilote / copilote :** @alice / @bob
- **Fait :** Lab 1 étapes 1 à 5 ; `dvc push` OK ; premier run MLflow dans l'expérience `scoring` (#3).
- **Bloqué / appris :** `dvc push` refusé (identifiants absents de `.dvc/config.local`, corrigé).
- **Prochaine étape :** Bob pilote le Lab 1 étapes 6-8 ; ouvrir l'ADR 0001 (métrique de promotion).

<!-- Vos entrées commencent ici. Modèle :

## S1 — AAAA-MM-JJ — Lab 0 : setup

- **Pilote / copilote :**
- **Fait :**
- **Bloqué / appris :**
- **Prochaine étape :**

-->

## S6 — 2026-12-17 — Lab 6 : CI/CD/CT

- **Pilote / copilote :** Nour / Ghofrane
- **Fait :** tests, CI, manifests Kustomize, Argo CD installé, webhook de dérive et pipeline CT (run KFP réussi, `@champion` v12).
- **Bloqué / appris :** webhook sans jeton valide refusé (401) ; `git push` sans branche refusé.
- **Terminé :** Argo CD, mission, canary et démo automatique en CI locale (`check-m6` 17/17, 1 SKIP).
- **Prochaine étape :** PR, relecture et run de la CI GitHub.

## S7 — 2026-12-21 — Lab 7 : monitoring

- **Pilote / copilote :** Ghofrane / Nour (relecture)
- **Fait :** alertes, drift (2/20), canary (CONTINUE), check-m7 15/15.
- **Bloqué / appris :** Argo CD annulait le canary manuel ; Grafana distroless sans la commande test.
- **Ensuite :** ré-entraînement réussi (champion v17, non déployé).
- **Canary GitOps v17 :** ROLLBACK (PSI 0,364), production remise en 2.1.5.
- **Prochaine étape :** relecture de la PR.
