# UO.GetWorldTilesArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.

## Syntaxe exacte

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

## Paramètres

- `minX` — La première bordure X du rectangle, incluse ; 0…65535.
- `minY` — La première bordure Y du rectangle, incluse ; 0…65535.
- `maxX` — Deuxième bordure incluse X ; le plus petit/plus grand des deux X est sélectionné automatiquement.
- `maxY` — Deuxième bordure incluse Y ; le plus petit/plus grand des deux Y est sélectionné automatiquement.
- `map` — Numéro de carte. Si cet argument n'est pas présent dans le formulaire sélectionné, la carte actuelle est utilisée. Le vrai client lit uniquement les tuiles de la carte actuellement chargée.

## Retour

Enregistrements Array. Chaque élément result[i] a le format suivant :

Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :

- `[0] kind` - String : "land", "static" ou "object".
- `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
- `[2] graphic` - Integer : Graphiques type.
- `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
- `[5] z` - Integer : hauteur de base mondiale.
- `[6] hue` - Integer : couleur, près du sol 0.
- `[7] flags` - Integer : bits d'indicateur 32 d'ordre inférieur tiledata.
- `[8] name` - String : nom de tiledata.
- `[9] layer` - Integer : une couche d'équipement de tiledata, près du sol 0 ; pas un index statique.
- `[10] height` - Integer : hauteur graphic à partir de tiledata, près du sol 0 ; ne coordonne pas Z.

GetArrayLength(result) - le nombre d'enregistrements, pas le nombre de cellules ni le nombre d'étapes d'itinéraire. Le résultat peut être vide. Un x/y peut avoir plusieurs entrées avec différents Z. L'entrée "object" contient serial ; L'entrée "static" n'a pas de serial appropriée.

## Comportement

- Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.
- Les indices de tableau commencent par 0. Vérifiez GetArrayLength avant de lire le champ. Z signifie la hauteur dans le monde ; layer est la propriété de l'équipement de tiledata et index est le numéro de série de l'entrée de cellule.
- La partie statique utilise GetStaticTiles : sa sélection actuelle comprend également Multi/Item. Le monde Item peut également être présent sous le nom de "object" avec serial ; Ne traitez pas chaque entrée comme un élément unique.
- GetWorldTilesArray limite la région des cellules 1 000 000. Le dépassement des coordonnées en dehors de 0...65535/map en dehors de 0...255 provoque une erreur de commande plutôt qu'un tableau partiel. Pour des sondages fréquents, choisissez une petite zone.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. GetWorldTilesArray

Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans la zone sélectionnée.

Formulaires enregistrés :
```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

Les données font référence à la carte actuellement chargée. Une autre carte ou une cellule inaccessible entraîne un tableau vide. Les requêtes directes de tuiles peuvent en outre signaler des discordances de carte ; GetWorldCell et GetWorldTilesArray renvoient immédiatement un tableau vide sans un tel message.

Fragment testé C# :
```csharp
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)
        {
            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));
            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));
            int world = NumberConversions.ToInt(map);
            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue
                || world < 0 || world > byte.MaxValue)
                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");
            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)
                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");
            // Live world items have no per-result map field. Never combine the
            // current world's items with a request for a different map, or scan
            // every cell only to report the same unloaded-map failure repeatedly.
            if (world != bridge.WorldNumber)
                return new InjectionValue(Array.Empty<InjectionValue>());

            var result = new List<InjectionValue>();
            for (int cellX = firstX; cellX <= lastX; cellX++)
            for (int cellY = firstY; cellY <= lastY; cellY++)
            {
                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);
                if (cell.Kind == InjectionValueKind.Array)
                    result.AddRange(cell.Array);
            }

            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())
            {
                int objectX = bridge.GetX(serial);
                int objectY = bridge.GetY(serial);
                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)
                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,
                        bridge.GetZ(serial), bridge.GetColor(serial), 1));
            }
            return new InjectionValue(result.ToArray());
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetWorldTilesArray`.

#### 2. GetWorldItems

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Les indices de tableau commencent par 0. Vérifiez GetArrayLength avant de lire le champ. Z signifie hauteur dans le monde ; layer est la propriété de l'équipement de tiledata et index est le numéro de série de l'entrée de cellule.

Fragment testé C# :
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetWorldItems`.

#### 3. GetX

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La partie statique utilise GetStaticTiles : sa sélection actuelle comprend également Multi/Item. World Item peut également être présent sous le nom de "object" avec serial ; Ne traitez pas chaque entrée comme un élément unique.

Fragment testé C# :
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 4. GetY

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

GetWorldTilesArray limite la région des cellules 1 000 000. Le dépassement des coordonnées en dehors de 0...65535/map en dehors de 0...255 provoque une erreur de commande plutôt qu'un tableau partiel. Pour des sondages fréquents, choisissez une petite zone.

Fragment testé C# :
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

#### 5. GetGraphics

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

GetWorldTilesArray limite la région des cellules 1 000 000. Le dépassement des coordonnées en dehors de 0...65535/map en dehors de 0...255 provoque une erreur de commande plutôt qu'un tableau partiel. Pour des sondages fréquents, choisissez une petite zone.

Fragment testé C# :
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetGraphics`.

#### 6. GetZ

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

GetWorldTilesArray limite la région des cellules 1 000 000. Le dépassement des coordonnées en dehors de 0...65535/map en dehors de 0...255 provoque une erreur de commande plutôt qu'un tableau partiel. Pour des sondages fréquents, choisissez une petite zone.

Fragment testé C# :
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetZ`.

#### 7. GetColor

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

GetWorldTilesArray limite la région des cellules 1 000 000. Le dépassement des coordonnées en dehors de 0...65535/map en dehors de 0...255 provoque une erreur de commande plutôt qu'un tableau partiel. Pour des sondages fréquents, choisissez une petite zone.

Fragment testé C# :
```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetColor`.

Enregistrements Array. Chaque élément result[i] a le format suivant :

Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :

- `[0] kind` - String : "land", "static" ou "object".
- `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
- `[2] graphic` - Integer : Graphiques type.
- `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
- `[5] z` - Integer : hauteur de base mondiale.
- `[6] hue` - Integer : couleur, près du sol 0.
- `[7] flags` - Integer : bits d'indicateur 32 d'ordre inférieur tiledata.
- `[8] name` - String : nom de tiledata.
- `[9] layer` - Integer : une couche d'équipement de tiledata, près du sol 0 ; pas un index statique.
- `[10] height` - Integer : hauteur graphic à partir de tiledata, près du sol 0 ; ne coordonne pas Z.

GetArrayLength(result) - le nombre d'enregistrements, pas le nombre de cellules ni le nombre d'étapes d'itinéraire. Le résultat peut être vide. Un x/y peut avoir plusieurs entrées avec différents Z. L'entrée "object" contient serial ; L'entrée "static" n'a pas de serial appropriée.


## Exemples

### Compter et répertorier les enregistrements

```vb
# Compter et répertorier les enregistrements
#
# Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans
# zone sélectionnée.
#
# Enregistrements Array. Chaque élément de result[i] a le format suivant :
#
# Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :
#
# - `[0] kind` - String : "land", "static" ou "object".
# - `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
# - `[2] graphic` - Integer : Graphiques type.
# - `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
# - `[5] z` - Integer : hauteur de la base dans le monde.
# - `[6] hue` - Integer : couleur, proche du sol 0.
# - `[7] flags` - Integer : bits 32 de poids faible des drapeaux tiledata.
# - `[8] name` - String : nom de tiledata.
# - `[9] layer` - Integer : une couche d'équipement de tiledata, proche du sol 0 ; pas un index statique.
# - `[10] height` - Integer : hauteur graphic à partir de tiledata, près du sol 0 ; pas la coordonnée Z.
#
# GetArrayLength(result) - le nombre d'enregistrements, pas le nombre de cellules ni le nombre d'étapes d'itinéraire. Résultat
# peut être vide. Un x/y peut avoir plusieurs enregistrements avec différents Z. Entrée "object"
# a serial ; l'entrée "static" n'a pas de serial approprié.

SUB Main()
    # GetWorldCell lit une cellule ; GetWorldTilesArray dans cet exemple lit le carré 3×3 avec
    # limites incluses.
    # cells[i] est un tableau imbriqué. tile[0] - catégorie, [2] - graphic, [5] - Z.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- GetWorldCell lit une cellule ; GetWorldTilesArray dans cet exemple lit le carré 3×3 avec les bordures activées.
- cells[i] est un tableau imbriqué. tile[0] - catégorie, [2] - graphic, [5] - Z.

### Afficher uniquement les entrées avec l'élément serial

```vb
# Afficher uniquement les entrées avec l'élément serial
#
# Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans
# zone sélectionnée.
#
# Enregistrements Array. Chaque élément de result[i] a le format suivant :
#
# Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :
#
# - `[0] kind` - String : "land", "static" ou "object".
# - `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
# - `[2] graphic` - Integer : Graphiques type.
# - `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
# - `[5] z` - Integer : hauteur de la base dans le monde.
# - `[6] hue` - Integer : couleur, proche du sol 0.
# - `[7] flags` - Integer : bits 32 de poids faible des drapeaux tiledata.
# - `[8] name` - String : nom de tiledata.
# - `[9] layer` - Integer : une couche d'équipement de tiledata, proche du sol 0 ; pas un index statique.
# - `[10] height` - Integer : hauteur graphic à partir de tiledata, près du sol 0 ; pas la coordonnée Z.
#
# GetArrayLength(result) - le nombre d'enregistrements, pas le nombre de cellules ni le nombre d'étapes d'itinéraire. Résultat
# peut être vide. Un x/y peut avoir plusieurs enregistrements avec différents Z. Entrée "object"
# a serial ; l'entrée "static" n'a pas de serial approprié.

SUB Main()
    # La zone est sélectionnée par coordonnées et non par conteneur.
    # La vérification de kind="object" sépare les éléments en série des éléments terrestres/statiques ; [1] contient serial.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[0] = 'object' THEN
            UO.Print('Object serial: ' + CStr(tile[1]))
        END IF
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- La zone est sélectionnée par coordonnées et non par conteneur.
- La vérification de kind="object" sépare les éléments en série des éléments terrestres/statiques ; [1] contient serial.

### Sélectionnez les entrées à la hauteur des caractères

```vb
# Sélectionnez les entrées à la hauteur des caractères
#
# Lit les enregistrements au sol étendus, les enregistrements en surface et les éléments du monde chargés dans
# zone sélectionnée.
#
# Enregistrements Array. Chaque élément de result[i] a le format suivant :
#
# Array à partir des champs 11 d'un enregistrement ; les indices commencent par 0 :
#
# - `[0] kind` - String : "land", "static" ou "object".
# - `[1] serial` - Integer : élément dynamique serial ; pour land/static est égal à 0.
# - `[2] graphic` - Integer : Graphiques type.
# - `[3] x`, `[4] y` - Integer : coordonnées mondiales de la cellule.
# - `[5] z` - Integer : hauteur de la base dans le monde.
# - `[6] hue` - Integer : couleur, proche du sol 0.
# - `[7] flags` - Integer : bits 32 de poids faible des drapeaux tiledata.
# - `[8] name` - String : nom de tiledata.
# - `[9] layer` - Integer : une couche d'équipement de tiledata, proche du sol 0 ; pas un index statique.
# - `[10] height` - Integer : hauteur graphic à partir de tiledata, près du sol 0 ; pas la coordonnée Z.
#
# GetArrayLength(result) - le nombre d'enregistrements, pas le nombre de cellules ni le nombre d'étapes d'itinéraire. Résultat
# peut être vide. Un x/y peut avoir plusieurs enregistrements avec différents Z. Entrée "object"
# a serial ; l'entrée "static" n'a pas de serial approprié.

SUB Main()
    # tile[5] et GetZ() sont comparés dans les mêmes unités de hauteur mondiale.
    # L'égalité Z filtre la base, mais ne signifie pas que tout l'étage est praticable ou correspond.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        IF tile[5] = UO.GetZ() THEN
            UO.Print(tile[8])
        END IF
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- tile[5] et GetZ() sont comparés dans les mêmes unités de hauteur mondiale.
- L'égalité Z filtre la base, mais ne signifie pas que tout l'étage est praticable ou correspond.

---

[ru](API-UO-GetWorldTilesArray) · [en](API-UO-GetWorldTilesArray-en) · [uk](API-UO-GetWorldTilesArray-uk) · [de](API-UO-GetWorldTilesArray-de) · [fr](API-UO-GetWorldTilesArray-fr) · [it](API-UO-GetWorldTilesArray-it) · [es](API-UO-GetWorldTilesArray-es) · [zh-tw](API-UO-GetWorldTilesArray-zh-tw) · [ja](API-UO-GetWorldTilesArray-ja) · [ko](API-UO-GetWorldTilesArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
