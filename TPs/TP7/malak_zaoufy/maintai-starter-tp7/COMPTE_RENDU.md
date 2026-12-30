# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** Groupe 9  ·  **Membres :** Malak Zaoufy  ·  **Date :** 16/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TPs/TP7/malak_zaoufy/maintai-starter-tp7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml` (déplacé depuis le starter vers la racine du dépôt Git `application_intelligente`, avec `working-directory: TPs/TP7/malak_zaoufy/maintai-starter-tp7` pour correspondre à l'arborescence du dépôt).

Dernière ligne de `python -m pytest` après la mise en place :

```
============= 9 failed, 41 passed, 4 warnings in 64.99s (0:01:04) =============
```

*(Les 8 échecs attendus du starter — 3 dans `tests/test_ci.py` pour le sprint 1 et 5 dans `tests/test_monitoring.py` pour le sprint 2 — plus `test_workflow_works_in_the_project_folder` avant l'adaptation de `working-directory` de `TP/TP7` vers `TPs/TP7/malak_zaoufy/maintai-starter-tp7`.)*

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: TPs/TP7/malak_zaoufy/maintai-starter-tp7

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TPs/TP7/malak_zaoufy/maintai-starter-tp7/requirements.txt
      - run: pip install -r requirements.txt
      - run: pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: python -m pytest
      - uses: actions/upload-artifact@v6
        with:
          name: maintai-modele
          path: |
            TPs/TP7/malak_zaoufy/maintai-starter-tp7/models/
            TPs/TP7/malak_zaoufy/maintai-starter-tp7/data/sensors.csv

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Le premier run de la CI (après le sprint 1, avant l'implémentation du sprint 2 — `5 failed, 45 passed` en local) :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | https://github.com/ZAKii4/application_intelligente/actions/runs/49915075639 |
| durée | 1 min 15 s (21:57:55Z -> 21:59:10Z) |
| étape en échec | `Run python -m pytest` (étape 9 du job `test`) |
| étapes et job « skipped » | L'étape `Run actions/upload-artifact@v6` (dans le job `test`) et l'ensemble du job `image` (bloqué par `needs: test`) |
| tests en échec (journal de l'étape rouge) | Les 5 tests de `tests/test_monitoring.py` : `test_each_request_is_logged_with_its_status_and_duration`, `test_stats_count_requests_and_server_errors`, `test_each_prediction_is_written_to_the_log`, `test_hotter_machines_drift_on_temperature_only`, `test_drift_command_exit_code` |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

L'onglet **Actions** reste complètement vide (aucun workflow détecté, aucun run déclenché). GitHub ne recherche et n'exécute les fichiers de workflow que dans le dossier `.github/workflows/` situé à la **racine** du dépôt Git. De plus, `tests/test_ci.py` échoue explicitement (`10 failed`) avec un message demandant de déplacer `.github` à la racine.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Une pull request rouge signifie qu'au moins une vérification automatique (`ruff`, génération des données, entraînement, tests `pytest` ou construction Docker) a échoué sur une machine propre. La fusionner casserait la branche `main` pour toute l'équipe, empêcherait de livrer ou publier une version fiable, et ferait perdre la garantie que `main` est toujours dans un état testable et déployable.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
api-1  | 2026-12-16 22:05:59,427 INFO GET /health 200 4.5 ms
api-1  | 2026-12-16 22:05:59,794 INFO POST /v1/predict 401 6.5 ms
api-1  | 2026-12-16 22:06:02,260 INFO POST /v1/predict 200 12.5 ms
```

Réponse de `GET /stats` après vos essais :

```json
{"requests":103,"errors":0,"mean_latency_ms":69.7,"by_status":{"200":102,"401":1}}
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux (50) | `python -m maintai.simulate --key <clé>` | `temperature_c` `0.02` ok · `vibration_mm_s` `0.06` ok · `load_pct` `0.02` ok · `runtime_hours` `0.12` ok (« Pas de dérive. ») | `0` |
| puis plus chauds (+50 à +15 °C, soit 100 cumulés) | `python -m maintai.simulate --key <clé> --hotter 15 --seed 2` | `temperature_c` **`0.76` DÉRIVE** · `vibration_mm_s` `0.03` ok · `load_pct` `0.04` ok · `runtime_hours` `0.13` ok | `1` |

Le run de la CI après le sprint 2 : lien, durée, résultat.

- **Lien** : https://github.com/ZAKii4/application_intelligente/actions/runs/49915413321
- **Durée** : 2 min 40 s (21:59:44Z -> 22:02:24Z)
- **Résultat** : **vert (`success`)** — 50 tests passés (`50 passed` en local également), artefact `maintai-modele` téléversé et job `image` (`docker build -t maintai:ci .`) réussi (publication `ghcr.io` ignorée car ce n'est pas un tag `v*`).

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image » du run tag `v0.5.0`, https://github.com/ZAKii4/application_intelligente/actions/runs/49916800533, 2 min 13 s, vert) :

```
ghcr.io/zakii4/maintai:v0.5.0
```

*(Image `v0.5.1` également publiée via le tag `v0.5.1` : `ghcr.io/zakii4/maintai:v0.5.1`, run https://github.com/ZAKii4/application_intelligente/actions/runs/49917089815, 2 min 42 s, vert.)*

Sur le poste de déploiement isolé (`maintai-prod`, contenant uniquement `compose.yaml`, `.env`, `models/` et `data/sensors.csv` ; membre : Malak Zaoufy), sortie de `docker compose ps` :

```
NAME                 IMAGE                           COMMAND                  SERVICE   CREATED         STATUS          PORTS
maintai-prod-api-1   ghcr.io/zakii4/maintai:v0.5.0   "uvicorn maintai.api…"   api       4 minutes ago   Up 21 seconds   0.0.0.0:8001->8000/tcp, [::]:8001->8000/tcp
maintai-prod-ui-1    ghcr.io/zakii4/maintai:v0.5.0   "python -m streamlit…"   ui        4 minutes ago   Up 18 seconds   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

*(Note : le port hôte `8001` a été utilisé lors du test local pour ne pas perturber un conteneur tiers déjà présent sur `8000` ; `deploy/compose.yaml` dans le dépôt conserve bien `"8000:8000"`.)*

| Essai (via l'IPv4 Wi-Fi `192.168.11.110`, pas l'adresse WSL `172.22.64.1`) | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://192.168.11.110:8001/health` | `200 OK` — `{"status":"ok","model_loaded":true}` |
| l'interface Streamlit | `http://192.168.11.110:8501` | `200 OK` (`/_stcore/health`, interface Streamlit joignable) |
| `simulate --url ... --hotter 15` | `http://192.168.11.110:8001` | `50 relevés envoyés à http://192.168.11.110:8001 : 16 alertes` |

Sortie de `docker compose exec api python -m maintai.drift` sur le poste de déploiement :

```
50 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  1.48   DÉRIVE
  vibration_mm_s   écart  0.06   ok
  load_pct         écart  0.02   ok
  runtime_hours    écart  0.12   ok
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.
```

*(Code de sortie : `1`.)*

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Au sprint 2, `logs/predictions.jsonl` contenait **100 relevés** : les 50 premiers étaient des relevés normaux (+0 °C) et les 50 suivants étaient réchauffés de +15 °C. Le décalage moyen sur l'ensemble du journal était donc dilué de moitié (+7,5 °C, soit environ `0,76` écart-type, avec $\sigma \approx 10\text{ °C}$). Ici, le conteneur de déploiement est parti d'un journal vide et n'a reçu que les **50 relevés chauds (+15 °C)** : la moyenne est entièrement décalée d'environ +15 °C, ce qui produit un écart presque double (`1,48` écart-type).

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` (`/openapi.json`) | Durée (modification `.env` -> réponse API) |
|---|---|---|---|
| version 1 | `ghcr.io/zakii4/maintai:v0.5.0` | `MaintAI API 0.5.0` | `26,3 s` |
| version 2 | `ghcr.io/zakii4/maintai:v0.5.1` | `MaintAI API 0.5.1` | `23,2 s` |
| retour arrière | `ghcr.io/zakii4/maintai:v0.5.0` | `MaintAI API 0.5.0` | `23,4 s` |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

- **Ce qu'il faut** : Docker (Docker Engine / Docker Desktop avec Compose), le fichier `deploy/compose.yaml`, un fichier `.env` créé sur place (`MAINTAI_IMAGE`, `MAINTAI_API_KEY`, `MAINTAI_CORS_ORIGINS`), et l'artefact `maintai-modele` téléchargé depuis la CI (`models/` et `data/sensors.csv`).
- **Ce qui n'y est pas** : ni Python, ni `.venv`, ni Git, ni le code source (`maintai/`, `ui/`, `tests/`), ni `Dockerfile`, ni les outils d'entraînement ou de test (`mlflow`, `dvc`, `pytest`, `ruff`).

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | Sur un PC ou un serveur unique (Docker Compose) + runners GitHub Actions pour la CI | Sur un cluster **Kubernetes** (auto-hébergé sur site ou managé cloud : GKE, EKS, AKS) | Dans le **cloud géré Microsoft Azure** (calcul managé CPU/GPU, stockage Blob) |
| Ce qu'il faut installer ou payer | Gratuit pour petits dépôts ; Docker local + GitHub/GHCR ; tout est configuré dans le dépôt | Coût important en infrastructure et compétences : administrer un cluster Kubernetes + installer Kubeflow | Abonnement cloud Azure facturé à la minute de calcul, au stockage et aux endpoints (pas de serveurs à administrer) |
| Suivi des expériences | MLflow local (`mlflow.db`, `mlruns/`) + DVC pour versionner les données | Kubeflow Experiments / Metadata (ou intégration MLflow sur Kubernetes) | Suivi intégré nativement (Azure ML Studio : runs, métriques, datasets versionnés, Model Registry) |
| Pipeline d'entraînement planifié | Entraînement manuel ou déclenché sur événement/cron simple via GitHub Actions (adapté aux petits jeux de données) | **Kubeflow Pipelines (KFP)** : DAG conteneurisés (`@dsl.component`, `@dsl.pipeline`), planification native, exécution distribuée sur nœuds GPU | **Azure ML Pipelines / Jobs** (`job.yml`, `az ml job create`), planification, clusters auto-scalables à la demande |
| Mise en service du modèle | `docker compose up -d` avec image `ghcr.io` + volume `models/` (un seul hôte, brève coupure au redéploiement) | **KServe** : déploiement sans coupure (canary, rolling update), auto-scaling (scale-to-zero), support GPU | **Managed Online / Batch Endpoints** : déploiement bleu/vert, split de trafic, auto-scaling et authentification gérés |
| Surveillance | Maison et légère : `/health`, `/stats`, `docker compose logs`, `predictions.jsonl` + script `python -m maintai.drift` | Intégration Prometheus/Grafana, journaux centralisés Kubernetes et outils de détection de dérive (Evidently, Alibi Detect) | **Azure Monitor** + **Model Monitoring** intégré (latence, erreurs, data drift et alertes automatiques) |
| Quand ça vaut la complexité | Dès le début : une équipe réduite, un ou quelques modèles légers, budget nul, besoin de simplicité et de maîtrise complète | Beaucoup de modèles, gros volumes/GPU, ré-entraînements planifiés fréquents, plusieurs équipes et besoin de portabilité multi-cloud ou on-premise | Entreprise déjà sur Azure, aucune équipe dédiée à gérer des serveurs/Kubernetes, besoin de passer vite en production avec SLA et gouvernance |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Pour MaintAI aujourd'hui (une petite équipe, un seul modèle tabulaire `scikit-learn` léger entraîné en quelques secondes sur 5 000 relevés, un seul serveur cible), **notre chaîne actuelle (MLflow + DVC + Docker + GitHub Actions/ghcr.io)** est clairement recommandée : elle couvre les garanties essentielles (CI bloquante, reproductibilité, surveillance à trois niveaux, rollback en quelques secondes) sans coût cloud ni complexité Kubernetes. Je changerais d'avis dès que le projet nécessitera des ré-entraînements automatiques fréquents sur de gros volumes/GPU, de la haute disponibilité sans coupure avec montée en charge automatique, ou la gestion simultanée de dizaines de modèles par plusieurs équipes (passage vers **Azure ML** si l'entreprise est déjà sur Azure sans équipe ops Kubernetes, ou **Kubeflow** si elle dispose d'un cluster Kubernetes ou d'une contrainte forte d'hébergement sur site / multi-cloud).

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

Lorsqu'un tag `v*` passe le job `test`, GitHub Actions publie l'image immuable sur `ghcr.io/zakii4/maintai:<tag>` et produit l'artefact `maintai-modele` (`models/` et `data/sensors.csv`), qui sont respectivement téléchargés via `deploy/compose.yaml` et montés en volumes en lecture seule sur un poste ne disposant que de Docker. Le retour arrière s'effectue en quelques secondes sans reconstruction ni accès au code source, simplement en rétablissant l'ancien tag dans `MAINTAI_IMAGE` (`.env`) puis en relançant `docker compose up -d`.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   - **Elle vérifie** tout ce qui est automatisé et exécuté dans `ci.yml` sur une machine Linux neuve : l'installation propre des dépendances (`requirements.txt`, `pip install -e .`), le style et les erreurs statiques (`ruff check`), la génération des données et l'entraînement du modèle, tous les tests unitaires et d'intégration (`pytest`), ainsi que la constructibilité de l'image (`docker build`).
   - **Elle ne vérifie pas** ce qui n'est pas testé : la qualité réelle des données de production (dérive future), la configuration spécifique du serveur cible (`.env`, réseau, pare-feu, montage des volumes), la tenue en charge réelle, ni les bugs ou exigences métiers non couverts par des tests.

2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   Publier à chaque push remplirait le registre d'images intermédiaires non stabilisées et rendrait difficile l'identification des versions validées pour la production. Restreindre la publication aux tags `v*` (après tests verts grâce à `needs: test`) garantit qu'une image publiée correspond à une release explicite, immuable, traçable et validée sur `main`, ce qui rend aussi les retours arrière fiables.

3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   Il vient de `${{ secrets.GITHUB_TOKEN }}`, un jeton temporaire généré automatiquement par GitHub pour chaque exécution du workflow et doté uniquement des droits déclarés dans `permissions:` (`contents: read`, `packages: write`). Aucun mot de passe personnel n'est jamais écrit dans le dépôt Git.

4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   C'est le **niveau 3 (la surveillance du modèle et de ses entrées)** — via le journal `logs/predictions.jsonl` et l'analyse de dérive `python -m maintai.drift` — qui peut détecter que les données reçues ne ressemblent plus aux données d'entraînement. Le niveau 1 (`/health`) vérifie seulement que le service répond et qu'un modèle est chargé, et le niveau 2 (logs HTTP et `/stats`) vérifie seulement les codes retour et les temps de réponse : une API peut répondre `200 OK` très vite tout en produisant des prédictions dégradées.

## 8. Le rendu Git

- Lien du dépôt / rendu : https://github.com/ZAKii4/application_intelligente (dossier `TPs/TP7/malak_zaoufy/maintai-starter-tp7`, workflow `.github/workflows/ci.yml`)
- La CI est verte sur GitHub Actions : **oui** (`main` vert : https://github.com/ZAKii4/application_intelligente/actions/runs/49915413321 ; tag `v0.5.0` vert : https://github.com/ZAKii4/application_intelligente/actions/runs/49916800533 ; tag `v0.5.1` vert : https://github.com/ZAKii4/application_intelligente/actions/runs/49917089815)
- Le tag `tp7` existe sur GitHub : **oui**
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? **non**

## 9. Ce qui reste flou

Rien de bloquant après les manipulations : l'articulation entre CI bloquante (`needs: test`), publication conditionnelle sur tag (`ghcr.io`), séparation entre image et artefact modèle, surveillance à trois niveaux et rollback via `.env` est bien comprise. Un point à approfondir pour des systèmes plus critiques serait la mise en place d'un déploiement sans coupure (rolling update / bleu-vert) et l'automatisation des alertes de dérive.
