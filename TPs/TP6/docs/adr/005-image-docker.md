# ADR 005 : périmètre de l'image Docker de MaintAI (modèle en volume et exclusions `.dockerignore`)

Date : 09/12/2026 · Auteurs : Khamlich Zakaria (Groupe G9)

## Contexte

MaintAI doit pouvoir s'exécuter de manière identique sur n'importe quel poste ou serveur disposant de Docker, sans préparation manuelle d'un `.venv`. Lors de la construction de l'image `maintai:0.4.0`, nous devons trancher ce qui est figé dans l'image au `docker build` et ce qui reste hors de l'image, exclu par `.dockerignore` puis fourni au lancement (`docker run` / `docker compose up`).

## Options étudiées

### 1. Livraison du modèle entraîné (`models/`)

1. **Option A — Intégrer le modèle dans l'image (`COPY models ./models`)** :
   - *Ce que l'on gagne* : un artefact unique et autosuffisant qui démarre sans option `-v`, avec l'assurance que le fichier `model.joblib` est toujours présent dans le conteneur.
   - *Ce que l'on perd* : chaque ré-entraînement (nouvelles données, ajustement du seuil d'alerte ou des hyperparamètres vu au TP5) impose de reconstruire et redistribuer une image complète (~1,16 Go) alors que ni le code ni les bibliothèques n'ont changé.
2. **Option B — Exclure le modèle de l'image et le monter par un volume en lecture seule (`-v ./models:/app/models:ro`)** :
   - *Ce que l'on gagne* : découplage propre entre le cycle de vie du code (versionné dans l'image) et celui du modèle/des données (MLOps) ; possibilité de remplacer le modèle sans `docker build` ; protection de l'artefact grâce au montage en lecture seule (`:ro`).
   - *Ce que l'on perd* : le conteneur dépend d'un volume externe au démarrage (si `-v` est omis, `/health` renvoie `"model_loaded": false` et `/v1/predict` échoue en `503`), et il faut veiller à ce que la version de `scikit-learn` dans l'image reste identique à celle ayant produit `model.joblib`.

### 2. Filtrage du contexte de build (`.dockerignore`)

1. **Option A — Contexte de build non filtré (pas de `.dockerignore` strict)** :
   - *Ce que l'on gagne* : aucun fichier d'exclusion à maintenir ; tout le répertoire de travail est disponible lors du build.
   - *Ce que l'on perd* : risque majeur de fuite de secrets si `.env` (`MAINTAI_API_KEY`) est copié dans une couche de l'image ; envoi au démon Docker de centaines de mégaoctets inutiles (`.venv/`, `mlruns/`, `mlflow.db`, `.dvc/`, `data/`, `.git/`) qui ralentissent le build, alourdissent l'image et invalident inutilement le cache des couches.
2. **Option B — Exclure strictement via `.dockerignore` les secrets, données, modèles et outils de développement** :
   - *Ce que l'on gagne* : sécurité (aucun secret dans l'image), contexte de build minimal et rapide, couches reproductibles et cache Docker préservé.
   - *Ce que l'on perd* : nécessité de maintenir `.dockerignore` à jour et de passer explicitement la configuration et les artefacts au lancement (`--env-file`, `-v`).

## Décision

Nous retenons l'**Option B** pour le modèle comme pour `.dockerignore` (dans la continuité du wheel Python du TP4 qui emballait le code sans le modèle) :

- **Dans l'image (`maintai:0.4.0`)** : uniquement `python:3.11-slim`, les dépendances d'exécution figées de `requirements-docker.txt` (notamment `scikit-learn==1.8.0`, sans `mlflow`, `dvc` ni `pytest`) et le code applicatif (`maintai/` et `ui/`).
- **Laissé dehors par `.dockerignore` et pourquoi** :
  - `.env` : contient le secret `MAINTAI_API_KEY`, qui ne doit jamais figurer dans une image partageable (fourni au lancement via `--env-file .env` / `env_file: .env`).
  - `models/` et `data/` : artefacts MLOps volumineux qui évoluent sans modification du code (fournis au lancement par des volumes en lecture seule `./models:/app/models:ro` pour `api` et `./data:/app/data:ro` pour `ui`).
  - `mlflow.db`, `mlruns/` et `.dvc/` : base de suivi d'expériences et cache DVC servant uniquement à l'entraînement et au versionnement des données, inutiles pour servir l'API ou l'interface.
  - `.venv/`, `__pycache__/`, `.pytest_cache/`, `.ruff_cache/`, `tests/`, `.git/`, `dist/`, `build/`, `*.egg-info/` : environnement virtuel local de l'hôte, caches, tests et fichiers Git qui gonfleraient le contexte de build ou entreraient en conflit avec l'environnement Linux du conteneur.

## Conséquences

- **Ce que cela facilite** : mise à jour du modèle ou des données sans reconstruire l'image ; builds incrémentaux très rapides (~1 s) lorsque seul le code change grâce au cache de la couche `pip install` ; partage sécurisé de l'image sans exposition de la clé API.
- **Ce que cela rend plus exigeant** : le lancement requiert plusieurs paramètres (ports, `env_file`, volumes), ce que nous fiabilisons en les déclarant dans `compose.yaml`.
- **Points à surveiller** : maintenir l'alignement strict de `scikit-learn==1.8.0` entre l'environnement d'entraînement et `requirements-docker.txt`, et vérifier au déploiement que `/health` retourne bien `"model_loaded": true`.
