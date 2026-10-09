# UO.GetStaticTileAt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada.

## Sintaxis exacta

```text
UO.GetStaticTileAt(x:Any, y:Any, index:Any) -> Any
UO.GetStaticTileAt(x:Any, y:Any, map:Any, index:Any) -> Any
```

## Parámetros

- `x` — Celdas X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celdas Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.
- `index` — El número de serie del registro en los resultados es GetStaticTiles, comenzando con 0. Esto no es graphic, ni Z, ni una capa de equipo. En forma de argumentos 3, index ocupa el tercer lugar; en forma de argumentos 4, map tercero, index cuarto.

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

#### 1. GetStaticTileAt

Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada. Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje. Los índices de matriz comienzan con 0. Verifique GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)
            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetStaticTileAt`.

#### 2. GetStaticTileAt

El método `GetStaticTileAt` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetStaticTiles`.

```csharp
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)
        {
            int cellX = NumberConversions.ToInt(x);
            int cellY = NumberConversions.ToInt(y);
            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();
            int tileIndex = NumberConversions.ToInt(index);
            if (tileIndex < 0 || tileIndex >= statics.Length / 3)
                return new InjectionValue(Array.Empty<InjectionValue>());
            int offset = tileIndex * 3;
            return offset + 2 < statics.Length
                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)
                : new InjectionValue(Array.Empty<InjectionValue>());
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetStaticTileAt`.

#### 3. GetStaticTiles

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
# Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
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
# Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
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
# Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada.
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
    VAR tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0)
    IF GetArrayLength(tile) = 11 THEN
        UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5])
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WaitTargetTile recibe graphic, x, y, z de los campos 2…5.
- Esto es sólo una preparación para el próximo target. El ejemplo no activa una herramienta o hechizo. serial=0 para estática no debe pasarse como ID del elemento.

---

[ru](API-UO-GetStaticTileAt) · [en](API-UO-GetStaticTileAt-en) · [uk](API-UO-GetStaticTileAt-uk) · [de](API-UO-GetStaticTileAt-de) · [fr](API-UO-GetStaticTileAt-fr) · [it](API-UO-GetStaticTileAt-it) · [es](API-UO-GetStaticTileAt-es) · [zh-tw](API-UO-GetStaticTileAt-zh-tw) · [ja](API-UO-GetStaticTileAt-ja) · [ko](API-UO-GetStaticTileAt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
