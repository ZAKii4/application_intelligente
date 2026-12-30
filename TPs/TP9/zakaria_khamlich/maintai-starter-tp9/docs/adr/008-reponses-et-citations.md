# ADR 008 : réponses et citations du RAG

Date : 30/12/2026 · Auteur : équipe TP9

## Contexte

MaintAI doit répondre aux questions des techniciens à partir du corpus local et indiquer
les documents utilisés. La recherche sémantique peut produire des résultats
proches mais insuffisamment pertinents, tandis que le modèle peut inventer des
citations ou reformuler une source de manière infidèle.

## Options étudiées

1. Donner directement toutes les réponses du modèle : simple, mais les sources
   peuvent être absentes ou fausses.
2. Donner au modèle les `k` meilleurs morceaux et demander les citations :
   efficace, mais les morceaux trop éloignés peuvent polluer la réponse.
3. Réutiliser la recherche sémantique, filtrer les scores, imposer un schéma
   Pydantic et vérifier les sources contre les morceaux réellement fournis :
   option retenue, avec le contrôle du code comme garantie finale.

## Décision

- Recherche : `k = 3` morceaux.
- Seuil : `SCORE_MIN = 0.35`. Un morceau sous ce cosinus n'est pas donné au
  modèle.
- Format : chaque morceau est encadré par
  `<document source="nom.md">...</document>` ; la réponse JSON contient
  `reponse` et `sources`.
- Les sources du modèle sont limitées aux noms réellement présents dans les
  morceaux donnés, dédupliquées en conservant l'ordre.
- Si aucun morceau n'atteint le seuil, si le JSON est invalide, ou si aucune
  source vérifiable ne reste, l'assistant répond exactement :
  `Je ne trouve pas la réponse dans les documents.`

Ces choix correspondent au contrat du TP9 et au résultat vérifié de
**102 tests réussis**, dont les tests du sprint RAG, de l'API et de la sécurité.

## Conséquences

- Une citation prouve seulement que le document a été fourni au modèle : elle ne
  garantit pas à elle seule que la réponse est juste ou fidèle.
- Le seuil écarte les passages très éloignés, mais ne sépare pas complètement
  les questions hors corpus des questions valides ; les règles de réponse
  restent donc nécessaires.
- Toute réponse doit être relue manuellement pour les cas critiques.
- Les documents réservés sont filtrés avant la recherche pour les rôles
  non-administrateurs.
