# UO.GetLandTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el registro de terreno extendido de la celda seleccionada.

## Sintaxis exacta

```text
UO.GetLandTileAt(x:Any, y:Any) -> Any
UO.GetLandTileAt(x:Any, y:Any, map:Any) -> Any
```

## Parámetros

- `x` — Celdas X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celdas Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

## Devuelve

Array de los campos 11 de un registro; Los índices comienzan con 0:

- `[0] kind` - String: "land", "static" o "object".
- `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
- `[2] graphic` - Integer: Gráficos type.
- `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
- `[5] z` - Integer: altura base mundial.
- `[6] hue` - Integer: color, cerca del suelo 0.
- `[7] flags` - Integer: bits de bandera 32 de orden inferior tiledata.
- `[8] name` - String: nombre procedente de tiledata.
- `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - Integer: altura de graphic desde tiledata, cerca del suelo 0; no la coordenada Z.

Una matriz `[]` vacía significa que no hay entrada o que la tarjeta/celda es inaccesible. Para GetStaticTileAt, index negativo/demasiado grande también da `[]`; El desbordamiento del índice no selecciona la entrada de otra persona.

## Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje.
- Los índices de matriz comienzan con 0. Verifique GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetLandTileAt

Devuelve el registro de terreno extendido de la celda seleccionada. Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje. Los índices de matriz comienzan con 0. Verifique GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)
            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetLandTileAt`.

#### 2. GetLandTileAt

El método `GetLandTileAt` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetLandscapeTile`.

```csharp
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int world = NumberConversions.ToInt(map);
            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();
            return land.Length >= 2
                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetLandTileAt`.

#### 3. GetLandscapeTile

El método `GetLandscapeTile` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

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

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLandscapeTile`.

Resultado del comando externo: Array de los campos 11 de un registro; Los índices comienzan con 0:

- `[0] kind` - String: "land", "static" o "object".
- `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
- `[2] graphic` - Integer: Gráficos type.
- `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
- `[5] z` - Integer: altura base mundial.
- `[6] hue` - Integer: color, cerca del suelo 0.
- `[7] flags` - Integer: bits de bandera 32 de orden inferior tiledata.
- `[8] name` - String: nombre procedente de tiledata.
- `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - Integer: altura de graphic desde tiledata, cerca del suelo 0; no la coordenada Z.

Una matriz `[]` vacía significa que no hay entrada o que la tarjeta/celda es inaccesible. Para GetStaticTileAt, index negativo/demasiado grande también da `[]`; El desbordamiento del índice no selecciona la entrada de otra persona.


## Ejemplos

### Lea type, Z y capa por separado

```vb
# Lea type, Z y capa por separado
#
# Devuelve el registro de terreno extendido de la celda seleccionada.
#
# Array de los campos 11 de un registro; Los índices comienzan con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
# - `[2] graphic` - Integer: Gráficos type.
# - `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
# - `[5] z` - Integer: altura base mundial.
# - `[6] hue` - Integer: color, cerca del suelo 0.
# - `[7] flags` - Integer: bits de bandera 32 de orden inferior tiledata.
# - `[8] name` - String: nombre procedente de tiledata.
# - `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice
# estático.
# - `[10] height` - Integer: altura de graphic desde tiledata, cerca del suelo 0; no la
# coordenada Z.
#
# Una matriz `[]` vacía significa que no hay entrada o que la tarjeta/celda es inaccesible. Para
# GetStaticTileAt, index negativo/demasiado grande también da `[]`; El desbordamiento del índice
# no selecciona la entrada de otra persona.

SUB Main()
    # x/y — posición del carácter; la tarjeta se baja y se selecciona automáticamente. Para
    # GetStaticTileAt, index=0 significa la primera entrada.
    # Los campos [2], [5], [9] tienen significados diferentes; todos se leen solo después de
    # verificar la longitud de 11.

    # x/y — posición del carácter; la tarjeta se baja y se selecciona automáticamente. Para GetStaticTileAt, index=0 significa la primera entrada.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print('Type: ' + CStr(tile[2]))
        UO.Print('World Z: ' + CStr(tile[5]))
        UO.Print('Equipment layer: ' + CStr(tile[9]))
    ELSE
        UO.Print('Tile is unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x/y — posición del carácter; la tarjeta se baja y se selecciona automáticamente. Para GetStaticTileAt, index=0 significa la primera entrada.
- Los campos [2], [5], [9] tienen significados diferentes; todos se leen solo después de verificar la longitud de 11.

### Obtener nombre y altura graphic

```vb
# Obtener nombre y altura graphic
#
# Devuelve el registro de terreno extendido de la celda seleccionada.
#
# Array de los campos 11 de un registro; Los índices comienzan con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
# - `[2] graphic` - Integer: Gráficos type.
# - `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
# - `[5] z` - Integer: altura base mundial.
# - `[6] hue` - Integer: color, cerca del suelo 0.
# - `[7] flags` - Integer: bits de bandera 32 de orden inferior tiledata.
# - `[8] name` - String: nombre procedente de tiledata.
# - `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice
# estático.
# - `[10] height` - Integer: altura de graphic desde tiledata, cerca del suelo 0; no la
# coordenada Z.
#
# Una matriz `[]` vacía significa que no hay entrada o que la tarjeta/celda es inaccesible. Para
# GetStaticTileAt, index negativo/demasiado grande también da `[]`; El desbordamiento del índice
# no selecciona la entrada de otra persona.

SUB Main()
    # Se utilizan las mismas coordenadas; GetStaticTileAt lee index=0.
    # tile[8] es la cadena de nombre, tile[10] es la dimensión de altura de tiledata, no la base de
    # Z.

    # Se utilizan las mismas coordenadas; GetStaticTileAt lee index=0.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.Print(tile[8])
        UO.Print('Graphic height: ' + CStr(tile[10]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se utilizan las mismas coordenadas; GetStaticTileAt lee index=0.
- tile[8] es la cadena de nombre, tile[10] es la dimensión de altura de tiledata, no la base de Z.

### Prepare el objetivo usando type y coordenadas

```vb
# Prepare el objetivo usando type y coordenadas
#
# Devuelve el registro de terreno extendido de la celda seleccionada.
#
# Array de los campos 11 de un registro; Los índices comienzan con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
# - `[2] graphic` - Integer: Gráficos type.
# - `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
# - `[5] z` - Integer: altura base mundial.
# - `[6] hue` - Integer: color, cerca del suelo 0.
# - `[7] flags` - Integer: bits de bandera 32 de orden inferior tiledata.
# - `[8] name` - String: nombre procedente de tiledata.
# - `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice
# estático.
# - `[10] height` - Integer: altura de graphic desde tiledata, cerca del suelo 0; no la
# coordenada Z.
#
# Una matriz `[]` vacía significa que no hay entrada o que la tarjeta/celda es inaccesible. Para
# GetStaticTileAt, index negativo/demasiado grande también da `[]`; El desbordamiento del índice
# no selecciona la entrada de otra persona.

SUB Main()
    # WaitTargetTile recibe graphic, x, y, z de los campos 2…5.
    # Esto es sólo una preparación para el próximo target. El ejemplo no activa una herramienta o
    # hechizo. serial=0 para estática no debe pasarse como ID del elemento.

    # WaitTargetTile recibe graphic, x, y, z de los campos 2…5.
    VAR tile = UO.GetLandTileAt(UO.GetX(), UO.GetY())
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WaitTargetTile recibe graphic, x, y, z de los campos 2…5.
- Esto es sólo una preparación para el próximo target. El ejemplo no activa una herramienta o hechizo. serial=0 para estática no debe pasarse como ID del elemento.

---

[ru](API-UO-GetLandTileAt) · [en](API-UO-GetLandTileAt-en) · [uk](API-UO-GetLandTileAt-uk) · [de](API-UO-GetLandTileAt-de) · [fr](API-UO-GetLandTileAt-fr) · [it](API-UO-GetLandTileAt-it) · [es](API-UO-GetLandTileAt-es) · [zh-tw](API-UO-GetLandTileAt-zh-tw) · [ja](API-UO-GetLandTileAt-ja) · [ko](API-UO-GetLandTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
