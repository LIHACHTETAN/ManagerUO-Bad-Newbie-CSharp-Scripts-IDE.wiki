# UO.CheckLOS

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante CheckPortableLineOfSight.

## Sintaxis exacta

```text
UO.CheckLOS(Xfrom:Any, Yfrom:Any, Zfrom:Any, Xto:Any, Yto:Any, Zto:Any, WorldNum:Any) -> Any
```

## Parámetros

- `Xfrom` — Original X: 0..65535.
- `Yfrom` — Original Y: 0..65535.
- `Zfrom` — Originales Z, Integer.
- `Xto` — Final X: 0..65535.
- `Yto` — Final Y: 0..65535.
- `Zto` — Finales Z, Integer.
- `WorldNum` — 0..255. Un rayo de longitud no nula lee solo _world.Map/World.Map cargado: CheckWorldStep requiere WorldNum == _world.MapIndex y un Player.Pathfinder vivo. No carga ni consulta otro facet; mapa/jugador/pathfinder ausente o paso no disponible: 0. X/Y iguales omiten el bucle: X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 dan 1 incluso sin mapa o con otro número. No prueba geometría/accesibilidad. Es una comprobación local, no la decisión LOS del servidor.

## Devuelve

Integer 1: la viga local ha alcanzado X/Y y la altura final difiere de Zto en no más de 20; 0: coordenadas no válidas, obstáculo o límite de verificación.

## Comportamiento

- El haz viaja utilizando el algoritmo Bresenham, pasos máximos de 4096. En cada celda se tienen en cuenta BadLocations, CheckWorldStep y la altura devuelta.
- Para LosOptions != 0, se utiliza adicionalmente CheckLosCell; El bit 0x100 comprueba ambos cuadrados laterales de la diagonal. La verificación de geometría local no valida las reglas LOS de un servidor en particular y no mueve nada.
- El byte bajo (value & 0xFF) elige el algoritmo 1..4; otros valores usan 3 en CheckLosCell. 1/2 bloquean Wall e Impassable, 3 también NoShoot, y 4 activa NoShoot solo con 0x200 y omite obstáculos Window solo con 0x400. El bit 0x100 comprueba ambas celdas laterales de cada paso diagonal para cualquier algoritmo. value=0 desactiva comprobaciones adicionales CheckLosCell/diagonales, pero mantiene BadLocations y CheckWorldStep. 4+0x100+0x200+0x400 elige custom con los tres bits; el setter conserva el Integer original, no un algoritmo normalizado.
- Un rayo de longitud no nula lee solo _world.Map/World.Map cargado: CheckWorldStep requiere WorldNum == _world.MapIndex y un Player.Pathfinder vivo. No carga ni consulta otro facet; mapa/jugador/pathfinder ausente o paso no disponible: 0. X/Y iguales omiten el bucle: X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 dan 1 incluso sin mapa o con otro número. No prueba geometría/accesibilidad. Es una comprobación local, no la decisión LOS del servidor.
- CheckLosCell recorre Land/Static/Multi/Item cargados en la celda. Impassable Land bloquea si abs(rayZ-land.Z)<=20. Los indicadores Static/Multi/Item se aplican en tile.Z-2 .. tile.Z+max(1,Height)+2; Window permitido en custom se omite antes de Wall/Impassable/NoShoot. El rayo X/Y usa Bresenham, máximo 4096 pasos; Z sigue superficies CheckWorldStep, no interpolación hacia Zto, con tolerancia final 20.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante CheckPortableLineOfSight. El haz viaja utilizando el algoritmo Bresenham, pasos máximos de 4096. En cada celda se tienen en cuenta BadLocations, CheckWorldStep y la altura devuelta. Cuando se utiliza adicionalmente LosOptions != 0 CheckLosCell; El bit 0x100 comprueba ambas celdas laterales de la diagonal. La verificación de geometría local no valida las reglas LOS de un servidor en particular y no mueve nada.

```csharp
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

El método `CheckPortableLineOfSight` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `CheckWorldStep`, `CheckLosCell`. El estado de `BadLocations`, `LosOptions` es leído o modificado.

El byte bajo (value & 0xFF) elige el algoritmo 1..4; otros valores usan 3 en CheckLosCell. 1/2 bloquean Wall e Impassable, 3 también NoShoot, y 4 activa NoShoot solo con 0x200 y omite obstáculos Window solo con 0x400. El bit 0x100 comprueba ambas celdas laterales de cada paso diagonal para cualquier algoritmo. value=0 desactiva comprobaciones adicionales CheckLosCell/diagonales, pero mantiene BadLocations y CheckWorldStep. 4+0x100+0x200+0x400 elige custom con los tres bits; el setter conserva el Integer original, no un algoritmo normalizado.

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

Un rayo de longitud no nula lee solo _world.Map/World.Map cargado: CheckWorldStep requiere WorldNum == _world.MapIndex y un Player.Pathfinder vivo. No carga ni consulta otro facet; mapa/jugador/pathfinder ausente o paso no disponible: 0. X/Y iguales omiten el bucle: X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 dan 1 incluso sin mapa o con otro número. No prueba geometría/accesibilidad. Es una comprobación local, no la decisión LOS del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

El método `CheckWorldStep` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

Un rayo de longitud no nula lee solo _world.Map/World.Map cargado: CheckWorldStep requiere WorldNum == _world.MapIndex y un Player.Pathfinder vivo. No carga ni consulta otro facet; mapa/jugador/pathfinder ausente o paso no disponible: 0. X/Y iguales omiten el bucle: X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 dan 1 incluso sin mapa o con otro número. No prueba geometría/accesibilidad. Es una comprobación local, no la decisión LOS del servidor.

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

CheckLosCell recorre Land/Static/Multi/Item cargados en la celda. Impassable Land bloquea si abs(rayZ-land.Z)<=20. Los indicadores Static/Multi/Item se aplican en tile.Z-2 .. tile.Z+max(1,Height)+2; Window permitido en custom se omite antes de Wall/Impassable/NoShoot. El rayo X/Y usa Bresenham, máximo 4096 pasos; Z sigue superficies CheckWorldStep, no interpolación hacia Zto, con tolerancia final 20.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CheckWorldStep`.

#### 4. CheckLosCell

El método `CheckLosCell` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

El byte bajo (value & 0xFF) elige el algoritmo 1..4; otros valores usan 3 en CheckLosCell. 1/2 bloquean Wall e Impassable, 3 también NoShoot, y 4 activa NoShoot solo con 0x200 y omite obstáculos Window solo con 0x400. El bit 0x100 comprueba ambas celdas laterales de cada paso diagonal para cualquier algoritmo. value=0 desactiva comprobaciones adicionales CheckLosCell/diagonales, pero mantiene BadLocations y CheckWorldStep. 4+0x100+0x200+0x400 elige custom con los tres bits; el setter conserva el Integer original, no un algoritmo normalizado.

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

CheckLosCell recorre Land/Static/Multi/Item cargados en la celda. Impassable Land bloquea si abs(rayZ-land.Z)<=20. Los indicadores Static/Multi/Item se aplican en tile.Z-2 .. tile.Z+max(1,Height)+2; Window permitido en custom se omite antes de Wall/Impassable/NoShoot. El rayo X/Y usa Bresenham, máximo 4096 pasos; Z sigue superficies CheckWorldStep, no interpolación hacia Zto, con tolerancia final 20.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CheckLosCell`.

Resultado del comando externo: Integer 1 - el rayo local ha alcanzado X/Y y la altura final difiere de Zto en no más de 20; 0: coordenadas no válidas, obstáculo o límite de verificación.


## Ejemplos

### Línea en la celda actual

```vb
# Línea en la celda actual
#
# Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante
# CheckPortableLineOfSight.
#
# Integer 1: la viga local ha alcanzado X/Y y la altura final difiere de Zto en no más de 20; 0:
# coordenadas no válidas, obstáculo o límite de verificación.

SUB Main()
    # Los puntos idénticos pasan en X/Y/map válidos.

    # Los puntos idénticos pasan en X/Y/map válidos.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum())
    UO.Print(STR(visible))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los puntos idénticos pasan en X/Y/map válidos.

### Comprobando una celda adyacente

```vb
# Comprobando una celda adyacente
#
# Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante
# CheckPortableLineOfSight.
#
# Integer 1: la viga local ha alcanzado X/Y y la altura final difiere de Zto en no más de 20; 0:
# coordenadas no válidas, obstáculo o límite de verificación.

SUB Main()
    # La altura y la permeabilidad de la celda vecina se leen en el mapa local.

    # La altura y la permeabilidad de la celda vecina se leen en el mapa local.
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    VAR clear = UO.CheckLOS(x,y,z,x+1,y,z,UO.WorldNum())
    UO.Print(STR(clear))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La altura y la permeabilidad de la celda vecina se leen en el mapa local.

### Coordenada no válida

```vb
# Coordenada no válida
#
# Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante
# CheckPortableLineOfSight.
#
# Integer 1: la viga local ha alcanzado X/Y y la altura final difiere de Zto en no más de 20; 0:
# coordenadas no válidas, obstáculo o límite de verificación.

SUB Main()
    # Se rechaza un X negativo con resultado de 0 sin pasar por el mapa.

    # Se rechaza un X negativo con resultado de 0 sin pasar por el mapa.
    VAR clear = UO.CheckLOS(-1,0,0,0,0,0,0)
    UO.Print(STR(clear))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se rechaza un X negativo con resultado de 0 sin pasar por el mapa.

---

[ru](API-UO-CheckLOS) · [en](API-UO-CheckLOS-en) · [uk](API-UO-CheckLOS-uk) · [de](API-UO-CheckLOS-de) · [fr](API-UO-CheckLOS-fr) · [it](API-UO-CheckLOS-it) · [es](API-UO-CheckLOS-es) · [zh-tw](API-UO-CheckLOS-zh-tw) · [ja](API-UO-CheckLOS-ja) · [ko](API-UO-CheckLOS-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
