# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :** 9  ·  **Membres :** Zakaria Khamlich  ·  **Date :** 23/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP8.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).
> Quand une partie demande une **prédiction**, écrivez-la **avant** d'exécuter, et ne la corrigez pas ensuite.

---

## 1. Mise en place (dans `TPs/TP8/zakaria_khamlich/maintai-starter-tp8`)

Sortie de `ollama list` (les deux modèles) :

```
NAME                        ID              SIZE      MODIFIED           
qwen3-embedding:0.6b        ac6da0dfba84    639 MB    About a minute ago    
qwen2.5:1.5b                65ec06548149    986 MB    4 minutes ago         
mxbai-embed-large:latest    468836162de7    669 MB    13 days ago           
qwen2.5vl:3b                fb90415cde1e    3.2 GB    2 weeks ago           
qwen3:8b                    500a1f067a9f    5.2 GB    2 weeks ago
```

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```
16 failed, 57 passed, 4 warnings in 63.94s (0:01:03)
```

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** Sur les 5 messages de `messages.txt`, combien de réponses du LLM seront valides **sans** le schéma imposé ? Et avec ?

Sans : **0/5**  ·  Avec : **5/5** (écrit avant toute exécution).

Raison : sans schéma, un petit modèle (1,5 milliard de paramètres) a tendance à encadrer sa réponse en ```` ```json ```` et à inventer ses propres noms de champs ou valeurs (« chauffe », « high ») : Pydantic refusera. Avec `format` = le schéma, Ollama contraint le décodage : la forme sera toujours valide, mais le contenu pourra être faux (un seul symptôme possible alors que la presse 3 chauffe ET vibre).

Votre classe `Incident` et votre fonction `extraire_incident` :

```python
class Incident(BaseModel):
    """Le formulaire que le LLM doit remplir."""

    machine: str
    # une seule valeur parmi six : toute autre chaîne est refusée par Pydantic
    symptome: Literal["surchauffe", "vibration", "bruit", "fuite", "arret", "autre"]
    # 1 = peut attendre, 3 = intervenir tout de suite
    urgence: int = Field(ge=1, le=3)
    # absente si le technicien ne donne pas de chiffre ; bornes réalistes pour un atelier
    temperature_c: float | None = Field(default=None, ge=-20, le=150)


def extraire_incident(message: str, llm: LLM) -> Incident:
    """Demande au LLM de remplir le formulaire ; vérifie ; renvoie l'erreur une fois ; abandonne."""
    consigne = (
        "Extrais l'incident de ce message de technicien. Réponds uniquement en JSON "
        f"avec les champs machine, symptome, urgence (1 à 3), temperature_c.\n\n{message}"
    )
    for essai in range(2):                      # au plus deux essais
        brut = llm(consigne)
        try:
            return Incident.model_validate_json(brut)   # lit le JSON ET vérifie les règles
        except ValidationError as err:
            if essai == 0:                      # seconde chance : le LLM voit son erreur
                consigne += f"\n\nRéponse invalide : {err.errors()[0]['msg']}. Corrige et réponds en JSON."
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Sortie de `python -m maintai.llm "..."` pour deux messages, et le temps de réponse :

```
$ python -m maintai.llm "la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin"
{"machine": "Presse 3", "symptome": "autre", "urgence": 2, "temperature_c": 85.0}
real 1.22
$ python -m maintai.llm "Compresseur C2 : bruit métallique au démarrage, rien d'urgent"
{"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}
real 1.01
$ python -m maintai.llm "fuite d'huile sous le tour T1, la flaque grandit, j'ai arrêté la machine"
{"machine": "T1", "symptome": "fuite", "urgence": 2, "temperature_c": null}
real 0.96
$ python -m maintai.llm "convoyeur 4 à l'arrêt complet, la ligne est bloquée"
{"machine": "Convoyeur 4", "symptome": "arret", "urgence": 2, "temperature_c": null}
real 1.14
$ python -m maintai.llm "pompe P7 un peu chaude (62 degrés) mais tourne normalement"
{"machine": "Pompe P7", "symptome": "autre", "urgence": 2, "temperature_c": 62.0}
real 1.12
```

Temps de réponse : environ **1 s** par message (MacBook Air M4 : Ollama calcule sur le GPU intégré
via Metal ; le polycopié annonce 5 à 20 s sur un portable sans carte graphique).

**Mesure de la prédiction** (même consigne, appel direct à `ollama()` avec et sans `format`) :

| | Valides | Ce que le modèle écrit |
|---|---|---|
| Sans schéma | **0/5** | du JSON encadré par ```` ```json ````, et des champs en anglais (`symptom`, `urgency`) dans 4 cas sur 5 ; valeurs libres (« chauffe, 85°C, et vibre fort », « chauffante ») |
| Avec schéma | **5/5** | du JSON nu, les bons noms de champs, des valeurs autorisées |

Exemple brut sans schéma (presse 3) :

~~~
```json
{
  "machine": "presse 3",
  "symptome": "chauffe, 85°C, et vibre fort",
  "urgence": 2,
  "temperature_c": 85
}
```
~~~

La prédiction est confirmée : 0/5 sans, 5/5 avec.

Un incident **valide mais faux** que vous avez obtenu : le message, la réponse, et ce qui est faux.

Message : « la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin »

Réponse acceptée par Pydantic : `{"machine": "Presse 3", "symptome": "autre", "urgence": 2, "temperature_c": 85.0}`

Ce qui est faux :
- **`symptome: "autre"`** alors que le message décrit une surchauffe ET une vibration : le formulaire
  n'a qu'une case symptôme, et le modèle a choisi la valeur « fourre-tout » au lieu de `surchauffe` ou `vibration`.
- **`urgence: 2`** pour une machine à 85 °C qui vibre fort : on attendrait 3.

Deux autres cas du même genre :
- « pompe P7 un peu chaude (62 degrés) mais **tourne normalement** » donne `urgence: 2` et `symptome: "autre"` :
  l'urgence devrait être 1, et le symptôme `surchauffe`.
- « convoyeur 4 à l'arrêt complet, **la ligne est bloquée** » donne `urgence: 2` : une ligne bloquée est une urgence 3.

Leçon : Pydantic vérifie la **forme** (types, valeurs permises, bornes), pas la **vérité**. Il faudrait des
règles métier (température > 80 °C ⇒ urgence ≥ 2, « bloquée » ⇒ 3), un modèle plus gros, des exemples
dans la consigne, ou une validation humaine.

## 3. Sprint 2 : chercher par le sens

**Prédiction.** Avec des morceaux de 30 mots, puis de 150 mots : lequel aura le meilleur hit@3 ? le meilleur hit@1 ? Pourquoi ?

Écrite avant les mesures : **150 mots aura le meilleur hit@3**, **30 mots le meilleur hit@1**. Un grand morceau contient presque tout un document : s'il vient du bon document, il contient presque sûrement la réponse attendue, donc en 3 essais on la trouve. Mais son vecteur est une « moyenne » de plusieurs idées, donc moins précis pour gagner la 1re place ; un petit morceau colle mieux à une question précise, mais la réponse peut être coupée entre deux morceaux.

Vos fonctions `decouper` et `chercher` :

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    """Des morceaux de `taille` mots ; deux morceaux voisins partagent `chevauchement` mots."""
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    pas = taille - chevauchement              # un nouveau morceau commence tous les `pas` mots
    morceaux = []
    for debut in range(0, len(mots), pas):
        morceaux.append(" ".join(mots[debut:debut + taille]))
        if debut + taille >= len(mots):       # ce morceau atteint la fin : aucun mot perdu, on s'arrête
            break
    return morceaux


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    """Les k morceaux les plus proches de la question, du plus proche au moins proche."""
    q = normaliser(embed([question]))[0]      # le même modèle que pour l'index, longueur 1
    scores = index.vecteurs @ q               # un cosinus par morceau, d'un seul coup
    meilleurs = np.argsort(scores)[::-1][:k]  # argsort trie du plus petit au plus grand : on inverse
    return [
        {"source": index.morceaux[i]["source"], "texte": index.morceaux[i]["texte"],
         "score": round(float(scores[i]), 3)}
        for i in meilleurs
    ]
```

Sorties de `python -m maintai.rag.index` et `python -m maintai.rag.evaluate` (et `-k 1`) pour vos deux tailles :

```
===== taille 60, chevauchement 15
$ python -m maintai.rag.index --taille 60 --chevauchement 15
55 morceaux de 60 mots (chevauchement 15), vecteurs de 1024 nombres, 13 s -> index
$ python -m maintai.rag.index --question "Que faire si la vibration dépasse 15 mm/s ?"
0.670  procedure_vibration.md           # Procédure : vibration anormale Cette procédure s'applique à toutes l...
0.637  procedure_vibration.md           et 15 mm/s, la machine reste en service mais une inspection est progra...
0.582  procedure_vibration.md           dans le registre de maintenance. La remise en service n'est autorisée ...
$ python -m maintai.rag.evaluate
hit@3 = 0.87 (13/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
$ python -m maintai.rag.evaluate -k 1
hit@1 = 0.53 (8/15 questions)
  ratée : Que faire si la vibration dépasse 15 mm/s ?
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Le compresseur fait un bruit de métal quand il démarre, d'où ça vient ?
  ratée : La bande transporteuse ne bouge plus, que vérifier en premier ?
  ratée : Il y a une flaque d'huile sous le tour, que faire ?
  ratée : Quelles sont les étapes pour mettre une machine en sécurité avant de la réparer ?
===== taille 30, chevauchement 10
$ python -m maintai.rag.index --taille 30 --chevauchement 10
118 morceaux de 30 mots (chevauchement 10), vecteurs de 1024 nombres, 4 s -> index
$ python -m maintai.rag.evaluate
hit@3 = 0.80 (12/15 questions)
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Pourquoi la presse 3 est-elle tombée en panne en 2024 ?
  ratée : Quelle pression doit-on avoir aux prises d'air de l'atelier ?
$ python -m maintai.rag.evaluate -k 1
hit@1 = 0.53 (8/15 questions)
  ratée : Que faire si la vibration dépasse 15 mm/s ?
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Quelles sont les étapes pour mettre une machine en sécurité avant de la réparer ?
  ratée : Pourquoi la presse 3 est-elle tombée en panne en 2024 ?
  ratée : Quelle pression doit-on avoir aux prises d'air de l'atelier ?
  ratée : Combien de temps faut-il pour recharger un chariot élévateur ?
===== taille 150, chevauchement 30
$ python -m maintai.rag.index --taille 150 --chevauchement 30
22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 2 s -> index
$ python -m maintai.rag.evaluate
hit@3 = 0.87 (13/15 questions)
  ratée : Où faut-il jeter les chiffons pleins d'huile ?
  ratée : Quand a-t-on changé la courroie du compresseur C1 ?
$ python -m maintai.rag.evaluate -k 1
hit@1 = 0.67 (10/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Le compresseur fait un bruit de métal quand il démarre, d'où ça vient ?
  ratée : Que se passe-t-il si la pompe tourne sans eau ?
  ratée : Où faut-il jeter les chiffons pleins d'huile ?
  ratée : Quand a-t-on changé la courroie du compresseur C1 ?
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| 30 mots, 10 | 118 | 4 | 0,53 (8/15) | 0,80 (12/15) |
| 60 mots, 15 (défaut) | 55 | 13 (*) | 0,53 (8/15) | 0,87 (13/15) |
| 150 mots, 30 | 22 | 2 | **0,67 (10/15)** | **0,87 (13/15)** |

(*) le premier index de la séance inclut le chargement du modèle d'embedding en mémoire ; les suivants
ne le paient plus. Les durées sont celles d'un MacBook Air M4 (GPU intégré).

**Confrontation avec la prédiction.**
- hit@3 : prédit « 150 mots meilleur » → **en partie juste** : 150 bat 30 (0,87 contre 0,80), mais égalité avec 60.
- hit@1 : prédit « 30 mots meilleur » → **faux** : 30 mots n'est pas meilleur (0,53), c'est 150 mots qui gagne (0,67).
  Notre corpus est fait de documents courts (77 à 156 mots, sauf le manuel et le registre) : un morceau
  de 150 mots couvre presque un document entier, son vecteur résume bien « de quoi parle le document »,
  ce qui suffit à le placer premier. Un morceau de 30 mots porte peu de contexte : avec lui,
  3 questions sortent même du top 3 (dont la pression aux prises d'air).
- Limite : 15 questions seulement ; 0,53 contre 0,67, c'est 2 questions d'écart.

Une question ratée : quel morceau la recherche a-t-elle rendu à la place, et pourquoi selon vous ?

Avec 150 mots : **« Où faut-il jeter les chiffons pleins d'huile ? »** (attendu : « fût rouge », dans `manuel_atelier.md`).

- Premier résultat (0,437) : `manuel_atelier.md`, le morceau qui **commence** par « …les poubelles ordinaires.
  Les huiles usagées sont vidées dans la cuve de récupération… », puis parle de chariots, de produits, d'outillage.
  Bon document, mais il ne contient pas « fût rouge ».
- Le bon morceau n'arrive qu'en **4e position sur 22** (0,331), juste hors du top 3 : la phrase « Les chiffons et absorbants souillés d'huile
  vont dans le fût rouge » est **tout à la fin** d'un morceau de 150 mots qui parle surtout d'air comprimé,
  d'électricité et d'éclairage. Son vecteur représente donc ces thèmes-là, pas les déchets.
- Pourquoi : le morceau suivant commence 30 mots avant la fin du précédent (le chevauchement), c'est-à-dire
  juste **après** « …le fût rouge du local technique, jamais dans ». Il reprend la fin de la section Déchets,
  mais pas la phrase de la réponse : la réponse n'est entière que dans un morceau dont le sens dominant est
  ailleurs. C'est le défaut d'un découpage par nombre de mots qui ignore les titres (`## 5. Déchets`) :
  un découpage par section du Markdown aurait gardé la section « Déchets » entière.

## 4. Décision : l'ADR 007 « taille des morceaux »

Copiez `docs/adr/000-modele.md` en `docs/adr/007-taille-des-morceaux.md` et remplissez-le avec **vos** mesures.

Fait : [`docs/adr/007-taille-des-morceaux.md`](docs/adr/007-taille-des-morceaux.md). Décision : **150 mots,
chevauchement 30, k = 3**, réévaluée en séance 11 avec le LLM dans la boucle.

## 5. Questions de compréhension

1. Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?

   Pour que le même code serve avec n'importe quel LLM : Ollama en service, un faux LLM dans les tests,
   une API payante demain, sans toucher à `extraire_incident` (injection de dépendance). Sans ce paramètre,
   les tests appelleraient le vrai Ollama : sur la machine de GitHub, il n'y a ni Ollama ni modèle, donc
   `ConnectError` et CI rouge ; et même en local, les tests seraient lents (secondes au lieu de 0,1 s) et non
   reproductibles.

2. Votre test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` passe. Prouve-t-il que le vrai modèle corrige ses erreurs ?

   Non. Il prouve que **notre code** renvoie l'erreur une fois au LLM et accepte la seconde réponse. Le faux
   LLM est programmé pour répondre juste au deuxième essai ; rien ne dit que qwen2.5:1.5b corrigera vraiment.
   D'ailleurs, avec le schéma imposé, nos 5 messages ont tous été valides du premier coup : la seconde chance
   n'a jamais servi en vrai. Il faudrait une mesure sur de vrais messages pour le savoir.

3. Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?

   Chaque modèle d'embedding range les textes dans **son propre espace** : la case 17 du vecteur n'a pas de
   sens commun entre deux modèles. Même deux modèles qui donnent des vecteurs de même longueur
   (1024 nombres pour qwen3-embedding comme pour mxbai-embed-large) n'ont pas les mêmes axes. Comparer une question encodée par un modèle à un index
   encodé par un autre, c'est comparer des coordonnées GPS à des numéros de rue : le cosinus ne veut plus rien
   dire. Changer de modèle d'embedding impose de reconstruire l'index.

4. Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?

   Pas en soi : un cosinus n'a de sens que **comparé** aux autres. Sur notre corpus, la bonne réponse obtient
   0,58 à 0,67 (question sur la vibration) ; pour la question des chiffons, `notice_tour.md`, sans rapport,
   obtient déjà 0,351 (et le polycopié cite 0,38 pour une phrase sans rapport). Un 0,40 est donc plutôt faible ici, et la question sur les chiffons montre qu'un premier résultat à 0,437 peut ne pas contenir
   la réponse. Le seuil dépend du modèle et du corpus : il faut le mesurer, pas le deviner.


## 6. Le rendu Git

Branche, commits, lien de la pull request, état de la CI (verte ?) :

- Dépôt : `ZAKii4/application_intelligente`, projet dans `TPs/TP8/zakaria_khamlich/maintai-starter-tp8`.
- Branche de travail : `tp8`, créée depuis `main`, puis supprimée après la fusion.
- Commits :
  1. `TP8 : starter (TPs/TP8/zakaria_khamlich) et ci.yml du TP8 à la racine`
  2. `TP8 : sprints 1 et 2 (Incident, extraire_incident, decouper, chercher) et prédictions écrites avant les mesures`
  3. `TP8 : mesures (LLM avec/sans schéma, hit@k pour 30/60/150 mots), compte rendu et ADR 007`

  Les prédictions sont committées **avant** les mesures : l'historique Git le montre.
- Pull request : https://github.com/ZAKii4/application_intelligente/pull/5, `tp8` → `main`, fusionnée
  par un commit de fusion (pas de squash, pour garder l'ordre prédictions puis mesures).
- CI : **verte** sur la pull request et sur `main` après la fusion (jobs `test` et `image`) ; 73 passed en local.
- Tag : `tp8`, posé sur le commit de fusion dans `main` et poussé sur GitHub.
- `git status` : ni `.venv/` ni `index/` (ignorés par `.gitignore`).

## 7. Ce qui reste flou

- Comment savoir qu'un incident valide est **juste** sans relire chaque message ? Un jeu de messages
  étiquetés à la main et une mesure d'exactitude par champ seraient nécessaires.
- Le découpage par nombre de mots ignore la structure Markdown (`## 5. Déchets`) : un découpage par section
  ferait-il mieux que 150 mots ? À mesurer.
- 15 questions de test : l'écart entre tailles (2 questions) est-il significatif ?
