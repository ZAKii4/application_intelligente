# ADR 006 : Déploiement par registre d'images (ghcr.io), artefact CI et retour arrière par tag

Date : 16/12/2026 · Auteurs : Malak Zaoufy

## Contexte

MaintAI doit pouvoir être déployé sur une machine de production disposant uniquement de Docker (ni Python, ni code source, ni environnement virtuel), avec la garantie que seule une version testée est mise en service et qu'un retour arrière vers la version précédente est réalisable en moins d'une minute. L'image Docker contenant le code et ses dépendances doit donc être livrée séparément du modèle entraîné et des secrets.

## Options étudiées

1. **Cloner le dépôt Git et reconstruire l'image (`docker compose up --build`) sur le PC de déploiement** :
   - *Avantages* : pas besoin de registre d'images ni de téléchargement d'artefact séparé.
   - *Inconvénients* : impose Git, le code source et parfois Python sur la machine cible ; chaque déploiement et chaque retour arrière reconstruit l'image (lent et fragile si une dépendance externe bouge) ; rien ne garantit que le commit déployé a passé la CI.
2. **Embarquer le modèle dans l'image publiée sur `ghcr.io`** :
   - *Avantages* : un seul objet à télécharger sur la machine de déploiement.
   - *Inconvénients* : contredit l'ADR 005 (couplage fort entre cycle de vie du code et du modèle), alourdit l'image et oblige à republier une image complète à chaque ré-entraînement.
3. **Publier l'image testée sur `ghcr.io` via un tag `v*`, livrer le modèle par l'artefact CI `maintai-modele`, et piloter la version via `.env` (`deploy/compose.yaml`)** :
   - *Avantages* : la machine cible n'a besoin que de Docker, `deploy/compose.yaml`, `.env` et l'artefact (`models/`, `data/sensors.csv`) ; seule une version dont le job `test` est vert (`needs: test`) et taguée `v*` est publiée ; le retour arrière consiste uniquement à modifier `MAINTAI_IMAGE` dans `.env` puis relancer `docker compose up -d` (quelques secondes).
   - *Inconvénients* : transfert manuel de l'artefact `maintai-modele` et création manuelle du `.env` sur la machine cible ; nécessite de garder cohérents le tag d'image et les versions de bibliothèques ayant sérialisé le modèle (`scikit-learn==1.8.0`).

## Décision

Nous retenons **l'option 3** :

1. **Arrivée de l'image** : lors d'un tag Git `v*` (ex. `v0.5.0`, `v0.5.1`), GitHub Actions exécute d'abord le job `test` (`ruff`, génération des données, entraînement, `pytest`), puis le job `image` (`needs: test`) construit l'image et la publie sur GitHub Container Registry (`ghcr.io/zakii4/maintai:<tag>`) à l'aide du jeton temporaire `GITHUB_TOKEN`. Sur la machine de déploiement, `deploy/compose.yaml` télécharge l'image désignée par `MAINTAI_IMAGE` dans `.env` (sans directive `build:`).
2. **Arrivée du modèle et des données de référence** : le même run CI téléverse l'artefact `maintai-modele` (`models/` et `data/sensors.csv`). Il est dézippé à côté de `compose.yaml` et monté en lecture seule (`./models:/app/models:ro`, `./data:/app/data:ro`), tandis que `./logs:/app/logs` stocke le journal des prédictions (`predictions.jsonl`) pour le contrôle de dérive (`maintai.drift`).
3. **Retour arrière** : pour revenir à une version antérieure, il suffit de remplacer la ligne `MAINTAI_IMAGE=ghcr.io/zakii4/maintai:v0.5.1` par `MAINTAI_IMAGE=ghcr.io/zakii4/maintai:v0.5.0` dans `.env` et d'exécuter `docker compose up -d`. Docker recrée uniquement les conteneurs sur l'image précédente déjà taguée et immuable, sans toucher au code ni reconstruire.

## Conséquences

- **Ce que ce choix facilite** : déploiement reproductible sur un poste nu (Docker seul), traçabilité complète (un tag `v*` = un commit testé = une image + un artefact modèle), changement de version et rollback en quelques secondes, surveillance prête à l'emploi (`/health`, `/stats`, logs Docker, `maintai.drift`).
- **Ce que ce choix coûte** :
  - *Manipulation manuelle* : l'opérateur doit encore télécharger/dézipper l'artefact `maintai-modele`, éditer `.env` et lancer `docker compose up -d` (pas de déploiement continu automatisé CD ni d'auto-scaling).
  - *Visibilité et gouvernance du registre* : pour éviter de stocker un Personal Access Token sur la machine cible, le paquet GHCR doit être rendu public (ou alors il faut gérer un `docker login` dédié en production privée).
  - *Couplage de compatibilité et coupure brève* : `docker compose up -d` provoque une brève interruption pendant la recréation des conteneurs (pas de déploiement bleu/vert ou rolling update comme sous Kubernetes), et une montée de version changeant `scikit-learn` ou le contrat d'entrée du modèle impose de déployer conjointement un nouvel artefact `maintai-modele`.
- **À surveiller** : la disponibilité du service (`/health`), les erreurs serveur et la latence (`/stats` et `docker compose logs api`), ainsi que la dérive des données reçues (`docker compose exec api python -m maintai.drift`).
