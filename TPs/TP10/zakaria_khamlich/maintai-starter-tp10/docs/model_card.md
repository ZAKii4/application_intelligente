# Fiche du modèle : MaintAI, prédiction de panne

Version : 1.0.0 · Date : 30/12/2026 · Équipe : MaintAI TP10

## Ce que fait le modèle
MaintAI reçoit quatre relevés de capteurs, produit une probabilité de panne et compare cette probabilité à un seuil
d'alerte. Le modèle est une régression logistique avec normalisation des variables ; la décision opérationnelle reste
prise par l'équipe de maintenance.

## Données
Le jeu fourni contient 5 000 relevés synthétiques, avec 13,6 % de pannes. Les variables sont `temperature_c` (°C),
`vibration_mm_s` (mm/s), `load_pct` (% de charge) et `runtime_hours` (heures). La cible est `failure`. Le découpage
stratifié utilise 4 000 relevés pour l'entraînement et 1 000 pour le test.

## Performances
Au seuil 0,15, sur le jeu de test : rappel 0,875, précision 0,500, F1 0,636 et exactitude 0,864. La baseline « jamais
de panne » atteint une exactitude de 0,864 mais un rappel de 0,000 : elle ne détecte aucune panne.

## Seuil d'alerte
Seuil utilisé : 0,15

Le seuil vient de l'ADR 009. Avec 10 000 DH par panne ratée et 1 500 DH par fausse alerte, le balayage des seuils donne
0,15 comme seuil mesuré le moins cher : 348 500 DH sur les 1 000 relevés du test. Il correspond à 119 vraies alertes,
119 fausses alertes et 17 pannes ratées.

## Ce qui compte pour le modèle
Pour ce jeu, la vibration est la variable la plus importante, suivie de la température, de la charge puis des heures
de fonctionnement, tant pour les coefficients que pour l'importance par permutation. `/v1/explain` décompose une
prédiction locale en contributions SHAP exactes sur l'échelle du logit.

## Limites
- Les données sont synthétiques et ne représentent pas forcément toutes les conditions réelles de l'atelier.
- Les explications décrivent le modèle ; elles ne prouvent pas une cause physique de panne.
- Les variables absentes peuvent être déterminantes dans la réalité (usure de pièces, entretien, qualité de lubrification).
- Les prédictions hors des plages observées doivent être traitées avec prudence.
- Les probabilités sont utilisées à des fins de priorisation ; elles ne remplacent pas l'inspection ni la consignation.

## Usage prévu
MaintAI aide à prioriser les inspections de maintenance et à expliquer les alertes aux techniciens. Il ne doit pas
servir seul à condamner une machine, à effectuer une maintenance dangereuse sans procédure, ni à prendre une décision
de sécurité ou juridique.
