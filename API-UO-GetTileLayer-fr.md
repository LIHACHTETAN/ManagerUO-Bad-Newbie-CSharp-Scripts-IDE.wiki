# UO.GetTileLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le numéro de couche d'équipement à partir de l'entrée tiledata.

## Syntaxe exacte

```text
UO.GetTileLayer(group:Any, tileId:Any) -> Integer
```

## Paramètres

- `group` — 0 - table des terres (land) ; 1 - tableau des graphic statiques. L'implémentation considère tout group différent de zéro comme une deuxième table ; utilisez 0 ou 1.
- `tileId` — Graphic/type enregistre dans tiledata, généralement l'entier 0…65535. Ce n'est pas le serial d'un objet ou un indice de statique à l'intérieur d'une cellule.

## Retour

Integer — numéro de la couche d'équipement graphic : par exemple 1=Rhand, 2=Lhand, 21=Backpack. Pour le sol, l'entrée manquante ou la couche nulle, 0 est renvoyé. Ce n'est pas l'ordre de la statique dans une cellule, ni dans un sol, ni dans Z.

## Comportement

- Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est identique.
- La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetTileLayer

Lit le numéro de couche d'équipement à partir de l'entrée tiledata. A ce stade, les `GetTileDataProperties` sont appelés. Cette commande lit l'entrée de référence graphic ; les coordonnées mondiales ne sont pas nécessaires. group=0 et group=1 sélectionnent des tables différentes même si tileId est identique. La propriété est lue à partir des données graphic, et non à partir de l'état actuel d'un élément particulier.

```csharp
public int GetTileLayer(InjectionValue group, InjectionValue tileId)
        {
            int tileGroup = NumberConversions.ToInt(group);
            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();
            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetTileLayer`.

#### 2. GetTileDataProperties

La méthode `GetTileDataProperties` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTileDataProperties`.

Résultat de la commande externe : Integer - numéro de la couche d'équipement graphic : par exemple 1=Rhand, 2=Lhand, 21=Backpack. Pour le sol, l'entrée manquante ou la couche nulle, 0 est renvoyé. Ce n'est pas l'ordre de la statique dans une cellule, ni dans un sol, ni dans Z.


## Exemples

### Lisez la propriété du célèbre static graphic

```vb
# Lisez la propriété du célèbre static graphic
#
# Lit le numéro de couche d'équipement à partir de l'entrée tiledata.
#
# Integer — numéro de la couche d'équipement graphic : par exemple 1=Rhand, 2=Lhand,
# 21=Backpack. Pour le sol, l'entrée manquante ou la couche nulle, 0 est renvoyé. Ce n'est pas
# l'ordre de la statique dans une cellule, ni dans un sol, ni dans Z.

SUB Main()
    # group=1 sélectionne static tiledata ; tileId=0x0CCA - Arbre graphic.
    # value contient le résultat décrit dans la section Retours ; sa signification ne coïncide pas
    # avec serial.

    # group=1 sélectionne static tiledata ; tileId=0x0CCA - Arbre graphic.
    VAR value = UO.GetTileLayer(1, 0x0CCA)
    IF value = 1 THEN
        UO.Print('Right-hand graphic')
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
# Lit le numéro de couche d'équipement à partir de l'entrée tiledata.
#
# Integer — numéro de la couche d'équipement graphic : par exemple 1=Rhand, 2=Lhand,
# 21=Backpack. Pour le sol, l'entrée manquante ou la couche nulle, 0 est renvoyé. Ce n'est pas
# l'ordre de la statique dans une cellule, ni dans un sol, ni dans Z.

SUB Main()
    # FindType renvoie serial. GetType le transforme en graphic numérique.
    # group=1 est utilisé pour les éléments ; dans tileId, graphic est transmis, pas item.

    # FindType renvoie serial. GetType le transforme en graphic numérique.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileLayer(1, graphic)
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
# Lit le numéro de couche d'équipement à partir de l'entrée tiledata.
#
# Integer — numéro de la couche d'équipement graphic : par exemple 1=Rhand, 2=Lhand,
# 21=Backpack. Pour le sol, l'entrée manquante ou la couche nulle, 0 est renvoyé. Ce n'est pas
# l'ordre de la statique dans une cellule, ni dans un sol, ni dans Z.

SUB Main()
    # Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la
    # carte actuelle.
    # land[0] contient des terrains graphic. group=0 choisit land tiledata. Pour
    # GetTileLayer/GetTileHeight, le sol donne 0.

    # Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileLayer(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les deux premiers arguments GetLandscapeTile sont le monde actuel X/Y ; la troisième est la carte actuelle.
- land[0] contient des terrains graphic. group=0 choisit land tiledata. Pour GetTileLayer/GetTileHeight, le sol donne 0.

---

[ru](API-UO-GetTileLayer) · [en](API-UO-GetTileLayer-en) · [uk](API-UO-GetTileLayer-uk) · [de](API-UO-GetTileLayer-de) · [fr](API-UO-GetTileLayer-fr) · [it](API-UO-GetTileLayer-it) · [es](API-UO-GetTileLayer-es) · [zh-tw](API-UO-GetTileLayer-zh-tw) · [ja](API-UO-GetTileLayer-ja) · [ko](API-UO-GetTileLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
