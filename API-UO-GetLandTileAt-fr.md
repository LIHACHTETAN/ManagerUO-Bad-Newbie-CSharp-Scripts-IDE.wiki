# UO.GetLandTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie l'enregistrement foncier étendu de la cellule sélectionnée.

## Syntaxe exacte

```text
UO.GetLandTileAt(x:Any, y:Any) -> Any
UO.GetLandTileAt(x:Any, y:Any, map:Any) -> Any
```

## Paramètres

- `x` — Cellules X de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `y` — Cellules Y de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

## Retour

Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :

- `[0] kind` - String : "land", "static" ou "object".
- `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
- `[2] graphic` - Integer : Graphiques type.
- `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
- `[5] z` - Integer : hauteur de base mondiale.
- `[6] hue` - Integer : couleur, près du sol 0.
- `[7] flags` - Integer : bits d'indicateur d'ordre inférieur 32 tiledata.
- `[8] name` - String : nom de tiledata.
- `[9] layer` - Integer : une couche d'équipement de tiledata, près du sol 0 ; pas un index statique.
- `[10] height` - Integer : hauteur du graphic à partir du tiledata, près du sol 0 ; pas la coordonnée Z.

Un tableau `[]` vide signifie aucune entrée ou une carte/cellule inaccessible. Pour GetStaticTileAt, index négatif/trop grand donne également `[]` ; le débordement d'index ne sélectionne pas l'entrée de quelqu'un d'autre.

## Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez GetArrayLength avant de lire le champ. Z signifie la hauteur dans le monde ; layer est la propriété de l'équipement de tiledata et index est le numéro de série de l'entrée de cellule.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetLandTileAt

Renvoie l'enregistrement foncier étendu de la cellule sélectionnée. Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message. Les indices de tableau commencent par 0. Vérifiez GetArrayLength avant de lire le champ. Z signifie hauteur dans le monde ; layer est la propriété de l'équipement de tiledata et index est le numéro de série de l'entrée de cellule.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)
            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetLandTileAt`.

#### 2. GetLandTileAt

La méthode `GetLandTileAt` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, les `GetLandscapeTile` sont appelés.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int world = NumberConversions.ToInt(map);
            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();
            return land.Length >= 2
                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetLandTileAt`.

#### 3. GetLandscapeTile

La méthode `GetLandscapeTile` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetLandscapeTile`.

Résultat de la commande externe : Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :

- `[0] kind` - String : "land", "static" ou "object".
- `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
- `[2] graphic` - Integer : Graphiques type.
- `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
- `[5] z` - Integer : hauteur de base mondiale.
- `[6] hue` - Integer : couleur, près du sol 0.
- `[7] flags` - Integer : bits d'indicateur d'ordre inférieur 32 tiledata.
- `[8] name` - String : nom de tiledata.
- `[9] layer` - Integer : une couche d'équipement de tiledata, près du sol 0 ; pas un index statique.
- `[10] height` - Integer : hauteur du graphic à partir du tiledata, près du sol 0 ; pas la coordonnée Z.

Un tableau `[]` vide signifie aucune entrée ou une carte/cellule inaccessible. Pour GetStaticTileAt, index négatif/trop grand donne également `[]` ; le débordement d'index ne sélectionne pas l'entrée de quelqu'un d'autre.


## Exemples

### Lire type, Z et la couche séparément

```vb
# Lire type, Z et la couche séparément
#
# Renvoie l'enregistrement foncier étendu de la cellule sélectionnée.
#
# Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :
#
# - `[0] kind` - String : "land", "static" ou "object".
# - `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
# - `[2] graphic` - Integer : Graphiques type.
# - `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
# - `[5] z` - Integer : hauteur de base mondiale.
# - `[6] hue` - Integer : couleur, près du sol 0.
# - `[7] flags` - Integer : bits d'indicateur d'ordre inférieur 32 tiledata.
# - `[8] name` - String : nom de tiledata.
# - `[9] layer` - Integer : une couche d'équipement de tiledata, près du sol 0 ; pas un index
# statique.
# - `[10] height` - Integer : hauteur du graphic à partir du tiledata, près du sol 0 ; pas la
# coordonnée Z.
#
# Un tableau `[]` vide signifie aucune entrée ou une carte/cellule inaccessible. Pour
# GetStaticTileAt, index négatif/trop grand donne également `[]` ; le débordement d'index ne
# sélectionne pas l'entrée de quelqu'un d'autre.

SUB Main()
    # x/y — position du caractère ; la carte est abaissée et sélectionnée automatiquement. Pour
    # GetStaticTileAt, index=0 signifie la première entrée.
    # Les champs [2], [5], [9] ont des significations différentes ; tous sont lus uniquement après
    # avoir vérifié la longueur de 11.

    # x/y — position du caractère ; la carte est abaissée et sélectionnée automatiquement. Pour GetStaticTileAt, index=0 signifie la première entrée.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- x/y — position du caractère ; la carte est abaissée et sélectionnée automatiquement. Pour GetStaticTileAt, index=0 signifie la première entrée.
- Les champs [2], [5], [9] ont des significations différentes ; tous sont lus uniquement après avoir vérifié la longueur de 11.

### Obtenir le nom et la taille graphic

```vb
# Obtenir le nom et la taille graphic
#
# Renvoie l'enregistrement foncier étendu de la cellule sélectionnée.
#
# Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :
#
# - `[0] kind` - String : "land", "static" ou "object".
# - `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
# - `[2] graphic` - Integer : Graphiques type.
# - `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
# - `[5] z` - Integer : hauteur de base mondiale.
# - `[6] hue` - Integer : couleur, près du sol 0.
# - `[7] flags` - Integer : bits d'indicateur d'ordre inférieur 32 tiledata.
# - `[8] name` - String : nom de tiledata.
# - `[9] layer` - Integer : une couche d'équipement de tiledata, près du sol 0 ; pas un index
# statique.
# - `[10] height` - Integer : hauteur du graphic à partir du tiledata, près du sol 0 ; pas la
# coordonnée Z.
#
# Un tableau `[]` vide signifie aucune entrée ou une carte/cellule inaccessible. Pour
# GetStaticTileAt, index négatif/trop grand donne également `[]` ; le débordement d'index ne
# sélectionne pas l'entrée de quelqu'un d'autre.

SUB Main()
    # Les mêmes coordonnées sont utilisées ; GetStaticTileAt lit index=0.
    # tile[8] est la chaîne de nom, tile[10] est la dimension de hauteur de tiledata, et non de la
    # base Z.

    # Les mêmes coordonnées sont utilisées ; GetStaticTileAt lit index=0.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Les mêmes coordonnées sont utilisées ; GetStaticTileAt lit index=0.
- tile[8] est la chaîne de nom, tile[10] est la dimension de hauteur de tiledata, et non de la base Z.

### Préparez la cible en utilisant type et les coordonnées

```vb
# Préparez la cible en utilisant type et les coordonnées
#
# Renvoie l'enregistrement foncier étendu de la cellule sélectionnée.
#
# Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :
#
# - `[0] kind` - String : "land", "static" ou "object".
# - `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
# - `[2] graphic` - Integer : Graphiques type.
# - `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
# - `[5] z` - Integer : hauteur de base mondiale.
# - `[6] hue` - Integer : couleur, près du sol 0.
# - `[7] flags` - Integer : bits d'indicateur d'ordre inférieur 32 tiledata.
# - `[8] name` - String : nom de tiledata.
# - `[9] layer` - Integer : une couche d'équipement de tiledata, près du sol 0 ; pas un index
# statique.
# - `[10] height` - Integer : hauteur du graphic à partir du tiledata, près du sol 0 ; pas la
# coordonnée Z.
#
# Un tableau `[]` vide signifie aucune entrée ou une carte/cellule inaccessible. Pour
# GetStaticTileAt, index négatif/trop grand donne également `[]` ; le débordement d'index ne
# sélectionne pas l'entrée de quelqu'un d'autre.

SUB Main()
    # WaitTargetTile reçoit graphic, x, y, z des champs 2…5.
    # Ce n'est qu'une préparation pour le prochain target. L'exemple ne déclenche pas d'outil ou de
    # sort. serial=0 pour les statistiques ne doit pas être transmis comme ID de l'élément.

    # WaitTargetTile reçoit graphic, x, y, z des champs 2…5.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- WaitTargetTile reçoit graphic, x, y, z des champs 2…5.
- Ce n'est qu'une préparation pour le prochain target. L'exemple ne déclenche pas d'outil ou de sort. serial=0 pour les statistiques ne doit pas être transmis comme ID de l'élément.

---

[ru](API-UO-GetLandTileAt) · [en](API-UO-GetLandTileAt-en) · [uk](API-UO-GetLandTileAt-uk) · [de](API-UO-GetLandTileAt-de) · [fr](API-UO-GetLandTileAt-fr) · [it](API-UO-GetLandTileAt-it) · [es](API-UO-GetLandTileAt-es) · [zh-tw](API-UO-GetLandTileAt-zh-tw) · [ja](API-UO-GetLandTileAt-ja) · [ko](API-UO-GetLandTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
