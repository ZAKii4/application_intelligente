# Fiche du modèle : MaintAI, prédiction de panne

Version : 1.0.0 · Date : 30/12/2026 · Équipe : Groupe 9 (Malak Zaoufy)

## Ce que fait le modèle
MaintAI reçoit un relevé de quatre mesures de capteurs d'une machine industrielle (`temperature_c`, `vibration_mm_s`, `load_pct`, `runtime_hours`) et estime la probabilité qu'une panne survienne, accompagnée d'un indicateur booléen d'alerte au seuil configuré et d'une explication locale via `/v1/explain`. Le modèle est une régression logistique (`LogisticRegression`) précédée d'une standardisation des variables (`StandardScaler`) dans un pipeline scikit-learn. L'alerte est une aide à la décision : le technicien ou le chef d'atelier reste toujours responsable de la décision d'inspection ou d'arrêt de la machine.

## Données
Les données sont **synthétiques**, générées de façon reproductible par `python -m maintai.dataset` (`SEED = 42`), avec **5 000 relevés** au total. Chaque relevé contient quatre variables numériques :
- `temperature_c` : température du moteur (°C, centrée autour de 60 °C) ;
- `vibration_mm_s` : vitesse de vibration (mm/s, distribution gamma de moyenne ~3 mm/s) ;
- `load_pct` : charge de la machine (% de la capacité nominale, entre 20 % et 100 %) ;
- `runtime_hours` : heures de fonctionnement cumulées (h, entre 0 et 20 000 h).

La variable cible est `failure` (binaire : `0` = machine saine, `1` = panne), avec un taux de panne d'environ **13,6 %** (136 pannes sur les 1 000 relevés du jeu de test). Le jeu de données est découpé de manière stratifiée en **80 % entraînement** (4 000 relevés) et **20 % test** (1 000 relevés).

## Performances
Évaluation sur le jeu de test (1 000 relevés, 136 pannes réelles) au seuil retenu (`0,15`), comparée à la baseline « jamais de panne » (`DummyClassifier(strategy="most_frequent")`) :

| Modèle | Exactitude | Rappel | Précision | F1 |
|---|---|---|---|---|
| Baseline (« jamais de panne ») | 0,864 | 0,000 | 0,000 | 0,000 |
| MaintAI (seuil `0,15`) | 0,864 | 0,875 | 0,500 | 0,636 |

Malgré une exactitude identique à la baseline (`0,864`) à cause du déséquilibre de classes, MaintAI détecte **87,5 % des pannes** (119/136) là où la baseline n'en détecte aucune. Mesures sans seuil sur ce jeu de test : AUC = `0,944`, Average Precision (AP) = `0,76`.

## Seuil d'alerte
Seuil utilisé : 0,15

Ce seuil a été choisi par minimisation du coût métier (voir `docs/adr/009-seuil-par-le-cout.md`) avec une panne ratée évaluée à **10 000 DH** et une fausse alerte à **1 500 DH**. Le seuil théorique pour des probabilités calibrées vaut `1 500 / (1 500 + 10 000) = 0,130` et le seuil mesuré le moins cher sur la grille `0,05..0,95` est **`0,15`**. Il entraîne un coût de **348 500 DH** pour 1 000 relevés (17 pannes ratées et 119 fausses alertes), contre `433 000 DH` pour l'ancien seuil `0,30` et `459 500 DH` pour le seuil du meilleur F1 (`0,35`).

## Ce qui compte pour le modèle
Les deux méthodes d'explication globale classent les quatre variables dans le même ordre décroissant d'importance :
1. `vibration_mm_s` : coefficient standardisé `+2,164`, importance par permutation `+0,519` ;
2. `temperature_c` : coefficient standardisé `+1,370`, importance par permutation `+0,171` ;
3. `load_pct` : coefficient standardisé `+1,248`, importance par permutation `+0,162` ;
4. `runtime_hours` : coefficient standardisé `+0,718`, importance par permutation `+0,055`.

Pour une alerte individuelle, la route `POST /v1/explain` calcule les valeurs SHAP exactes sur l'échelle du logit (`base + somme des contributions = logit`, puis sigmoïde = probabilité). Le technicien voit ainsi immédiatement quelle variable (vibration, température, charge ou ancienneté) a le plus poussé le score de cette machine au-dessus du relevé moyen.

## Limites
- **Données synthétiques** : le modèle n'a pas encore été entraîné ni validé sur de vrais historiques de pannes industrielles ; ses performances réelles devront être réévaluées dès l'arrivée de données terrain.
- **Variables absentes** : le modèle ignore le type exact de machine, l'historique des interventions récentes, la qualité de la lubrification, la température ambiante ou la vitesse de variation des capteurs dans le temps (pas de série temporelle).
- **Hors domaine d'entraînement et linéarité** : une régression logistique suppose une relation monotone linéaire sur le logit et ne capture pas d'interactions complexes ni de seuils brusques ; les prédictions deviennent peu fiables pour des relevés en dehors des plages d'entraînement ou en cas de dérive de capteur.
- **Explication ≠ causalité** : les contributions SHAP expliquent le calcul du modèle, pas la cause physique certaine d'une panne.

## Usage prévu
- **Usage prévu** : prioriser les inspections de maintenance préventive en atelier en signalant les machines présentant un risque élevé de panne, et fournir un premier éclairage sur les variables qui ont déclenché l'alerte.
- **Usages exclus** : ne pas utiliser pour déclencher automatiquement un arrêt d'urgence sans validation humaine, pour certifier la sécurité d'un équipement critique, ni pour diagnostiquer de façon autonome la cause mécanique d'une panne.
