# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Affiche des informations sur l'objet terrestre/statique de la carte actuelle.

## Syntaxe exacte

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## Paramètres

- `x` — Coordonnée mondiale X. Sous forme d'argument unique, Y est extrait du caractère.
- `y` — Coordonnée mondiale Y. Deux arguments spécifient X/Y ; Cette commande n'a pas les paramètres Z ou map.

## Retour

Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

## Comportement

- Une commande interactive sans arguments ouvre la portée de ground/static ; La sélection d'élément ou de personnage est rejetée. La vignette sélectionnée est affichée dans la fenêtre et le journal.
- Un script normal sans arguments lit X/Y d'un caractère sans portée. Les formes de coordonnées recherchent spécifiquement le sol (Land) de la cellule spécifiée : elles ne sélectionnent pas le calque statique à Z.
- En mode commande, le terrain trouvé est également affiché dans la fenêtre. Dans un script normal, les informations sont consignées dans le journal. Pour lire des enregistrements statiques dans un tableau, utilisez GetStaticTileData/GetWorldCell.
- La carte doit être chargée. S'il n'y a pas de terrain, aucun objet n'est retourné - un message s'affiche.

### Fonctions internes : de l'appel au résultat

Les étapes ci-dessous indiquent les méthodes de projet réelles et le flux de données de cette équipe. Les fonctions de script sont définies dans les exemples.

#### 1. ExecuteLegacyManualAlias

Affiche des informations sur l'objet terrestre/statique de la carte actuelle.

Formulaires enregistrés :
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

Une commande interactive sans arguments ouvre la portée de ground/static ; La sélection d'élément ou de personnage est rejetée. La vignette sélectionnée est affichée dans la fenêtre et le journal.

Fragment testé C# :
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

Un script normal sans arguments lit X/Y d'un caractère sans portée. Les formes de coordonnées recherchent spécifiquement le sol (Land) de la cellule spécifiée : elles ne sélectionnent pas la couche statique à Z.

Fragment testé C# :
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

En mode commande, le terrain trouvé est également affiché dans la fenêtre. Dans un script normal, les informations sont consignées dans le journal. Pour lire des enregistrements statiques dans un tableau, utilisez GetStaticTileData/GetWorldCell.

Fragment testé C# :
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTileInfoText`.

#### 4. GetX

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La carte doit être chargée. S'il n'y a pas de terrain, aucun objet n'est retourné - un message s'affiche.

Fragment testé C# :
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 5. GetY

Les valeurs d'entrée et les appels sont extraits de l'étape précédente. La méthode spécifique lit/modifie uniquement les données affichées ci-dessous.

La carte doit être chargée. S'il n'y a pas de terrain, aucun objet n'est retourné - un message s'affiche.

Fragment testé C# :
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type, quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.


## Exemples

### Le sol sous le personnage

```vb
# Le sol sous le personnage
#
# Affiche des informations sur l'objet terrestre/statique de la carte actuelle.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # Il n’y a pas d’arguments ; dans la procédure, X/Y sont extraits du caractère.
    # Il s'agit d'une sortie d'informations, pas de Array ou d'un numéro de couche.

    UO.InfoTile()
END SUB
```

**Explication des paramètres et du déroulement:**

- Il n’y a pas d’arguments ; dans la procédure, X/Y sont extraits du caractère.
- Il s'agit d'une sortie d'informations, pas de Array ou d'un numéro de couche.

### Cellule spécifiée

```vb
# Cellule spécifiée
#
# Affiche des informations sur l'objet terrestre/statique de la carte actuelle.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # x=1445, y=1690 — cellule de la carte actuelle.
    # La commande décrit le sol de cette cellule ; pour un objet statique, vous avez besoin d'une sélection interactive soit
    # API lecture statique.

    UO.InfoTile(1445, 1690)
END SUB
```

**Explication des paramètres et du déroulement:**

- x=1445, y=1690 — cellule de la carte actuelle.
- La commande décrit le sol de cette cellule ; pour un objet statique, vous avez besoin d'une sélection interactive ou d'une lecture statique API.

### Cellule voisine le long de X

```vb
# Cellule voisine le long de X
#
# Affiche des informations sur l'objet terrestre/statique de la carte actuelle.
#
# Unit - Il n'y a pas de valeur de retour. Le résultat ne peut pas être attribué comme serial, graphic/type,
# Quantité ou true/false. Les informations sont sorties vers l'interface/le journal plutôt que renvoyées au script.

SUB Main()
    # Seul x a été transmis ; Y reste la coordonnée du personnage.
    # Height et map ne sont pas spécifiés comme arguments.

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**Explication des paramètres et du déroulement:**

- Seul x a été transmis ; Y reste la coordonnée du personnage.
- Height et map ne sont pas spécifiés comme arguments.

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
