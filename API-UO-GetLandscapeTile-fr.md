# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le terrain d'une cellule de la carte actuelle.

## Syntaxe exacte

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## Paramètres

- `x` — Cellules X de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `y` — Cellules Y de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

## Retour

Array à partir de trois Integer : `[0] graphic` - type atterrit ; `[1] z` - altitude mondiale de la terre ; `[2] flags` — bits 32 de poids faible des indicateurs tiledata. Si la carte/tuile n'est pas disponible ou s'il n'y a pas de terrain, un tableau vide `[]` est renvoyé. Il s'agit d'un enregistrement plat, pas d'une liste de trois tuiles.

## Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez GetArrayLength avant de lire le champ. Z signifie la hauteur dans le monde ; layer est la propriété de l'équipement de tiledata et index est le numéro de série de l'entrée de cellule.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetLandscapeTile

Lit le terrain d'une cellule de la carte actuelle. A ce stade, les `GetLandscapeTile` sont appelés. Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message. Les indices de tableau commencent par 0. Veuillez vérifier GetArrayLength avant de lire le champ. Z signifie la hauteur du monde ; layer est la propriété de l'équipement de tiledata et index est le numéro de série de l'entrée de cellule.

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetLandscapeTile`.

#### 2. GetLandscapeTile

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

Résultat de l'équipe externe : Array sur trois Integer : `[0] graphic` - type atterrit ; `[1] z` - altitude mondiale de la terre ; `[2] flags` — bits 32 de poids faible des indicateurs tiledata. Si la carte/tuile n'est pas disponible ou s'il n'y a pas de terrain, un tableau vide `[]` est renvoyé. Il s'agit d'un enregistrement plat, pas d'une liste de trois tuiles.


## Exemples

### Montrer le sol sous le personnage

```vb
# Montrer le sol sous le personnage
#
# Lit le terrain d'une cellule de la carte actuelle.
#
# Array à partir de trois Integer : `[0] graphic` - type atterrit ; `[1] z` - altitude mondiale
# de la terre ; `[2] flags` — bits 32 de poids faible des indicateurs tiledata. Si la
# carte/tuile n'est pas disponible ou s'il n'y a pas de terrain, un tableau vide `[]` est
# renvoyé. Il s'agit d'un enregistrement plat, pas d'une liste de trois tuiles.

SUB Main()
    # x/y sont tirés de la position du personnage ; map=WorldNum() sélectionne la carte actuelle.
    # La présence de trois champs est vérifiée avant indexation ; land[0] - graphic, land[1] - Z.

    # x/y sont tirés de la position du personnage ; map=WorldNum() sélectionne la carte actuelle.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- x/y sont tirés de la position du personnage ; map=WorldNum() sélectionne la carte actuelle.
- La présence de trois champs est vérifiée avant indexation ; land[0] - graphic, land[1] - Z.

### Comparez la hauteur d'une cellule adjacente

```vb
# Comparez la hauteur d'une cellule adjacente
#
# Lit le terrain d'une cellule de la carte actuelle.
#
# Array à partir de trois Integer : `[0] graphic` - type atterrit ; `[1] z` - altitude mondiale
# de la terre ; `[2] flags` — bits 32 de poids faible des indicateurs tiledata. Si la
# carte/tuile n'est pas disponible ou s'il n'y a pas de terrain, un tableau vide `[]` est
# renvoyé. Il s'agit d'un enregistrement plat, pas d'une liste de trois tuiles.

SUB Main()
    # x+1 est une cellule voisine, y et map sont conservées.
    # deltaZ compare le terrain et le caractère. Il ne s'agit pas d'un test de réussite : les ponts
    # et la statique sont comptés séparément.

    # x+1 est une cellule voisine, y et map sont conservées.
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- x+1 est une cellule voisine, y et map sont conservées.
- deltaZ compare le terrain et le caractère. Il ne s'agit pas d'un test de réussite : les ponts et la statique sont comptés séparément.

### Lire le nom de la terre trouvée

```vb
# Lire le nom de la terre trouvée
#
# Lit le terrain d'une cellule de la carte actuelle.
#
# Array à partir de trois Integer : `[0] graphic` - type atterrit ; `[1] z` - altitude mondiale
# de la terre ; `[2] flags` — bits 32 de poids faible des indicateurs tiledata. Si la
# carte/tuile n'est pas disponible ou s'il n'y a pas de terrain, un tableau vide `[]` est
# renvoyé. Il s'agit d'un enregistrement plat, pas d'une liste de trois tuiles.

SUB Main()
    # group=0 sélectionne le terrain ; land[0] - graphic.
    # GetTileName renvoie du texte, tandis que GetLandscapeTile renvoie un tableau.

    # group=0 sélectionne le terrain ; land[0] - graphic.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- group=0 sélectionne le terrain ; land[0] - graphic.
- GetTileName renvoie du texte, tandis que GetLandscapeTile renvoie un tableau.

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
