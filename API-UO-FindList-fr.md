# UO.FindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche les éléments téléchargés ou mobiles sur plusieurs type/hue. Renvoie le premier serial sous forme de chaîne et stocke l'intégralité du résultat ordonné pour FindItem, FindCount et GetFoundItems.

## Syntaxe exacte

```text
UO.FindList(list:Any) -> String
UO.FindList(list:Any, container:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> String
UO.FindList(list:Any, container:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any, includeIgnored:Any) -> String
```

## Paramètres

- `list` — Nom d'ensemble non vide AddFindList ; ou un tableau plat de valeurs numériques type ; ou une chaîne de types délimités par |, une virgule, un point-virgule ou un espace, comme "0x0EED|0x0F7A". Les types tableau/chaîne utilisent n’importe quel hue. Les paires [type,hue] au sein d'un tableau ne sont pas prises en charge ; pour hue, créez un ensemble nommé. L'ordre des entrées détermine la priorité. Le Graphic/type de l'article est soit un body, soit un mobile, et non un serial. Généralement Integer 0..65535, y compris 0x0EED ; -1 ou 0xFFFF désigne n'importe quel type lors de la recherche. Fournissez une valeur par entrée. Plusieurs types sont ajoutés par des appels séparés.
- `container` — -1 par défaut : éléments dont le conteneur racine est un personnage (y compris les sacs et équipements imbriqués). "my" = -1. ground, "ground", UO.Ground(), numérique 0 ou 1 sélectionnent le monde : éléments au sol et mobiles, sauf self. Le conteneur "backpack" ou serial >1 recherche uniquement le contenu direct, sans récursion. L'alias de l'objet est résolu en serial ; un alias incorrect peut donner 0, alors vérifiez-le auprès de GetSerial à l'avance.
- `distance` — Rayon non négatif des cellules selon max(abs(dx),abs(dy)) ; diagonale - une cellule. Affecte la recherche de ground ; le contenu direct du conteneur n'est pas limité par la distance. Par défaut et avec un argument négatif, UO.FindDistance() est prise. 0 - le même X/Y.
- `notoriety` — -1 par défaut, n'importe quel code. Un nombre, une chaîne "5|6" ou un tableau plat de nombres spécifie les codes autorisés mobiles ; Avec ce filtre, les Items sont exclus. Codes : 0 inconnu, 1 innocent, 2 ally, 3 gray, 4 criminal, 5 enemy, 6 murderer, 7 invulnerable ; le sens de la relation est déterminé par le serveur. Un masque vide/any/-1 sans codes spécifiques ne limite pas. Lors du mélange de wildcard et de codes, les codes spécifiques restent une limitation. Les jetons non numériques sont ignorés à côté des jetons valides ; un masque composé uniquement de jetons erronés ne trouve rien.
- `nearest` — La valeur par défaut est FALSE. FALSE/0 : écrivez d'abord la priorité list, puis la priorité inférieure serial. TRUE/1 : Distance d'abord, puis priorité à l'enregistrement, puis serial. Il s'agit d'une commande, pas d'un filtre supplémentaire.
- `maxZ` — Différence absolue acceptable entre Z et le caractère inclus. Par défaut ou si l'argument est négatif, UO.FindVertical() est utilisé ; 0 autorise uniquement le même Z. Pour un conteneur serial explicite >1, prenez Z du conteneur chargé (s'il n'y en a pas, Z choses) ; pour les autres modes - candidat Z. Les coordonnées de la chose dans gump ne sont pas la hauteur du monde.
- `includeIgnored` — Par défaut, FALSE : les serial de Ignore d'un runtime donné sont exclus. TRUE/1 les inclut uniquement dans cette recherche et n'efface pas Ignore.

## Retour

String : hex-serial du premier résultat (par exemple "0x40000011") ou la chaîne vide "" s'il n'y a pas de correspondance. Il s'agit de ID, pas de type, de quantité et non de Boolean : vérifiez result <> "", pas result = TRUE. Avec une requête normale non vide, FindItem stocke le même ID sous forme de nombre, FindCount() - le nombre d'objets distinct, GetFoundItems() - un tableau de leurs serial numériques.

## Comportement

- Arguments de position 1 à 7 ; Vous ne pouvez sauter que la queue. Pour spécifier maxZ, transmettez explicitement les arguments précédents. La recherche est synchrone en fonction de l'état chargé localement : n'ouvre pas le conteneur, ne charge pas le contenu, ne vérifie pas la ligne de vue/disponibilité et n'attaque pas.
- Chaque objet est inclus une fois, même s'il répond à plusieurs règles. Sa priorité est la première entrée correspondante. Le nom inconnu tente d'être analysé comme une chaîne de type ; type/hue illisible provoque une erreur de conversion.
- Une requête non vide efface les FindItem/FindCount/GetFoundItems précédents avant la sélection ; aucune correspondance ne laisse des résultats vides. Exception : un tableau vide ou une chaîne vide list renvoie "" AVANT d'appeler la recherche et conserve les résultats précédents. Ne considérez pas FindCount comme un nouveau résultat après un tel appel.
- La modification des définitions de AddFindList/ClearFindList/DeleteFindList ne modifie pas l'ensemble déjà trouvé. Une autre recherche dans ce runtime remplace FindItem et le tableau global, alors enregistrez GetFoundItems avant la recherche imbriquée.
- Les définitions sont dans l'état de script donné runtime. Indépendant autre runtime a son propre ensemble ; La fermeture de la fenêtre IDE n'efface pas ces règles. Il ne s'agit pas d'un fichier de paramètres ni d'une liste d'objets de jeu globaux.
- AddFindList ajoute l'entrée à la fin ; les répétitions ne sont pas supprimées. Pour réapprovisionner votre poste, appelez d'abord ClearFindList("name"). La modification des définitions n’efface pas les FindItem/FindCount/GetFoundItems déjà reçus.
- L'enregistrement stocke les champs de texte. Le littéral numérique 0x0EED est stocké sous "3821", la chaîne "0x0EED" est stockée sous "0x0EED". La recherche convertit les deux options en nombre et DeleteFindList compare exactement le texte enregistré. Utilisez le même formulaire lors de l’ajout et de la suppression.
- Le nom inconnu dans FindList n'est pas un ensemble enregistré vide : le moteur tente de l'analyser comme une liste de types numériques. Un nom non numérique provoque une erreur de conversion. Après avoir supprimé la dernière entrée, créez un nouvel ensemble avant de rechercher ce nom.

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. CompactFindList

Résout une liste nommée ou analyse les types, remplace defaults ; convertit le conteneur et le masque notoriety.

Transfère les tableaux individuels type/hue et toutes les restrictions vers bridge.FindList ; serial se transforme en chaîne hex.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindList`.

#### 2. ParseIntMask

Collecte les codes autorisés ; Le masque invalid-only reçoit un marqueur négatif spécial.

Ce marqueur ne doit indiquer aucune correspondance, ni une recherche illimitée.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 3. FindList

Réinitialise les résultats précédents, vérifie type/hue, conteneur, Ignore, distance, Z et notoriety.

Sélectionne uniquement les objets chargés ; Le masque invalid-only laisse immédiatement un résultat vide.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

#### 4. MatchesFindContainer

Fait la distinction entre la racine de votre propre inventaire, le sol et le contenu direct du conteneur spécifié.

Le rayon est appliqué en mode ground.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MatchesFindContainer`.

#### 5. RegisterFound

Après le tri, écrit le serial correspondant et le nombre d'unités dans le résultat global.

Le premier serial spécifie la valeur de retour ; les objets en double ne sont pas ajoutés.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `RegisterFound`.

L'assistant BASIC ci-dessous montre la configuration et l'utilisation du résultat ; la traversée des collections internes du monde reste au sein du client.


## Exemples

### Sélectionnez une ressource par priorité et déplacez une pile

```vb
SUB BuildLoot()
    # Effacer uniquement notre ensemble évite les doublons lors d’un nouvel appel.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    VAR item = UO.FindList("loot", ground, 2, -1, FALSE, 5)
    IF item = "" THEN
        RETURN
    END IF
    # count=0 : toute la pile sélectionnée. Le serveur vérifie la possibilité de transfert.
    VAR accepted = UO.MoveItem(item, 0, "backpack")
    IF accepted = 0 THEN
        UO.Print("Move was not accepted")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Au FALSE, l'or a la priorité sur le deuxième type, même à une plus grande distance. Les rayons 2 et maxZ=5 limitent les candidats ; ils ne garantissent pas le droit de récupérer la chose.
- Il s'agit d'une véritable action de jeu : seul le premier objet trouvé est transféré. Le résultat MoveItem ne signifie pas que le serveur a confirmé l'intégralité du déplacement.

### Enregistrez le mobile le plus proche parmi deux notoriety

```vb
SUB Main()
    # Une chaîne de types sans liste nommée, n'importe quel hue.
    VAR target = UO.FindList("0x0190|0x0191", ground, 12, "5|6", TRUE, 10, FALSE)
    IF target <> "" THEN
        UO.AddObject("candidate", target)
        UO.Print("Candidate: " + UO.GetName(target))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Sept paramètres : deux body, monde, rayon 12, codes 5 ou 6, le plus proche en premier, différence Z pas plus que 10, ignoré exclu. Il n’y a que sélection et sauvegarde ; le script attaquant doit vérifier séparément les conditions appropriées.

### Compter les stocks de plusieurs types à partir d'un tableau

```vb
SUB Main()
    DIM types[1]
    types[0] = 0x0EED
    types[1] = 0x0F7A
    VAR first = UO.FindList(types, "backpack")
    VAR total = 0
    IF first <> "" THEN
        VAR items = UO.GetFoundItems()
        FOR EACH item IN items
            # ID -> quantité de cette pile particulière.
            total += UO.FindCount(item)
        NEXT
    END IF
    IF total < 100 THEN
        UO.Print("Stock below limit: " + CStr(total))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- DIM types[1] crée les index 0 et 1 dans ce moteur. Les unités des deux types sont additionnées, pas le nombre de piles. backpack est limité au contenu direct ; Les sacs insérés ne sont pas inclus ici.

---

[ru](API-UO-FindList) · [en](API-UO-FindList-en) · [uk](API-UO-FindList-uk) · [de](API-UO-FindList-de) · [fr](API-UO-FindList-fr) · [it](API-UO-FindList-it) · [es](API-UO-FindList-es) · [zh-tw](API-UO-FindList-zh-tw) · [ja](API-UO-FindList-ja) · [ko](API-UO-FindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
