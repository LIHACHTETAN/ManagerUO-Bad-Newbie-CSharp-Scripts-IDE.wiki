# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Vérifie la praticabilité locale d'une ligne entre deux points de la carte via CheckPortableLineOfSight.

## Syntaxe exacte

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## Paramètres

- `Xfrom` — X d'origine: 0..65535.
- `Yfrom` — Y d'origine: 0..65535.
- `Zfrom` — Z d'origine, Integer.
- `Xto` — X final : 0..65535.
- `Yto` — Y final : 0..65535.
- `Zto` — Finale Z, Integer.
- `WorldNum` — 0..255. Un rayon non nul lit seulement _world.Map/World.Map actuellement chargée : CheckWorldStep exige WorldNum == _world.MapIndex et un Player.Pathfinder vivant. Aucun autre facet n’est chargé/interrogé ; carte/joueur/pathfinder absent ou pas indisponible : 0. L’exception X/Y identiques saute toute la boucle : X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 donnent 1 même sans carte ou avec un autre numéro. Ce n’est pas une preuve de géométrie/accès. Le résultat est local, pas la décision LOS du serveur.

## Retour

Integer 1 - la poutre locale a atteint X/Y et la hauteur finale ne diffère de Zto que de 20 ; 0 - coordonnées, obstacle ou limite de contrôle invalides.

## Comportement

- Le faisceau se déplace à l'aide de l'algorithme Bresenham, pas maximum 4096. Sur chaque cellule, BadLocations, CheckWorldStep et la hauteur renvoyée sont pris en compte.
- Pour LosOptions != 0, CheckLosCell est également utilisé ; le bit 0x100 vérifie les deux carrés latéraux de la diagonale. La vérification de la géométrie locale ne valide pas les règles LOS d'un serveur particulier et ne déplace rien.
- L’octet bas (value & 0xFF) sélectionne l’algorithme 1..4 ; les autres valeurs utilisent 3 dans CheckLosCell. 1/2 bloquent Wall et Impassable, 3 bloque aussi NoShoot, et 4 active NoShoot seulement avec 0x200 et ignore les obstacles Window seulement avec 0x400. Le bit 0x100 vérifie aussi les deux cellules latérales de chaque pas diagonal, quel que soit l’algorithme. value=0 désactive les contrôles supplémentaires CheckLosCell/diagonaux, mais conserve BadLocations et CheckWorldStep. Par exemple 4+0x100+0x200+0x400 choisit custom avec les trois bits ; le setter conserve l’Integer original, pas un algorithme normalisé.
- Un rayon non nul lit seulement _world.Map/World.Map actuellement chargée : CheckWorldStep exige WorldNum == _world.MapIndex et un Player.Pathfinder vivant. Aucun autre facet n’est chargé/interrogé ; carte/joueur/pathfinder absent ou pas indisponible : 0. L’exception X/Y identiques saute toute la boucle : X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 donnent 1 même sans carte ou avec un autre numéro. Ce n’est pas une preuve de géométrie/accès. Le résultat est local, pas la décision LOS du serveur.
- CheckLosCell parcourt Land/Static/Multi/Item chargés dans une cellule. Impassable Land bloque si abs(rayZ-land.Z)<=20. Les drapeaux Static/Multi/Item s’appliquent dans tile.Z-2 .. tile.Z+max(1,Height)+2 ; un Window autorisé en custom est ignoré avant Wall/Impassable/NoShoot. Le rayon X/Y utilise Bresenham, au plus 4096 pas ; Z suit les surfaces de CheckWorldStep, pas une interpolation vers Zto, avec tolérance finale 20.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Vérifie la praticabilité locale d'une ligne entre deux points de la carte via CheckPortableLineOfSight. Le faisceau se déplace à l'aide de l'algorithme Bresenham, pas maximum 4096. Sur chaque cellule, BadLocations, CheckWorldStep et la hauteur renvoyée sont pris en compte. Lorsque LosOptions != 0 CheckLosCell est également utilisé ; le bit 0x100 vérifie les deux cellules latérales de la diagonale. La vérification de la géométrie locale ne valide pas les règles LOS d'un serveur particulier et ne déplace rien.

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

La méthode `CheckPortableLineOfSight` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `CheckWorldStep`, `CheckLosCell` sont appelés. L'état de `BadLocations`, `LosOptions` est lu ou modifié.

L’octet bas (value & 0xFF) sélectionne l’algorithme 1..4 ; les autres valeurs utilisent 3 dans CheckLosCell. 1/2 bloquent Wall et Impassable, 3 bloque aussi NoShoot, et 4 active NoShoot seulement avec 0x200 et ignore les obstacles Window seulement avec 0x400. Le bit 0x100 vérifie aussi les deux cellules latérales de chaque pas diagonal, quel que soit l’algorithme. value=0 désactive les contrôles supplémentaires CheckLosCell/diagonaux, mais conserve BadLocations et CheckWorldStep. Par exemple 4+0x100+0x200+0x400 choisit custom avec les trois bits ; le setter conserve l’Integer original, pas un algorithme normalisé.

```csharp
private bool CheckPortableLineOfSight(int fromX, int fromY, int fromZ, int toX, int toY, int toZ, int map)
        {
            if (fromX < 0 || fromX > ushort.MaxValue || fromY < 0 || fromY > ushort.MaxValue
                || toX < 0 || toX > ushort.MaxValue || toY < 0 || toY > ushort.MaxValue
                || map < 0 || map > byte.MaxValue)
                return false;
            int x = fromX;
            int y = fromY;
            int z = fromZ;
            int dx = Math.Abs(toX - fromX);
            int dy = Math.Abs(toY - fromY);
            int sx = fromX < toX ? 1 : -1;
            int sy = fromY < toY ? 1 : -1;
            int error = dx - dy;
            for (int guard = 0; guard < 4096 && (x != toX || y != toY); guard++)
            {
                int oldX = x;
                int oldY = y;
                int twice = error * 2;
                if (twice > -dy) { error -= dy; x += sx; }
                if (twice < dx) { error += dx; y += sy; }
                if (state.BadLocations.Contains(x + "," + y)) return false;
                int[] step = bridge.CheckWorldStep(oldX, oldY, z, x, y, map);
                if (step.Length == 0 || step[0] == 0) return false;
                if (step.Length > 1) z = step[1];

                int losOptions = state.LosOptions;
                if (losOptions != 0)
                {
                    if (bridge.CheckLosCell(x, y, z, map, losOptions) == 0)
                        return false;

                    // Sphere corner-check compatibility: for diagonal ray steps,
                    // optionally require both adjacent cardinal cells to remain clear.
                    if ((losOptions & 0x100) != 0 && x != oldX && y != oldY)
                    {
                        if (bridge.CheckLosCell(x, oldY, z, map, losOptions) == 0
                            || bridge.CheckLosCell(oldX, y, z, map, losOptions) == 0)
                            return false;
                    }
                }
            }
            return x == toX && y == toY && Math.Abs((long)z - toZ) <= 20;
        }
```

Un rayon non nul lit seulement _world.Map/World.Map actuellement chargée : CheckWorldStep exige WorldNum == _world.MapIndex et un Player.Pathfinder vivant. Aucun autre facet n’est chargé/interrogé ; carte/joueur/pathfinder absent ou pas indisponible : 0. L’exception X/Y identiques saute toute la boucle : X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 donnent 1 même sans carte ou avec un autre numéro. Ce n’est pas une preuve de géométrie/accès. Le résultat est local, pas la décision LOS du serveur.

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

La méthode `CheckWorldStep` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

Un rayon non nul lit seulement _world.Map/World.Map actuellement chargée : CheckWorldStep exige WorldNum == _world.MapIndex et un Player.Pathfinder vivant. Aucun autre facet n’est chargé/interrogé ; carte/joueur/pathfinder absent ou pas indisponible : 0. L’exception X/Y identiques saute toute la boucle : X/Y dans 0..65535, WorldNum dans 0..255 et abs(Zfrom-Zto)<=20 donnent 1 même sans carte ou avec un autre numéro. Ce n’est pas une preuve de géométrie/accès. Le résultat est local, pas la décision LOS du serveur.

```csharp
public int[] CheckWorldStep(int currentX, int currentY, int currentZ, int destinationX, int destinationY, int map) => Invoke(() =>
        {
            if (_world.Map == null || _world.Player?.Pathfinder == null || _world.Player.IsDestroyed || map != _world.MapIndex)
            {
                return new[] { 0, currentZ };
            }

            // Validate before the identity shortcut and before coordinate arithmetic.
            // Otherwise an absent map cell can report success without touching terrain.
            int[,] blocks = Client.UO?.FileManager?.Maps?.MapBlocksSize;
            if ((uint)currentX > ushort.MaxValue || (uint)currentY > ushort.MaxValue
                || (uint)destinationX > ushort.MaxValue || (uint)destinationY > ushort.MaxValue
                || currentZ < sbyte.MinValue || currentZ > sbyte.MaxValue
                || blocks == null || (uint)map >= blocks.GetLength(0) || blocks.GetLength(1) < 2
                || blocks[map, 0] <= 0 || blocks[map, 1] <= 0
                || (currentX >> 3) >= blocks[map, 0] || (currentY >> 3) >= blocks[map, 1]
                || (destinationX >> 3) >= blocks[map, 0] || (destinationY >> 3) >= blocks[map, 1])
                return new[] { 0, currentZ };

            int deltaX = destinationX - currentX;
            int deltaY = destinationY - currentY;
            if (Math.Abs(deltaX) > 1 || Math.Abs(deltaY) > 1)
                return new[] { 0, currentZ };

            int dx = Math.Sign(deltaX);
            int dy = Math.Sign(deltaY);
            int direction = dx == 0
                ? (dy < 0 ? 0 : dy > 0 ? 4 : -1)
                : dy == 0
                    ? (dx > 0 ? 2 : 6)
                    : dx > 0
                        ? (dy < 0 ? 1 : 3)
                        : (dy > 0 ? 5 : 7);
            if (direction < 0) return new[] { 1, currentZ };

            Direction actualDirection = (Direction)direction;
            int x = currentX;
            int y = currentY;
            sbyte z = (sbyte)currentZ;
            bool passable = _world.Player.Pathfinder.CanWalkForQuery(ref actualDirection, ref x, ref y, ref z)
                && x == destinationX && y == destinationY;
            return new[] { passable ? 1 : 0, (int)z };
        });
```

CheckLosCell parcourt Land/Static/Multi/Item chargés dans une cellule. Impassable Land bloque si abs(rayZ-land.Z)<=20. Les drapeaux Static/Multi/Item s’appliquent dans tile.Z-2 .. tile.Z+max(1,Height)+2 ; un Window autorisé en custom est ignoré avant Wall/Impassable/NoShoot. Le rayon X/Y utilise Bresenham, au plus 4096 pas ; Z suit les surfaces de CheckWorldStep, pas une interpolation vers Zto, avec tolérance finale 20.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CheckWorldStep`.

#### 4. CheckLosCell

La méthode `CheckLosCell` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

L’octet bas (value & 0xFF) sélectionne l’algorithme 1..4 ; les autres valeurs utilisent 3 dans CheckLosCell. 1/2 bloquent Wall et Impassable, 3 bloque aussi NoShoot, et 4 active NoShoot seulement avec 0x200 et ignore les obstacles Window seulement avec 0x400. Le bit 0x100 vérifie aussi les deux cellules latérales de chaque pas diagonal, quel que soit l’algorithme. value=0 désactive les contrôles supplémentaires CheckLosCell/diagonaux, mais conserve BadLocations et CheckWorldStep. Par exemple 4+0x100+0x200+0x400 choisit custom avec les trois bits ; le setter conserve l’Integer original, pas un algorithme normalisé.

```csharp
public int CheckLosCell(int x, int y, int z, int map, int options) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return 0;

            int algorithm = options & 0xFF;
            if (algorithm < 1 || algorithm > 4)
                algorithm = 3;
            bool useNoShoot = algorithm == 3 || (algorithm == 4 && (options & 0x200) != 0);
            bool allowWindow = algorithm == 4 && (options & 0x400) != 0;

            bool Blocks(StaticTiles data, int tileZ)
            {
                int height = Math.Max(1, (int)data.Height);
                bool overlapsRay = z >= tileZ - 2 && z <= tileZ + height + 2;
                if (!overlapsRay)
                    return false;
                if (data.IsWindow && allowWindow)
                    return false;
                return data.IsWall || data.IsImpassable || useNoShoot && data.IsNoShoot;
            }

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                {
                    if (land.TileData.IsImpassable && Math.Abs(z - land.Z) <= 20)
                        return 0;
                    continue;
                }

                if (tile is Static staticTile && Blocks(staticTile.ItemData, staticTile.Z))
                    return 0;
                if (tile is Multi multi && Blocks(multi.ItemData, multi.Z))
                    return 0;
                if (tile is Item item && Blocks(item.ItemData, item.Z))
                    return 0;
            }

            return 1;
        });
```

CheckLosCell parcourt Land/Static/Multi/Item chargés dans une cellule. Impassable Land bloque si abs(rayZ-land.Z)<=20. Les drapeaux Static/Multi/Item s’appliquent dans tile.Z-2 .. tile.Z+max(1,Height)+2 ; un Window autorisé en custom est ignoré avant Wall/Impassable/NoShoot. Le rayon X/Y utilise Bresenham, au plus 4096 pas ; Z suit les surfaces de CheckWorldStep, pas une interpolation vers Zto, avec tolérance finale 20.

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CheckLosCell`.

Résultat de la commande externe : Integer 1 - le rayon local a atteint X/Y et la hauteur finale ne diffère de Zto que de 20 ; 0 - coordonnées, obstacle ou limite de contrôle invalides.


## Exemples

### Ligne sur la cellule actuelle

```vb
# Ligne sur la cellule actuelle
#
# Vérifie la praticabilité locale d'une ligne entre deux points de la carte via
# CheckPortableLineOfSight.
#
# Integer 1 - la poutre locale a atteint X/Y et la hauteur finale ne diffère de Zto que de 20 ;
# 0 - coordonnées, obstacle ou limite de contrôle invalides.

SUB Main()
    # Les points identiques passent à X/Y/map valide.

    # Les points identiques passent à X/Y/map valide.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**Explication des paramètres et du déroulement:**

- Les points identiques passent à X/Y/map valide.

### Vérification d'une cellule adjacente

```vb
# Vérification d'une cellule adjacente
#
# Vérifie la praticabilité locale d'une ligne entre deux points de la carte via
# CheckPortableLineOfSight.
#
# Integer 1 - la poutre locale a atteint X/Y et la hauteur finale ne diffère de Zto que de 20 ;
# 0 - coordonnées, obstacle ou limite de contrôle invalides.

SUB Main()
    # La hauteur et la perméabilité de la cellule voisine sont lues sur la carte locale.

    # La hauteur et la perméabilité de la cellule voisine sont lues sur la carte locale.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**Explication des paramètres et du déroulement:**

- La hauteur et la perméabilité de la cellule voisine sont lues sur la carte locale.

### Coordonnée invalide

```vb
# Coordonnée invalide
#
# Vérifie la praticabilité locale d'une ligne entre deux points de la carte via
# CheckPortableLineOfSight.
#
# Integer 1 - la poutre locale a atteint X/Y et la hauteur finale ne diffère de Zto que de 20 ;
# 0 - coordonnées, obstacle ou limite de contrôle invalides.

SUB Main()
    # Un X négatif est rejeté avec un résultat 0 sans passer par la map.

    # Un X négatif est rejeté avec un résultat 0 sans passer par la map.
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**Explication des paramètres et du déroulement:**

- Un X négatif est rejeté avec un résultat 0 sans passer par la map.

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
