# Compte rendu · TP6 : conteneuriser MaintAI (Docker, Docker Compose)

**Groupe :** Groupe 9  ·  **Membres :** Malak Zaoufy  ·  **Date :** 09/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP6.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP6`)

Sortie de `docker run hello-world` (première ligne) et de `docker version` (lignes Client et Server) :

```
Hello from Docker!

Client:
 Version:           29.1.3
 API version:       1.52
 OS/Arch:           windows/amd64
 Context:           desktop-linux

Server: Docker Desktop 4.55.0 (213807)
 Engine:
  Version:          29.1.3
  API version:      1.52 (minimum version 1.44)
  OS/Arch:          linux/amd64
```

Dernière ligne de `python -m pytest` après la mise en place :

```
=============== 5 failed, 33 passed, 4 warnings in 36.38s ================
```

## 2. Image et conteneur (pendant le premier build)

1. Quelle différence entre une image et un conteneur ?
   Une **image** est un paquet figé, en lecture seule, produit par `docker build` à partir du `Dockerfile` (système Linux minimal, Python, bibliothèques figées et code). Un **conteneur** est une instance isolée en cours d'exécution créée à partir de cette image via `docker run` (avec ses propres processus, son réseau et les volumes/variables injectés au lancement).

2. Pourquoi `COPY requirements-docker.txt` est-il placé avant `COPY maintai` ?
   Chaque instruction du `Dockerfile` crée une couche mise en cache. Comme l'installation des bibliothèques (`RUN pip install`) est longue et change rarement alors que le code (`maintai/`, `ui/`) change souvent, copier et installer `requirements-docker.txt` en premier permet à Docker de réutiliser le cache (`CACHED`) lors des builds suivants tant que les dépendances n'ont pas changé.

3. Pourquoi `requirements-docker.txt` contient-il `scikit-learn==1.8.0` et pas `scikit-learn>=1.5` ?
   Le modèle est sérialisé au format `joblib` et dépend strictement de la version exacte de `scikit-learn` utilisée lors de l'entraînement (`1.8.0`). Utiliser `>=1.5` risquerait d'installer une version différente dans l'image et de provoquer des erreurs de chargement ou des prédictions incohérentes.

4. Pourquoi ni `mlflow`, ni `dvc`, ni `pytest` dans l'image ?
   L'image sert uniquement à exécuter l'API et l'interface en production ; on n'y entraîne pas de modèle et on n'y lance pas les tests. Exclure ces outils de développement et de suivi réduit fortement la taille de l'image, le temps de build et la surface d'attaque.

## 3. Sprint 1 : le Dockerfile

Votre `Dockerfile` :

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements-docker.txt .
RUN pip install --no-cache-dir -r requirements-docker.txt

COPY maintai ./maintai
COPY ui ./ui

ENV MAINTAI_MODELS_DIR=/app/models
ENV MAINTAI_DATA_PATH=/app/data/sensors.csv

EXPOSE 8000

CMD ["uvicorn", "maintai.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Build | Durée | Taille de l'image (`docker images`) |
|---|---|---|
| premier build | 148,3 s (dont 96,7 s pour `RUN pip install`) | 1,13 GB (260 MB content size) |
| après une modification du code (cache actif) | 3,9 s (`RUN pip install` : 0,0 s) | 1,13 GB (260 MB content size) |

Que signifie `CACHED` dans le journal du second build ?

`CACHED` indique que Docker a détecté que l'instruction et ses fichiers d'entrée n'ont pas changé depuis le build précédent : il réutilise directement la couche déjà stockée en cache sans la réexécuter (notamment `RUN pip install`), ce qui réduit le build de plusieurs minutes à quelques secondes.

## 4. Sprint 1 : lancer un conteneur

Votre commande `docker run` :

```powershell
docker run -d --name maintai-api -p 8000:8000 --env-file .env -v "${PWD}\models:/app/models:ro" maintai:0.4.0
```

| Essai | Réponse |
|---|---|
| `GET /health` | `200 OK` — `{"status":"ok","model_loaded":true}` |
| `POST /v1/predict` sans clé | `401 Unauthorized` — `{"detail":"Clé API absente ou invalide"}` |
| `POST /v1/predict` avec la clé | `200 OK` — `{"failure_probability": 0.9475, "alert": true, "threshold": 0.3, "model_version": "2026-12-09T15:56:19Z"}` |

**Piège 1.** Sans l'option `-v ...models...`, que répondent `/health` et `/v1/predict` ? Pourquoi ?

`/health` répond `{"status":"ok","model_loaded":false}` et `/v1/predict` renvoie une erreur `503 Service Unavailable` (`"Modèle non chargé : lancez python -m maintai.train puis redémarrez l'API"`). En effet, le dossier `models/` est volontairement exclu de l'image par `.dockerignore` : sans montage de volume `-v`, le dossier `/app/models` n'existe pas dans le conteneur et le modèle `model.joblib` ne peut pas être chargé au démarrage.

**Piège 2.** Avec `--host 127.0.0.1`, que disent `docker logs test` et `http://localhost:8002/health` ? Pourquoi ?

`docker logs test` affiche bien `Uvicorn running on http://127.0.0.1:8000`, mais appeler `http://localhost:8002/health` depuis le PC échoue (connexion fermée / réponse vide). Dans un conteneur, `127.0.0.1` correspond uniquement à l'interface locale interne au conteneur lui-même : les requêtes redirigées depuis le PC par `-p 8002:8000` n'y ont pas accès. Il faut écouter sur toutes les interfaces avec `--host 0.0.0.0`.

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
      [
        "python",
        "-m",
        "streamlit",
        "run",
        "ui/app.py",
        "--server.address=0.0.0.0",
        "--server.port=8501",
        "--server.headless=true",
      ]
    environment:
      - MAINTAI_API_URL=http://api:8000
    ports:
      - "8501:8501"
    volumes:
      - ./data:/app/data:ro
    depends_on:
      - api
```

Sortie de `docker compose ps` :

```
NAME        IMAGE           COMMAND                  SERVICE   CREATED          STATUS                  PORTS
tp6-api-1   maintai:0.4.0   "uvicorn maintai.api…"   api       20 seconds ago   Up Less than a second   0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
tp6-ui-1    maintai:0.4.0   "python -m streamlit…"   ui        19 seconds ago   Up Less than a second   0.0.0.0:8501->8501/tcp, [::]:8501->8501/tcp
```

Quelle URL affiche la barre latérale de l'interface ? D'où vient-elle ?

La barre latérale affiche **`http://api:8000`**. Elle provient de la variable d'environnement `MAINTAI_API_URL=http://api:8000` définie dans `compose.yaml` pour le service `ui`, puis lue dans `ui/app.py` via `os.getenv("MAINTAI_API_URL", "http://localhost:8000")`.

Résultat des deux commandes `docker compose exec ui ...` (avec `api` puis avec `localhost`). Pourquoi la seconde échoue-t-elle ?

```
> docker compose exec ui python -c "import httpx; print(httpx.get('http://api:8000/health').text)"
{"status":"ok","model_loaded":true}

> docker compose exec ui python -c "import httpx; print(httpx.get('http://localhost:8000/health').text)"
httpx.ConnectError: [Errno 111] Connection refused
```

La seconde commande échoue parce que chaque conteneur dispose de son propre réseau isolé : dans le conteneur `ui`, `localhost` désigne le conteneur `ui` lui-même (où seule l'interface Streamlit écoute sur le port `8501`, pas l'API sur `8000`). Dans le navigateur du PC, `http://localhost:8000` fonctionne uniquement grâce à la publication de port `8000:8000` de Docker vers l'hôte. Entre conteneurs sur le réseau créé par Compose (`tp6_default`), les services se joignent par leur nom de service (`http://api:8000`).

Dernière ligne de `python -m pytest` à la fin du sprint 2 :

```
38 passed, 4 warnings in 45.38s
```

## 6. Décision : l'ADR 005

Dans `docs/adr/005-image-docker.md`. Résumez ici votre décision en deux phrases :

Le modèle entraîné n'est pas copié dans l'image Docker mais monté au lancement via un volume en lecture seule (`./models:/app/models:ro`), afin de découpler le cycle de vie du modèle de celui du code et d'éviter de reconstruire l'image à chaque ré-entraînement. Le fichier `.dockerignore` exclut les secrets (`.env`), les données et modèles (`data/`, `models/`) ainsi que les outils locaux/ML (`.venv/`, `mlflow.db`, `mlruns/`, `.dvc/`, `tests/`) pour garantir une image sécurisée, légère et rapide à construire.

## 7. Questions de compréhension

1. Qu'est-ce qui entre dans l'image, et qu'est-ce qui arrive au lancement ? Donnez le moyen pour chaque élément.
   - **Dans l'image (`docker build` via le `Dockerfile`)** : Linux + Python 3.11 (`FROM python:3.11-slim`), les bibliothèques figées de `requirements-docker.txt` (`COPY` + `RUN pip install`), le code source `maintai/` et `ui/` (`COPY`), les chemins par défaut (`ENV`), et la commande de démarrage (`CMD`).
   - **Au lancement (`docker run` ou `compose.yaml`)** : le modèle entraîné (`models/` via `-v` / `volumes: ...:ro`), les données (`data/` via `volumes: ...:ro`), la clé secrète `MAINTAI_API_KEY` (`.env` via `--env-file .env` / `env_file: .env`), l'URL inter-services (`MAINTAI_API_URL` via `environment:`), et les ports exposés sur le PC (`-p` / `ports:`).

2. Pourquoi la clé API n'est-elle jamais dans l'image ?
   Une image Docker est faite pour être partagée ou stockée dans un registre : y intégrer `.env` exposerait le secret à toute personne ayant accès à l'image (et dans son historique de couches). De plus, injecter la clé au lancement permet de changer ou faire tourner le secret selon l'environnement (dev, test, prod) sans reconstruire l'image.

3. Livrer un modèle (TP4, TP5) : qu'est-ce que Docker ajoute à la liste ?
   Après avoir empaqueté le code en wheel installable (TP4) et versionné/suivi les données, expériences et modèles avec DVC et MLflow (TP5), Docker ajoute l'emballage complet et reproductible de l'**environnement d'exécution** (système d'exploitation, version exacte de Python et dépendances figées) ainsi que l'**orchestration multi-services** (API + interface sur un même réseau avec Docker Compose), permettant de faire tourner MaintAI à l'identique sur n'importe quelle machine ou serveur sans préparer de `.venv`.

## 8. Le rendu Git

- Lien de la pull request : rendu poussé sur `main` (`https://github.com/ZAKii4/application_intelligente`, dossier `TPs/TP6/malak_zaoufy/maintai-starter-tp6`)
- Le tag `tp6` existe sur GitHub : oui
- `git status` avant le commit : `.env`, `models/` ou `data/*.csv` apparaissaient-ils ? non

## 9. Ce qui reste flou

Rien de particulier après les manipulations : la distinction entre image, conteneur, volumes montés au lancement et résolution DNS par nom de service dans Docker Compose est claire.
