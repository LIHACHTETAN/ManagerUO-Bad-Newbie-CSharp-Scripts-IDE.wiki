# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les entrées au-dessus du sol dans une cellule de la carte actuelle.

## Syntaxe exacte

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## Paramètres

- `x` — Cellules X de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `y` — Cellules Y de la carte actuellement chargée ; coordonnée mondiale, pas position à l'intérieur du gump.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

## Retour

Array est une séquence plate de triples Integer `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Le nombre d'entrées est égal à la longueur du tableau / 3. Pour l'entrée i, graphic est dans `[i*3]`, Z est dans `[i*3+1]`, hue est dans `[i*3+2]`. Un tableau vide signifie aucune entrée ou une carte/cellule inaccessible. Serial et le numéro de couche ne sont pas renvoyés ici.

## Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez GetArrayLength avant de lire le champ. Z signifie la hauteur dans le monde ; layer est la propriété de l'équipement de tiledata et index est le numéro de série de l'entrée de cellule.
- Le bridge actuel répertorie Static, Multi et le monde Item dans la chaîne cellulaire. Le nom de la commande ne limite pas le résultat uniquement aux enregistrements statics.mul. La commande en chaîne ne garantit pas le tri par Z.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetStaticTiles

Lit les entrées au-dessus du sol dans une cellule de la carte actuelle. A ce stade, les `GetStaticTiles` sont appelés. Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message. Les indices de tableau commencent par 0. Veuillez vérifier GetArrayLength avant de lire le champ. Z signifie la hauteur du monde ; layer est la propriété de l'équipement de tiledata et index est le numéro de série de l'entrée de cellule. Le bridge actuel répertorie Static, Multi et le monde Item dans la chaîne cellulaire. Le nom de la commande ne limite pas le résultat uniquement aux enregistrements statics.mul. La commande en chaîne ne garantit pas le tri par Z.

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetStaticTiles`.

#### 2. GetStaticTiles

La méthode `GetStaticTiles` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetStaticTiles`.

Le résultat de la commande externe : Array est une séquence plate de Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Le nombre d'entrées est égal à la longueur du tableau / 3. Pour l'entrée i, graphic est dans `[i*3]`, Z est dans `[i*3+1]`, hue est dans `[i*3+2]`. Un tableau vide signifie aucune entrée ou une carte/cellule inaccessible. Serial et le numéro de couche ne sont pas renvoyés ici.


## Exemples

### Compter les entrées de cellule

```vb
# Compter les entrées de cellule
#
# Lit les entrées au-dessus du sol dans une cellule de la carte actuelle.
#
# Array est une séquence plate de triples Integer `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Le nombre d'entrées est égal à la longueur du tableau / 3. Pour l'entrée i, graphic est dans
# `[i*3]`, Z est dans `[i*3+1]`, hue est dans `[i*3+2]`. Un tableau vide signifie aucune entrée
# ou une carte/cellule inaccessible. Serial et le numéro de couche ne sont pas renvoyés ici.

SUB Main()
    # x/y/map sélectionnent la cellule actuelle.
    # La longueur du tableau correspond au nombre de champs. La division par 3 donne le nombre
    # d'enregistrements.

    # x/y/map sélectionnent la cellule actuelle.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Explication des paramètres et du déroulement:**

- x/y/map sélectionnent la cellule actuelle.
- La longueur du tableau correspond au nombre de champs. La division par 3 donne le nombre d'enregistrements.

### Itérer sur graphic et la hauteur de tous les enregistrements

```vb
# Itérer sur graphic et la hauteur de tous les enregistrements
#
# Lit les entrées au-dessus du sol dans une cellule de la carte actuelle.
#
# Array est une séquence plate de triples Integer `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Le nombre d'entrées est égal à la longueur du tableau / 3. Pour l'entrée i, graphic est dans
# `[i*3]`, Z est dans `[i*3+1]`, hue est dans `[i*3+2]`. Un tableau vide signifie aucune entrée
# ou une carte/cellule inaccessible. Serial et le numéro de couche ne sont pas renvoyés ici.

SUB Main()
    # offset est l'indice du premier champ du triplet suivant, augmentant de 3.
    # Le contrôle offset+2 protège la lecture de l'intégralité de l'enregistrement.

    # offset est l'indice du premier champ du triplet suivant, augmentant de 3.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- offset est l'indice du premier champ du triplet suivant, augmentant de 3.
- Le contrôle offset+2 protège la lecture de l'intégralité de l'enregistrement.

### Lire la première entrée de hue

```vb
# Lire la première entrée de hue
#
# Lit les entrées au-dessus du sol dans une cellule de la carte actuelle.
#
# Array est une séquence plate de triples Integer `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# Le nombre d'entrées est égal à la longueur du tableau / 3. Pour l'entrée i, graphic est dans
# `[i*3]`, Z est dans `[i*3+1]`, hue est dans `[i*3+2]`. Un tableau vide signifie aucune entrée
# ou une carte/cellule inaccessible. Serial et le numéro de couche ne sont pas renvoyés ici.

SUB Main()
    # x+1 sélectionne une cellule adjacente.
    # tiles[2] — couleur du premier enregistrement ; Ce n'est pas la troisième tuile.

    # x+1 sélectionne une cellule adjacente.
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- x+1 sélectionne une cellule adjacente.
- tiles[2] — couleur du premier enregistrement ; Ce n'est pas la troisième tuile.

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
