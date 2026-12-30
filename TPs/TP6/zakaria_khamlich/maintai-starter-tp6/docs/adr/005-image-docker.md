# ADR 005 : modèle monté par volume et exclusions de `.dockerignore`

Date : 09/12/2026 · Auteurs : Khamlich Zakaria (Groupe G9)

## Contexte

MaintAI doit pouvoir tourner sur un autre poste ou sur un serveur sans qu'on ait à installer Python 3.11 ni à préparer un `.venv` à la main. En construisant l'image `maintai:0.4.0`, il faut décider ce qu'on fige à l'intérieur de l'image au `docker build` et ce qu'on laisse dehors avec `.dockerignore` pour le fournir seulement au lancement.

## Options étudiées

### Décision 1 : où placer le modèle (`models/`) ?
1. **Copier le modèle dans l'image (`COPY models ./models`)** : on gagne une image tout-en-un qui démarre sans option `-v`, sans risque d'oublier le dossier du modèle ; mais on perd l'indépendance entre le code et l'entraînement : chaque nouveau run retenu (nouvelles données, nouveau seuil comme au TP5) oblige à reconstruire et redistribuer une image entière de 1,16 Go alors qu'aucune ligne de code n'a changé.
2. **Garder le modèle hors de l'image et le monter par un volume (`-v ./models:/app/models:ro`)** : on gagne la possibilité de remplacer le modèle sans toucher à l'image ni refaire `docker build`, et `:ro` empêche le conteneur de modifier les fichiers ; en contrepartie, un conteneur lancé sans `-v` démarre sans modèle (`model_loaded: false`, erreur 503 sur `/v1/predict`), et il faut que la version de `scikit-learn` dans l'image reste bien alignée avec celle qui a écrit `model.joblib`.

### Décision 2 : que laisser hors du build (`.dockerignore`) ?
1. **Ne rien filtrer (pas de `.dockerignore` complet)** : aucun fichier d'exclusion à maintenir ; mais on risque d'embarquer `.env` (fuite de la clé `MAINTAI_API_KEY` dans une image partageable) et on envoie au démon Docker des centaines de mégaoctets inutiles (`.venv/`, `data/`, `mlflow.db`, `mlruns/`, `.dvc/`, `.git/`), ce qui alourdit et ralentit chaque build.
2. **Filtrer strictement avec `.dockerignore`** : on gagne un contexte de build très léger (quelques kilooctets), un cache Docker stable et l'assurance qu'aucun secret ni fichier local n'entre dans l'image ; en contrepartie, il faut maintenir `.dockerignore` et passer explicitement au lancement ce dont le conteneur a besoin (`--env-file`, volumes).

## Décision

- **Le modèle n'entre pas dans l'image** (même logique que le wheel du TP4) : l'image `maintai:0.4.0` ne contient que `python:3.11-slim`, les bibliothèques de service aux versions figées (`requirements-docker.txt`, avec `scikit-learn==1.8.0`) et le code (`maintai/`, `ui/`). Le modèle est monté en lecture seule au démarrage (`./models:/app/models:ro`).
- **`.dockerignore` exclut tout ce qui est secret, évolutif ou lié au développement** :
  - `.env` : contient `MAINTAI_API_KEY`, qui ne doit jamais entrer dans une image (passé au lancement avec `--env-file .env`) ;
  - `models/` et `data/` : changent au rythme des données et des entraînements sans nouveau code (montés par volumes `:ro`) ;
  - `mlflow.db`, `mlruns/` et `.dvc/` : servent uniquement à suivre les entraînements et versionner les données, pas à servir les prédictions ;
  - `.venv/`, `tests/`, `.git/`, `__pycache__/`, `.pytest_cache/`, `dist/`, `build/`, `*.egg-info/` : fichiers locaux du poste de développement inutiles en production.

## Conséquences

- Facilite : changer de modèle, de jeu de données ou de clé API sans reconstruire l'image ; builds très rapides (~1,6 s quand seul le code change) grâce au cache de `pip install` ; partage de l'image sans risque de divulguer la clé.
- Rend plus difficile : la commande `docker run` demande plusieurs options (port, `--env-file`, `-v`) ; `compose.yaml` règle ce point en centralisant toute la configuration des deux services (`api` et `ui`).
- À surveiller : garder `scikit-learn==1.8.0` aligné entre l'entraînement et `requirements-docker.txt`, vérifier avec `git status` que `.env` et `models/` ne sont jamais commités, et contrôler sur `/health` que `model_loaded` vaut bien `true` après démarrage.
