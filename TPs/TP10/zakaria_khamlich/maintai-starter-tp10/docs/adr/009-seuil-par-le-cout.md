# ADR 009 : choisir le seuil d'alerte par le coût

Date : 30/12/2026 · Auteurs : équipe MaintAI TP10

## Contexte
Une panne ratée peut arrêter l'atelier et coûte beaucoup plus cher qu'une fausse alerte. Le seuil 0,3 et le seuil
maximisant le F1 ne tiennent pas compte de ce déséquilibre économique.

## Options étudiées
1. Conserver 0,3 : seuil simple, mais rappel seulement 0,750 sur le jeu de test et coût de 433 000 DH.
2. Utiliser le meilleur F1 : seuil 0,35, rappel 0,721, précision 0,649 et coût de 459 500 DH.
3. Minimiser le coût estimé : seuil 0,15, rappel 0,875, précision 0,500 et coût de 348 500 DH sur 1 000 relevés.

## Décision
Nous retenons le seuil 0,15 pour des coûts de 10 000 DH par panne ratée et 1 500 DH par fausse alerte. Le seuil
théorique est 0,130 ; le seuil mesuré le moins cher sur la grille disponible est 0,15.

## Conséquences
Le seuil 0,15 augmente le nombre d'alertes mais réduit les pannes ratées : 119 vraies alertes, 119 fausses alertes
et 17 pannes ratées sur le jeu de test. L'atelier doit prévoir davantage d'inspections, tandis que les coûts liés aux
pannes non détectées diminuent. Le choix devra être recalculé si les coûts ou la distribution des relevés changent.
