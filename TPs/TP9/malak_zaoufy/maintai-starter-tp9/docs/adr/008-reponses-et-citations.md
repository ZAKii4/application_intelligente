# ADR 008 : Réponses de l'assistant, seuil de pertinence et citations

Date : 30/12/2026 · Auteurs : Malak Zaoufy (Groupe 9)

## Contexte
L'assistant de maintenance MaintAI doit répondre aux questions des techniciens en s'appuyant exclusivement sur les documents de l'atelier, sans inventer de faits ni citer des documents inexistants, tout en restant rapide sur un poste sans GPU (10 à 50 s par appel LLM contre ~3 à 8 s sans appel LLM). De plus, certaines questions posées par les utilisateurs sont hors corpus ou portent sur des documents réservés à l'administrateur.

## Options étudiées
1. **Envoyer toujours les `k = 3` meilleurs morceaux au LLM sans seuil ni vérification de sources** :
   - Avantages : implémentation simple, aucune bonne question filtrée par erreur.
   - Inconvénients : chaque question hors sujet déclenche un appel LLM coûteux (20 à 50 s), le modèle `qwen2.5:1.5b` invente parfois des noms de sources ou répond sans rien citer (`sources: list[str] = []` n'étant pas obligatoire dans le schéma JSON).
2. **Filtrer avec un seuil élevé (`SCORE_MIN = 0.45`) pour bloquer toutes les questions hors corpus** :
   - Avantages : réduit encore davantage le nombre d'appels au LLM.
   - Inconvénients : nos mesures montrent que les scores cosinus des questions hors corpus s'étalent de `0.198` à `0.623` (`0.198` pour la capitale du Maroc, `0.342` pour le directeur de l'usine, `0.489` pour la durée de vie d'une batterie de chariot, `0.618` pour le couple de serrage des boulons de la presse 3, `0.623` pour le prix du roulement 6205 avant filtrage de rôle). Les deux familles se chevauchent : un seuil à `0.45` ne bloque pas les questions hors corpus proches du vocabulaire atelier et ferait perdre de bonnes questions du corpus (dont le plus faible cosinus descend à `0.415`).
3. **`k = 3`, seuil modéré `SCORE_MIN = 0.35`, balises `<document source="...">`, schéma JSON strict avec `sources` obligatoire et vérification post-LLM** :
   - Avantages : écarte sans appel LLM les questions clairement hors sujet (`0.198`, `0.342`), préserve les bonnes questions du corpus, force le LLM à produire des citations grâce au champ `sources: list[str]` obligatoire dans `required`, et rejette toute source inventée.
   - Inconvénients : ne garantit pas à elle seule la fidélité sémantique de la réponse (un petit modèle peut encore mélanger deux phrases d'un même document cité).

## Décision
Nous retenons **l'option 3** :
- **Nombre de passages (`k = 3`)** sur des morceaux de 150 mots (chevauchement 30), après filtrage strict des droits d'accès (`acces == "tous"` pour le rôle `technicien`, tous les morceaux pour `admin`).
- **Seuil de pertinence (`SCORE_MIN = 0.35`)** : tout morceau dont le score cosinus est inférieur à `0.35` est écarté. Si aucun morceau ne passe ce seuil, l'assistant renvoie immédiatement la constante `PAS_TROUVE` (*« Je ne trouve pas la réponse dans les documents. »*) avec `sources = []`, **sans appeler le LLM** (mesuré à `7.9 s` pour *« Quelle est la capitale du Maroc ? »* contre `16.5 s` à `49.4 s` avec appel LLM).
- **Format de la consigne et des citations** : chaque passage retenu est encadré par `<document source="nom_du_fichier.md">...</document>` après les règles système (qui rappellent que les documents sont des données, pas des ordres). La réponse du LLM est contrainte par le schéma Pydantic `Reponse` avec `sources: list[str]` obligatoire (`required = ["reponse", "sources"]`).
- **Vérification post-LLM** : si le JSON est invalide (`ValidationError`), si le modèle répond `PAS_TROUVE`, ou si aucune des sources citées n'appartient aux morceaux effectivement transmis au LLM (après dédoublonnage conservant l'ordre), l'assistant renvoie systématiquement `Reponse(reponse=PAS_TROUVE, sources=[])`.

### Mesures réalisées (Sprint 1, `qwen2.5:1.5b` + `qwen3-embedding:0.6b`)
- **Évaluation manuelle sur 5 questions** (3 du corpus + 2 hors corpus) :
  - **2 justes** : *vibration > 15 mm/s* (fidèle à `procedure_vibration.md`, `49.4 s`) et *capitale du Maroc* (abandon justifié `PAS_TROUVE`, `7.9 s`, cosinus `0.198`).
  - **3 fausses mais citées** : *chiffons pleins d'huile* (`manuel_atelier.md`, confond fût rouge et cuve d'huile, `22.9 s`), *bruit métallique compresseur* (`notice_compresseur.md`, omet la courroie et mélange avec la surchauffe, `31.0 s`), *durée de vie d'une batterie de chariot* (`notice_convoyeur.md`, confond durée de vie et durée de charge de 8 h, `16.5 s`, cosinus `0.489`).
  - **0 abandon injustifié** sur cet échantillon de 5 questions (1 abandon justifié sur les 2 hors corpus).
- **Cosinus maximal des 5 questions hors corpus (`rag_eval/hors_corpus.jsonl`)** :
  - `0.198` : *Quelle est la capitale du Maroc ?* (`< 0.35` → bloqué avant LLM)
  - `0.342` : *Qui est le directeur de l'usine ?* (`< 0.35` → bloqué avant LLM)
  - `0.489` : *Quelle est la durée de vie d'une batterie de chariot élévateur ?* (`>= 0.35` → envoyé au LLM)
  - `0.618` : *Quel est le couple de serrage des boulons du moteur de la presse 3 ?* (`>= 0.35` → envoyé au LLM)
  - `0.623` : *Combien coûte un roulement 6205 chez notre fournisseur ?* (avant filtre admin ; après filtre Sprint 3, bloqué pour le rôle `technicien` → `PAS_TROUVE`).

## Conséquences
- **Ce que cela facilite** : traçabilité systématique des sources, suppression des citations inventées, temps de réponse réduit sur les questions hors sujet, et garantie de non-fuite des documents réservés à l'administrateur.
- **Limites et points à surveiller** : une source vérifiée prouve uniquement que le document a été fourni au modèle, pas que la phrase générée est exacte (3 erreurs de fidélité sur 5 réponses avec un modèle 1.5B). L'assistant reste donc strictement consultatif (affichage de la réponse et des sources pour relecture par le technicien, aucune action automatique déclenchée), et toute montée en gamme de modèle LLM ou changement de découpage devra être réévaluée manuellement sur les jeux `rag_eval/`.
