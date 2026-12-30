# Compte rendu · TP8, partie 1 : un LLM dans MaintAI, et la recherche par le sens

**Groupe :** Groupe 9  ·  **Membres :** Malak Zaoufy  ·  **Date :** 30/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP8.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).
> Quand une partie demande une **prédiction**, écrivez-la **avant** d'exécuter, et ne la corrigez pas ensuite.

---

## 1. Mise en place (dans `TPs/TP8/malak_zaoufy/maintai-starter-tp8`)

Sortie de `ollama list` (les deux modèles) :

```
NAME                    ID              SIZE      MODIFIED
qwen3-embedding:0.6b    ac6da0dfba84    639 MB    Less than a second ago
qwen2.5:1.5b            65ec06548149    986 MB    32 seconds ago
qwen2.5vl:3b            fb90415cde1e    3.2 GB    13 days ago
qwen2.5:3b              357c53fb659c    1.9 GB    4 weeks ago
llama3.2:3b             a80c4f17acd5    2.0 GB    6 months ago
llama3.2:latest         a80c4f17acd5    2.0 GB    9 months ago
```

Dernière ligne de `python -m pytest` avant d'écrire le moindre code :

```
16 failed, 57 passed, 4 warnings in 56.02s
```

*(Les 16 échecs sont bien les 8 tests de `tests/test_llm.py` pour le sprint 1 et les 8 tests de `tests/test_rag.py` pour le sprint 2 ; le fichier `.github/workflows/ci.yml` à la racine du dépôt pointe sur `TPs/TP8/malak_zaoufy/maintai-starter-tp8`.)*

## 2. Sprint 1 : du message du technicien à un incident vérifié

**Prédiction.** Sur les 5 messages de `messages.txt`, combien de réponses du LLM seront valides **sans** le schéma imposé ? Et avec ?

Sans : 1/5  ·  Avec : 5/5

*(Hypothèse avant exécution : sans schéma imposé, un petit modèle 1.5B entoure souvent sa sortie de blocs Markdown `` ```json `` ou choisit des valeurs de `symptome`/`urgence` hors règles ; avec `format=Incident.model_json_schema()`, Ollama force la conformité structurelle à chaque token, donc 5/5 réponses valides au sens Pydantic, sans garantie d'exactitude métier.)*

**Mesure réelle observée :** Sans : **0/5** · Avec : **5/5**.
Sans le schéma imposé (`schema=None`), les 5 réponses ont toutes été encadrées par `` ```json ... ``` `` (rejetées par `model_validate_json`), et à l'intérieur du JSON le modèle utilisait en plus des clés anglaises (`"symptom"`, `"urgency"`) ainsi que des valeurs libres (`"fuite d'huile"`, `"Arrêt complet"`, `"chaude"`) hors de la liste `Literal`.

Votre classe `Incident` et votre fonction `extraire_incident` :

```python
class Incident(BaseModel):
    """Le formulaire que le LLM doit remplir."""

    machine: str
    symptome: Literal["surchauffe", "vibration", "bruit", "fuite", "arret", "autre"]
    urgence: int = Field(ge=1, le=3)
    temperature_c: float | None = Field(default=None, ge=-20, le=150)


def extraire_incident(message: str, llm: LLM) -> Incident:
    """Demande au LLM de remplir le formulaire ; vérifie ; renvoie l'erreur une fois ; abandonne."""
    consigne = (
        "Extrais l'incident de ce message de technicien. Réponds uniquement en JSON "
        f"avec les champs machine, symptome, urgence (1 à 3), temperature_c.\n\n{message}"
    )
    for _ in range(2):
        brut = llm(consigne)
        try:
            return Incident.model_validate_json(brut)
        except ValidationError as err:
            consigne += (
                f"\n\nRéponse invalide : {err.errors()[0]['msg']}. "
                "Corrige et réponds uniquement en JSON."
            )
    raise ValueError("Le LLM n'a pas produit de JSON valide")
```

Tests unitaires du sprint 1 (`python -m pytest tests/test_llm.py`) : **10 passed**.

Sortie de `python -m maintai.llm "..."` pour les messages de `messages.txt`, et le temps de réponse :

```
$ python -m maintai.llm "la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin"
{"machine": "la presse 3", "symptome": "surchauffe", "urgence": 3, "temperature_c": 85.0}
(temps : 16.70 s)

$ python -m maintai.llm "Compresseur C2 : bruit métallique au démarrage, rien d'urgent"
{"machine": "Compresseur C2", "symptome": "bruit", "urgence": 1, "temperature_c": null}
(temps : 10.19 s)

$ python -m maintai.llm "fuite d'huile sous le tour T1, la flaque grandit, j'ai arrêté la machine"
{"machine": "T1", "symptome": "fuite", "urgence": 2, "temperature_c": null}
(temps : 11.59 s)

$ python -m maintai.llm "convoyeur 4 à l'arrêt complet, la ligne est bloquée"
{"machine": "Convoyeur 4", "symptome": "arret", "urgence": 3, "temperature_c": null}
(temps : 17.31 s)

$ python -m maintai.llm "pompe P7 un peu chaude (62 degrés) mais tourne normalement"
{"machine": "Pompe P7", "symptome": "autre", "urgence": 2, "temperature_c": 62.0}
(temps : 15.51 s)
```

Un incident **valide mais faux** que vous avez obtenu : le message, la réponse, et ce qui est faux.

- **Message :** `"pompe P7 un peu chaude (62 degrés) mais tourne normalement"`
- **Réponse :** `{"machine": "Pompe P7", "symptome": "autre", "urgence": 2, "temperature_c": 62.0}`
- **Ce qui est faux :** Pydantic accepte ce JSON car tous les champs respectent le schéma (`"autre"` est dans le `Literal`, `2` est entre 1 et 3, `62.0` est entre -20 et 150). Pourtant, sur le plan métier, le symptôme est mal classé (`"autre"` au lieu de `"surchauffe"` alors que le technicien signale que la pompe est chaude à 62 °C), et l'urgence est surestimée à `2` alors que la machine « tourne normalement » (urgence `1`).
- *(Autre exemple valide mais incomplet : pour `"la presse 3 chauffe, 85 °C, et vibre fort depuis ce matin"`, le modèle rend `"symptome": "surchauffe"` et fait totalement disparaître la forte vibration, car le formulaire n'autorise qu'un seul symptôme.)*

## 3. Sprint 2 : chercher par le sens

**Prédiction.** Avec des morceaux de 30 mots, puis de 150 mots : lequel aura le meilleur hit@3 ? le meilleur hit@1 ? Pourquoi ?

- **Meilleur hit@3 :** probablement **150 mots** (chevauchement 30), car chaque morceau garde tout le contexte autour de la réponse (titre, machine, symptôme et action) et évite de couper un fait en deux.
- **Meilleur hit@1 :** probablement **30 mots** (chevauchement 10) sur les documents longs qui couvrent plusieurs sujets distincts (`manuel_atelier.md`, `registre_maintenance_2025.md`), car chaque vecteur représente une idée très ciblée sans dilution ; en revanche, si une question demande un contexte un peu plus large, 150 mots pourrait compenser et garder un bon hit@1.

Vos fonctions `decouper` et `chercher` :

```python
def decouper(texte: str, taille: int = 60, chevauchement: int = 15) -> list[str]:
    """Des morceaux de `taille` mots ; deux morceaux voisins partagent `chevauchement` mots."""
    if not 0 <= chevauchement < taille:
        raise ValueError("Il faut 0 <= chevauchement < taille")
    mots = texte.split()
    if not mots:
        return []
    pas = taille - chevauchement
    morceaux = []
    for debut in range(0, len(mots), pas):
        morceaux.append(" ".join(mots[debut : debut + taille]))
        if debut + taille >= len(mots):
            break
    return morceaux


def chercher(question: str, index: Index, embed: Embedder, k: int = 3) -> list[dict]:
    """Les k morceaux les plus proches de la question, du plus proche au moins proche."""
    q = normaliser(embed([question]))[0]
    scores = index.vecteurs @ q
    meilleurs = np.argsort(scores)[::-1][:k]
    return [
        {
            "source": index.morceaux[i]["source"],
            "texte": index.morceaux[i]["texte"],
            "score": round(float(scores[i]), 3),
        }
        for i in meilleurs
    ]
```

Suite complète de tests après les sprints 1 et 2 (`python -m pytest`) : **`73 passed, 4 warnings in 171.95s`**, et `ruff check maintai tests ui` : **`All checks passed!`**.

Top 3 obtenu sur l'index par défaut (`60 mots, chevauchement 15`) pour la question `"Que faire si la vibration dépasse 15 mm/s ?"` :

```
55 morceaux de 60 mots (chevauchement 15), vecteurs de 1024 nombres, 96 s -> ...\index
0.668  procedure_vibration.md           # Procédure : vibration anormale Cette procédure s'applique à toutes l...
0.634  procedure_vibration.md           et 15 mm/s, la machine reste en service mais une inspection est progra...
0.575  procedure_vibration.md           dans le registre de maintenance. La remise en service n'est autorisée ...
hit@3 = 0.87 (13/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
hit@1 = 0.53 (8/15 questions)
```

Sorties de `python -m maintai.rag.index` et `python -m maintai.rag.evaluate` (et `-k 1`) pour nos deux tailles comparées (`30/10` et `150/30`) :

```
=== --taille 30 --chevauchement 10 ===
118 morceaux de 30 mots (chevauchement 10), vecteurs de 1024 nombres, 108 s -> ...\index
hit@3 = 0.73 (11/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Pourquoi la presse 3 est-elle tombée en panne en 2024 ?
  ratée : Quelle pression doit-on avoir aux prises d'air de l'atelier ?
hit@1 = 0.53 (8/15 questions)
  ratée : Que faire si la vibration dépasse 15 mm/s ?
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Tous les combien faut-il vidanger l'huile de la presse hydraulique ?
  ratée : Quelles sont les étapes pour mettre une machine en sécurité avant de la réparer ?
  ratée : Pourquoi la presse 3 est-elle tombée en panne en 2024 ?
  ratée : Quelle pression doit-on avoir aux prises d'air de l'atelier ?
  ratée : Combien de temps faut-il pour recharger un chariot élévateur ?

=== --taille 150 --chevauchement 30 ===
22 morceaux de 150 mots (chevauchement 30), vecteurs de 1024 nombres, 64 s -> ...\index
hit@3 = 0.87 (13/15 questions)
  ratée : Où faut-il jeter les chiffons pleins d'huile ?
  ratée : Quand a-t-on changé la courroie du compresseur C1 ?
hit@1 = 0.67 (10/15 questions)
  ratée : Le moteur de la presse est brûlant, faut-il l'arrêter ?
  ratée : Le compresseur fait un bruit de métal quand il démarre, d'où ça vient ?
  ratée : Que se passe-t-il si la pompe tourne sans eau ?
  ratée : Où faut-il jeter les chiffons pleins d'huile ?
  ratée : Quand a-t-on changé la courroie du compresseur C1 ?
```

| Taille, chevauchement | Morceaux | Durée de l'index (s) | hit@1 | hit@3 |
|---|---|---|---|---|
| `30, 10` | 118 | 108 s | `0.53` (8/15) | `0.73` (11/15) |
| `60, 15` *(référence)* | 55 | 96 s | `0.53` (8/15) | `0.87` (13/15) |
| `150, 30` | 22 | 64 s | `0.67` (10/15) | `0.87` (13/15) |

Une question ratée : quel morceau la recherche a-t-elle rendu à la place, et pourquoi selon vous ?

- **Question ratée (avec `150, 30`) :** `"Où faut-il jeter les chiffons pleins d'huile ?"` (source attendue : `manuel_atelier.md`, passage attendu : `"fût rouge"`).
- **Top 3 rendu par la recherche :**
  ```
  0.435  manuel_atelier.md           les poubelles ordinaires. Les huiles usagées sont vidées dans la cuve ...
  0.369  procedure_lubrification.md  # Procédure : lubrification des roulements Un roulement mal graissé ch...
  0.347  notice_tour.md              # Notice : tour à commande numérique TN-400 (tours T1 et T2) ## Descri...
  ```
- **Explication :** Le découpage en blocs fixes de 150 mots (pas de 120) a tranché exactement au milieu de la phrase `« Les chiffons et absorbants souillés d'huile vont dans le fût rouge du local technique, jamais dans les poubelles ordinaires. »`. Le premier morceau de `manuel_atelier.md` contient `"fût rouge"` tout à la fin, mais son vecteur est dilué par quatre autres sections sans rapport (horaires, EPI, air comprimé, éclairage) ; il n'entre donc pas dans le top 3. Le deuxième morceau commence juste après (`"les poubelles ordinaires. Les huiles usagées..."`) — il est bien choisi en rang 1 car il parle de poubelles et d'huiles usagées, mais il ne contient plus `"fût rouge"`. Les rangs 2 et 3 (`procedure_lubrification.md` et `notice_tour.md`) remontent à cause du champ lexical de l'huile, avec des scores faibles (`0.369` et `0.347`). Un phénomène identique explique le second échec en `150, 30` (`"Quand a-t-on changé la courroie du compresseur C1 ?"`), où la coupure passe juste après `"14 avril : compresseur C1, remplacement de la courroie"`.

## 4. Décision : l'ADR 007 « taille des morceaux »

Voir [docs/adr/007-taille-des-morceaux.md](docs/adr/007-taille-des-morceaux.md) : choix de **150 mots, chevauchement 30** (`hit@1 = 0.67`, `hit@3 = 0.87`, indexation en `64 s`), en documentant le compromis sur la taille du contexte (~450 mots pour `k = 3`) qui sera lu par `qwen2.5:1.5b` en séance 11.

## 5. Questions de compréhension

1. **Pourquoi `extraire_incident` reçoit-elle le LLM en paramètre ? Que se passerait-il dans la CI de GitHub sinon ?**
   Passer le LLM en paramètre (`llm: LLM`, injection de dépendance) découple la logique d'extraction et de validation du fournisseur réel. En production on passe `ollama_incident`, et changer Ollama pour une API cloud ne modifie qu'une seule fonction. Dans les tests unitaires et la CI GitHub, on passe un `faux_llm` déterministe et instantané. Sans ce paramètre, les tests tenteraient de contacter `http://localhost:11434` sur le runner `ubuntu-latest` de GitHub Actions où Ollama et le modèle ne sont ni installés ni démarrés : la CI échouerait immédiatement avec `ConnectError` (ou serait lente et non déterministe).

2. **Votre test `test_une_reponse_invalide_est_renvoyee_une_fois_avec_l_erreur` passe. Prouve-t-il que le vrai modèle corrige ses erreurs ?**
   **Non.** Ce test utilise un `faux_llm` qui renvoie une première réponse invalide (`"urgence": 7`) puis une seconde réponse valide codée en dur. Il prouve uniquement que **notre code Python** (`extraire_incident`) détecte la `ValidationError`, ajoute le message d'erreur à la consigne, rappelle la fonction `llm` une seconde fois et valide le retour. Il ne prouve absolument pas que le vrai modèle `qwen2.5:1.5b` saura comprendre le message d'erreur et produire un JSON valide ou exact au second essai.

3. **Pourquoi faut-il le même modèle d'embedding pour l'index et pour les questions ?**
   Chaque modèle d'embedding projette les textes dans son propre espace vectoriel (dimensions, axes sémantiques et géométrie appris pendant son entraînement). Les vecteurs produits par deux modèles différents ne vivent pas dans le même espace (et n'ont souvent même pas la même dimension) : calculer un produit scalaire ou une similarité cosinus entre un vecteur de document issu d'un modèle A et un vecteur de question issu d'un modèle B n'a aucun sens mathématique ni sémantique.

4. **Un score de 0,40 entre une question et un morceau : est-ce une bonne correspondance ?**
   **Non, c'est généralement faible / proche du bruit.** Comme observé avec `qwen3-embedding:0.6b` (le polycopié donne ~0,38 pour deux phrases sans rapport et ~0,63 pour deux phrases de même sens ; et dans nos propres mesures, les vrais passages pertinents de `procedure_vibration.md` obtiennent `0,668` et `0,634`, alors que des documents hors sujet comme `procedure_lubrification.md` ou `notice_tour.md` sur la question des chiffons obtiennent `0,369` et `0,347`), un score autour de `0,40` indique plutôt une proximité lexicale superficielle ou une absence de vrai bon passage. De plus, la recherche top-$k$ renvoie toujours $k$ morceaux même si aucun document du corpus ne contient la réponse : un score autour de `0,40` doit donc alerter sur un faible niveau de confiance.

## 6. Le rendu Git

- **Dépôt :** https://github.com/ZAKii4/application_intelligente
- **Emplacement (selon l'arborescence du dépôt) :** `TPs/TP8/malak_zaoufy/maintai-starter-tp8` (et `.github/workflows/ci.yml` à la racine pointant vers ce dossier)
- **Branche :** `main` (commit `d540b21`)
- **État de la CI GitHub Actions :** **verte (`success`)** — jobs `test` et `image` réussis : https://github.com/ZAKii4/application_intelligente/actions/runs/52725541659
- **Vérifications locales avant push :** `ruff check maintai tests ui` (`All checks passed!`), `python -m pytest` (`73 passed`), `git status` propre (ni `.venv/`, ni `index/`, ni `models/`, ni `data/*.csv`).

## 7. Ce qui reste flou

Les mécanismes vus dans cette séance (sortie structurée via schéma JSON + Pydantic, injection de dépendance pour tester sans Ollama, découpage avec chevauchement, embeddings normalisés et `hit@k`) sont bien compris. Un point intéressant à approfondir pour la suite (séance 11) est l'amélioration du découpage — par exemple découper selon les titres Markdown (`##`) plutôt qu'à nombre de mots fixe pour éviter de couper une phrase en deux comme sur `manuel_atelier.md` ou `registre_maintenance_2025.md` — ainsi que la gestion d'un seuil minimal de similarité cosinus pour savoir quand le corpus ne contient pas la réponse.
