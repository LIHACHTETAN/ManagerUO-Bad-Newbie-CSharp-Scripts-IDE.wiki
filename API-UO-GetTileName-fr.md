# UO.GetTileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le nom graphic à partir de l'entrée tiledata.

## Syntaxe exacte

```text
UO.GetTileName(group:Any, tileId:Any) -> String
```

## Paramètres

- `group` — 0 - table des terres (land) ; 1 - tableau des graphic statiques. L'implémentation considère tout group différent de zéro comme une deuxième table ; utilisez 0 ou 1.
- `tileId` — Graphic/type enregistre dans tiledata, généralement l'entier 0…65535. Ce n'est pas le serial d'un objet ou un indice de statique à l'intérieur d'une cellule.

## Retour

String - nom issu des fichiers du jeu tiledata. Une chaîne vide signifie un nom vide ou un tileId non valide. Le nom est tiré des ressources du jeu et n'est pas automatiquement traduit dans la langue de l'interface IDE. Ce n'est pas le nom d'un élément spécifique du serveur.

## Comportement

- Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est identique.
- La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetTileName

Lit le nom graphic à partir de l'entrée tiledata. A ce stade, les `GetTileDataName` sont appelés. Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est identique. La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

```csharp
public string GetTileName(InjectionValue group, InjectionValue tileId)
            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetTileName`.

#### 2. GetTileDataName

La méthode `GetTileDataName` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTileDataName`.

Résultat de la commande externe : String - nom issu des fichiers du jeu tiledata. Une chaîne vide signifie un nom vide ou un tileId non valide. Le nom est tiré des ressources du jeu et n'est pas automatiquement traduit dans la langue de l'interface IDE. Ce n'est pas le nom d'un élément spécifique du serveur.


## Exemples

### Lisez la propriété du célèbre static graphic

```vb
# Lisez la propriété du célèbre static graphic
#
# Lit le nom graphic à partir de l'entrée tiledata.
#
# String - nom issu des fichiers du jeu tiledata. Une chaîne vide signifie un nom vide ou un
# tileId non valide. Le nom est tiré des ressources du jeu et n'est pas automatiquement traduit
# dans la langue de l'interface IDE. Ce n'est pas le nom d'un élément spécifique du serveur.

SUB Main()
    # group=1 sélectionne static tiledata ; tileId=0x0CCA - Arbre graphic.
    # value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas
    # avec serial.

    # group=1 sélectionne static tiledata ; tileId=0x0CCA - Arbre graphic.
    VAR value = UO.GetTileName(1, 0x0CCA)
    IF value <> '' THEN
        UO.Print(value)
    ELSE
        UO.Print('No tiledata name')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- group=1 sélectionne static tiledata ; tileId=0x0CCA - Arbre graphic.
- value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas avec serial.

### Lire la propriété graphic de l'élément trouvé

```vb
# Lire la propriété graphic de l'élément trouvé
#
# Lit le nom graphic à partir de l'entrée tiledata.
#
# String - nom issu des fichiers du jeu tiledata. Une chaîne vide signifie un nom vide ou un
# tileId non valide. Le nom est tiré des ressources du jeu et n'est pas automatiquement traduit
# dans la langue de l'interface IDE. Ce n'est pas le nom d'un élément spécifique du serveur.

SUB Main()
    # FindType renvoie serial. GetType le transforme en graphic numérique.
    # group=1 est utilisé pour les éléments ; dans tileId, graphic est transmis, pas item.

    # FindType renvoie serial. GetType le transforme en graphic numérique.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileName(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- FindType renvoie serial. GetType le transforme en graphic numérique.
- group=1 est utilisé pour les éléments ; dans tileId, graphic est transmis, pas item.

### Lire la propriété du terrain sous le caractère

```vb
# Lire la propriété du terrain sous le caractère
#
# Lit le nom graphic à partir de l'entrée tiledata.
#
# String - nom issu des fichiers du jeu tiledata. Une chaîne vide signifie un nom vide ou un
# tileId non valide. Le nom est tiré des ressources du jeu et n'est pas automatiquement traduit
# dans la langue de l'interface IDE. Ce n'est pas le nom d'un élément spécifique du serveur.

SUB Main()
    # Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la
    # carte actuelle.
    # land[0] contient des terrains graphic. group=0 choisit land tiledata. Pour
    # GetTileLayer/GetTileHeight, le sol donne 0.

    # Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileName(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
- land[0] contient des terrains graphic. group=0 choisit land tiledata. Pour GetTileLayer/GetTileHeight, le sol donne 0.

---

[ru](API-UO-GetTileName) · [en](API-UO-GetTileName-en) · [uk](API-UO-GetTileName-uk) · [de](API-UO-GetTileName-de) · [fr](API-UO-GetTileName-fr) · [it](API-UO-GetTileName-it) · [es](API-UO-GetTileName-es) · [zh-tw](API-UO-GetTileName-zh-tw) · [ja](API-UO-GetTileName-ja) · [ko](API-UO-GetTileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
