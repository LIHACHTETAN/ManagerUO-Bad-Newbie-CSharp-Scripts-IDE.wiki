# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de jeu actuellement chargée.

## Syntaxe exacte

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## Paramètres

- `x` — Coordonnée X de la cellule, Integer.
- `y` — Coordonnée Y de la cellule, Integer.
- `map` — Numéro de carte ; doit correspondre à World.MapIndex et World.Map doit exister.
- `tileStart` — Limite inférieure activée Graphic.
- `tileEnd` — Limite supérieure incluse Graphic. La plage inversée n'est pas réorganisée et ne produit pas de correspondances.
- `uoPath` — Le paramètre de compatibilité est converti en String, mais le bridge actuel ne l'utilise pas et ne charge pas l'autre dossier de fichiers UO.

## Retour

Array Integer avec quatre plats [graphic,x,y,z,graphic,x,y,z,...]. L'erreur de mappage donne un tableau vide et un message ; aucune correspondance n'entraîne également un tableau vide.

## Comportement

- Suit World.Map.GetTile(x,y).TNext et vérifie tileStart<=Graphic<=tileEnd. Les types d'objets ne sont pas filtrés séparément : il s'agit d'une chaîne de cellules, pas seulement de statics.
- La commande lit la géométrie chargée du client. Les données d'un autre map/facet ne sont pas chargées. Le paramètre uoPath n'est pas utilisé pour télécharger des fichiers ; le nombre d'entrées est égal à la longueur du tableau/4.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. GetTileXYM

Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de jeu actuellement chargée. A ce stade, les `GetTileXYM` sont appelés. Suit World.Map.GetTile(x,y).TNext et vérifie tileStart<=Graphic<=tileEnd. Les types d'objets ne sont pas filtrés séparément : il s'agit d'une chaîne de cellules, pas seulement de statics. La commande lit la géométrie chargée du client. Les données d'un autre map/facet ne sont pas chargées. Le paramètre uoPath n'est pas utilisé pour télécharger des fichiers ; le nombre d'entrées est égal à la longueur du tableau/4.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `GetTileXYM`.

#### 2. GetTileXYM

La méthode `GetTileXYM` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetTileXYM`.

Résultat de la commande externe : Array Integer à quatre plats [graphic,x,y,z,graphic,x,y,z,...]. L'erreur de mappage donne un tableau vide et un message ; aucune correspondance n'entraîne également un tableau vide.


## Exemples

### Tous les graphiques de la cellule actuelle

```vb
# Tous les graphiques de la cellule actuelle
#
# Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de
# jeu actuellement chargée.
#
# Array Integer avec quatre plats [graphic,x,y,z,graphic,x,y,z,...]. L'erreur de mappage donne
# un tableau vide et un message ; aucune correspondance n'entraîne également un tableau vide.

SUB Main()
    # Chaque entrée prend quatre Integer.

    # Chaque entrée prend quatre Integer.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**Explication des paramètres et du déroulement:**

- Chaque entrée prend quatre Integer.

### Imprimer graphic et la hauteur

```vb
# Imprimer graphic et la hauteur
#
# Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de
# jeu actuellement chargée.
#
# Array Integer avec quatre plats [graphic,x,y,z,graphic,x,y,z,...]. L'erreur de mappage donne
# un tableau vide et un message ; aucune correspondance n'entraîne également un tableau vide.

SUB Main()
    # Les index i et i+3 correspondent aux graphic et z d'un enregistrement.

    # Les index i et i+3 correspondent aux graphic et z d'un enregistrement.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**Explication des paramètres et du déroulement:**

- Les index i et i+3 correspondent aux graphic et z d'un enregistrement.

### Plage inversée

```vb
# Plage inversée
#
# Lit le graphic ID correspondant à partir de la chaîne d'objets de la cellule de la carte de
# jeu actuellement chargée.
#
# Array Integer avec quatre plats [graphic,x,y,z,graphic,x,y,z,...]. L'erreur de mappage donne
# un tableau vide et un message ; aucune correspondance n'entraîne également un tableau vide.

SUB Main()
    # La plage 100..99 ne contient aucun graphic et produit un tableau vide.

    # La plage 100..99 ne contient aucun graphic et produit un tableau vide.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**Explication des paramètres et du déroulement:**

- La plage 100..99 ne contient aucun graphic et produit un tableau vide.

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
