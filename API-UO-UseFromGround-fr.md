# UO.UseFromGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Recherche un objet du graphic donné sur le terrain/dans le monde et provoque immédiatement son application. Généralement utilisé pour les objets à proximité, comme l'ouverture d'un sac à dos. Caractéristique importante de ce runtime : la recherche est basée sur FindType et peut également trouver mobile avec un tel body ; il ne s'agit pas strictement d'un échantillon item-only. Pour les éléments avec un rayon explicite et une sélection la plus proche, utilisez UseType(..., ground, ...).

## Syntaxe exacte

```text
UO.UseFromGround(type:Any) -> Integer
UO.UseFromGround(type:Any, color:Any) -> Integer
```

## Paramètres

- `type` — Obligatoire graphic. Par exemple, 0x0E75 est un sac à dos. Nombre ou chaîne numérique hex ; nombre négatif/0xFFFF - n'importe quel graphic. Les valeurs corporelles telles que 0x0190 (homme) et 0x0191 (femme) peuvent sélectionner mobile ; ne les remplacez pas par l'article type. Deux types ne sont pas transmis en même temps par ce formulaire.
- `color` — hue en option, -1 par défaut (n'importe lequel). Nombre négatif/0xFFFF - n'importe lequel, 0 - uniquement hue 0. Il n'y a pas d'autres paramètres : container, distance, nearest et maxZ ne sont pas ajoutés à cette commande.

## Retour

Integer - serial du premier objet trouvé, transmis à UseObject ou 0. Ce n'est pas le nombre d'objets, ni graphic ni TRUE/FALSE. L'objet peut être trouvé, mais le serveur peut ne pas autoriser son utilisation. Vérifiez id <> 0 et séparément l'effet de jeu attendu.

## Comportement

- Utilise les FindDistance et FindVertical actuels, prend en compte Ignore. Le conteneur de recherche est corrigé comme ground, le contenu imbriqué n'est pas parcouru. Mobiles exclut self ; il n'y a pas de restriction distincte sur la vie/visibilité/notoriety.
- Met à jour FindItem/FindCount/GetFoundItems avec toutes les correspondances de recherche, mais applique uniquement le premier résultat. Le plus proche n’est pas garanti ; les éléments du monde sont vérifiés avant mobiles.
- Ne récupère pas un objet dans le sac à dos, ne déplace pas le personnage, n'attend pas la réponse du serveur ni la fin de target. S'il n'y a pas de correspondance, imprime un message. Pour effectuer une recherche sans action, utilisez [UO.FindType](API-UO-FindType-fr).

### Fonctions internes : séquence d'exécution

La mise en œuvre de ce moteur est décrite ci-dessous. Les noms de méthodes internes ne sont pas des commandes BASIC supplémentaires.

#### 1. UseFromGround

Transfère type, color, ground=1, default range et recursive=false vers bridge.FindType.

Pour une valeur non nulle, serial appelle UseObject et renvoie ce serial.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseFromGround`.

#### 2. FindType

Réinitialise Find*, fait le tour des objets du monde, puis mobiles avec le même filtre.

Enregistre toutes les correspondances et renvoie le premier ID.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

Les assistants suivants modifient temporairement les paramètres de recherche et les restaurent sur Finally.


## Exemples

### Ouvrir un sac à dos de type standard couché

```vb
# Ouvrir un sac à dos de type standard couché
#
# Recherche un objet du graphic donné sur le terrain/dans le monde et provoque immédiatement son application. Habituellement
# utilisé pour les objets à proximité, par exemple pour ouvrir un sac à dos. Caractéristique importante
# ce runtime : la recherche est basée sur FindType et peut également trouver mobile avec ce body ; ce n'est pas
# strictement échantillon item-only. Pour les éléments avec un rayon explicite et une sélection la plus proche, utilisez
# UseType(..., ground, ...).
#
# Integer - serial du premier objet trouvé, transmis à UseObject ou 0. Ce n'est pas un numéro
# objets, pas graphic et non TRUE/FALSE. L'objet peut être trouvé, mais le serveur peut le refuser
# demande. Vérifiez id <> 0 et séparément l'effet de jeu attendu.

SUB Main()
    # type uniquement ; n'importe quel hue. Les FindDistance/FindVertical actuels sont utilisés. bag - ID en premier
    # résultat, et pas nécessairement le plus proche. Le contenu ne s'ouvrira que si le serveur le permet.

    VAR bag = UO.UseFromGround(0x0E75)
    IF bag <> 0 THEN
        UO.AddObject("ground_bag", bag)
    ELSE
        UO.Print("No loaded ground backpack matches the search settings")
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- type uniquement ; n'importe quel hue. Les FindDistance/FindVertical actuels sont utilisés. bag - ID du premier résultat, et pas forcément le plus proche. Le contenu ne s'ouvrira que si le serveur le permet.

### Placez un sac à dos de la couleur souhaitée à côté, à la même hauteur.

```vb
SUB Main()
    VAR oldDistance = UO.FindDistance()
    VAR oldZ = UO.FindVertical()
    TRY
        UO.FindDistance(2)
        UO.FindVertical(0)
        # 0x0044 est un hue spécifique, pas une quantité ou une distance.
        VAR bag = UO.UseFromGround(0x0E75, 0x0044)
        IF bag <> 0 THEN
            UO.AddObject("colored_ground_bag", bag)
        END IF
    FINALLY
        UO.FindDistance(oldDistance)
        UO.FindVertical(oldZ)
    END TRY
END SUB
```

**Explication des paramètres et du déroulement:**

- La recherche est limitée à deux cellules et au même Z. La couleur 0x0044 est donnée à titre d'exemple : remplacez-la par hue de votre article. Les paramètres sont restaurés même en cas d'erreur.

### Fonction complète avec rayon de recherche explicite

```vb
FUNCTION OpenGroundBagWithin(radius)
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(radius)
        RETURN UO.UseFromGround(0x0E75, -1)
    FINALLY
        UO.FindDistance(previous)
    END TRY
END FUNCTION

SUB Main()
    VAR selected = OpenGroundBagWithin(2)
    IF selected <> 0 THEN
        # Retirez la fenêtre de ce sac à dos après l'avoir vu, pas un autre conteneur.
        WAIT(3000)
        UO.CloseClientUIWindow(3, selected)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- radius spécifie FindDistance, et non le troisième argument UseFromGround. 3000 ms - temps de visualisation de l'exemple, pas de confirmation d'ouverture ; type de fenêtre 3 - conteneur. Les résultats de cette recherche restent dans Find*.

---

[ru](API-UO-UseFromGround) · [en](API-UO-UseFromGround-en) · [uk](API-UO-UseFromGround-uk) · [de](API-UO-UseFromGround-de) · [fr](API-UO-UseFromGround-fr) · [it](API-UO-UseFromGround-it) · [es](API-UO-UseFromGround-es) · [zh-tw](API-UO-UseFromGround-zh-tw) · [ja](API-UO-UseFromGround-ja) · [ko](API-UO-UseFromGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
