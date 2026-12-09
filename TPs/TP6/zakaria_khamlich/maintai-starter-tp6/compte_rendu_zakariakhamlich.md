# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** G9  ·  **Membres :** Khamlich Zakaria  ·  **Date :** 09/12/2026

> Environnement : macOS (Apple Silicon), Python 3.11.14, Docker Desktop 4.95.0.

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

Les 5 échecs viennent tous de `tests/test_docker.py` (les fichiers Docker et `ui/app.py` ne sont pas encore complétés). Les 33 tests des TP précédents passent toujours.

## 2. Image et conteneur (pendant le premier build)

1. Quelle différence entre une image et un conteneur ?
   Une **image** (`maintai:0.4.0`), c'est le paquet figé produit par `docker build` à partir du `Dockerfile` : il contient Linux, Python 3.11, les bibliothèques et le code, mais il ne tourne pas. Un **conteneur**, c'est une instance en marche lancée depuis cette image avec `docker run`, isolée avec ses propres processus et son propre réseau. À partir d'une seule image, on peut lancer plusieurs conteneurs (par exemple un pour l'API et un autre pour Streamlit).

2. Pourquoi `COPY requirements-docker.txt` est-il placé avant `COPY maintai` ?
   Chaque instruction du `Dockerfile` crée une couche mise en cache, et Docker réutilise ce cache jusqu'à la première couche qui change (toutes les suivantes sont alors reconstruites). Les bibliothèques changent rarement mais sont longues à installer (~36 s), alors que le code dans `maintai/` bouge souvent : installer `requirements-docker.txt` avant de copier le code évite de relancer `pip install` à chaque modification d'un fichier Python.

3. Pourquoi `requirements-docker.txt` contient-il `scikit-learn==1.8.0` et pas `scikit-learn>=1.5` ?
   Le fichier `model.joblib` a été entraîné et sauvegardé avec `scikit-learn 1.8.0`. Au TP4, on avait justement vu qu'en le rechargeant dans un environnement neuf qui avait installé `1.9.1`, on obtenait des `InconsistentVersionWarning` (avec le risque que le modèle ne se charge plus ou prédise différemment). Figer `==1.8.0` garantit que l'image utilise exactement la même version que l'entraînement.

4. Pourquoi ni `mlflow`, ni `dvc`, ni `pytest` dans l'image ?
   Dans le conteneur, on ne fait ni entraînement, ni suivi de runs (`mlflow`), ni versionnement des données (`dvc`), ni exécution des tests (`pytest`) : l'image sert uniquement à faire tourner l'API et l'interface. Ne pas les installer garde une image bien plus légère et raccourcit le build.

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
| premier build | `56,34 s` | `1.16 GB` |
| après une modification de `maintai/predict.py` | `1,63 s` | `1.16 GB` |

Que signifie `CACHED` dans le journal du second build ?

`CACHED` veut dire que Docker n'a pas refait l'étape : comme ni le `Dockerfile` sur ces lignes ni `requirements-docker.txt` n'ont changé depuis le premier build, il réutilise directement les couches déjà construites (notamment le `pip install`). Il ne reprend le travail qu'à partir de `COPY maintai ./maintai`, ce qui fait tomber le build de 56 s à moins de 2 s.

## 4. Sprint 1 : lancer un conteneur

Votre commande `docker run` :

```bash
docker run -d --name maintai-api -p 8000:8000 --env-file .env -v "$PWD/models:/app/models:ro" maintai:0.4.0
```

*(Sous macOS j'utilise `"$PWD/models:/app/models:ro"`, l'équivalent de `"%cd%\models:/app/models:ro"` sous Windows.)*

| Essai | Réponse |
|---|---|
| `GET /health` | `200` — `{"status":"ok","model_loaded":true}` |
| `POST /v1/predict` sans clé | `401` — `{"detail":"Clé API absente ou invalide"}` |
| `POST /v1/predict` avec la clé | `200` — `{"failure_probability":0.9475,"alert":true,"threshold":0.3,"model_version":"2026-12-09T15:47:09Z"}` |

Remarque : en testant d'abord `curl` avec `@releve.json`, j'ai eu une `422` parce que ce fichier de test contient `temperature_c: 500` (> 150). Avec un relevé valide comme celui par défaut (`72 °C, 6 mm/s, 85 %, 15000 h`), on obtient bien `200` et une probabilité de `0.9475`.

**Piège 1.** Sans l'option `-v ...models...`, que répondent `/health` et `/v1/predict` ? Pourquoi ?

`/health` répond `200` mais avec `{"status":"ok","model_loaded":false}`, et `/v1/predict` (même avec la bonne clé) renvoie `503` : `{"detail":"Modèle non chargé : lancez python -m maintai.train puis redémarrez l'API"}`. Comme `models/` est exclu par `.dockerignore`, l'image ne contient pas `model.joblib` : sans le volume `-v`, le dossier `/app/models` est absent dans le conteneur, le chargement échoue au démarrage et l'API tourne sans modèle.

**Piège 2.** Avec `--host 127.0.0.1`, que disent `docker logs test` et `http://localhost:8002/health` ? Pourquoi ?

`docker logs test` affiche `INFO: Uvicorn running on http://127.0.0.1:8000` : uvicorn a bien démarré dans le conteneur. Pourtant, `http://localhost:8002/health` depuis le Mac échoue (`curl: (56) Recv failure: Connection reset by peer`, réponse vide). Dans un conteneur, `127.0.0.1` désigne uniquement le conteneur lui-même : uvicorn n'écoute pas sur l'interface réseau reliée au Mac, donc le port publié `-p 8002:8000` ne peut pas l'atteindre. Il faut `--host 0.0.0.0` pour écouter sur toutes les interfaces du conteneur.

## 5. Sprint 2 : Docker Compose

Votre `compose.yaml` :

```yaml
services:
  api:
    build: .
    image: maintai:0.4.0
    env_file: .env
    ports:
      - "8000:8000"
    volumes:
      - ./models:/app/models:ro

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

*(On garde bien `python -m streamlit` dans `command`, sinon `sys.path` ne contient que `ui/` et l'erreur `No module named 'maintai'` vue au TP3 revient.)*

Sortie de `docker compose ps` :

```
NAME        IMAGE           COMMAND                  SERVICE   CREATED         STATUS        PORTS
tp6-api-1   maintai:0.4.0   "uvicorn maintai.api…"   api       2 seconds ago   Up 1 second   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
tp6-ui-1    maintai:0.4.0   "python -m streamlit…"   ui        2 seconds ago   Up 1 second   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

Quelle URL affiche la barre latérale de l'interface ? D'où vient-elle ?

La barre latérale affiche directement `http://api:8000` (au lieu de `http://localhost:8000`). Elle vient de la variable d'environnement `MAINTAI_API_URL: http://api:8000` passée au service `ui` dans `compose.yaml` et lue dans `ui/app.py` via `os.getenv("MAINTAI_API_URL", "http://localhost:8000")` — cela règle d'ailleurs la limite qu'on avait notée à la fin du TP3 où l'URL était encore codée en dur sur `localhost`.

Résultat des deux commandes `docker compose exec ui ...` (avec `api` puis avec `localhost`). Pourquoi la seconde échoue-t-elle ?

```
$ docker compose exec ui python -c "import httpx; print(httpx.get('http://api:8000/health').text)"
{"status":"ok","model_loaded":true}

$ docker compose exec ui python -c "import httpx; print(httpx.get('http://localhost:8000/health').text)"
httpx.ConnectError: [Errno 111] Connection refused
```

La première marche parce que Compose met `api` et `ui` sur un même réseau (`tp6_default`) où chaque service est joignable par son nom (`api`). La seconde échoue avec `Connection refused` parce que la commande s'exécute **dans le conteneur `ui`** : pour `ui`, `localhost` c'est lui-même, et rien ne tourne sur son port `8000` (il ne fait tourner que Streamlit sur `8501`). Dans le navigateur, `http://localhost:8000` fonctionne parce que le navigateur tourne sur le Mac, sur lequel le port `8000` du conteneur `api` est publié.

Enfin, `docker compose down` arrête et supprime les deux conteneurs (`tp6-ui-1`, `tp6-api-1`) ainsi que le réseau `tp6_default`, mais conserve l'image `maintai:0.4.0` et nos fichiers sur le disque.

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```
======================== 38 passed, 4 warnings in 8.90s ========================
```

## 6. Décision : l'ADR 005

Dans `docs/adr/005-image-docker.md`. Résumez ici votre décision en deux phrases :

On ne met dans l'image `maintai:0.4.0` que le code (`maintai/`, `ui/`) et les bibliothèques d'exécution aux versions figées, tandis que `.dockerignore` laisse dehors le modèle (`models/`), les données (`data/`), le secret (`.env`) et tout l'outillage local (`mlflow.db`, `mlruns/`, `.dvc/`, `.venv/`, `tests/`). Le modèle et les données arrivent au lancement par des volumes en lecture seule (`:ro`) et la clé par `--env-file .env`, ce qui permet de changer de modèle ou de clé sans refaire `docker build` et sans jamais mettre de secret dans l'image.

## 7. Questions de compréhension

1. Qu'est-ce qui entre dans l'image, et qu'est-ce qui arrive au lancement ? Donnez le moyen pour chaque élément.
   - **Dans l'image (au `docker build`, via le `Dockerfile`)** : Linux + Python 3.11 (`FROM python:3.11-slim`), les bibliothèques figées (`COPY requirements-docker.txt` puis `RUN pip install`) et le code de l'application (`COPY maintai` et `COPY ui`).
   - **Au lancement (`docker run` ou `compose.yaml`)** : le modèle avec un volume (`-v ./models:/app/models:ro`), les données pour l'interface avec un volume (`-v ./data:/app/data:ro`), la clé API avec `--env-file .env` (`env_file: .env`) et l'adresse de l'API avec une variable d'environnement (`MAINTAI_API_URL=http://api:8000`).

2. Pourquoi la clé API n'est-elle jamais dans l'image ?
   Une image Docker est faite pour être partagée (collègues, serveur, registre), et n'importe qui disposant de l'image peut inspecter ses couches et ses variables `ENV`. Si la clé ou `.env` entrait dedans, le secret fuiterait immédiatement, et il faudrait reconstruire l'image à chaque changement de clé.

3. Livrer un modèle (TP4, TP5) : qu'est-ce que Docker ajoute à la liste ?
   Aux TP4 et TP5, on savait livrer le code (Git / wheel), les données (DVC), le modèle et la liste des versions exactes (MLflow / `requirements.txt`), mais il fallait encore préparer chaque machine à la main : installer la bonne version de Python, créer le `.venv`, installer les paquets et lancer deux terminaux. Docker emballe directement le système Linux, Python 3.11, les bibliothèques déjà installées et le code, et Compose démarre l'API et l'interface ensemble sur leur réseau de la même manière sur n'importe quel PC ou serveur.

## 8. Le rendu Git

- Architecture du dépôt respectée : `TPs/TP6/zakaria_khamlich/maintai-starter-tp6`, comme pour les TP2 et TP3
- Lien de la pull request : https://github.com/ZAKii4/application_intelligente/pull/4
- Le tag `tp6` existe sur GitHub : **oui**
- `git status` avant le commit : `.env`, `models/` ou `data/*.csv` apparaissaient-ils ? **non** (ignorés par `.gitignore`)

## 9. Ce qui reste flou

Si on réentraîne le modèle et qu'on remplace `model.joblib` dans `./models` pendant que les conteneurs tournent, l'API garde l'ancien modèle en mémoire puisqu'il n'est chargé qu'une fois au démarrage : il reste à voir comment mettre à jour le modèle sans couper l'API. Même question pour un déploiement sur un vrai serveur distant (mettre du HTTPS devant les ports 8000/8501 et passer les secrets autrement qu'en copiant `.env` à la main).
