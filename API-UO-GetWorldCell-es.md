# UO.GetWorldCell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.

## Sintaxis exacta

```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

## Parámetros

- `x` — Celdas X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celdas Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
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

#### 1. GetWorldCell

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.

Formularios registrados:
```text
UO.GetWorldCell(x:Any, y:Any) -> Any
UO.GetWorldCell(x:Any, y:Any, map:Any) -> Any
```

Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje.

Fragmento probado C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)
            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetWorldCell`.

#### 2. GetWorldCell

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Los índices de matriz comienzan con 0. Verifique GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.

Fragmento probado C#:
```csharp
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)
            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetWorldCell`.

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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

    VAR cells = UO.GetWorldCell(UO.GetX(), UO.GetY())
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

[ru](API-UO-GetWorldCell) · [en](API-UO-GetWorldCell-en) · [uk](API-UO-GetWorldCell-uk) · [de](API-UO-GetWorldCell-de) · [fr](API-UO-GetWorldCell-fr) · [it](API-UO-GetWorldCell-it) · [es](API-UO-GetWorldCell-es) · [zh-tw](API-UO-GetWorldCell-zh-tw) · [ja](API-UO-GetWorldCell-ja) · [ko](API-UO-GetWorldCell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
