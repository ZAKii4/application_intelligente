# ADR 007 : Taille des morceaux pour la recherche par le sens

Date : 23/12/2026 · Auteurs : Zakaria Khamlich

## Contexte
MaintAI doit retrouver, dans 17 documents d'atelier (2 369 mots : notices, procédures, rapports), le passage
qui répond à la question d'un technicien. Les documents sont découpés en morceaux de mots consécutifs, et chaque
morceau reçoit un vecteur (qwen3-embedding:0.6b, 1024 nombres). Il faut choisir la taille et le chevauchement
des morceaux : ce choix décide de ce qui est trouvé, et en séance 11, de ce que le LLM lira pour répondre.

## Options étudiées
Mesures sur les 15 questions de `rag_eval/questions.jsonl` (un « hit » : bon document ET réponse attendue
dans le morceau), MacBook Air M4 :

| Taille, chevauchement | Morceaux | Index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 30, 10 | 118 | 4 | 0,53 | 0,80 |
| 60, 15 | 55 | 13 (dont chargement du modèle) | 0,53 | 0,87 |
| 150, 30 | 22 | 2 | **0,67** | **0,87** |

1. **30 mots, chevauchement 10** : morceaux précis et courts à lire, mais un morceau de 30 mots porte peu de
   contexte : 3 questions ratées dans le top 3 (dont la pression aux prises d'air) ; le pire hit@3 (0,80).
2. **60 mots, chevauchement 15** (valeur par défaut) : bon hit@3 (0,87), mais hit@1 de 0,53 seulement ;
   180 mots à lire pour le LLM avec k = 3.
3. **150 mots, chevauchement 30** : le meilleur hit@1 (0,67) et le meilleur hit@3 (0,87, à égalité) ;
   la plupart de nos documents font 77 à 156 mots, donc un morceau couvre presque un document entier.
   Inconvénient : 450 mots à lire pour le LLM avec k = 3, dont une partie hors sujet ; une réponse placée
   en fin de morceau peut être « noyée » (question des chiffons : le bon morceau arrive 4e).

## Décision
Nous retenons **150 mots, chevauchement 30, k = 3**. C'est la seule taille qui améliore la mesure qui compte
le plus pour un technicien pressé (le premier résultat est le bon : 10/15 contre 8/15), sans perdre en hit@3.
Ce choix est lié à notre corpus de documents courts ; il est à réévaluer si des documents longs arrivent.

## Conséquences
- **Séance 11 (le LLM lira les morceaux trouvés)** : la consigne contiendra environ 450 mots de contexte
  (≈ 600 à 700 jetons) au lieu de 180 avec 60 mots. Cela reste très en dessous de la fenêtre de qwen2.5:1.5b,
  mais la réponse sera un peu plus lente, et le petit modèle devra trier : une partie du texte fourni parle
  d'autre chose (air comprimé, éclairage…). Il faudra lui demander de citer la source et de dire « je ne sais pas ».
- Index plus petit (22 vecteurs) et plus rapide à construire : négligeable ici, utile si le corpus grandit.
- **À surveiller** : 15 questions seulement, l'écart entre tailles tient à 2 questions. Piste mesurable :
  découper par section Markdown (`## …`) plutôt que par nombre de mots, pour ne plus couper une section
  comme « Déchets » ; et mesurer la qualité des **réponses** du LLM, pas seulement le hit@k.
- L'index doit être reconstruit (`python -m maintai.rag.index --taille 150 --chevauchement 30`) à chaque
  changement de taille, de corpus ou de modèle d'embedding ; il n'est pas versionné (`index/` ignoré).
