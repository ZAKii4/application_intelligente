# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** G9  ·  **Membres :** Khamlich Zakaria  ·  **Date :** 09/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP6.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP6`)

Sortie de `docker run hello-world` (première ligne) et de `docker version` (lignes Client et Server) :

```
Hello from Docker!

Client:
 Version:           29.8.2
 API version:       1.56
 OS/Arch:           darwin/arm64

Server: Docker Desktop 4.95.0 (242831)
 Engine:
  Version:          29.8.2
  API version:      1.56 (minimum version 1.40)
  OS/Arch:          linux/arm64
```

Dernière ligne de `python -m pytest` après la mise en place :

```
5 failed, 33 passed, 4 warnings in 9.12s
```

## 2. Image et conteneur (pendant le premier build)

1. Quelle différence entre une image et un conteneur ?
   Une **image** (`maintai:0.4.0`) est un paquet figé, immuable et en lecture seule construit par `docker build` à partir de la recette du `Dockerfile` (elle embarque Linux, Python 3.11, les bibliothèques figées et le code). Un **conteneur** est une instance en cours d'exécution lancée à partir de cette image par `docker run`, isolée avec ses propres processus, son système de fichiers et son interface réseau. Une même image permet de lancer plusieurs conteneurs distincts (comme `api` et `ui`).
2. Pourquoi `COPY requirements-docker.txt` est-il placé avant `COPY maintai` ?
   Chaque instruction du `Dockerfile` génère une couche mise en cache, et Docker réutilise les couches en cache uniquement jusqu'à la première couche modifiée. Comme les dépendances (`requirements-docker.txt`, dont l'installation par `pip install` est l'étape la plus longue) changent rarement alors que le code (`maintai/`, `ui/`) change fréquemment, copier `requirements-docker.txt` et lancer `RUN pip install` avant `COPY maintai` évite de réinstaller toutes les bibliothèques à chaque modification du code.
3. Pourquoi `requirements-docker.txt` contient-il `scikit-learn==1.8.0` et pas `scikit-learn>=1.5` ?
   L'artefact `models/model.joblib` a été sérialisé avec `joblib` par `scikit-learn==1.8.0` (vu au TP4). Avec `scikit-learn>=1.5`, un futur `docker build` installerait une version plus récente susceptible d'être incompatible à la désérialisation (`InconsistentVersionWarning`, changement interne d'attributs ou d'estimations, voire échec au chargement). Figer `scikit-learn==1.8.0` garantit la compatibilité binaire exacte avec le modèle entraîné.
4. Pourquoi ni `mlflow`, ni `dvc`, ni `pytest` dans l'image ?
   L'image `maintai:0.4.0` est destinée uniquement au **service en production** (exécuter l'API FastAPI et l'interface Streamlit), et non à l'entraînement (`mlflow`), au versionnement des données (`dvc`) ou à l'exécution des tests (`pytest`). Les exclure allège fortement l'image, accélère le `docker build` et réduit la surface d'attaque.

## 3. Sprint 1 : le Dockerfile

Votre `Dockerfile` :

```dockerfile
# Image de MaintAI : le code et ses bibliothèques, sans les données ni le modèle.
# Construire : docker build -t maintai:0.4.0 .

FROM python:3.11-slim

WORKDIR /app

COPY requirements-docker.txt .
RUN pip install --no-cache-dir -r requirements-docker.txt

COPY maintai ./maintai
COPY ui ./ui

ENV MAINTAI_MODELS_DIR=/app/models \
    MAINTAI_DATA_PATH=/app/data/sensors.csv

EXPOSE 8000

CMD ["uvicorn", "maintai.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Build | Durée | Taille de l'image (`docker images`) |
|---|---|---|
| premier build | `56,34 s` | `1.16 GB` (`253 MB` content size) |
| après une modification de `maintai/predict.py` | `1,63 s` | `1.16 GB` (`253 MB` content size) |

Que signifie `CACHED` dans le journal du second build ?

`CACHED` indique que Docker a détecté que ni l'instruction ni les fichiers d'entrée de cette étape (`WORKDIR /app`, `COPY requirements-docker.txt .`, `RUN pip install --no-cache-dir -r requirements-docker.txt`) n'ont changé depuis le build précédent : il réutilise instantanément la couche stockée en cache local sans la réexécuter, et ne reconstruit qu'à partir de `COPY maintai ./maintai`.

## 4. Sprint 1 : lancer un conteneur

Votre commande `docker run` :

```bash
docker run -d --name maintai-api -p 8000:8000 --env-file .env -v "$PWD/models:/app/models:ro" maintai:0.4.0
# (équivalent Windows cmd : docker run -d --name maintai-api -p 8000:8000 --env-file .env -v "%cd%\models:/app/models:ro" maintai:0.4.0)
```

| Essai | Réponse |
|---|---|
| `GET /health` | `HTTP 200` — `{"status":"ok","model_loaded":true}` |
| `POST /v1/predict` sans clé | `HTTP 401` — `{"detail":"Clé API absente ou invalide"}` |
| `POST /v1/predict` avec la clé | `HTTP 200` — `{"failure_probability":0.9475,"alert":true,"threshold":0.3,"model_version":"2026-12-09T15:47:09Z"}` |

**Piège 1.** Sans l'option `-v ...models...`, que répondent `/health` et `/v1/predict` ? Pourquoi ?

Sans l'option `-v`, `GET /health` répond `HTTP 200` avec `{"status":"ok","model_loaded":false}` et `POST /v1/predict` (avec clé valide) répond `HTTP 503` avec `{"detail":"Modèle non chargé : lancez python -m maintai.train puis redémarrez l'API"}`. Cela s'explique par le fait que `models/` est exclu de l'image par `.dockerignore` : sans montage de volume, `/app/models/model.joblib` n'existe pas dans le conteneur, donc `Predictor.load()` lève `FileNotFoundError` au démarrage et l'API passe `model_loaded` à `false`.

**Piège 2.** Avec `--host 127.0.0.1`, que disent `docker logs test` et `http://localhost:8002/health` ? Pourquoi ?

`docker logs test` affiche `INFO: Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)` (le serveur a bien démarré), mais l'appel à `http://localhost:8002/health` depuis le PC échoue avec une réponse vide (`curl: (56) Recv failure: Connection reset by peer`). Dans un conteneur isolé, `127.0.0.1` désigne uniquement la boucle locale interne **de ce conteneur** : `uvicorn` n'écoute pas sur l'interface réseau reliée au pont Docker du PC hôte. Il faut écouter sur `0.0.0.0` (toutes les interfaces du conteneur) pour que la redirection `-p 8002:8000` aboutisse.

## 5. Sprint 2 : Docker Compose

Votre `compose.yaml` :

```yaml
# MaintAI en deux conteneurs : l'API et l'interface Streamlit.
# Lancer : docker compose up --build      Arrêter : docker compose down

services:
  api:
    build: .
    image: maintai:0.4.0
    env_file: .env # MAINTAI_API_KEY, comme au TP2
    ports:
      - "8000:8000"
    volumes:
      - ./models:/app/models:ro # PC:conteneur

  ui:
    image: maintai:0.4.0
    command:
      - python
      - -m
      - streamlit
      - run
      - ui/app.py
      - --server.address=0.0.0.0
      - --server.port=8501
      - --server.headless=true
    environment:
      MAINTAI_API_URL: http://api:8000
    ports:
      - "8501:8501"
    volumes:
      - ./data:/app/data:ro
    depends_on:
      - api
```

Sortie de `docker compose ps` :

```
NAME        IMAGE           COMMAND                  SERVICE   CREATED         STATUS        PORTS
tp6-api-1   maintai:0.4.0   "uvicorn maintai.api…"   api       2 seconds ago   Up 1 second   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
tp6-ui-1    maintai:0.4.0   "python -m streamlit…"   ui        2 seconds ago   Up 1 second   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

Quelle URL affiche la barre latérale de l'interface ? D'où vient-elle ?

La barre latérale affiche `http://api:8000`. Elle provient de la variable d'environnement `MAINTAI_API_URL: http://api:8000` définie dans le service `ui` de `compose.yaml` et lue au démarrage de `ui/app.py` grâce à `os.getenv("MAINTAI_API_URL", "http://localhost:8000")`.

Résultat des deux commandes `docker compose exec ui ...` (avec `api` puis avec `localhost`). Pourquoi la seconde échoue-t-elle ?

```
$ docker compose exec ui python -c "import httpx; print(httpx.get('http://api:8000/health').text)"
{"status":"ok","model_loaded":true}

$ docker compose exec ui python -c "import httpx; print(httpx.get('http://localhost:8000/health').text)"
httpx.ConnectError: [Errno 111] Connection refused
```

Depuis l'intérieur du conteneur `ui`, `localhost` désigne **le conteneur `ui` lui-même**, dans lequel ne tourne que Streamlit sur le port `8501` (rien n'écoute sur le port `8000` de `ui`). Dans le navigateur, `http://localhost:8000` fonctionne car le navigateur s'exécute sur le **PC hôte**, où le port `8000` du conteneur `api` est publié (`- "8000:8000"`). Entre conteneurs sur le réseau virtuel créé par Compose (`tp6_default`), la résolution DNS interne de Docker permet à `ui` de joindre l'API par son nom de service : `http://api:8000`. Quant à `docker compose down`, elle arrête et supprime les conteneurs (`tp6-ui-1`, `tp6-api-1`) ainsi que le réseau `tp6_default`, tout en conservant l'image `maintai:0.4.0` et les fichiers montés sur le PC.

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```
38 passed, 4 warnings in 8.98s
```

## 6. Décision : l'ADR 005

Dans `docs/adr/005-image-docker.md`. Résumez ici votre décision en deux phrases :

Nous avons choisi de n'embarquer dans l'image `maintai:0.4.0` que l'environnement d'exécution (`python:3.11-slim` et `requirements-docker.txt` aux versions figées) ainsi que le code (`maintai/` et `ui/`), en excluant via `.dockerignore` le modèle (`models/`), les données (`data/`), le secret (`.env`) et les outils d'entraînement ou de test (`mlflow.db`, `mlruns/`, `.dvc/`, `.venv/`, `tests/`). Le modèle et les données sont montés au lancement par des volumes en lecture seule (`:ro`) et la clé API est fournie par `--env-file .env`, ce qui découple le cycle de vie du modèle de celui du code et empêche toute fuite de secret dans l'image.

## 7. Questions de compréhension

1. Qu'est-ce qui entre dans l'image, et qu'est-ce qui arrive au lancement ? Donnez le moyen pour chaque élément.
   - **Dans l'image (au `docker build`)** : le système Linux et Python 3.11 (`FROM python:3.11-slim`), les bibliothèques d'exécution figées (`COPY requirements-docker.txt` + `RUN pip install`), le code de l'API et de l'interface (`COPY maintai ./maintai`, `COPY ui ./ui`) et les chemins par défaut (`ENV`).
   - **Au lancement (`docker run` / `docker compose up`)** : le modèle `models/` (volume `-v ./models:/app/models:ro` sur `api`), les données `data/` (volume `-v ./data:/app/data:ro` sur `ui`), le secret `MAINTAI_API_KEY` (`--env-file .env` / `env_file: .env`) et l'adresse réseau de l'API (`environment: MAINTAI_API_URL: http://api:8000`).
2. Pourquoi la clé API n'est-elle jamais dans l'image ?
   Une image Docker a vocation à être poussée sur un registre et partagée ; toutes ses couches et variables `ENV` figées au build sont inspectables par quiconque possède l'image (`docker history`, `docker inspect`, extraction des couches). Injecter la clé au lancement via `--env-file .env` évite d'exposer le secret et permet de faire tourner la même image en développement, en recette et en production avec des clés différentes sans rebuild.
3. Livrer un modèle (TP4, TP5) : qu'est-ce que Docker ajoute à la liste ?
   Aux TP4 et TP5, nous avions le package Python (`.whl`), les dépendances figées (`requirements.txt`), la traçabilité de l'entraînement (`MLflow`) et le versionnement des données (`DVC`), mais l'exécution dépendait encore du système d'exploitation hôte, de l'installation locale de la bonne version de Python et de la création manuelle d'un `.venv`. Docker ajoute **l'isolation et la portabilité complètes de l'environnement d'exécution** (OS Linux + Python 3.11 + bibliothèques système et Python + commande de lancement, orchestrés en multi-conteneurs via Compose), garantissant que MaintAI tourne à l'identique sur tout PC ou serveur.

## 8. Le rendu Git

- Lien de la pull request : à renseigner lors de l'ouverture de la PR `tp6` sur `https://github.com/ZAKii4/application_intelligente/pulls`
- Le tag `tp6` existe sur GitHub : à pousser après fusion de la PR (`git tag tp6 && git push --tags`)
- `git status` avant le commit : `.env`, `models/` ou `data/*.csv` apparaissaient-ils ? **non** (ignorés par `.gitignore`)

## 9. Ce qui reste flou

Le rechargement sans interruption de service (*zero-downtime reload*) d'un nouveau modèle déposé dans le volume `./models` (puisque `Predictor.load` n'est appelé qu'au démarrage d'`uvicorn` dans le `lifespan`), ainsi que la mise en production de `compose.yaml` derrière un reverse-proxy HTTPS avec gestion des secrets serveur.
