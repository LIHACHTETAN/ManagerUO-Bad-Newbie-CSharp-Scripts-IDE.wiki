# UO.GetWorldTilesArray

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.

## Sintaxis exacta

```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

## Parámetros

- `minX` — El primer borde X del rectángulo, incluido; 0…65535.
- `minY` — El primer borde Y del rectángulo, incluido; 0…65535.
- `maxX` — Segundo borde incluido X; el más pequeño/más grande de los dos X se selecciona automáticamente.
- `maxY` — Segundo borde incluido Y; el más pequeño/más grande de los dos Y se selecciona automáticamente.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

## Devuelve

Registros Array. Cada elemento result[i] tiene el siguiente formato:

Array de los campos 11 de un registro; Los índices comienzan con 0:

- `[0] kind` - String: "land", "static" o "object".
- `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
- `[2] graphic` - Integer: Gráficos type.
- `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
- `[5] z` - Integer: altura base mundial.
- `[6] hue` - Integer: color, cerca del suelo 0.
- `[7] flags` - Integer: bits de bandera 32 de orden inferior tiledata.
- `[8] name` - String: nombre de tiledata.
- `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - Integer: altura graphic desde tiledata, cerca del suelo 0; no coordinar Z.

GetArrayLength(result): el número de registros, no el número de celdas ni el número de pasos de ruta. El resultado puede estar vacío. Un x/y puede tener varias entradas con diferentes Z. La entrada "object" tiene serial; La entrada "static" no tiene un serial adecuado.

## Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje.
- Los índices de matriz comienzan con 0. Verifique GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.
- La parte estática utiliza GetStaticTiles: su selección actual también incluye Multi/Item. World Item también podría presentarse como "object" con serial; No trate cada entrada como un elemento único.
- GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder o coordinar fuera de 0...65535/map fuera de 0...255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GetWorldTilesArray

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.

Formularios registrados:
```text
UO.GetWorldTilesArray(minX:Any, minY:Any, maxX:Any, maxY:Any, map:Any) -> Any
```

Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje.

Fragmento probado C#:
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

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetWorldTilesArray`.

#### 2. GetWorldItems

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Los índices de matriz comienzan con 0. Verifique GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.

Fragmento probado C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetWorldItems`.

#### 3. GetX

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La parte estática utiliza GetStaticTiles: su selección actual también incluye Multi/Item. World Item también podría presentarse como "object" con serial; No trate cada entrada como un elemento único.

Fragmento probado C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 4. GetY

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder o coordinar fuera de 0...65535/map fuera de 0...255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

Fragmento probado C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

#### 5. GetGraphics

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder o coordinar fuera de 0...65535/map fuera de 0...255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

Fragmento probado C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGraphics`.

#### 6. GetZ

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder o coordinar fuera de 0...65535/map fuera de 0...255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

Fragmento probado C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetZ`.

#### 7. GetColor

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder o coordinar fuera de 0...65535/map fuera de 0...255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

Fragmento probado C#:
```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetColor`.

Registros Array. Cada elemento result[i] tiene el siguiente formato:

Array de los campos 11 de un registro; Los índices comienzan con 0:

- `[0] kind` - String: "land", "static" o "object".
- `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
- `[2] graphic` - Integer: Gráficos type.
- `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
- `[5] z` - Integer: altura base mundial.
- `[6] hue` - Integer: color, cerca del suelo 0.
- `[7] flags` - Integer: bits de bandera 32 de orden inferior tiledata.
- `[8] name` - String: nombre de tiledata.
- `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - Integer: altura graphic desde tiledata, cerca del suelo 0; no coordinar Z.

GetArrayLength(result): el número de registros, no el número de celdas ni el número de pasos de ruta. El resultado puede estar vacío. Un x/y puede tener varias entradas con diferentes Z. La entrada "object" tiene serial; La entrada "static" no tiene un serial adecuado.


## Ejemplos

### Contar y enumerar registros

```vb
# Contar y enumerar registros
#
# Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en
# área seleccionada.
#
# Registros Array. Cada elemento de result[i] tiene el siguiente formato:
#
# Array de los campos 11 de un registro; Los índices comienzan con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
# - `[2] graphic` - Integer: Gráficos type.
# - `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
# - `[5] z` - Integer: altura de la base en el mundo.
# - `[6] hue` - Integer: color, cerca del suelo 0.
# - `[7] flags` - Integer: bits 32 de orden inferior de banderas tiledata.
# - `[8] name` - String: nombre de tiledata.
# - `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice estático.
# - `[10] height` - Integer: altura graphic desde tiledata, cerca del suelo 0; no la coordenada Z.
#
# GetArrayLength(result): el número de registros, no el número de celdas ni el número de pasos de ruta. Resultado
# puede estar vacío. Un x/y puede tener varios registros con diferentes Z. Entrada "object"
# tiene serial; La entrada "static" no tiene un serial adecuado.

SUB Main()
    # GetWorldCell lee una celda; GetWorldTilesArray en este ejemplo lee el cuadrado 3×3 con
    # límites incluidos.
    # cells[i] es una matriz anidada. tile[0] - categoría, [2] - graphic, [5] - Z.

    VAR cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum())
    VAR i = 0
    WHILE i < GetArrayLength(cells)
        VAR tile = cells[i]
        UO.Print(tile[0] + ': ' + CStr(tile[2]) + ', Z=' + CStr(tile[5]))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetWorldCell lee una celda; GetWorldTilesArray en este ejemplo lee el cuadrado 3×3 con los bordes habilitados.
- cells[i] es una matriz anidada. tile[0] - categoría, [2] - graphic, [5] - Z.

### Mostrar solo entradas con el artículo serial

```vb
# Mostrar solo entradas con el artículo serial
#
# Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en
# área seleccionada.
#
# Registros Array. Cada elemento de result[i] tiene el siguiente formato:
#
# Array de los campos 11 de un registro; Los índices comienzan con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
# - `[2] graphic` - Integer: Gráficos type.
# - `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
# - `[5] z` - Integer: altura de la base en el mundo.
# - `[6] hue` - Integer: color, cerca del suelo 0.
# - `[7] flags` - Integer: bits 32 de orden inferior de banderas tiledata.
# - `[8] name` - String: nombre de tiledata.
# - `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice estático.
# - `[10] height` - Integer: altura graphic desde tiledata, cerca del suelo 0; no la coordenada Z.
#
# GetArrayLength(result): el número de registros, no el número de celdas ni el número de pasos de ruta. Resultado
# puede estar vacío. Un x/y puede tener varios registros con diferentes Z. Entrada "object"
# tiene serial; La entrada "static" no tiene un serial adecuado.

SUB Main()
    # El área se selecciona por coordenadas, no por contenedor.
    # Verificar kind="object" separa los elementos en serie de tierra/estático; [1] contiene serial.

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

**Explicación de los parámetros y la ejecución:**

- El área se selecciona por coordenadas, no por contenedor.
- Verificar kind="object" separa los elementos en serie de tierra/estático; [1] contiene serial.

### Seleccionar entradas a la altura de los caracteres

```vb
# Seleccionar entradas a la altura de los caracteres
#
# Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en
# área seleccionada.
#
# Registros Array. Cada elemento de result[i] tiene el siguiente formato:
#
# Array de los campos 11 de un registro; Los índices comienzan con 0:
#
# - `[0] kind` - String: "land", "static" o "object".
# - `[1] serial` - Integer: elemento dinámico serial; para land/static es igual a 0.
# - `[2] graphic` - Integer: Gráficos type.
# - `[3] x`, `[4] y` - Integer: coordenadas mundiales de la celda.
# - `[5] z` - Integer: altura de la base en el mundo.
# - `[6] hue` - Integer: color, cerca del suelo 0.
# - `[7] flags` - Integer: bits 32 de orden inferior de banderas tiledata.
# - `[8] name` - String: nombre de tiledata.
# - `[9] layer` - Integer: una capa de equipo de tiledata, cerca del suelo 0; no es un índice estático.
# - `[10] height` - Integer: altura graphic desde tiledata, cerca del suelo 0; no la coordenada Z.
#
# GetArrayLength(result): el número de registros, no el número de celdas ni el número de pasos de ruta. Resultado
# puede estar vacío. Un x/y puede tener varios registros con diferentes Z. Entrada "object"
# tiene serial; La entrada "static" no tiene un serial adecuado.

SUB Main()
    # tile[5] y GetZ() se comparan en las mismas unidades de altura mundial.
    # La igualdad Z filtra la base, pero no quiere decir que todo el suelo sea transitable ni coincida.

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

**Explicación de los parámetros y la ejecución:**

- tile[5] y GetZ() se comparan en las mismas unidades de altura mundial.
- La igualdad Z filtra la base, pero no quiere decir que todo el suelo sea transitable ni coincida.

---

[ru](API-UO-GetWorldTilesArray) · [en](API-UO-GetWorldTilesArray-en) · [uk](API-UO-GetWorldTilesArray-uk) · [de](API-UO-GetWorldTilesArray-de) · [fr](API-UO-GetWorldTilesArray-fr) · [it](API-UO-GetWorldTilesArray-it) · [es](API-UO-GetWorldTilesArray-es) · [zh-tw](API-UO-GetWorldTilesArray-zh-tw) · [ja](API-UO-GetWorldTilesArray-ja) · [ko](API-UO-GetWorldTilesArray-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
