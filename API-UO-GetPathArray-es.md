# UO.GetPathArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve la ruta desde la posición actual del personaje hasta X/Y sin realizar ningún movimiento.

## Sintaxis exacta

```text
UO.GetPathArray(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any) -> Any
```

## Parámetros

- `Xdst` — Coordenada mundial de destino X, 0..65535. Esto no es serial ni una posición dentro de un gump.
- `x` — Coordenada mundial de destino X, 0..65535. Esto no es serial ni una posición dentro de un gump.
- `Ydst` — Coordenada mundial de destino Y, 0..65535.
- `y` — Coordenada mundial de destino Y, 0..65535.
- `Optimized` — TRUE permite transiciones diagonales; FALSE deja cuatro direcciones rectas en esta forma compatible. Esto es diferente del significado de Optimized en MoveXY.
- `Accuracy` — Tolerancia para X y Y en celdas: ambas desviaciones deben encajar dentro de ella. El valor está limitado al rango 0..20; 0 requiere X/Y exactos.

## Devuelve

Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

## Comportamiento

- El equipo sólo calcula la ruta; no inicia movimiento ni abre puertas. Para la ejecución utilice NewMoveXY/MoveXYZ y verifique su propio resultado.
- La búsqueda evita obstáculos al considerar que los movimientos adyacentes tienen el mismo coste; en un mapa constante se busca el camino con el menor número de pasos. Se comprueba la permeabilidad real de cada costilla, incluida la altura y las limitaciones de las diagonales del cliente.
- No más de 4096 nodos abiertos y no más de 4096 pasos. El límite de trabajo puede dar como resultado una matriz vacía incluso si hay una ruta larga y compleja; Divida las rutas largas en secciones.
- En el cliente, el cálculo se divide en porciones de hasta nodos 32 con una verificación de presupuesto de aproximadamente 1 ms entre nodos. La cancelación se comprueba entre raciones. La lectura de la tarjeta permanece en el hilo del juego; no es una promesa de un tiempo de lectura de disco individual fijo.
- El mapa puede cambiar después de la verificación: los personajes se mueven, las puertas se cierran, el servidor corrige la situación. La matriz resultante es un plan para los datos locales disponibles, no una confirmación del servidor.
- SetBadLocation excluye celdas, SetBadObject excluye áreas alrededor de objetos mundiales cargados adecuados. Se utiliza una instantánea de sus listas runtime en el momento de la solicitud; Las prohibiciones de otro lanzamiento no se heredan. No se comprueba la posición de la celda inicial: está especificada por el código de llamada. No puede utilizar un Z arbitrario dentro de una pared como posición inicial válida.
- La tarjeta actual, el origen X/Y/Z y el destino Z se toman del personaje. Tolerancia Z=255. No hay filtros adicionales mobiles/statics y resolución de puertas cerradas en forma de cuatro argumentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve la ruta desde la posición actual del personaje hasta X/Y sin realizar ningún movimiento. En esta etapa, se llaman `GetX`, `GetY`, `GetZ`. El equipo sólo calcula la ruta; no inicia movimiento ni abre puertas. Para la ejecución utilice NewMoveXY/MoveXYZ y verifique su propio resultado. La búsqueda evita obstáculos al considerar que los movimientos adyacentes tienen el mismo coste; en un mapa constante se busca el camino con el menor número de pasos. Se comprueba la permeabilidad real de cada costilla, incluida la altura y las limitaciones de las diagonales del cliente. No más de 4096 nodos abiertos y no más de 4096 pasos. El límite de trabajo puede dar como resultado una matriz vacía incluso si hay una ruta larga y compleja; Divida las rutas largas en secciones. En el cliente, el cálculo se divide en porciones de hasta nodos 32 con una verificación de presupuesto de aproximadamente 1 ms entre nodos. La cancelación se comprueba entre raciones. La lectura de la tarjeta permanece en el hilo del juego; no es una promesa de un tiempo de lectura de disco individual fijo. El mapa puede cambiar después de la verificación: los personajes se mueven, las puertas se cierran, el servidor corrige la situación. La matriz resultante es un plan para los datos locales disponibles, no una confirmación del servidor. SetBadLocation excluye celdas, SetBadObject excluye áreas alrededor de objetos mundiales cargados adecuados. Se utiliza una instantánea de sus listas runtime en el momento de la solicitud; Las prohibiciones de otro lanzamiento no se heredan. No se comprueba la posición de la celda inicial: está especificada por el código de llamada. No puede utilizar un Z arbitrario dentro de una pared como posición inicial válida. La tarjeta actual, el origen X/Y/Z y el destino Z se toman del personaje. Tolerancia Z=255. No hay filtros adicionales mobiles/statics y resolución de puertas cerradas en forma de cuatro argumentos.

```csharp
case "getpatharray":
                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),
                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. BuildPortablePath

El método `BuildPortablePath` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `GetX`, `GetY`, `GetZ`.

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

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `BuildPortablePath`.

#### 3. BuildPortablePath

El método `BuildPortablePath` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. Las ramas de error arrojan NativeSubrutineException: las condiciones se dan en el código.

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

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `BuildPortablePath`.

#### 4. BuildPortablePath

El método `BuildPortablePath` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `GetMobiles`, `GetX`, `GetY`, `HasDoorAt`, `GetStaticTiles`, `CheckWorldStep`, `Wait`. El estado de `BadLocations`, `BadObjects`, `MoveThroughCorner`, `MoveBetweenTwoCorners` es leído o modificado.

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

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `BuildPortablePath`.

#### 5. GetX

El método `GetX` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 6. GetY

El método `GetY` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

#### 7. GetZ

El método `GetZ` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetZ`.

#### 8. GetMobiles

El método `GetMobiles` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetMobiles() => Invoke(() => _world.Mobiles.Values
            .Where(mobile => !mobile.IsDestroyed)
            .Select(mobile => (int)mobile.Serial).ToArray());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetMobiles`.

#### 9. HasDoorAt

El método `HasDoorAt` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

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

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `HasDoorAt`.

#### 10. GetStaticTiles

El método `GetStaticTiles` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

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

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetStaticTiles`.

#### 11. CheckWorldStep

El método `CheckWorldStep` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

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

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CheckWorldStep`.

#### 12. Wait

El método `Wait` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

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

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Wait`.

El resultado del comando externo es Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.


## Ejemplos

### Descubra el número de pasos

```vb
# Descubra el número de pasos
#
# Devuelve la ruta desde la posición actual del personaje hasta X/Y sin realizar ningún
# movimiento.
#
# Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el
# punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El
# número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una
# matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa
# inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se
# devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

SUB Main()
    # Xdst: cinco celdas al este; ex Ydst; Optimized=TRUE; Accuracy=0.
    # count incluye el punto de partida. La resta de 1 se realiza solo después de verificar si hay
    # una matriz que no esté vacía.

    # Xdst: cinco celdas al este; ex Ydst; Optimized=TRUE; Accuracy=0.
    VAR path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), TRUE, 0)
    VAR count = GetArrayLength(path)
    IF count > 0 THEN
        UO.Print('Steps: ' + STR(count - 1))
    ELSE
        UO.Print('Complete path is unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Xdst: cinco celdas al este; ex Ydst; Optimized=TRUE; Accuracy=0.
- count incluye el punto de partida. La resta de 1 se realiza solo después de verificar si hay una matriz que no esté vacía.

### Enumerar las coordenadas de la ruta

```vb
# Enumerar las coordenadas de la ruta
#
# Devuelve la ruta desde la posición actual del personaje hasta X/Y sin realizar ningún
# movimiento.
#
# Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el
# punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El
# número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una
# matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa
# inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se
# devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

SUB Main()
    # Objetivo 1445/1690; Optimized=FALSE excluye diagonales; Accuracy=1 resuelve la celda más
    # cercana en el cuadrado de tolerancia.
    # point[0]/[1]/[2] - X/Y/Z. Este no es graphic, serial ni tipo de superficie.

    # Objetivo 1445/1690; Optimized=FALSE excluye diagonales; Accuracy=1 resuelve la celda más cercana en el cuadrado de tolerancia.
    VAR path = UO.GetPathArray(1445, 1690, FALSE, 1)
    VAR i = 0
    WHILE i < GetArrayLength(path)
        VAR point = path[i]
        UO.Print(STR(point[0]) + ',' + STR(point[1]) + ',' + STR(point[2]))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Objetivo 1445/1690; Optimized=FALSE excluye diagonales; Accuracy=1 resuelve la celda más cercana en el cuadrado de tolerancia.
- point[0]/[1]/[2] - X/Y/Z. Este no es graphic, serial ni tipo de superficie.

### Verifique la ruta antes del comando de movimiento individual

```vb
# Verifique la ruta antes del comando de movimiento individual
#
# Devuelve la ruta desde la posición actual del personaje hasta X/Y sin realizar ningún
# movimiento.
#
# Array de los registros `[x,y,z]`, cada campo es Integer. `[0]` de la matriz exterior es el
# punto de partida; la última entrada está dentro de la tolerancia objetivo especificada. El
# número de pasos es igual a GetArrayLength(path)-1 solo para una matriz que no esté vacía. Una
# matriz `[]` vacía significa que no se obtuvo la ruta válida completa (objetivo/mapa
# inalcanzable, restricciones o límite de búsqueda). Si el punto de partida ya es adecuado, se
# devuelve un registro y el número de pasos es 0. La ruta parcial no se devuelve.

SUB Main()
    # El primer equipo sólo cuenta el camino. El segundo comprueba/ejecuta de nuevo el movimiento,
    # callback=0, timeout=5000.
    # Si solo necesitas ir, el GetPathArray preliminar es opcional y añade trabajo.

    # El primer equipo sólo cuenta el camino. El segundo comprueba/ejecuta de nuevo el movimiento, callback=0, timeout=5000.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR path = UO.GetPathArray(x, y, TRUE, 0)
    IF GetArrayLength(path) > 0 THEN
        VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE, 0, 5000)
        UO.Print('Movement result: ' + STR(ok))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer equipo sólo cuenta el camino. El segundo comprueba/ejecuta de nuevo el movimiento, callback=0, timeout=5000.
- Si solo necesitas ir, el GetPathArray preliminar es opcional y añade trabajo.

---

[ru](API-UO-GetPathArray) · [en](API-UO-GetPathArray-en) · [uk](API-UO-GetPathArray-uk) · [de](API-UO-GetPathArray-de) · [fr](API-UO-GetPathArray-fr) · [it](API-UO-GetPathArray-it) · [es](API-UO-GetPathArray-es) · [zh-tw](API-UO-GetPathArray-zh-tw) · [ja](API-UO-GetPathArray-ja) · [ko](API-UO-GetPathArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
