# ADR 007 : Taille et chevauchement des morceaux de l'index RAG

Date : 30/12/2026 · Auteurs : Malak Zaoufy

## Contexte
MaintAI doit retrouver en quelques secondes le bon passage dans le corpus documentaire de l'atelier (`corpus/`, 17 fichiers Markdown, ~2 367 mots) pour répondre aux questions des techniciens, puis transmettre les morceaux retenus au LLM local (`qwen2.5:1.5b` via Ollama sur CPU) en séance 11. Le choix de la taille des morceaux (`--taille`) et du chevauchement (`--chevauchement`) impose un compromis direct entre qualité de recherche (`hit@1`, `hit@3`), temps d'indexation et coût de génération côté LLM.

## Options étudiées
Mesures réalisées sur les 15 questions de `rag_eval/questions.jsonl` avec `qwen3-embedding:0.6b` (vecteurs de dimension 1024) :

| Option (taille, chevauchement) | Morceaux | Durée de l'index | `hit@1` | `hit@3` |
|---|---|---|---|---|
| Option 1 : `30 mots, chevauchement 10` | 118 | 108 s | `0.53` (8/15) | `0.73` (11/15) |
| Option 2 : `60 mots, chevauchement 15` (référence) | 55 | 96 s | `0.53` (8/15) | `0.87` (13/15) |
| Option 3 : `150 mots, chevauchement 30` | 22 | 64 s | `0.67` (10/15) | `0.87` (13/15) |

1. **Option 1 (`30 mots, chevauchement 10`)** :
   - *Avantages* : contexte très court envoyé au LLM en séance 11 (~90 mots pour `k = 3`), donc inférence rapide et faible bruit par morceau.
   - *Inconvénients* : plus mauvais `hit@3` (`0.73`, 4 questions ratées) car les petits morceaux coupent trop souvent le lien entre le contexte (nom de machine ou symptôme) et la valeur/consigne attendue ; temps d'indexation le plus long (`108 s` pour 118 morceaux).
2. **Option 2 (`60 mots, chevauchement 15`)** :
   - *Avantages* : atteint le meilleur `hit@3` (`0.87`, 13/15) tout en gardant un contexte raisonnable pour `qwen2.5:1.5b` en séance 11 (~180 mots pour `k = 3`, soit ~250 tokens).
   - *Inconvénients* : `hit@1` limité à `0.53` (8/15), ce qui impose de toujours fournir `k = 3` morceaux au LLM ; indexation en `96 s`.
3. **Option 3 (`150 mots, chevauchement 30`)** :
   - *Avantages* : meilleur `hit@1` (`0.67`, 10/15), meilleur `hit@3` à égalité (`0.87`, 13/15) et indexation la plus rapide (`64 s` pour seulement 22 morceaux). La plupart des notices et procédures courtes tiennent en un seul morceau cohérent.
   - *Inconvénients* : morceaux 2,5× plus longs (~450 mots pour `k = 3`, soit ~600–700 tokens envoyés au LLM en séance 11), ce qui augmente la latence de traitement du prompt sur CPU avec `qwen2.5:1.5b` et dilue plusieurs sujets dans un même morceau pour les documents multi-thèmes (`manuel_atelier.md`, `registre_maintenance_2025.md`).

## Décision
Nous retenons **150 mots avec un chevauchement de 30 mots** (`--taille 150 --chevauchement 30`).

À égalité sur `hit@3` (`0.87`), cette configuration surpasse nettement `30/10` (`hit@3 = 0.73`) et améliore `hit@1` de +14 points par rapport à `60/15` (`0.67` contre `0.53`), tout en réduisant le temps de reconstruction de l'index à `64 s`. Comme le bon passage arrive plus souvent dès le rang 1, cela réduit le risque de noyer le LLM sous des passages hors sujet.

## Conséquences
- **Ce que cela facilite** : meilleure précision au premier résultat (`hit@1 = 0.67`), index plus compact (22 vecteurs) et plus rapide à recalculer lors des mises à jour du corpus, et préservation du contexte complet sur les notices et procédures courtes.
- **Ce que cela coûte en séance 11** : le LLM local (`qwen2.5:1.5b`) recevra environ **450 mots** (~600–700 tokens) pour `k = 3` morceaux en plus de la consigne et de la question, contre ~180 mots en `60/15`. Sur un poste sans GPU, cela allonge le temps de réponse de plusieurs secondes et augmente le risque qu'un petit modèle 1.5B soit distrait par des informations voisines non pertinentes dans le même morceau.
- **Ce qu'il faudra surveiller** : la latence de bout en bout en séance 11 (si elle devient trop élevée, on pourra tester `k = 2` ou revenir à `60/15`), ainsi que les coupures en milieu de section sur les documents longs à plusieurs thèmes (`manuel_atelier.md`, `registre_maintenance_2025.md`), où un découpage par titres Markdown (`##`) serait une amélioration naturelle.
