# UO.GetPathArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna mossa.

## Sintassi esatta

```text
UO.GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```

## Parametri

- `Xdst` — Coordinate mondiali di destinazione X, 0..65535. Questa non è serial e non è una posizione all'interno di un gump.
- `x` — Coordinate mondiali di destinazione X, 0..65535. Questa non è serial e non è una posizione all'interno di un gump.
- `Ydst` — Coordinate mondiali di destinazione Y, 0..65535.
- `y` — Coordinate mondiali di destinazione Y, 0..65535.
- `Optimized` — TRUE consente transizioni diagonali; FALSE lascia quattro direzioni diritte in questa forma compatibile. Questo è diverso dal significato di Optimized in MoveXY.
- `Accuracy` — Tolleranza per X e Y nelle celle: entrambe le deviazioni devono rientrare in tale tolleranza. Il valore è limitato all'intervallo 0..20; 0 richiede X/Y esatto.

## Restituisce

Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il numero di passaggi è 0. Il percorso parziale non viene restituito.

## Comportamento

- La squadra calcola solo il percorso; non avvia il movimento né apre le porte. Per l'esecuzione utilizzare NewMoveXY/MoveXYZ e verificare il proprio risultato.
- La ricerca evita gli ostacoli considerando che le mosse adiacenti hanno lo stesso costo; su una mappa costante si cerca il percorso con il minor numero di passi. Viene controllata l’effettiva pervietà di ciascuna costola, compresa l’altezza e i limiti delle diagonali del cliente.
- Non più di 4096 nodi aperti e non più di 4096 passi. Il limite di lavoro può risultare in una matrice vuota anche se è presente un percorso lungo e complesso; dividere i percorsi lunghi in sezioni.
- Nel client, il calcolo è suddiviso in porzioni fino a 32 nodi con un controllo del budget di circa 1 ms tra i nodi. L'annullamento viene controllato tra una porzione e l'altra. La lettura della carta rimane nel thread del gioco; non è una promessa di un tempo di lettura fisso del singolo disco.
- La mappa può cambiare dopo la verifica: i personaggi si muovono, le porte si chiudono, il server corregge la situazione. L'array risultante è un piano per i dati locali disponibili, non una conferma del server.
- SetBadLocation esclude le celle, SetBadObject esclude le aree attorno a oggetti del mondo caricati idonei. Viene utilizzata un'istantanea delle tue liste runtime al momento della richiesta; i divieti di un altro lancio non vengono ereditati. La validità della cella iniziale non viene controllata: è specificata dal codice chiamante. Non è possibile utilizzare una Z arbitraria all'interno di un muro come posizione di partenza valida.
- La carta corrente, X/Y/Z di origine e Z di destinazione vengono prese dal personaggio. Tolleranza Z=255. Non sono presenti filtri aggiuntivi mobiles/statics e risoluzione delle porte chiuse in formato a quattro argomenti.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna mossa. In questa fase vengono chiamati `GetX`, `GetY`, `GetZ`. La squadra calcola solo il percorso; non avvia il movimento né apre le porte. Per l'esecuzione utilizzare NewMoveXY/MoveXYZ e verificare il proprio risultato. La ricerca evita gli ostacoli considerando che le mosse adiacenti hanno lo stesso costo; su una mappa costante si cerca il percorso con il minor numero di passi. Viene controllata l’effettiva pervietà di ciascuna costola, compresa l’altezza e i limiti delle diagonali del cliente. Non più di nodi aperti 4096 e non più di passi 4096. Il limite di lavoro può risultare in una matrice vuota anche se è presente un percorso lungo e complesso; dividere i percorsi lunghi in sezioni. Nel client, il calcolo è suddiviso in porzioni fino a 32 nodi con un controllo del budget di circa 1 ms tra i nodi. L'annullamento viene controllato tra una porzione e l'altra. La lettura della carta rimane nel thread del gioco; non è una promessa di un tempo di lettura fisso del singolo disco. La mappa può cambiare dopo la verifica: i personaggi si muovono, le porte si chiudono, il server corregge la situazione. L'array risultante è un piano per i dati locali disponibili, non una conferma del server. SetBadLocation esclude le celle, SetBadObject esclude le aree attorno a oggetti del mondo caricati idonei. Viene utilizzata un'istantanea delle tue liste runtime al momento della richiesta; i divieti di un altro lancio non vengono ereditati. La validità della cella iniziale non viene controllata: è specificata dal codice chiamante. Non è possibile utilizzare uno Z arbitrario all'interno di un muro come posizione di partenza valida. La carta corrente, X/Y/Z di origine e Z di destinazione vengono prese dal personaggio. Tolleranza Z=255. Non sono presenti filtri aggiuntivi mobiles/statics e risoluzione delle porte chiuse in formato a quattro argomenti.

```csharp
case "getpatharray":
                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. BuildPortablePath

Il metodo `BuildPortablePath` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetX`, `GetY`, `GetZ`.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `BuildPortablePath`.

#### 3. BuildPortablePath

Il metodo `BuildPortablePath` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. I rami di errore lanciano NativeSubrutineException: le condizioni sono fornite nel codice.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `BuildPortablePath`.

#### 4. BuildPortablePath

Il metodo `BuildPortablePath` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetMobiles`, `GetX`, `GetY`, `HasDoorAt`, `GetStaticTiles`, `CheckWorldStep`, `Wait`. Lo stato di `BadLocations`, `BadObjects`, `MoveThroughCorner`, `MoveBetweenTwoCorners` viene letto o modificato.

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

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `BuildPortablePath`.

#### 5. GetX

Il metodo `GetX` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 6. GetY

Il metodo `GetY` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 7. GetZ

Il metodo `GetZ` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetZ`.

#### 8. GetMobiles

Il metodo `GetMobiles` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values
            .Where(mobile => !mobile.IsDestroyed)
            .Select(mobile => (int)mobile.Serial).ToArray());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMobiles`.

#### 9. HasDoorAt

Il metodo `HasDoorAt` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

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

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `HasDoorAt`.

#### 10. GetStaticTiles

Il metodo `GetStaticTiles` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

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

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetStaticTiles`.

#### 11. CheckWorldStep

Il metodo `CheckWorldStep` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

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

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CheckWorldStep`.

#### 12. Wait

Il metodo `Wait` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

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

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Wait`.

Il risultato del comando esterno è Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il numero di passaggi è 0. Il percorso parziale non viene restituito.


## Esempi

### Scopri il numero di passaggi

```vb
# Scopri il numero di passaggi
#
# Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna
# mossa.
#
# Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di
# partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è
# uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che
# non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni
# o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il
# numero di passaggi è 0. Il percorso parziale non viene restituito.

SUB Main()
    # Xdst - cinque celle a est; Ydst precedente; Optimized=TRUE; Accuracy=0.
    # count include il punto iniziale. La sottrazione di 1 viene eseguita solo dopo aver verificato
    # la presenza di un array non vuoto.

    # Xdst - cinque celle a est; Ydst precedente; Optimized=TRUE; Accuracy=0.
    VAR path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), TRUE, 0)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        UO.Print('Steps: ' + STR(count - 1))
    ELSE
        UO.Print('Complete path is unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Xdst - cinque celle a est; Ydst precedente; Optimized=TRUE; Accuracy=0.
- count include il punto iniziale. La sottrazione di 1 viene eseguita solo dopo aver verificato la presenza di un array non vuoto.

### Enumerare le coordinate del percorso

```vb
# Enumerare le coordinate del percorso
#
# Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna
# mossa.
#
# Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di
# partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è
# uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che
# non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni
# o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il
# numero di passaggi è 0. Il percorso parziale non viene restituito.

SUB Main()
    # Obiettivo 1445/1690; Optimized=FALSE esclude le diagonali; Accuracy=1 risolve la cella più
    # vicina nel quadrato di tolleranza.
    # point[0]/[1]/[2] - X/Y/Z. Questo non è graphic, serial o tipo di superficie.

    # Obiettivo 1445/1690; Optimized=FALSE esclude le diagonali; Accuracy=1 risolve la cella più vicina nel quadrato di tolleranza.
    VAR path = UO.GetPathArray(1445, 1690, FALSE, 1)
    VAR i = 0
    WHILE i < GetArrayLength(path)
        VAR point = path[i]
        UO.Print(STR(point[0]) + ',' + STR(point[1]) + ',' + STR(point[2]))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Obiettivo 1445/1690; Optimized=FALSE esclude le diagonali; Accuracy=1 risolve la cella più vicina nel quadrato di tolleranza.
- point[0]/[1]/[2] - X/Y/Z. Questo non è graphic, serial o tipo di superficie.

### Controllare il percorso prima del comando di spostamento individuale

```vb
# Controllare il percorso prima del comando di spostamento individuale
#
# Restituisce il percorso dalla posizione attuale del personaggio a X/Y senza eseguire alcuna
# mossa.
#
# Array dai record `[x,y,z]`, ogni campo è Integer. `[0]` dell'array esterno è il punto di
# partenza; l'ultima voce rientra nella tolleranza target specificata. Il numero di passi è
# uguale a GetArrayLength(path)-1 solo per un array non vuoto. Un array `[]` vuoto significa che
# non è stato ottenuto il percorso valido completo (bersaglio/mappa irraggiungibile, restrizioni
# o limite di ricerca). Se il punto iniziale è già adatto, viene restituito un record e il
# numero di passaggi è 0. Il percorso parziale non viene restituito.

SUB Main()
    # La prima squadra conta solo il percorso. Il secondo controlla/esegue nuovamente il movimento,
    # callback=0, timeout=5000.
    # Se hai solo bisogno di andare, il GetPathArray preliminare è facoltativo e aggiunge lavoro.

    # La prima squadra conta solo il percorso. Il secondo controlla/esegue nuovamente il movimento, callback=0, timeout=5000.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR path = UO.GetPathArray(x, y, TRUE, 0)
    IF GetArrayLength(path) > 0 THEN
        VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE, 0, 5000)
        UO.Print('Movement result: ' + STR(ok))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima squadra conta solo il percorso. Il secondo controlla/esegue nuovamente il movimento, callback=0, timeout=5000.
- Se hai solo bisogno di andare, il GetPathArray preliminare è facoltativo e aggiunge lavoro.

---

[ru](API-UO-GetPathArray) · [en](API-UO-GetPathArray-en) · [uk](API-UO-GetPathArray-uk) · [de](API-UO-GetPathArray-de) · [fr](API-UO-GetPathArray-fr) · [it](API-UO-GetPathArray-it) · [es](API-UO-GetPathArray-es) · [zh-tw](API-UO-GetPathArray-zh-tw) · [ja](API-UO-GetPathArray-ja) · [ko](API-UO-GetPathArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
