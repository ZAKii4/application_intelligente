# 6. Déploiement par image Docker versionnée

- Statut : accepté
- Date : 2026-12-30

## Contexte

MaintAI doit être déployé sur un PC qui ne dispose ni du code source ni de
Python. La version en service doit être reproductible, testée et remplaçable
rapidement.

## Décision

Le workflow GitHub Actions construit l'image Docker à partir du code testé,
puis publie une image `ghcr.io/<propriétaire>/maintai:<tag>` uniquement pour
les tags `v*`. Le modèle produit par le même run est distribué séparément
comme artefact `maintai-modele` et placé dans `models/` à côté du fichier
`compose.yaml` du PC de déploiement.

Sur le PC de déploiement, `compose.yaml` télécharge l'image désignée par
`MAINTAI_IMAGE` dans `.env`; il monte `models/` en lecture seule et charge
la clé API depuis `.env`. Pour revenir à une version précédente, il suffit
de remettre le tag précédent dans `MAINTAI_IMAGE` puis de relancer
`docker compose up -d`.

## Conséquences

Cette chaîne est simple à comprendre et permet un rollback en quelques
secondes, sans réinstaller Python ni reconstruire le projet. Elle suppose
cependant une publication correcte sur ghcr.io, un réseau autorisant le
téléchargement de l'image, un stockage fiable des artefacts de modèle et
une maintenance humaine des tags et des versions. Les images et les
artefacts doivent rester associés au même run pour garantir que le modèle
déployé correspond exactement au code testé.
