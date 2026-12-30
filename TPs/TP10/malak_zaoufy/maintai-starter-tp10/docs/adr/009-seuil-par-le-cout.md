# ADR 009 : Choisir le seuil d'alerte par le coût des erreurs

Date : 30/12/2026 · Auteurs : Malak Zaoufy (Groupe 9)

## Contexte
Dans l'atelier, les deux types d'erreurs du modèle de prédiction de panne n'ont pas du tout le même coût : une panne imprévue non détectée (faux négatif) coûte **10 000 DH** (arrêt de production, réparation d'urgence), alors qu'une fausse alerte (faux positif) coûte **1 500 DH** (temps d'inspection préventive inutile). Le seuil d'alerte historique (`0,30`), choisi à l'œil lors du TP7, ne tient pas compte de cette asymétrie de coût.

## Options étudiées
Mesures sur le jeu de test (1 000 relevés dont 136 pannes réelles) :

1. **Seuil `0,30` (choix précédent)** :
   - Résultats : 102 VP, 62 FP, 34 FN, 802 VN · rappel `0,750`, précision `0,622`, F1 `0,680`.
   - Coût : `34 × 10 000 + 62 × 1 500 = 433 000 DH`.
   - Avantage : nombre d'alertes modéré (164). Inconvénient : 34 pannes ratées (25 % des pannes), coût trop élevé.
2. **Seuil `0,35` (meilleur F1)** :
   - Résultats : 98 VP, 53 FP, 38 FN, 811 VN · rappel `0,721`, précision `0,649`, F1 `0,683`.
   - Coût : `38 × 10 000 + 53 × 1 500 = 459 500 DH`.
   - Avantage : meilleur compromis symétrique entre rappel et précision. Inconvénient : traite faux positifs et faux négatifs à égalité, ce qui laisse passer 38 pannes et coûte encore plus cher.
3. **Seuil `0,15` (seuil le moins cher mesuré ; proche du seuil théorique `0,130`)** :
   - Résultats : 119 VP, 119 FP, 17 FN, 745 VN · rappel `0,875`, précision `0,500`, F1 `0,636`.
   - Coût : `17 × 10 000 + 119 × 1 500 = 348 500 DH`.
   - Avantage : réduit le coût de **84 500 DH** pour 1 000 relevés par rapport au seuil `0,30` (et de **111 000 DH** par rapport au meilleur F1) en divisant par deux le nombre de pannes ratées (de 34 à 17).
   - Inconvénient : augmente le volume total d'alertes à vérifier (238 alertes au lieu de 164, dont 1 alerte sur 2 est une fausse alerte).

## Décision
Retenir le seuil **`0,15`** comme valeur par défaut (`MAINTAI_THRESHOLD = 0.15` dans `maintai/config.py`). C'est le seuil qui minimise le coût total attendu pour l'atelier (`348 500 DH` pour 1 000 relevés) tout en garantissant un rappel de `0,875` (≥ `0,85`) et une précision de `0,500` (≥ `0,45`).

## Conséquences
- **Pour l'atelier** : le nombre de pannes imprévues sur 1 000 relevés passe de 34 à 17 (87,5 % des pannes sont détectées à temps), mais l'équipe de maintenance devra inspecter davantage d'alertes (238 alertes dont 119 fausses alertes, soit environ une fausse alerte sur deux).
- **Pour la CI et le code** : le seuil par défaut est fixé à `0.15` dans `maintai/config.py` et vérifié par le test de qualité minimale (`rappel >= 0,85`, `precision >= 0,45`) dans `tests/test_comportement.py`.
- **À surveiller** : si le coût d'une panne ou d'une inspection évolue, ou si la calibration des probabilités dérive sur de nouvelles données réelles, il faudra relancer `python -m maintai.evaluation` et réviser ce seuil dans un nouvel ADR.
