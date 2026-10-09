# UO.GetStaticTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit l’entrée d’aide étendue static graphic à partir de tiledata.

## Syntaxe exacte

```text
UO.GetStaticTileData(Tile:Any) -> Any
```

## Paramètres

- `Tile` — Enregistrements Graphic/type, pas serial et pas d'index à l'intérieur de la cellule. La table statique est sélectionnée par le nom de la commande lui-même.

## Retour

Array à partir des champs 17 pour graphic valide. Tous les champs Integer, sauf name (String) :

- `[0] graphic` - Enregistrements graphic/type.
- `[1] flags` — bits d'indicateur d'ordre inférieur 32.
- `[2] name` - nom de tiledata (String).
- `[3] weight` - poids de tiledata.
- `[4] layer` — numéro de couche d'équipement.
- `[5] count` est le champ Count de tiledata, pas le nombre d'éléments dans le monde.
- Animations `[6] animId` - ID.
- `[7] hue` - hue de tiledata.
- `[8] lightIndex` — indice de source lumineuse.
- `[9] height` - hauteur graphic, pas hauteur mondiale Z.
- `[10] wet` - 1 si wet est installé, sinon 0.
- `[11] impassable` - 1 si impassable, sinon 0.
- `[12] surface` - 1 si surface, sinon 0.
- `[13] foliage` - 1 si foliage, sinon 0.
- `[14] door` - 1 si door, sinon 0.
- `[15] wall` - 1 si wall, sinon 0.
- `[16] container` - 1 si container, sinon 0.

Pour un graphic non valide, il n'existe aucune propriété de référence : le tableau court `[переданный graphic, 0, ""]` est renvoyé. Vérifiez toute la longueur avant de lire les propriétés. Ce n'est pas Pascal record ou une liste d'objets.

## Comportement

- La commande lit tiledata et ne nécessite aucun élément avec ce graphic dans le monde. Les indicateurs décrivent la ressource ; le résultat ne remplace pas une vérification complète de l'itinéraire.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Lit l’entrée d’aide étendue static graphic à partir de tiledata. La commande lit tiledata et ne nécessite aucun élément avec ce graphic dans le monde. Les indicateurs décrivent la ressource ; le résultat ne remplace pas une vérification complète de l'itinéraire.

```csharp
case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

La méthode `BuildTileData` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `BuildTileData`.

#### 3. BuildTileData

La méthode `BuildTileData` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `BuildTileData`.

#### 4. BuildTileData

La méthode `BuildTileData` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `GetTileFlags`, `GetTileDataName`, `GetTileDataProperties` sont appelés.

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `BuildTileData`.

#### 5. GetTileFlags

La méthode `GetTileFlags` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTileFlags`.

#### 6. GetTileDataName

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

#### 7. GetTileDataProperties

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

Résultat de la commande externe : Array à partir des champs 17 pour graphic valide. Tous les champs Integer, sauf name (String) :

- `[0] graphic` - Enregistrements graphic/type.
- `[1] flags` — bits d'indicateur d'ordre inférieur 32.
- `[2] name` - nom de tiledata (String).
- `[3] weight` - poids de tiledata.
- `[4] layer` — numéro de couche d'équipement.
- `[5] count` est le champ Count de tiledata, pas le nombre d'éléments dans le monde.
- Animations `[6] animId` - ID.
- `[7] hue` - hue de tiledata.
- `[8] lightIndex` — indice de source lumineuse.
- `[9] height` - hauteur graphic, pas hauteur mondiale Z.
- `[10] wet` - 1 si wet est installé, sinon 0.
- `[11] impassable` - 1 si impassable, sinon 0.
- `[12] surface` - 1 si surface, sinon 0.
- `[13] foliage` - 1 si foliage, sinon 0.
- `[14] door` - 1 si door, sinon 0.
- `[15] wall` - 1 si wall, sinon 0.
- `[16] container` - 1 si container, sinon 0.

Pour un graphic non valide, il n'existe aucune propriété de référence : le tableau court `[переданный graphic, 0, ""]` est renvoyé. Vérifiez toute la longueur avant de lire les propriétés. Ce n'est pas Pascal record ou une liste d'objets.


## Exemples

### Lire le nom de l'entrée

```vb
# Lire le nom de l'entrée
#
# Lit l’entrée d’aide étendue static graphic à partir de tiledata.
#
# Array à partir des champs 17 pour graphic valide. Tous les champs Integer, sauf name (String)
# :
#
# - `[0] graphic` - Enregistrements graphic/type.
# - `[1] flags` — bits d'indicateur d'ordre inférieur 32.
# - `[2] name` - nom de tiledata (String).
# - `[3] weight` - poids de tiledata.
# - `[4] layer` — numéro de couche d'équipement.
# - `[5] count` est le champ Count de tiledata, pas le nombre d'éléments dans le monde.
# - Animations `[6] animId` - ID.
# - `[7] hue` - hue de tiledata.
# - `[8] lightIndex` — indice de source lumineuse.
# - `[9] height` - hauteur graphic, pas hauteur mondiale Z.
# - `[10] wet` - 1 si wet est installé, sinon 0.
# - `[11] impassable` - 1 si impassable, sinon 0.
# - `[12] surface` - 1 si surface, sinon 0.
# - `[13] foliage` - 1 si foliage, sinon 0.
# - `[14] door` - 1 si door, sinon 0.
# - `[15] wall` - 1 si wall, sinon 0.
# - `[16] container` - 1 si container, sinon 0.
#
# Pour un graphic non valide, il n'existe aucune propriété de référence : le tableau court
# `[переданный graphic, 0, ""]` est renvoyé. Vérifiez toute la longueur avant de lire les
# propriétés. Ce n'est pas Pascal record ou une liste d'objets.

SUB Main()
    # Tile — numérique graphic de la table sélectionnée.
    # data[2] contient le nom. La vérification de la longueur sépare une entrée complète d'une
    # entrée courte d'un graphic invalide.

    # Tile — numérique graphic de la table sélectionnée.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Tile — numérique graphic de la table sélectionnée.
- data[2] contient le nom. La vérification de la longueur sépare une entrée complète d'une entrée courte d'un graphic invalide.

### Vérifier le drapeau booléen individuel

```vb
# Vérifier le drapeau booléen individuel
#
# Lit l’entrée d’aide étendue static graphic à partir de tiledata.
#
# Array à partir des champs 17 pour graphic valide. Tous les champs Integer, sauf name (String)
# :
#
# - `[0] graphic` - Enregistrements graphic/type.
# - `[1] flags` — bits d'indicateur d'ordre inférieur 32.
# - `[2] name` - nom de tiledata (String).
# - `[3] weight` - poids de tiledata.
# - `[4] layer` — numéro de couche d'équipement.
# - `[5] count` est le champ Count de tiledata, pas le nombre d'éléments dans le monde.
# - Animations `[6] animId` - ID.
# - `[7] hue` - hue de tiledata.
# - `[8] lightIndex` — indice de source lumineuse.
# - `[9] height` - hauteur graphic, pas hauteur mondiale Z.
# - `[10] wet` - 1 si wet est installé, sinon 0.
# - `[11] impassable` - 1 si impassable, sinon 0.
# - `[12] surface` - 1 si surface, sinon 0.
# - `[13] foliage` - 1 si foliage, sinon 0.
# - `[14] door` - 1 si door, sinon 0.
# - `[15] wall` - 1 si wall, sinon 0.
# - `[16] container` - 1 si container, sinon 0.
#
# Pour un graphic non valide, il n'existe aucune propriété de référence : le tableau court
# `[переданный graphic, 0, ""]` est renvoyé. Vérifiez toute la longueur avant de lire les
# propriétés. Ce n'est pas Pascal record ou une liste d'objets.

SUB Main()
    # data[11] - champ séparé impassable : 1=true, 0=false.
    # Ce test ne prend pas en compte les autres objets de la cellule ni les capacités du personnage.

    # data[11] - champ séparé impassable : 1=true, 0=false.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        IF data[11] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- data[11] - champ séparé impassable : 1=true, 0=false.
- Ce test ne prend pas en compte les autres objets de la cellule ni les capacités du personnage.

### Imprimer graphic et le masque du drapeau général

```vb
# Imprimer graphic et le masque du drapeau général
#
# Lit l’entrée d’aide étendue static graphic à partir de tiledata.
#
# Array à partir des champs 17 pour graphic valide. Tous les champs Integer, sauf name (String)
# :
#
# - `[0] graphic` - Enregistrements graphic/type.
# - `[1] flags` — bits d'indicateur d'ordre inférieur 32.
# - `[2] name` - nom de tiledata (String).
# - `[3] weight` - poids de tiledata.
# - `[4] layer` — numéro de couche d'équipement.
# - `[5] count` est le champ Count de tiledata, pas le nombre d'éléments dans le monde.
# - Animations `[6] animId` - ID.
# - `[7] hue` - hue de tiledata.
# - `[8] lightIndex` — indice de source lumineuse.
# - `[9] height` - hauteur graphic, pas hauteur mondiale Z.
# - `[10] wet` - 1 si wet est installé, sinon 0.
# - `[11] impassable` - 1 si impassable, sinon 0.
# - `[12] surface` - 1 si surface, sinon 0.
# - `[13] foliage` - 1 si foliage, sinon 0.
# - `[14] door` - 1 si door, sinon 0.
# - `[15] wall` - 1 si wall, sinon 0.
# - `[16] container` - 1 si container, sinon 0.
#
# Pour un graphic non valide, il n'existe aucune propriété de référence : le tableau court
# `[переданный graphic, 0, ""]` est renvoyé. Vérifiez toute la longueur avant de lire les
# propriétés. Ce n'est pas Pascal record ou une liste d'objets.

SUB Main()
    # data[0] répète le graphic transmis, data[1] est un masque de drapeau général.
    # Le masque peut contenir plusieurs bits à la fois ; sa valeur numérique n'est pas serial.

    # data[0] répète le graphic transmis, data[1] est un masque de drapeau général.
    VAR data = UO.GetStaticTileData(0x0CCA)
    IF GetArrayLength(data) = 17 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- data[0] répète le graphic transmis, data[1] est un masque de drapeau général.
- Le masque peut contenir plusieurs bits à la fois ; sa valeur numérique n'est pas serial.

---

[ru](API-UO-GetStaticTileData) · [en](API-UO-GetStaticTileData-en) · [uk](API-UO-GetStaticTileData-uk) · [de](API-UO-GetStaticTileData-de) · [fr](API-UO-GetStaticTileData-fr) · [it](API-UO-GetStaticTileData-it) · [es](API-UO-GetStaticTileData-es) · [zh-tw](API-UO-GetStaticTileData-zh-tw) · [ja](API-UO-GetStaticTileData-ja) · [ko](API-UO-GetStaticTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
