# UO.GetPathArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: fr -->

Renvoie le chemin depuis la position actuelle du personnage jusqu'à X/Y sans effectuer de déplacement.

## Syntaxe exacte

```text
UO.GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```

## Paramètres

- `Xdst` — Coordonnées du monde de destination X, 0..65535. Ce n'est pas serial ni une position à l'intérieur d'un gump.
- `x` — Coordonnées du monde de destination X, 0..65535. Ce n'est pas serial ni une position à l'intérieur d'un gump.
- `Ydst` — Coordonnées du monde de destination Y, 0..65535.
- `y` — Coordonnées du monde de destination Y, 0..65535.
- `Optimized` — TRUE permet des transitions diagonales ; FALSE laisse quatre directions droites dans cette forme compatible. Ceci est différent de la signification de Optimized dans MoveXY.
- `Accuracy` — Tolérance pour X et Y dans les cellules : les deux écarts doivent y correspondre. La valeur est limitée à la plage 0..20 ; 0 nécessite exactement X/Y.

## Retour

Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.

## Comportement

- L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour l'exécution, utilisez NewMoveXY/MoveXYZ et vérifiez leur propre résultat.
- La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client.
- Pas plus de nœuds ouverts 4096 et pas plus d’étapes 4096. La limite de travail peut aboutir à un tableau vide même s'il existe un chemin long et complexe ; diviser les longs itinéraires en sections.
- Dans le client, le calcul est divisé en parties allant jusqu'à des nœuds 32 avec une vérification budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe.
- La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur.
- SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes runtime au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l'intérieur d'un mur comme position de départ valide.
- La carte actuelle, la source X/Y/Z et la cible Z sont extraites du personnage. Tolérance Z=255. Il n'y a pas de filtres supplémentaires mobiles/statics et de résolution des portes fermées sous forme de quatre arguments.

### Fonctions internes : paramètres, état et implémentation réelle

Vous trouverez ci-dessous les méthodes C# réelles et la branche exécutable de cette commande. L'appel BASIC utilise le contrat de paramètres ci-dessus ; Les noms C# sont donnés pour vérifier l’implémentation et ne sont pas des commandes UO supplémentaires.

#### 1. ExecuteClientApiCompatibility

Renvoie le chemin depuis la position actuelle du personnage jusqu'à X/Y sans effectuer de déplacement. A ce stade, `GetX`, `GetY`, `GetZ` sont appelés. L'équipe calcule uniquement l'itinéraire ; il ne démarre pas le mouvement et n'ouvre pas les portes. Pour l'exécution, utilisez NewMoveXY/MoveXYZ et vérifiez leur propre résultat. La recherche évite les obstacles en considérant que les mouvements adjacents ont le même coût ; sur une carte constante, on recherche le chemin comportant le moins de pas. La perméabilité réelle de chaque côte est vérifiée, y compris la hauteur et les limites des diagonales du client. Pas plus de nœuds ouverts 4096 et pas plus que d'étapes 4096. La limite de travail peut aboutir à un tableau vide même s'il existe un chemin long et complexe ; diviser les longs itinéraires en sections. Dans le client, le calcul est divisé en parties allant jusqu'à des nœuds 32 avec un contrôle budgétaire d'environ 1 ms entre les nœuds. L'annulation est vérifiée entre les portions. La lecture de la carte reste sur le fil du jeu ; ce n'est pas une promesse d'un temps de lecture de disque individuel fixe. La carte peut changer après vérification : les personnages bougent, les portes se ferment, le serveur corrige la situation. Le tableau résultant est un plan pour les données locales disponibles, et non une confirmation du serveur. SetBadLocation exclut les cellules, SetBadObject exclut les zones autour des objets du monde chargés appropriés. Un instantané de vos listes runtime au moment de la demande est utilisé ; les interdictions d'un autre lancement ne sont pas héritées. La cellule de départ n'est pas vérifiée pour son statut : elle est précisée par le code appelant. Vous ne pouvez pas utiliser un Z arbitraire à l'intérieur d'un mur comme position de départ valide. La carte actuelle, la source X/Y/Z et la cible Z sont extraites du personnage. Tolérance Z=255. Il n'y a pas de filtres supplémentaires mobiles/statics et de résolution des portes fermées sous forme de quatre arguments.

```csharp
case "getpatharray":
                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `ExecuteClientApiCompatibility`.

#### 2. BuildPortablePath

La méthode `BuildPortablePath` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `GetX`, `GetY`, `GetZ` sont appelés.

```csharp
return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
                case "getpatharray3d":
                    return CompactGetPathArray3D(arguments);
                case "getlandtiledata":
                    return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `BuildPortablePath`.

#### 3. BuildPortablePath

La méthode `BuildPortablePath` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. Les branches d'erreur lancent NativeSubrutineException : les conditions sont données dans le code.

```csharp
return BuildPortablePath(
                NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]),
                NumberConversions.ToInt(values[6]), NumberConversions.ToInt(values[7]), NumberConversions.ToInt(values[8]),
                true, ToBoolean(values[9]),
                values.Length > 10 ? Math.Max(0, NumberConversions.ToInt(values[10])) : 0,
                values.Length > 11 ? Math.Max(0, NumberConversions.ToInt(values[11])) : 0,
                values.Length > 12 && ToBoolean(values[12]),
                values.Length > 13 && ToBoolean(values[13]),
                values.Length > 14 && ToBoolean(values[14]),
                values.Length <= 15 || ToBoolean(values[15]));
        }

        private int CompactStepQ(InjectionValue[] values)
        {
            if (values == null || values.Length < 2 || values.Length > 5)
                throw new NativeSubrutineException("UO.StepQ expects direction,run[,timeout[,queue[,waitForAck]]].");
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `BuildPortablePath`.

#### 4. BuildPortablePath

La méthode `BuildPortablePath` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source. A ce stade, `GetMobiles`, `GetX`, `GetY`, `HasDoorAt`, `GetStaticTiles`, `CheckWorldStep`, `Wait` sont appelés. L'état de `BadLocations`, `BadObjects`, `MoveThroughCorner`, `MoveBetweenTwoCorners` est lu ou modifié.

```csharp
private InjectionValue BuildPortablePath(int startX, int startY, int startZ, int finishX, int finishY, int finishZ,
            int map, int accuracy, int accuracyZ = 255, bool optimized = true, bool run = false,
            int maxSteps = 0, int maxDistance = 0, bool avoidMobiles = false, bool avoidStatics = false,
            bool allowDoors = false, bool allowDiagonal = true)
        {
            if (!PortablePathSearch.ValidPoint(startX, startY, startZ)
                || !PortablePathSearch.ValidPoint(finishX, finishY, finishZ) || map < 0 || map > byte.MaxValue)
                return new InjectionValue(Array.Empty<InjectionValue>());
            if (map != bridge.WorldNumber) return new InjectionValue(Array.Empty<InjectionValue>());
            int safeAccuracy = Math.Max(0, Math.Min(20, accuracy));
            int safeAccuracyZ = Math.Max(0, Math.Min(255, accuracyZ));
            int requestedDistance = Math.Max(Math.Abs(finishX - startX), Math.Abs(finishY - startY));
            if (maxDistance > 0 && requestedDistance > maxDistance)
                return new InjectionValue(Array.Empty<InjectionValue>());

            HashSet<(int, int)> occupiedByMobiles = avoidMobiles
                ? new HashSet<(int, int)>(bridge.GetMobiles()
                    .Where(id => id != bridge.Self)
                    .Select(id => (bridge.GetX(id), bridge.GetY(id))))
                : null;
            var staticCells = new Dictionary<(int, int), bool>();
            var doorCells = new Dictionary<(int, int, int), bool>();
            Func<int, int, bool> forbidden = null;
            if (state.BadLocations.Count != 0 || state.BadObjects.Count != 0)
            {
                if (bridge is IApiPathQueryScheduler snapshotScheduler)
                    snapshotScheduler.ExecutePathQuerySlice(() => forbidden = ScriptPathObstacles.Create(state, bridge));
                else forbidden = ScriptPathObstacles.Create(state, bridge);
            }

            int? CheckStep(int x, int y, int z, int nextX, int nextY)
            {
                if (forbidden?.Invoke(nextX, nextY) == true
                    || occupiedByMobiles != null && occupiedByMobiles.Contains((nextX, nextY))) return null;
                if (forbidden != null && x != nextX && y != nextY)
                {
                    int blockedSides = (forbidden(x, nextY) ? 1 : 0) + (forbidden(nextX, y) ? 1 : 0);
                    if (blockedSides == 1 && state.MoveThroughCorner == 0
                        || blockedSides == 2 && state.MoveBetweenTwoCorners == 0) return null;
                }
                bool doorAtCell = false;
                if (allowDoors && !doorCells.TryGetValue((nextX, nextY, z), out doorAtCell))
                {
                    doorAtCell = bridge.HasDoorAt(nextX, nextY, z, map) != 0;
                    doorCells[(nextX, nextY, z)] = doorAtCell;
                }
                if (avoidStatics)
                {
                    if (!staticCells.TryGetValue((nextX, nextY), out bool hasStatics))
                    {
                        hasStatics = bridge.GetStaticTiles(nextX, nextY, map).Length > 0;
                        staticCells[(nextX, nextY)] = hasStatics;
                    }
                    if (hasStatics && !doorAtCell) return null;
                }

                int[] step = bridge.CheckWorldStep(x, y, z, nextX, nextY, map);
                if (step.Length == 0 || step[0] == 0)
                {
                    // Preserve the explicit closed-door planning option. This is a
                    // tentative route; the movement command opens and rechecks doors.
                    return doorAtCell ? z : (int?)null;
                }
                return step.Length > 1 ? step[1] : z;
            }

            var points = PortablePathSearch.Find(startX, startY, startZ, finishX, finishY, finishZ,
                safeAccuracy, safeAccuracyZ, maxSteps, allowDiagonal && (optimized || run),
                CheckStep, () => bridge.Wait(0), slice =>
                {
                    if (bridge is IApiPathQueryScheduler scheduler) scheduler.ExecutePathQuerySlice(slice);
                    else slice();
                });
            return new InjectionValue(points.Select(point => new InjectionValue(new[] {
                new InjectionValue(point.X), new InjectionValue(point.Y), new InjectionValue(point.Z) })).ToArray());
        }
```

Origine du projet: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; fonction `BuildPortablePath`.

#### 5. GetX

La méthode `GetX` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetX`.

#### 6. GetY

La méthode `GetY` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetY`.

#### 7. GetZ

La méthode `GetZ` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetZ`.

#### 8. GetMobiles

La méthode `GetMobiles` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values
            .Where(mobile => !mobile.IsDestroyed)
            .Select(mobile => (int)mobile.Serial).ToArray());
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `GetMobiles`.

#### 9. HasDoorAt

La méthode `HasDoorAt` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public int HasDoorAt(int x, int y, int z, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return 0;
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (Math.Abs(tile.Z - z) > 20)
                    continue;

                bool isDoor = false;
                if (tile is Static staticTile)
                    isDoor = staticTile.ItemData.IsDoor;
                else if (tile is Multi multiTile)
                    isDoor = multiTile.ItemData.IsDoor;
                else if (tile is Item itemTile)
                    isDoor = itemTile.ItemData.IsDoor;

                if (isDoor)
                    return 1;
            }
            return 0;
        });
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `HasDoorAt`.

#### 10. GetStaticTiles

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

#### 11. CheckWorldStep

La méthode `CheckWorldStep` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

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

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `CheckWorldStep`.

#### 12. Wait

La méthode `Wait` exécute la partie suivante de l'implémentation client ; ses arguments et branches de résultats sont visibles dans le code source.

```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

Origine du projet: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; fonction `Wait`.

Le résultat de la commande externe est Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau externe est le point de départ ; la dernière entrée se situe dans la tolérance cible spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel n'est pas renvoyé.


## Exemples

### Découvrez le nombre d'étapes

```vb
# Découvrez le nombre d'étapes
#
# Renvoie le chemin depuis la position actuelle du personnage jusqu'à X/Y sans effectuer de
# déplacement.
#
# Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau
# externe est le point de départ ; la dernière entrée se situe dans la tolérance cible
# spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non
# vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu
# (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ
# convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel
# n'est pas renvoyé.

SUB Main()
    # Xdst - cinq cellules à l'est ; Ydst ancien ; Optimized=TRUE; Accuracy=0.
    # count inclut le point de départ. La soustraction de 1 n'est effectuée qu'après avoir vérifié
    # la présence d'un tableau non vide.

    # Xdst - cinq cellules à l'est ; Ydst ancien ; Optimized=TRUE; Accuracy=0.
    VAR path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), TRUE, 0)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        UO.Print('Steps: ' + STR(count - 1))
    ELSE
        UO.Print('Complete path is unavailable')
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- Xdst - cinq cellules à l'est ; Ydst ancien ; Optimized=TRUE; Accuracy=0.
- count inclut le point de départ. La soustraction de 1 n'est effectuée qu'après avoir vérifié la présence d'un tableau non vide.

### Énumérer les coordonnées de l'itinéraire

```vb
# Énumérer les coordonnées de l'itinéraire
#
# Renvoie le chemin depuis la position actuelle du personnage jusqu'à X/Y sans effectuer de
# déplacement.
#
# Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau
# externe est le point de départ ; la dernière entrée se situe dans la tolérance cible
# spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non
# vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu
# (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ
# convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel
# n'est pas renvoyé.

SUB Main()
    # Cible 1445/1690 ; Optimized=FALSE exclut les diagonales ; Accuracy=1 résout la cellule la plus
    # proche dans le carré de tolérance.
    # point[0]/[1]/[2] - X/Y/Z. Il ne s'agit pas d'un type graphic, serial ou de surface.

    # Cible 1445/1690 ; Optimized=FALSE exclut les diagonales ; Accuracy=1 résout la cellule la plus proche dans le carré de tolérance.
    VAR path = UO.GetPathArray(1445, 1690, FALSE, 1)
    VAR i = 0
    WHILE i < GetArrayLength(path)
        VAR point = path[i]
        UO.Print(STR(point[0]) + ',' + STR(point[1]) + ',' + STR(point[2]))
        i = i + 1
    WEND
END SUB
```

**Explication des paramètres et du déroulement:**

- Cible 1445/1690 ; Optimized=FALSE exclut les diagonales ; Accuracy=1 résout la cellule la plus proche dans le carré de tolérance.
- point[0]/[1]/[2] - X/Y/Z. Il ne s'agit pas d'un type graphic, serial ou de surface.

### Vérifiez le chemin avant la commande de déplacement individuel

```vb
# Vérifiez le chemin avant la commande de déplacement individuel
#
# Renvoie le chemin depuis la position actuelle du personnage jusqu'à X/Y sans effectuer de
# déplacement.
#
# Array à partir des enregistrements `[x,y,z]`, chaque champ est Integer. `[0]` du tableau
# externe est le point de départ ; la dernière entrée se situe dans la tolérance cible
# spécifiée. Le nombre de pas est égal à GetArrayLength(path)-1 uniquement pour un tableau non
# vide. Un tableau `[]` vide signifie que le chemin valide complet n'a pas été obtenu
# (cible/carte inaccessible, restrictions ou limite de recherche). Si le point de départ
# convient déjà, un enregistrement est renvoyé et le nombre d'étapes est 0. Le chemin partiel
# n'est pas renvoyé.

SUB Main()
    # La première équipe ne compte que le chemin. Le second vérifie/exécute à nouveau le mouvement,
    # callback=0, timeout=5000.
    # Si vous avez juste besoin d'y aller, le GetPathArray préliminaire est facultatif et ajoute du
    # travail.

    # La première équipe ne compte que le chemin. Le second vérifie/exécute à nouveau le mouvement, callback=0, timeout=5000.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR path = UO.GetPathArray(x, y, TRUE, 0)
    IF GetArrayLength(path) > 0 THEN
        VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE, 0, 5000)
        UO.Print('Movement result: ' + STR(ok))
    END IF
END SUB
```

**Explication des paramètres et du déroulement:**

- La première équipe ne compte que le chemin. Le second vérifie/exécute à nouveau le mouvement, callback=0, timeout=5000.
- Si vous avez juste besoin d'y aller, le GetPathArray préliminaire est facultatif et ajoute du travail.

---

[ru](API-UO-GetPathArray) · [en](API-UO-GetPathArray-en) · [uk](API-UO-GetPathArray-uk) · [de](API-UO-GetPathArray-de) · [fr](API-UO-GetPathArray-fr) · [it](API-UO-GetPathArray-it) · [es](API-UO-GetPathArray-es) · [zh-tw](API-UO-GetPathArray-zh-tw) · [ja](API-UO-GetPathArray-ja) · [ko](API-UO-GetPathArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
