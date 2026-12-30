# Compte rendu · TP10 : MaintAI 1.0, mesuré, expliqué, documenté

**Groupe :** TP10 · **Membres :** Zakaria Khamlich · **Date :** 30/12/2026

## 1. Mise en place

Dernière ligne de `python -m pytest` avant toute modification :

```text
27 failed, 106 passed, 4 warnings
```

## 2. Sprint 1 : mesurer, puis choisir le seuil par le coût

**Prédiction.** Le seuil le moins cher sera plus bas que 0,3 : une panne ratée coûte 10 000 DH contre
1 500 DH pour une fausse alerte, donc le modèle doit accepter davantage d'alertes pour limiter les pannes
ratées.

Les fonctions calculent les quatre cases de la matrice, les métriques avec zéro pour un dénominateur nul,
le coût `fn * cout_panne + fp * cout_alerte`, le seuil de coût minimal et
`cout_alerte / (cout_alerte + cout_panne)` pour le seuil théorique.

Sortie principale de `python -m maintai.evaluation` :

```text
Seuil théorique : 0.130 ; seuil mesuré le moins cher : 0.15
```

| | Seuil 0,3 (avant) | Meilleur F1 | Le moins cher |
|---|---|---|---|
| seuil | 0,30 | 0,35 | 0,15 |
| rappel / précision | 0,750 / 0,622 | 0,721 / 0,649 | 0,875 / 0,500 |
| coût pour 1 000 relevés (DH) | 433 000 | 459 500 | 348 500 |

Le F1 compte une panne ratée et une fausse alerte comme des erreurs équivalentes. Le coût réel les pondère
différemment : une panne ratée vaut 10 000 DH et une fausse alerte 1 500 DH.

## 3. Sprint 2 : expliquer le modèle

Sortie de `python -m maintai.explain` :

```text
Coefficients : temperature_c 1.370, vibration_mm_s 2.164, load_pct 1.248, runtime_hours 0.718
Permutation : temperature_c 0.171, vibration_mm_s 0.519, load_pct 0.162, runtime_hours 0.055
base -3.728 ; vibration +3.125 ; température +1.733 ; charge +1.313 ; heures +0.619
logit +3.062 -> probabilité 0.9553
```

Les coefficients et la permutation mettent la vibration en premier, puis la température, la charge et les
heures. Cet ordre correspond à la règle du jeu de données.

Les contributions standardisent le relevé, multiplient chaque valeur par son coefficient, ajoutent l'intercept
puis appliquent la sigmoïde. La route `/v1/explain` renvoie ces valeurs dans `ExplicationOut`.

Relevé testé :

```json
{"probabilite":0.9553,"base":-3.728,"contributions":{"vibration_mm_s":3.125,"temperature_c":1.733,"load_pct":1.313,"runtime_hours":0.619}}
```

Phrase dite au chef d'équipe : « Cette machine est signalée principalement parce que sa vibration est très
élevée ; elle apporte la plus forte contribution au risque, avec une probabilité estimée de 95,53 %. »

## 4. Sprint 3 : tester le comportement, documenter, livrer

Les tests de direction augmentent une seule variable à la fois, vérifient l'invariance à l'ordre des champs avec
`pytest.approx`, puis vérifient qu'un relevé à 85 °C, 9 mm/s, 95 % et 19 000 h atteint le seuil 0,15.

| Niveau | Fichiers |
|---|---|
| données | `test_data.py` |
| modèle | `test_train.py`, `test_comportement.py`, `test_evaluation.py`, `test_explain.py` |
| API | `test_api.py`, `test_assistant_api.py`, `test_explain_api.py`, `test_security.py` |
| client et interface | `test_client.py`, `test_cli.py`, `test_ui.py` |
| RAG et LLM | `test_answer.py`, `test_llm.py`, `test_rag.py`, `test_securite_rag.py` |
| livraison | `test_package.py`, `test_docker.py`, `test_ci.py`, `test_model_card.py` |

Résultat final :

```text
133 passed, 4 warnings
```

La fiche [docs/model_card.md](docs/model_card.md) est remplie.

Le TP10 est intégré dans `TPs/TP10/zakaria_khamlich/maintai-starter-tp10`, conformément à la structure des TP
précédents. La branche `tp10` a été poussée, la pull request #8 a été fusionnée dans `main`, la CI est verte et
le tag `v1.0.0` est publié.

## 5. Décision : ADR 009

L'ADR [009-seuil-par-le-cout.md](docs/adr/009-seuil-par-le-cout.md)
retient 0,15 pour 10 000 DH par panne ratée et 1 500 DH par fausse alerte. Sur le jeu de test, ce seuil produit
119 vraies alertes, 119 fausses alertes et 17 pannes ratées, pour 348 500 DH sur 1 000 relevés.

## 6. Questions de compréhension

1. Non : l'exactitude égale celle de la baseline, mais MaintAI détecte 87,5 % des pannes au seuil 0,15, tandis
   que la baseline en détecte 0 %.
2. À 0,5, le rappel tombe à 0,574 et le coût à 622 000 DH ; 0,15 donne rappel 0,875 et coût 348 500 DH.
3. Une forêt agrège des chemins et des votes de nombreux arbres ; ses sorties ne sont pas une somme linéaire
   de contributions par variable sur l'échelle du logit.
4. Les données, le seuil, les variables ou l'entraînement ont probablement changé le comportement appris ;
   il faut revoir les artefacts avant de modifier le test.

## 7. Le rendu Git

Le projet est livré dans le dépôt `ZAKii4/application_intelligente` :

- branche : `tp10` puis fusion dans `main`
- pull request : https://github.com/ZAKii4/application_intelligente/pull/8
- commit de fusion : `cb4e31a`
- CI : verte sur `main` et sur le tag `v1.0.0`
- tag : `v1.0.0`
- image : `ghcr.io/zaki4/maintai:v1.0.0`

## 8. Ce qui reste à faire pour le projet final

- intégrer votre propre projet sur une machine propre avec `docker compose up` ;
- répéter la démonstration de bout en bout ;
- fournir le rapport final, le tag `v1.0` de votre projet et l'adresse déployée ;
- préparer la soutenance de 8 minutes de démonstration, 5 minutes de questions et 2 minutes de changement.
