# ADR 005 : Contenu de l'image Docker et exclusions (.dockerignore)

Date : 09/12/2026 · Auteurs : Malak Zaoufy

## Contexte

MaintAI doit pouvoir être déployé de façon reproductible sur n'importe quel poste ou serveur disposant de Docker, sans préparation manuelle d'un `.venv`. Deux décisions d'architecture structurent la construction de l'image `maintai:0.4.0` : la manière de fournir le modèle entraîné (`models/`) au conteneur, et la liste des fichiers exclus du contexte de build via `.dockerignore`.

## Options étudiées

### 1. Placement du modèle entraîné (`models/`)
1. **Inclure le modèle dans l'image (`COPY models ./models`)** :
   - *Ce qu'on gagne* : une image autonome contenant tout ce qu'il faut pour démarrer, sans avoir à configurer de volume `-v` au lancement.
   - *Ce qu'on perd* : l'image est plus lourde et doit être reconstruite et redistribuée à chaque ré-entraînement du modèle, même si le code de l'application n'a pas changé.
2. **Monter le modèle au lancement via un volume en lecture seule (`./models:/app/models:ro`)** :
   - *Ce qu'on gagne* : séparation du cycle de vie du code et de celui du modèle (MLOps), image plus légère et réutilisable, mise à jour du modèle sans reconstruire l'image.
   - *Ce qu'on perd* : le démarrage dépend d'un montage externe (un oubli de `-v` entraîne `"model_loaded": false` et une erreur `503` sur `/v1/predict`) ; il faut également maintenir la compatibilité exacte de version entre l'entraînement et l'image (`scikit-learn==1.8.0`).

### 2. Exclusions du contexte de build (`.dockerignore`)
1. **Ne pas filtrer (ou filtrer minimalement) le contexte envoyé à Docker** :
   - *Ce qu'on gagne* : moins de fichiers de configuration à maintenir.
   - *Ce qu'on perd* : risque majeur d'exposer le secret `.env` dans une image partageable, image inutilement volumineuse (`.venv/`, `data/`, `models/`, `mlflow.db`, `mlruns/`, `.dvc/`, `.git/`, `tests/`), transferts de contexte plus lents et invalidations inutiles du cache Docker.
2. **Exclure explicitement les secrets, données, modèles et outils locaux/ML dans `.dockerignore`** :
   - *Ce qu'on gagne* : aucun secret ne peut entrer dans l'image, contexte de build léger et rapide, cache Docker préservé.
   - *Ce qu'on perd* : nécessité de maintenir `.dockerignore` à jour lorsque le projet évolue, et obligation d'injecter au lancement les éléments exclus nécessaires en exécution (`.env` via `--env-file` / `env_file`, `models/` et `data/` via volumes `:ro`).

## Décision

1. **Le modèle reste hors de l'image** et arrive au lancement via un volume en lecture seule (`./models:/app/models:ro` dans `compose.yaml` ou `-v` avec `docker run`), car les modèles évoluent indépendamment du code.
2. **`.dockerignore` laisse dehors** :
   - le secret **`.env`** (jamais dans une image partageable ; injecté au lancement par `env_file: .env`) ;
   - les données et le modèle (**`data/`**, **`models/`**), fournis par volumes en lecture seule ;
   - le suivi et le versionnement ML (**`mlflow.db`**, **`mlruns/`**, **`.dvc/`**), inutiles pour servir l'API et l'interface ;
   - l'environnement local, les tests et les caches (**`.venv/`**, **`tests/`**, **`.git/`**, **`__pycache__/`**, **`.pytest_cache/`**, **`.ruff_cache/`**, **`dist/`**, **`build/`**, **`*.egg-info/`**).

## Conséquences

- **Facilité** : l'image `maintai:0.4.0` est légère, sécurisée (sans secret) et ne change que lorsque le code ou les dépendances changent ; le modèle et la clé API peuvent être mis à jour sans rebuild.
- **Rendu plus exigeant** : le déploiement repose sur la bonne configuration au lancement (volumes `models/` et `data/`, fichier `.env`), ce qui est fiabilisé par `compose.yaml`.
- **À surveiller** : la cohérence entre la version de `scikit-learn` utilisée à l'entraînement et celle figée dans `requirements-docker.txt` (`scikit-learn==1.8.0`), ainsi que la mise à jour de `.dockerignore` en cas d'ajout de nouveaux fichiers sensibles ou volumineux.
