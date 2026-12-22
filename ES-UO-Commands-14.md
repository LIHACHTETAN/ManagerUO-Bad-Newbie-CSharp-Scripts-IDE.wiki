# Comandos UO 14

<a name="entry-api-uo-getstatictilesarray"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarray) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictilesarray) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarray) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarray) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarray)

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarray"></a>
## UO.GetStaticTilesArray

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getstatictilesarray-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetStaticTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Busca entradas estáticas/multielementos/elementos por graphic/type en un rectángulo.

<a name="entry-api-uo-getstatictilesarray-parámetros"></a>
### Parámetros

- `xmin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `ymin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `xmax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `ymax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `worldNum` — Mapa/faceta 0..255; utilice UO.WorldNum(). Otro mapa muestra una matriz vacía. Si el mapa cambia entre fragmentos, el resultado parcial se descarta.
- `tileType` - Un mosaico graphic/type, generalmente 0..65535; esto no es serial. 0 es exactamente graphic 0, -1 no significa ningún type. Un type que no coincide da un resultado en blanco.

<a name="entry-api-uo-getstatictilesarray-valor-devuelto"></a>
### Valor devuelto

Entradas de matriz [graphic, X, Y, Z, hue]; todos los campos int. graphic - type, Z - base, hue - color. Varias entradas de celda permanecen separadas. No hay coincidencias: matriz vacía. La cantidad es ArrayLength(resultado), no el resultado en sí. Los subíndices comienzan con 0. Este no es un registro bool, serial o Pascal; no hay un séptimo parámetro de salida.

<a name="entry-api-uo-getstatictilesarray-comportamiento"></a>
### Comportamiento

- Se leen los datos locales. La búsqueda no cambia FindItem/FindCount y no realiza un movimiento, objetivo o comando de red.
- Orden: X ascendente, dentro de X - Y ascendente. Los registros de una celda conservan el orden del puente; no está ordenado por distancia o altura.
- La búsqueda se procesa en fragmentos de hasta 32 celdas con un presupuesto flexible de aproximadamente 1 ms. La cancelación se comprueba entre raciones. Una celda compleja o una lectura en frío pueden exceder el presupuesto. Es mejor dividir un área grande; El mundo puede cambiar mientras se lee.
- La rama Estática del cliente actual incluye Estática, Multi y Elemento desde la celda, incluidos los elementos cargados en el suelo; Fijos y Móviles no están incluidos. Es más amplia que la selección clásica de archivos estáticos únicamente.

<a name="entry-api-uo-getstatictilesarray-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getstatictilesarray-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarray-1-buscar-cerca-de-un-personaje---guión-directo"></a>
#### 1. Buscar cerca de un personaje - guión directo

**Parámetros y flujo de ejecución:**

- x/y - posición self, mapa - mapa actual. La región 3×3 incluye los límites. En el ejemplo se transmiten dos type, en forma normal uno. Cambie las muestras para adaptarlas a sus recursos; este es un objeto graphic, no un objeto ID.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarray-2-ángulos-reorganizados-y-salida-de-todos-los-campos-función-de-script"></a>
#### 2. Ángulos reorganizados y salida de todos los campos: función de script

**Parámetros y flujo de ejecución:**

- La región 2×2 se transfiere del ángulo mayor al menor. El propio algoritmo normaliza los límites. fila - un registro; PrintTile se declara en su totalidad y solo formatea números, sin mover nada. graphic - type, x/y - coordenadas, z - altura, hue - color. Para terrenos se pasa un condicional hue=0: no hay campo de color en el registro de terrenos.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarray-3-volver-a-sondear-con-límite-de-reintentos-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a sondear con límite de reintentos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No más de tres búsquedas por celda; entre intentos WaitAsync(250). Cada llamada crea un nuevo resultado. La longitud cero significa que no hay coincidencias ahora, en lugar de que el objeto desaparezca permanentemente del servidor.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarray-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetstatictilesarrayanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetStaticTilesArray(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-E#helper-e29857bed1c7116f).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](ES-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarrayex"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarrayex) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatictilesarrayex) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarrayex) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarrayex) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarrayex)

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getstatictilesarrayex-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetStaticTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Busca entradas estáticas/multielementos/elementos por graphic/type en un rectángulo.

<a name="entry-api-uo-getstatictilesarrayex-parámetros"></a>
### Parámetros

- `xmin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `ymin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `xmax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `ymax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `worldNum` — Mapa/faceta 0..255; utilice UO.WorldNum(). Otro mapa muestra una matriz vacía. Si el mapa cambia entre fragmentos, el resultado parcial se descarta.
- `tileTypes` — Matriz de números graphic/type; cada type coincidente está activado. Repetir type no duplica las entradas. El escalar también se toma como uno type. Matriz vacía lo significa todo type; una matriz de uno 0 busca solo 0.

<a name="entry-api-uo-getstatictilesarrayex-valor-devuelto"></a>
### Valor devuelto

Entradas de matriz [graphic, X, Y, Z, hue]; todos los campos int. graphic - type, Z - base, hue - color. Varias entradas de celda permanecen separadas. No hay coincidencias: matriz vacía. La cantidad es ArrayLength(resultado), no el resultado en sí. Los subíndices comienzan con 0. Este no es un registro bool, serial o Pascal; no hay un séptimo parámetro de salida.

<a name="entry-api-uo-getstatictilesarrayex-comportamiento"></a>
### Comportamiento

- Se leen los datos locales. La búsqueda no cambia FindItem/FindCount y no realiza un movimiento, objetivo o comando de red.
- Orden: X ascendente, dentro de X - Y ascendente. Los registros de una celda conservan el orden del puente; no está ordenado por distancia o altura.
- La búsqueda se procesa en fragmentos de hasta 32 celdas con un presupuesto flexible de aproximadamente 1 ms. La cancelación se comprueba entre raciones. Una celda compleja o una lectura en frío pueden exceder el presupuesto. Es mejor dividir un área grande; El mundo puede cambiar mientras se lee.
- La rama Estática del cliente actual incluye Estática, Multi y Elemento desde la celda, incluidos los elementos cargados en el suelo; Fijos y Móviles no están incluidos. Es más amplia que la selección clásica de archivos estáticos únicamente.

<a name="entry-api-uo-getstatictilesarrayex-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getstatictilesarrayex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarrayex-1-buscar-cerca-de-un-personaje---guión-directo"></a>
#### 1. Buscar cerca de un personaje - guión directo

**Parámetros y flujo de ejecución:**

- x/y - posición self, mapa - mapa actual. La región 3×3 incluye los límites. En el ejemplo se transmiten dos type, en forma normal uno. Cambie las muestras para adaptarlas a sus recursos; este es un objeto graphic, no un objeto ID.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarrayex-2-ángulos-reorganizados-y-salida-de-todos-los-campos-función-de-script"></a>
#### 2. Ángulos reorganizados y salida de todos los campos: función de script

**Parámetros y flujo de ejecución:**

- La región 2×2 se transfiere del ángulo mayor al menor. El propio algoritmo normaliza los límites. fila - un registro; PrintTile se declara en su totalidad y solo formatea números, sin mover nada. graphic - type, x/y - coordenadas, z - altura, hue - color. Para terrenos se pasa un condicional hue=0: no hay campo de color en el registro de terrenos.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarrayex-3-volver-a-sondear-con-límite-de-reintentos-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a sondear con límite de reintentos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No más de tres búsquedas por celda; entre intentos WaitAsync(250). Cada llamada crea un nuevo resultado. La longitud cero significa que no hay coincidencias ahora, en lugar de que el objeto desaparezca permanentemente del servidor.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarrayex-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetstatictilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetStaticTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a65e60c1ddd251d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](ES-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](ES-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatus"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatus) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatus) · [English](EN-UO-Commands-13#entry-api-uo-getstatus) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatus) · [Français](FR-UO-Commands-14#entry-api-uo-getstatus) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatus) · [Español](ES-UO-Commands-14#entry-api-uo-getstatus) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatus) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatus) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatus)

<a name="entry-api-uo-getstatus-uogetstatus"></a>
## UO.GetStatus

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getstatus-firmas-de-c"></a>
### Firmas de C

```csharp
void UO.GetStatus(object? id);
```

Envía una solicitud al servidor para conocer el estado del mobile especificado.

<a name="entry-api-uo-getstatus-parámetros"></a>
### Parámetros

- `id` — Serie del objeto o nombre admitido de self/backpack/lasttarget/objeto guardado; Las cadenas numéricas y las cadenas 0x se resuelven en tiempo de ejecución.

<a name="entry-api-uo-getstatus-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="entry-api-uo-getstatus-comportamiento"></a>
### Comportamiento

- El formulario string resuelve el nombre mediante GetObject; La forma int representa serial directamente. Llamadas de puente GameActions.RequestMobileStatus(world,serial,true). El comando no devuelve datos y no espera una respuesta. Lea GetHP/GetMaxHP y otros captadores por separado después de la actualización mundial.

<a name="entry-api-uo-getstatus-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getstatus-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.GetStatus");
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-1-solicitando-estado-propio---guión-directo"></a>
#### 1. Solicitando estado propio - guión directo

**Parámetros y flujo de ejecución:**

- Se envía una solicitud de estado sin esperar respuesta.

```csharp
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-2-consulta-por-serial---función-de-script"></a>
#### 2. Consulta por serial - función de script

**Parámetros y flujo de ejecución:**

- El formulario int envía la misma solicitud.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="entry-api-uo-getstatus-3-lectura-después-de-una-pausa---clase-de-guión"></a>
#### 3. Lectura después de una pausa - clase de guión

**Parámetros y flujo de ejecución:**

- Una pausa no garantiza una nueva respuesta; Los captadores devuelven el modelo local actual.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatus-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusinteger"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(Integer)`

**Parámetros:** `id` (Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](ES-Runtime-Helpers-F#helper-f77c0bca38007aa5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`](ES-Runtime-Helpers-D#helper-d1a8167088abf29b): `bridge.GetStatus(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusstring"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(String)`

**Parámetros:** `id` (Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](ES-Runtime-Helpers-8#helper-8148f73a535b4d61).
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](ES-Runtime-Helpers-F#helper-f77c0bca38007aa5): `GetStatus(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](ES-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstr"></a>

[Українська](UO-Commands-16#entry-api-uo-getstr) · [Русский](RU-UO-Commands-17#entry-api-uo-getstr) · [English](EN-UO-Commands-13#entry-api-uo-getstr) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstr) · [Français](FR-UO-Commands-14#entry-api-uo-getstr) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstr) · [Español](ES-UO-Commands-14#entry-api-uo-getstr) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstr) · [日本語](JA-UO-Commands-15#entry-api-uo-getstr) · [한국어](KO-UO-Commands-14#entry-api-uo-getstr)

<a name="entry-api-uo-getstr-uogetstr"></a>
## UO.GetStr

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getstr-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetStr();
int UO.GetStr(object? objID);
```

Lee la potencia actual (Strength, Str) del personaje.

<a name="entry-api-uo-getstr-parámetros"></a>
### Parámetros

- `objID`: ObjID en el formato que se muestra únicamente, con un argumento: serial número de carácter, cadena decimal/0x hexadecimal, "self", "lasttarget" o nombre AddObject. Selecciona un objeto distinto de graphic/type. Sin argumento, se lee el carácter actual.

<a name="entry-api-uo-getstr-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="entry-api-uo-getstr-comportamiento"></a>
### Comportamiento

- Se admiten () para self y (ObjID) para un objeto explícito. No hay otros argumentos opcionales.
- Lee Player.Strength si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.
- ExecuteClientApiCompatibility.Arg primero resuelve el nombre del objeto y luego convierte el número. Una cadena no numérica desconocida provoca un error de conversión, no un destino. double se reduce a int, Array/void se reduce a 0. Para seleccionar un personaje, use el serial correcto, no tales transformaciones.

<a name="entry-api-uo-getstr-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getstr-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetStr();
UO.Print("GetStr: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstr-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.GetStr();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstr-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStr();
    await Delay(1000);
    var after = UO.GetStr();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstr-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
#### 3. Función de validación de requisitos completa: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- mínimo=80 es un ejemplo de requisito, no de límite de clientes. AttributeAtLeast(mínimo) rechaza el carácter faltante, lee la característica una vez y devuelve bool: true o false si >= mínimo. El significado lógico lo da la comparación, no la característica en sí.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStr();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getstr-4-seleccione-el-carácter-por-serial-y-el-nombre-del-objeto---script-directo"></a>
#### 4. Seleccione el carácter por serial y el nombre del objeto - script directo

**Parámetros y flujo de ejecución:**

- id es el resultado de UO.Self(), no de type. AddObject almacena ID como statSubject sin alcance porque se especifica el segundo argumento. Ambas llamadas seleccionan el mismo carácter, pero las lecturas no son atómicas.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetStr(id);
    var byName = UO.GetStr("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstr-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getstr-uogetstr--uogetstr"></a>
#### `UO.GetStr()` — `UO.GetStr()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`](ES-Runtime-Helpers-7#helper-7d51d3220950c429).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstr-uogetstrobjid--uogetstrany"></a>
#### `UO.GetStr(objID)` — `UO.GetStr(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-0#helper-033adff8e390a04d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](ES-Runtime-Helpers-0#helper-08e7ede148fd8f33): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstrength"></a>

[Українська](UO-Commands-16#entry-api-uo-getstrength) · [Русский](RU-UO-Commands-17#entry-api-uo-getstrength) · [English](EN-UO-Commands-13#entry-api-uo-getstrength) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstrength) · [Français](FR-UO-Commands-14#entry-api-uo-getstrength) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstrength) · [Español](ES-UO-Commands-14#entry-api-uo-getstrength) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstrength) · [日本語](JA-UO-Commands-15#entry-api-uo-getstrength) · [한국어](KO-UO-Commands-14#entry-api-uo-getstrength)

<a name="entry-api-uo-getstrength-uogetstrength"></a>
## UO.GetStrength

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getstrength-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetStrength();
```

Lee la potencia actual (Strength, Str) del personaje.

<a name="entry-api-uo-getstrength-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-getstrength-valor-devuelto"></a>
### Valor devuelto

int — puntos de estadísticas actuales, 0...65535 en el modelo del cliente; no porcentaje, ID, habilidad, modo de bloqueo o bool. 0 también significa carácter faltante/eliminado u objeto inaccesible. Compare con el requisito numérico, no == true. Este no es un límite de estadísticas ni un valor base garantizado sin modificadores.

<a name="entry-api-uo-getstrength-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- Lee Player.Strength si Player existe y no ha sido destruido; en caso contrario 0. Un personaje muerto presente no es un objeto eliminado. La estadística no se calcula a partir de HP, maná o resistencia.
- GetStr/GetInt/GetDex acepta ObjID. Los datos de PlayerMobile solo están disponibles para self; para otro serial - 0, incluso para mobile cargado. Las características de otra persona no se sustituyen ni se adivinan.
- Invoca lecturas en la transmisión del juego con la capacidad de cancelar la espera mediante script. No consulta el estado, no abre el destino, no envía un paquete, no cambia la característica y no agrega retraso.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.
- C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-getstrength-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getstrength-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetStrength();
UO.Print("GetStrength: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstrength-1-leer-y-mostrar-puntos-guión-directo"></a>
#### 1. Leer y mostrar puntos: guión directo

**Parámetros y flujo de ejecución:**

- el valor almacena el resultado numérico; Convertir.ToString simplemente lo formatea para la revista. No hay argumentos ni acciones de personajes.

```csharp
var value = UO.GetStrength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstrength-2-comparar-dos-imágenes---función-de-script"></a>
#### 2. Comparar dos imágenes - función de script

**Parámetros y flujo de ejecución:**

- antes y después separados 1000 ms; UO.Wait agregado al ejemplo. cambio=después-antes puede ser positivo, cero o negativo. Por sí solo, no distingue entre todas las actualizaciones intermedias y la salida del mundo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStrength();
    await Delay(1000);
    var after = UO.GetStrength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstrength-3-función-de-validación-de-requisitos-completa-clase-de-secuencia-de-comandos"></a>
#### 3. Función de validación de requisitos completa: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- mínimo=80 es un ejemplo de requisito, no de límite de clientes. AttributeAtLeast(mínimo) rechaza el carácter faltante, lee la característica una vez y devuelve bool: true o false si >= mínimo. El significado lógico lo da la comparación, no la característica en sí.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStrength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstrength-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getstrength-uogetstrength--uogetstrength"></a>
#### `UO.GetStrength()` — `UO.GetStrength()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`](ES-Runtime-Helpers-0#helper-0410b28080c2b41c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](ES-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Creación de API:** Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](ES-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsurfacez"></a>

[Українська](UO-Commands-17#entry-api-uo-getsurfacez) · [Русский](RU-UO-Commands-17#entry-api-uo-getsurfacez) · [English](EN-UO-Commands-13#entry-api-uo-getsurfacez) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getsurfacez) · [Français](FR-UO-Commands-14#entry-api-uo-getsurfacez) · [Italiano](IT-UO-Commands-14#entry-api-uo-getsurfacez) · [Español](ES-UO-Commands-14#entry-api-uo-getsurfacez) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsurfacez) · [日本語](JA-UO-Commands-15#entry-api-uo-getsurfacez) · [한국어](KO-UO-Commands-14#entry-api-uo-getsurfacez)

<a name="entry-api-uo-getsurfacez-uogetsurfacez"></a>
## UO.GetSurfaceZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getsurfacez-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetSurfaceZ(object? x, object? y, object? worldNum);
```

Lee la altura promedio de la superficie del suelo en una celda.

<a name="entry-api-uo-getsurfacez-parámetros"></a>
### Parámetros

- `x` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `y` — Coordenada mundial Y de la celda del mapa actual.
- `worldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

<a name="entry-api-uo-getsurfacez-valor-devuelto"></a>
### Valor devuelto

int: Land.AverageZ, incluida la altura negativa y 0. Si no hay ningún mapa/terreno o el mapa no coincide, se devuelve 0, por lo que este valor no distingue los datos faltantes de la altura real 0. Esto no es bool, el piso o la altura de la estática más cercana.

<a name="entry-api-uo-getsurfacez-comportamiento"></a>
### Comportamiento

- El comando lee el mapa local y no activa movimiento ni objetivo. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Nulo graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.

<a name="entry-api-uo-getsurfacez-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getsurfacez-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getsurfacez-1-altura-promedio-bajo-personaje---guión-directo"></a>
#### 1. Altura promedio bajo personaje - guión directo

**Parámetros y flujo de ejecución:**

- Los tres parámetros se relacionan con la celda actual del mapa. z es una altura numérica, no el resultado del movimiento.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

<a name="entry-api-uo-getsurfacez-2-verifique-la-disponibilidad-de-terreno-antes-de-leer-función-de-script"></a>
#### 2. Verifique la disponibilidad de terreno antes de leer: función de script

**Parámetros y flujo de ejecución:**

- GetMapCell es necesario para distinguir los datos faltantes de la altura 0. El mapa aún puede cambiar entre dos llamadas.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsurfacez-3-mostrar-cambio-en-la-altura-promedio-hacia-el-este-clase-de-escenario"></a>
#### 3. Mostrar cambio en la altura promedio hacia el este: clase de escenario

**Parámetros y flujo de ejecución:**

- La diferencia muestra la pendiente de la tierra. Este ejemplo no mueve nada y no calcula la ruta.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsurfacez-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getsurfacez-uogetsurfacezx-y-worldnum--uogetsurfacezanyanyany"></a>
#### `UO.GetSurfaceZ(x, y, worldNum)` — `UO.GetSurfaceZ(Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `worldNum` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-D#helper-dd8d0b18b0a64089).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](ES-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileflags"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileflags) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileflags) · [English](EN-UO-Commands-13#entry-api-uo-gettileflags) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileflags) · [Français](FR-UO-Commands-14#entry-api-uo-gettileflags) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileflags) · [Español](ES-UO-Commands-14#entry-api-uo-gettileflags) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileflags) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileflags) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileflags)

<a name="entry-api-uo-gettileflags-uogettileflags"></a>
## UO.GetTileFlags

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettileflags-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetTileFlags(object? group, object? tileId);
```

Lee la máscara de bits de propiedad graphic de la entrada de datos de mosaico.

<a name="entry-api-uo-gettileflags-parámetros"></a>
### Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

<a name="entry-api-uo-gettileflags-valor-devuelto"></a>
### Valor devuelto

int: bits bajos 32 de indicadores de datos de mosaico. El conjunto de bits más significativo da como resultado un número de signo negativo. 0 significa la ausencia de estas banderas o tileId no válido; Esto no es un signo independiente de error y no es un bool. Se pueden configurar varias propiedades al mismo tiempo.

<a name="entry-api-uo-gettileflags-comportamiento"></a>
### Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

<a name="entry-api-uo-gettileflags-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettileflags-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettileflags-1-leer-propiedad-de-estática-conocida-graphic---script-directo"></a>
#### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-2-leer-propiedad-graphic-de-un-elemento-encontrado---función-de-script"></a>
#### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-3-leer-la-propiedad-del-terreno-bajo-el-personaje---clase-de-escenario"></a>
#### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileflags-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettileflags-uogettileflagsgroup-tileid--uogettileflagsanyany"></a>
#### `UO.GetTileFlags(group, tileId)` — `UO.GetTileFlags(Any,Any)`

**Parámetros:** `group` (Any), `tileId` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileFlags`](ES-Runtime-Helpers-5#helper-5d7a996621ce497d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](ES-Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileheight"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileheight) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileheight) · [English](EN-UO-Commands-13#entry-api-uo-gettileheight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileheight) · [Français](FR-UO-Commands-14#entry-api-uo-gettileheight) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileheight) · [Español](ES-UO-Commands-14#entry-api-uo-gettileheight) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileheight) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileheight) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileheight)

<a name="entry-api-uo-gettileheight-uogettileheight"></a>
## UO.GetTileHeight

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettileheight-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetTileHeight(object? group, object? tileId);
```

Lee la altura graphic de la entrada de datos del mosaico.

<a name="entry-api-uo-gettileheight-parámetros"></a>
### Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

<a name="entry-api-uo-gettileheight-valor-devuelto"></a>
### Valor devuelto

int es la altura del gráfico en unidades Z de Tiledata. Este es el tamaño de altura del gráfico, no la coordenada mundial de su base Z. Para terreno, entrada faltante o altura cero, se devuelve 0. La altura por sí sola no prueba la capacidad para cruzar el país.

<a name="entry-api-uo-gettileheight-comportamiento"></a>
### Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

<a name="entry-api-uo-gettileheight-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettileheight-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettileheight-1-leer-propiedad-de-estática-conocida-graphic---script-directo"></a>
#### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="entry-api-uo-gettileheight-2-leer-propiedad-graphic-de-un-elemento-encontrado---función-de-script"></a>
#### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileheight-3-leer-la-propiedad-del-terreno-bajo-el-personaje---clase-de-escenario"></a>
#### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileheight-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettileheight-uogettileheightgroup-tileid--uogettileheightanyany"></a>
#### `UO.GetTileHeight(group, tileId)` — `UO.GetTileHeight(Any,Any)`

**Parámetros:** `group` (Any), `tileId` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileHeight`](ES-Runtime-Helpers-9#helper-9984bfa7393e8b91).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](ES-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetTileHeight(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilelayer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilelayer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilelayer) · [English](EN-UO-Commands-13#entry-api-uo-gettilelayer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilelayer) · [Français](FR-UO-Commands-14#entry-api-uo-gettilelayer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilelayer) · [Español](ES-UO-Commands-14#entry-api-uo-gettilelayer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilelayer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilelayer) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilelayer)

<a name="entry-api-uo-gettilelayer-uogettilelayer"></a>
## UO.GetTileLayer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettilelayer-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetTileLayer(object? group, object? tileId);
```

Lee el número de capa de equipo de la entrada de datos del mosaico.

<a name="entry-api-uo-gettilelayer-parámetros"></a>
### Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

<a name="entry-api-uo-gettilelayer-valor-devuelto"></a>
### Valor devuelto

int — número de la capa de equipo graphic: por ejemplo 1=Rhand, 2=Lhand, 21=Backpack. Para una capa básica, faltante o nula, se devuelve 0. Este no es el orden de la estática en una celda, ni en un piso, ni en Z.

<a name="entry-api-uo-gettilelayer-comportamiento"></a>
### Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

<a name="entry-api-uo-gettilelayer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettilelayer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilelayer-1-leer-propiedad-de-estática-conocida-graphic---script-directo"></a>
#### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-2-leer-propiedad-graphic-de-un-elemento-encontrado---función-de-script"></a>
#### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-3-leer-la-propiedad-del-terreno-bajo-el-personaje---clase-de-escenario"></a>
#### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilelayer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettilelayer-uogettilelayergroup-tileid--uogettilelayeranyany"></a>
#### `UO.GetTileLayer(group, tileId)` — `UO.GetTileLayer(Any,Any)`

**Parámetros:** `group` (Any), `tileId` (Any)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileLayer`](ES-Runtime-Helpers-E#helper-e8ae529f01cd0d22).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](ES-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetTileLayer(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilename"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilename) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilename) · [English](EN-UO-Commands-13#entry-api-uo-gettilename) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilename) · [Français](FR-UO-Commands-14#entry-api-uo-gettilename) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilename) · [Español](ES-UO-Commands-14#entry-api-uo-gettilename) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilename) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilename) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilename)

<a name="entry-api-uo-gettilename-uogettilename"></a>
## UO.GetTileName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettilename-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.GetTileName(object? group, object? tileId);
```

Lee el nombre graphic de la entrada de datos del mosaico.

<a name="entry-api-uo-gettilename-parámetros"></a>
### Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

<a name="entry-api-uo-gettilename-valor-devuelto"></a>
### Valor devuelto

string: nombre de los archivos de datos de mosaicos del juego. Una cadena vacía significa un nombre vacío o un tileId no válido. El nombre se toma de los recursos del juego y no se traduce automáticamente al idioma de la interfaz IDE. Este no es el nombre de un elemento específico del servidor.

<a name="entry-api-uo-gettilename-comportamiento"></a>
### Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

<a name="entry-api-uo-gettilename-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettilename-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilename-1-leer-propiedad-de-estática-conocida-graphic---script-directo"></a>
#### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-2-leer-propiedad-graphic-de-un-elemento-encontrado---función-de-script"></a>
#### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-3-leer-la-propiedad-del-terreno-bajo-el-personaje---clase-de-escenario"></a>
#### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilename-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettilename-uogettilenamegroup-tileid--uogettilenameanyany"></a>
#### `UO.GetTileName(group, tileId)` — `UO.GetTileName(Any,Any)`

**Parámetros:** `group` (Any), `tileId` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileName`](ES-Runtime-Helpers-6#helper-63c78b4a32419299).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](ES-Runtime-Helpers-3#helper-3b3a2e4bb1083701): `bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilexym"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilexym) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilexym) · [English](EN-UO-Commands-13#entry-api-uo-gettilexym) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilexym) · [Français](FR-UO-Commands-14#entry-api-uo-gettilexym) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilexym) · [Español](ES-UO-Commands-14#entry-api-uo-gettilexym) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilexym) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilexym) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilexym)

<a name="entry-api-uo-gettilexym-uogettilexym"></a>
## UO.GetTileXYM

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettilexym-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetTileXYM(object? x, object? y, object? map, object? tileStart, object? tileEnd, object? uoPath);
```

Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego actualmente cargada.

<a name="entry-api-uo-gettilexym-parámetros"></a>
### Parámetros

- `x` — Coordenada X celdas, int.
- `y` — Coordenada Y celdas, int.
- `map` — Número de tarjeta; debe coincidir con World.MapIndex y World.Map debe existir.
- `tileStart` — Borde gráfico inferior habilitado.
- `tileEnd`: el borde superior incluido del gráfico. El rango inverso no se reorganiza y no produce coincidencias.
- `uoPath`: el parámetro de compatibilidad se convierte a string, pero el puente actual no lo usa y no carga la otra carpeta de archivos UO.

<a name="entry-api-uo-gettilexym-valor-devuelto"></a>
### Valor devuelto

Array int con quads planos [graphic,x,y,z,graphic,x,y,z,...]. El error del mapa muestra una matriz vacía y un mensaje; ninguna coincidencia también da como resultado una matriz vacía.

<a name="entry-api-uo-gettilexym-comportamiento"></a>
### Comportamiento

- Sigue World.Map.GetTile(x,y).TNext y marca tileStart<=Graphic<=tileEnd. Los tipos de objetos no se filtran por separado: es una cadena de celdas, no solo elementos estáticos.
- El comando lee la geometría cargada del cliente. Los datos de otro mapa/faceta no se cargan. El parámetro uoPath no se utiliza para descargar archivos; el número de entradas es igual a la longitud de la matriz/4.

<a name="entry-api-uo-gettilexym-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettilexym-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettilexym-1-todos-los-gráficos-de-la-celda-actual-son-un-guión-directo"></a>
#### 1. Todos los gráficos de la celda actual son un guión directo.

**Parámetros y flujo de ejecución:**

- Cada entrada ocupa cuatro int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-2-imprimir-graphic-y-altura---función-de-script"></a>
#### 2. Imprimir graphic y altura - función de script

**Parámetros y flujo de ejecución:**

- Los índices i y i+3 corresponden a graphic yz del mismo registro.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-3-rango-inverso-clase-de-secuencia-de-comandos"></a>
#### 3. Rango inverso: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El rango 100..99 no contiene ningún graphic y produce una matriz vacía.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilexym-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettilexym-uogettilexymx-y-map-tilestart-tileend-uopath--uogettilexymanyanyanyanyanyany"></a>
#### `UO.GetTileXYM(x, y, map, tileStart, tileEnd, uoPath)` — `UO.GetTileXYM(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `map` (Any), `tileStart` (Any), `tileEnd` (Any), `uoPath` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileXYM`](ES-Runtime-Helpers-E#helper-e5ba7598b36efea2).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](ES-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](ES-Runtime-Helpers-3#helper-3381bc5a5da7d9bf): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](ES-Runtime-Helpers-6#helper-62aab63838058ca3): `uoPath.ToString()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettitle"></a>

[Українська](UO-Commands-17#entry-api-uo-gettitle) · [Русский](RU-UO-Commands-17#entry-api-uo-gettitle) · [English](EN-UO-Commands-13#entry-api-uo-gettitle) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettitle) · [Français](FR-UO-Commands-14#entry-api-uo-gettitle) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettitle) · [Español](ES-UO-Commands-14#entry-api-uo-gettitle) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettitle) · [日本語](JA-UO-Commands-15#entry-api-uo-gettitle) · [한국어](KO-UO-Commands-14#entry-api-uo-gettitle)

<a name="entry-api-uo-gettitle-uogettitle"></a>
## UO.GetTitle

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettitle-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetTitle(object? objID);
```

Lee el título del personaje conocido por el cliente: por ejemplo, profesión o firma después del nombre.

<a name="entry-api-uo-gettitle-parámetros"></a>
### Parámetros

- `objID`: objeto serial/ID obligatorio, no type ni cliloc. Acepta int, cadena decimal/hexadecimal, self, backpack, lasttarget, buscar elemento o nombre AddObject. 0 significa sin objeto.

<a name="entry-api-uo-gettitle-valor-devuelto"></a>
### Valor devuelto

string: texto del campo Título para dispositivos móviles. Cadena vacía si se desconoce el título, el objeto no es un carácter o falta ID. No es serial, un nombre completo ni una serie de propiedades. GetAltName usa el mismo campo que GetTitle.

<a name="entry-api-uo-gettitle-comportamiento"></a>
### Comportamiento

- La llamada en sí lee datos locales, no espera al servidor y no envía un solo clic. Para solicitar un nombre/título, utilice ClickOnObject solo; la respuesta llega de forma asincrónica.
- También se acepta una cadena vacía para un carácter existente. La verificación Exists responde a otra pregunta: si el objeto está cargado.
- En esta implementación, el nombre alternativo se asigna al campo Título del personaje.

<a name="entry-api-uo-gettitle-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettitle-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTitle("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettitle-1-título-de-tu-personaje---guión-directo"></a>
#### 1. Título de tu personaje - guión directo

**Parámetros y flujo de ejecución:**

- ObjID=self: carácter del cliente actual.
- título contiene sólo el título; un campo vacío no significa un error de script.

```csharp
var title = UO.GetTitle("self");
UO.Print(title);
```

<a name="entry-api-uo-gettitle-2-comprobar-carácter-seleccionado---función-script"></a>
#### 2. Comprobar carácter seleccionado - función script

**Parámetros y flujo de ejecución:**

- ObjID=id — serial del último objetivo. GetName y el título se leen por separado.
- El destino del elemento no tiene un campo Título y proporcionará una cadena vacía.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetTitle(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettitle-3-solicitar-el-nombre-antes-de-leer-clase-de-script"></a>
#### 3. Solicitar el nombre antes de leer: clase de script

**Parámetros y flujo de ejecución:**

- 350: ejemplo de una pausa en milisegundos después de un solo clic; este no es un parámetro captador.
- El servidor puede responder más tarde o no transferir el título. Preservar el manejo de cadenas vacías.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetTitle(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettitle-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettitle-uogettitleobjid--uogettitleany"></a>
#### `UO.GetTitle(objID)` — `UO.GetTitle(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-3#helper-360b98374ee0570c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](ES-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](ES-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltip"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltip) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltip) · [English](EN-UO-Commands-13#entry-api-uo-gettooltip) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltip) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltip) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltip) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltip) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltip) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltip) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltip)

<a name="entry-api-uo-gettooltip-uogettooltip"></a>
## UO.GetTooltip

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettooltip-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetTooltip(object? objID);
```

Lee el texto de propiedades del objeto terminado de OPL. GetTooltip y GetCliloc son sinónimos.

<a name="entry-api-uo-gettooltip-parámetros"></a>
### Parámetros

- `objID`: objeto serial/ID obligatorio, no type ni cliloc. Acepta int, cadena decimal/hexadecimal, self, backpack, lasttarget, buscar elemento o nombre AddObject. 0 significa sin objeto.

<a name="entry-api-uo-gettooltip-valor-devuelto"></a>
### Valor devuelto

string: nombre y texto de las propiedades, separados por avance de línea, o solo la parte que no está vacía. Cadena vacía si ObjID=0 o si no se reciben propiedades. Este es un texto ya preparado; numérico ID cliloc y los parámetros son devueltos por GetTooltipRec.

<a name="entry-api-uo-gettooltip-comportamiento"></a>
### Comportamiento

- Si la entrada ya existe en OPL, su texto se devuelve inmediatamente. Si no hay entrada, se envía una solicitud de propiedad y se espera una respuesta hasta 200 ms con una verificación cada 10 ms. Una pausa no garantiza una respuesta.
- Necesitamos un objeto accesible y soporte para propiedades por parte del servidor. Un resultado vacío no es prueba de la ausencia del objeto: use Exists solo.
- El texto puede contener marcas del servidor. No analice propiedades numéricas por posición de línea; use GetTooltipRec para esto.

<a name="entry-api-uo-gettooltip-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettooltip-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltip-1-propiedades-de-un-artículo-en-una-mochila---guión-directo"></a>
#### 1. Propiedades de un artículo en una mochila - guión directo

**Parámetros y flujo de ejecución:**

- FindType: oro 0x0EED, cualquier hue=-1, contenido directo backpack. ObjID=elemento - encontrado serial.
- El resultado del getter es el texto, no la cantidad de oro. Para cantidad, utilice FindCount(artículo).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-2-manejar-sin-respuesta-función-de-secuencia-de-comandos"></a>
#### 2. Manejar sin respuesta: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- ObjID=lasttarget debe apuntar al objeto deseado.
- Una cadena vacía se procesa por separado; No es necesario repetir automáticamente la solicitud en un bucle sin fin.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetTooltip("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-3-guardar-texto-hasta-la-siguiente-acción---clase-de-script"></a>
#### 3. Guardar texto hasta la siguiente acción - clase de script

**Parámetros y flujo de ejecución:**

- id y save son variables separadas: el ID único del objeto y una instantánea de su texto.
- guardado no cambiará automáticamente si las propiedades en el servidor cambian más adelante.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltip-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettooltip-uogettooltipobjid--uogettooltipany"></a>
#### `UO.GetTooltip(objID)` — `UO.GetTooltip(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-fcebda33d6606690).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](ES-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltiprec"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltiprec) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltiprec) · [English](EN-UO-Commands-13#entry-api-uo-gettooltiprec) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltiprec) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltiprec) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltiprec) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltiprec) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltiprec) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltiprec)

<a name="entry-api-uo-gettooltiprec-uogettooltiprec"></a>
## UO.GetTooltipRec

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettooltiprec-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetTooltipRec(object? objID);
```

Lee propiedades estructuradas: cliloc ID y parámetros de cada entrada OPL.

<a name="entry-api-uo-gettooltiprec-parámetros"></a>
### Parámetros

- `objID`: objeto serial/ID obligatorio, no type ni cliloc. Acepta int, cadena decimal/hexadecimal, self, backpack, lasttarget, buscar elemento o nombre AddObject. 0 significa sin objeto.

<a name="entry-api-uo-gettooltiprec-valor-devuelto"></a>
### Valor devuelto

Array<Array> es una instantánea única de las filas de propiedades. Cada línea es igual a [clilocID:int, parámetros:Array<string>]. filas[i][0] es el número del mensaje localizado, filas[i][1] es una matriz de parámetros. ArrayLength(filas) — número de propiedades; ArrayLength(parámetros): el número de parámetros para una propiedad. Una matriz vacía si ObjID=0 o no se reciben registros. Esta no es una lista de elementos ID ni un texto terminado.

<a name="entry-api-uo-gettooltiprec-comportamiento"></a>
### Comportamiento

- La entrada de la caché se devuelve inmediatamente. Si falta OPL, las propiedades se consultan con una espera de hasta 120 ms; cancelar el procedimiento interrumpe la espera. El vacío conocido OPL no provoca anticipación.
- Las pestañas de servicio iniciales se omiten como en ClilocLoader. Los parámetros internos vacíos guardan posiciones; #El número se guarda como una cadena para su posterior localización. Los parámetros desconocidos producen una matriz vacía.
- Cambiar la matriz devuelta no cambia la caché del cliente. Para texto utilice GetTooltip/GetCliloc; para traducir una línea - GetClilocByID(clilocID, parámetros).

<a name="entry-api-uo-gettooltiprec-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettooltiprec-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltiprec-1-ver-todos-los-números-de-propiedad---guión-directo"></a>
#### 1. Ver todos los números de propiedad - guión directo

**Parámetros y flujo de ejecución:**

- ObjID=lasttarget — objeto. las filas contienen propiedades, i es el índice de 0. la fila [0] es cliloc, no serial.
- El bucle falla en una matriz vacía. Cada registro se procesa una vez.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-2-traducir-cada-registro-con-sus-parámetros---función-script"></a>
#### 2. Traducir cada registro con sus parámetros - función script

**Parámetros y flujo de ejecución:**

- GetClilocByID recibe clilocID=fila[0] y matriz de sustitución=fila[1].
- Los parámetros se mantienen en orden. No pase toda la fila en lugar de una serie de parámetros.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-3-obtener-el-parámetro-numérico-de-una-propiedad-conocida---clase-de-script"></a>
#### 3. Obtener el parámetro numérico de una propiedad conocida - clase de script

**Parámetros y flujo de ejecución:**

- buscado - ejemplo de propiedad ID; reemplácelo con el clicoc deseado. args[0] es el primer parámetro, inicialmente string.
- Antes de Val, se verifica el número de parámetros y el formato del número. El parámetro puede ser texto o un enlace #cliloc.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltiprec-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettooltiprec-uogettooltiprecobjid--uogettooltiprecany"></a>
#### `UO.GetTooltipRec(objID)` — `UO.GetTooltipRec(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Array`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-4#helper-4d5a2ca7814a1250).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](ES-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradecontainer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradecontainer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradecontainer) · [English](EN-UO-Commands-13#entry-api-uo-gettradecontainer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradecontainer) · [Français](FR-UO-Commands-15#entry-api-uo-gettradecontainer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradecontainer) · [Español](ES-UO-Commands-14#entry-api-uo-gettradecontainer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradecontainer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradecontainer) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradecontainer)

<a name="entry-api-uo-gettradecontainer-uogettradecontainer"></a>
## UO.GetTradeContainer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettradecontainer-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetTradeContainer(object? tradeNum, object? num);
```

Devuelve el número serial de uno de los dos contenedores de intercambio.

<a name="entry-api-uo-gettradecontainer-parámetros"></a>
### Parámetros

- `tradeNum` — Entero: número de ventana actual de 1 a TradeCount(). 0 y valores negativos no están permitidos. Esto no es serial.
- `num` - 1 - contenedor propio, 2 - contenedor del socio. Los valores restantes devuelven 0.

<a name="entry-api-uo-gettradecontainer-valor-devuelto"></a>
### Valor devuelto

int: 32 bit serial contenedor; 0 si no hay ventana o Num. incorrecto. Esto no es type. Se conserva el bit más significativo: marque != 0, no > 0 o == true.

<a name="entry-api-uo-gettradecontainer-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-gettradecontainer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettradecontainer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTradeContainer(1, 1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradecontainer-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- total — instantánea del número de ventanas; index - índice/número actual. El ejemplo de enumeración no confirma nada. En GetTradeContainer dos llamadas leen su contenedor (1) y el de otra persona (2) de la primera ventana (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ours = UO.GetTradeContainer(1, 1);
    var theirs = UO.GetTradeContainer(1, 2);
    UO.Print(Hex(ours) + " / " + Hex(theirs));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
#### 3. Ayudante completo con todas las funciones: clase de script

**Parámetros y flujo de ejecución:**

- El ayudante se proporciona en su totalidad y, de hecho, se llama desde Main. Las comprobaciones de rango/ID reducen el riesgo de error, pero las llamadas múltiples no son atómicas: la ventana puede cambiar entre ellas. Para la acción expectedPartner — carácter serial guardado; Esta no es una revisión del precio o contenido del intercambio.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeContainer(index, 1);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradecontainer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettradecontainer-uogettradecontainertradenum-num--uogettradecontaineranyany"></a>
#### `UO.GetTradeContainer(tradeNum, num)` — `UO.GetTradeContainer(Any,Any)`

**Parámetros:** `tradeNum` (Any), `num` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a9168436bca9384f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`](ES-Runtime-Helpers-4#helper-4f25c3323732446c): `bridge.GetTradeContainer(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gettradecontainer": return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponent"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponent) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponent) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponent) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponent) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponent) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponent) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponent) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponent) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponent) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponent)

<a name="entry-api-uo-gettradeopponent-uogettradeopponent"></a>
## UO.GetTradeOpponent

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettradeopponent-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetTradeOpponent(object? tradeNum);
```

Devuelve el numérico serial del carácter asociado.

<a name="entry-api-uo-gettradeopponent-parámetros"></a>
### Parámetros

- `tradeNum` — Entero: número de ventana actual de 1 a TradeCount(). 0 y valores negativos no están permitidos. Esto no es serial.

<a name="entry-api-uo-gettradeopponent-valor-devuelto"></a>
### Valor devuelto

int: carácter serial de la ventana LocalSerial; 0 si no hay ventana. Ni un contenedor ni un bool; comprobar != 0.

<a name="entry-api-uo-gettradeopponent-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-gettradeopponent-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettradeopponent-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTradeOpponent(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponent-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var value = UO.GetTradeOpponent(1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- total — instantánea del número de ventanas; index - índice/número actual. El ejemplo de enumeración no confirma nada. En GetTradeContainer dos llamadas leen su contenedor (1) y el de otra persona (2) de la primera ventana (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Hex(value));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
#### 3. Ayudante completo con todas las funciones: clase de script

**Parámetros y flujo de ejecución:**

- El ayudante se proporciona en su totalidad y, de hecho, se llama desde Main. Las comprobaciones de rango/ID reducen el riesgo de error, pero las llamadas múltiples no son atómicas: la ventana puede cambiar entre ellas. Para la acción expectedPartner — carácter serial guardado; Esta no es una revisión del precio o contenido del intercambio.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeOpponent(index);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponent-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettradeopponent-uogettradeopponenttradenum--uogettradeopponentany"></a>
#### `UO.GetTradeOpponent(tradeNum)` — `UO.GetTradeOpponent(Any)`

**Parámetros:** `tradeNum` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-F#helper-fef7d3a8ed043652).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](ES-Runtime-Helpers-0#helper-0a6d6b7119f461ab): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponentname"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponentname) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponentname) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponentname) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponentname) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponentname) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponentname) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponentname) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponentname)

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentname"></a>
## UO.GetTradeOpponentName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettradeopponentname-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetTradeOpponentName(object? tradeNum);
```

Devuelve el nombre del socio recibido junto con la ventana de intercambio.

<a name="entry-api-uo-gettradeopponentname-parámetros"></a>
### Parámetros

- `tradeNum` — Entero: número de ventana actual de 1 a TradeCount(). 0 y valores negativos no están permitidos. Esto no es serial.

<a name="entry-api-uo-gettradeopponentname-valor-devuelto"></a>
### Valor devuelto

string: nombre del paquete de apertura de intercambio; cadena vacía si no hay ventana o nombre. No vuelve a preguntar el nombre.

<a name="entry-api-uo-gettradeopponentname-comportamiento"></a>
### Comportamiento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade número de ventanas con 1; TradeContainer/TradeOpponent/TradeName y todas las formas de TradeCheck - desde 0. Ésta es una compatibilidad obvia de este cliente: los libros de referencia externos para diferentes motores utilizan diferentes puntos de referencia.
- La lectura se realiza en el hilo del juego utilizando ventanas en vivo del mundo actual. Las ventanas cerradas no cuentan. Las llamadas de lectura no envían paquetes y no esperan una respuesta. El orden de UI puede cambiar al abrir, cerrar y mover la ventana hacia la parte superior; el número no es un identificador permanente.
- ConfirmTrade y su registro TradeCheck envían el paquete solo cuando cambia el consentimiento. El consentimiento de otra persona lo determina el servidor. CancelTrade envía la cancelación una vez. 1/true es el estado/procesamiento local y no una garantía de finalización del intercambio. Los nombres y ambos acuerdos no prueban que la composición de los artículos no haya cambiado.

<a name="entry-api-uo-gettradeopponentname-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettradeopponentname-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTradeOpponentName(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponentname-1-lectura-directa-o-acción---guión-directo"></a>
#### 1. Lectura directa o acción - guión directo

**Parámetros y flujo de ejecución:**

- La llamada se realiza una vez, el resultado se almacena en valor/resultado. 0 es el primer índice, 1 es el primer número (consulte la sintaxis de este comando). HEX muestra el serial numérico; Convertir.ToString: número o cadena.

```csharp
var value = UO.GetTradeOpponentName(1);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-gettradeopponentname-2-otros-scripts-y-opciones-función-de-script"></a>
#### 2. Otros scripts y opciones: función de script

**Parámetros y flujo de ejecución:**

- total — instantánea del número de ventanas; index - índice/número actual. El ejemplo de enumeración no confirma nada. En GetTradeContainer dos llamadas leen su contenedor (1) y el de otra persona (2) de la primera ventana (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponentName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-gettradeopponentname-3-ayudante-completo-con-todas-las-funciones-clase-de-script"></a>
#### 3. Ayudante completo con todas las funciones: clase de script

**Parámetros y flujo de ejecución:**

- El ayudante se proporciona en su totalidad y, de hecho, se llama desde Main. Las comprobaciones de rango/ID reducen el riesgo de error, pero las llamadas múltiples no son atómicas: la ventana puede cambiar entre ellas. Para la acción expectedPartner — carácter serial guardado; Esta no es una revisión del precio o contenido del intercambio.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return "";
        }

        return UO.GetTradeOpponentName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponentname-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentnametradenum--uogettradeopponentnameany"></a>
#### `UO.GetTradeOpponentName(tradeNum)` — `UO.GetTradeOpponentName(Any)`

**Parámetros:** `tradeNum` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-A#helper-a422fc033dd56d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`](ES-Runtime-Helpers-7#helper-7448292fe0f6224a): `bridge.GetTradeOpponentName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponentname": return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettype"></a>

[Українська](UO-Commands-17#entry-api-uo-gettype) · [Русский](RU-UO-Commands-17#entry-api-uo-gettype) · [English](EN-UO-Commands-13#entry-api-uo-gettype) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettype) · [Français](FR-UO-Commands-15#entry-api-uo-gettype) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettype) · [Español](ES-UO-Commands-14#entry-api-uo-gettype) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettype) · [日本語](JA-UO-Commands-15#entry-api-uo-gettype) · [한국어](KO-UO-Commands-15#entry-api-uo-gettype)

<a name="entry-api-uo-gettype-uogettype"></a>
## UO.GetType

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-gettype-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetType(object? objID);
```

Lee el numérico graphic de un elemento o body de un carácter.

<a name="entry-api-uo-gettype-parámetros"></a>
### Parámetros

<a name="entry-api-uo-gettype-valor-devuelto"></a>
### Valor devuelto

int - graphic/type de un artículo o body de un personaje, por ejemplo 0x0EED (3821) para oro. El valor 0 se devuelve si no se encuentra el objeto. GetType no devuelve serial ni el texto "0x..."; la forma de cadena viene dada por GetGraphic.

<a name="entry-api-uo-gettype-comportamiento"></a>
### Comportamiento

- El comando lee los datos locales del cliente. No envía destino y no cambia el objeto en el servidor.
- El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto mediante Exists(serial), y no solo por el valor de su propiedad.

<a name="entry-api-uo-gettype-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-gettype-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettype-1-comparar-numérico-type-con-una-constante---guión-directo"></a>
#### 1. Comparar numérico type con una constante - guión directo

**Parámetros y flujo de ejecución:**

- ObjID="lastobject" - alias de un objeto específico.
- 0x0EED es el número de graphic; La comparación no busca un objeto con tal serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettype-2-obtener-type-propia-mochila---función-de-script"></a>
#### 2. Obtener type propia mochila - función de script

**Parámetros y flujo de ejecución:**

- ObjID="backpack" - mochila actual.
- Convertir.ToString formatea el número devuelto para su salida.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="entry-api-uo-gettype-3-verifique-la-existencia-del-objeto-antes-de-leer-type---clase-de-script"></a>
#### 3. Verifique la existencia del objeto antes de leer type - clase de script

**Parámetros y flujo de ejecución:**

- La cadena vacía FindType se verifica antes de Exists.
- Exists devuelve el booleano 1/0; GetType devuelve el número graphic.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettype-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-gettype-uogettypeobjid--uogettypeany"></a>
#### `UO.GetType(objID)` — `UO.GetType(Any)`

**Parámetros:** `objID` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-5#helper-5515e7422f2a4933).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](ES-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](ES-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getusercodepage"></a>

[Українська](UO-Commands-17#entry-api-uo-getusercodepage) · [Русский](RU-UO-Commands-17#entry-api-uo-getusercodepage) · [English](EN-UO-Commands-13#entry-api-uo-getusercodepage) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getusercodepage) · [Français](FR-UO-Commands-15#entry-api-uo-getusercodepage) · [Italiano](IT-UO-Commands-14#entry-api-uo-getusercodepage) · [Español](ES-UO-Commands-14#entry-api-uo-getusercodepage) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getusercodepage) · [日本語](JA-UO-Commands-15#entry-api-uo-getusercodepage) · [한국어](KO-UO-Commands-15#entry-api-uo-getusercodepage)

<a name="entry-api-uo-getusercodepage-uogetusercodepage"></a>
## UO.GetUserCodepage

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getusercodepage-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetUserCodepage();
```

Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil.

<a name="entry-api-uo-getusercodepage-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-getusercodepage-valor-devuelto"></a>
### Valor devuelto

int — Codificación.Predeterminada.CodePage del proceso actual. Esta es la codificación .NET, no la codificación de voz seleccionada UO.

<a name="entry-api-uo-getusercodepage-comportamiento"></a>
### Comportamiento

- Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil. El valor depende del entorno .NET; no se puede considerar Windows garantizado ANSI.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="entry-api-uo-getusercodepage-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getusercodepage-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="entry-api-uo-getusercodepage-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil.

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="entry-api-uo-getusercodepage-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Devuelve Codificación.Predeterminada.CodePage sin leer la configuración del perfil. El valor depende del entorno .NET; no se puede considerar Windows garantizado ANSI.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getusercodepage-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getusercodepage-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getusercodepage-uogetusercodepage--uogetusercodepage"></a>
#### `UO.GetUserCodepage()` — `UO.GetUserCodepage()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`](ES-Runtime-Helpers-5#helper-5ad8f0934b2d1581).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getuserstatic"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatic) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatic) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatic) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatic) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatic) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatic) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatic) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatic) · [日本語](JA-UO-Commands-15#entry-api-uo-getuserstatic) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatic)

<a name="entry-api-uo-getuserstatic-uogetuserstatic"></a>
## UO.GetUserStatic

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getuserstatic-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.GetUserStatic(object? id);
```

Lee un registro estático de usuario guardado.

<a name="entry-api-uo-getuserstatic-parámetros"></a>
### Parámetros

- `id` - int ID, obtenido por AddUserStatic; no el graphic/type y no el serial del mundo.

<a name="entry-api-uo-getuserstatic-valor-devuelto"></a>
### Valor devuelto

string — registro serializado guardado; desconocido ID da una cadena vacía.

<a name="entry-api-uo-getuserstatic-comportamiento"></a>
### Comportamiento

- state.UserStatics.TryGetValue devuelve la cadena sin analizarla. Notación geométrica - "graphic|x|y|z|hue|map"; Las entradas de texto antiguas pueden ser texto diferente.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-getuserstatic-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getuserstatic-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatic-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee un registro estático de usuario guardado.

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="entry-api-uo-getuserstatic-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- state.UserStatics.TryGetValue devuelve la cadena sin analizarla. Notación geométrica - "graphic|x|y|z|hue|map"; Las entradas de texto antiguas pueden ser texto diferente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatic-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatic-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getuserstatic-uogetuserstaticid--uogetuserstaticany"></a>
#### `UO.GetUserStatic(id)` — `UO.GetUserStatic(Any)`

**Parámetros:** `id` (Any)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatic`](ES-Runtime-Helpers-6#helper-6ca2648abc52b697).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getuserstatics"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatics) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatics) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatics) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatics) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatics) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatics) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatics) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatics) · [日本語](JA-UO-Commands-16#entry-api-uo-getuserstatics) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatics)

<a name="entry-api-uo-getuserstatics-uogetuserstatics"></a>
## UO.GetUserStatics

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getuserstatics-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetUserStatics();
```

Lee el estado.UserStatics.

<a name="entry-api-uo-getuserstatics-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-getuserstatics-valor-devuelto"></a>
### Valor devuelto

Matriz de cadenas [id, serializedText], ordenadas por id. Cada identificación es int, serializedText - string; un diccionario vacío da una matriz vacía.

<a name="entry-api-uo-getuserstatics-comportamiento"></a>
### Comportamiento

- Lee el estado.UserStatics. La notación geométrica se almacena como "graphic|x|y|z|hue|map"; las entradas de texto más antiguas AddUserStatic pueden tener un formato diferente. Estas son entradas de usuarios locales, no todos mapas estáticos.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-getuserstatics-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getuserstatics-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatics-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el estado.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="entry-api-uo-getuserstatics-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Lee el estado.UserStatics. La notación geométrica se almacena como "graphic|x|y|z|hue|map"; las entradas de texto más antiguas AddUserStatic pueden tener un formato diferente. Estas son entradas de usuarios locales, no todos mapas estáticos.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatics-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatics-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getuserstatics-uogetuserstatics--uogetuserstatics"></a>
#### `UO.GetUserStatics()` — `UO.GetUserStatics()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatics`](ES-Runtime-Helpers-A#helper-a0bf85e9c2a4a7d5).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getwalkmounttimer"></a>

<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-firmas-de-c"></a>
<a name="entry-api-uo-getwalkmounttimer-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetWalkMountTimer();
```

Muestra el intervalo configurado de un paso de marcha a caballo en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-parámetros"></a>
<a name="entry-api-uo-getwalkmounttimer-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-valor-devuelto"></a>
<a name="entry-api-uo-getwalkmounttimer-valor-devuelto"></a>
### Valor devuelto

int de 200 a 2000 inclusive: intervalo configurado en milisegundos. El valor predeterminado es 200. Esta es la cantidad de veces, no true/false, no ID, ni la cantidad de celdas pasadas.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-comportamiento"></a>
<a name="entry-api-uo-getwalkmounttimer-comportamiento"></a>
### Comportamiento

- El ajuste se aplica al modo de conducción. El valor estándar y mínimo permitido es 200 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-scripts-independientes-de-c"></a>
<a name="entry-api-uo-getwalkmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-ejemplo-sencillo"></a>
<a name="entry-api-uo-getwalkmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-1-verificar-intervalo-actual---script-directo"></a>
<a name="entry-api-uo-getwalkmounttimer-1-verificar-intervalo-actual---script-directo"></a>
#### 1. Verificar intervalo actual - script directo

**Parámetros y flujo de ejecución:**

- UO.GetWalkMountTimer() se llama sin argumentos. delayMs — intervalo de caminata a caballo; otros modos no se miden aquí.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-2-estimar-la-contribución-de-los-retrasos-a-una-ruta-corta---función-de-escenario"></a>
<a name="entry-api-uo-getwalkmounttimer-2-estimar-la-contribución-de-los-retrasos-a-una-ruta-corta---función-de-escenario"></a>
#### 2. Estimar la contribución de los retrasos a una ruta corta - función de escenario

**Parámetros y flujo de ejecución:**

- pasos=5 es el número de pasos a evaluar, no un parámetro de comando. La multiplicación da sólo la contribución de los retrasos configurados; no es una promesa de hora de llegada ni de tiempo de espera de ruta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-3-eliminar-desaceleración-agregada-previamente---clase-de-script"></a>
<a name="entry-api-uo-getwalkmounttimer-3-eliminar-desaceleración-agregada-previamente---clase-de-script"></a>
#### 3. Eliminar desaceleración agregada previamente - clase de script

**Parámetros y flujo de ejecución:**

- anterior se compara con 200 ms. Se establece el intervalo estándar, se guardan los otros tres modos. El personaje no se mueve más allá del desafío en sí.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-implementación-del-comando"></a>
<a name="entry-api-uo-getwalkmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
#### `UO.GetWalkMountTimer()` — `UO.GetWalkMountTimer()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-9#helper-94b3a30973f11448).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkunmounttimer"></a>


<a name="entry-api-uo-getwalkunmounttimer"></a>

<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-firmas-de-c"></a>
<a name="entry-api-uo-getwalkunmounttimer-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Muestra el intervalo configurado de un paso de caminata en milisegundos. Útil para comprobar el modo, estimar el tiempo y guardar la configuración antes de reducir la velocidad temporalmente.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-parámetros"></a>
<a name="entry-api-uo-getwalkunmounttimer-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-valor-devuelto"></a>
<a name="entry-api-uo-getwalkunmounttimer-valor-devuelto"></a>
### Valor devuelto

int de 400 a 2000 inclusive: intervalo configurado en milisegundos. El valor predeterminado es 400. Esta es la cantidad de veces, no true/false, no ID, ni la cantidad de celdas pasadas.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-comportamiento"></a>
<a name="entry-api-uo-getwalkunmounttimer-comportamiento"></a>
### Comportamiento

- La configuración se aplica al modo caminar. El valor estándar y mínimo permitido es 400 ms; el límite superior es 2000 ms. Los otros tres modos tienen configuraciones separadas.
- Este es el intervalo de movimiento local del personaje, no el ping, FPS, el tiempo de espera de búsqueda de ruta o la duración medida del paso del servidor. Aumentar el número ralentiza el movimiento; disminuir por debajo del intervalo estándar no acelera el envío de paquetes.
- El equipo en sí no comienza a moverse, no se monta en la montura y no cambia el modo de caminar/correr. El modo se selecciona mientras se conduce; El cliente también tiene en cuenta el modo de velocidad y el vuelo especificados por el servidor.
- La configuración es general para el movimiento de este cliente: se puede utilizar mediante control manual, ruta de mapa y otros scripts. Cambiándolo temporalmente, mantiene el valor anterior y lo restablece después de la operación; no cambie un modo al mismo tiempo de varios procedimientos.
- Los pasos giratorios y desviados son diferentes de los movimientos normales. La confirmación del servidor, los retrasos en la comunicación y los obstáculos pueden aumentar el tiempo real. El cliente no envía una serie de pasos acelerados para ponerse al día con los fotogramas faltantes.
- El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado. Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-scripts-independientes-de-c"></a>
<a name="entry-api-uo-getwalkunmounttimer-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-ejemplo-sencillo"></a>
<a name="entry-api-uo-getwalkunmounttimer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-1-verificar-intervalo-actual---script-directo"></a>
<a name="entry-api-uo-getwalkunmounttimer-1-verificar-intervalo-actual---script-directo"></a>
#### 1. Verificar intervalo actual - script directo

**Parámetros y flujo de ejecución:**

- UO.GetWalkUnmountTimer() se llama sin argumentos. delayMs — intervalo de caminata; otros modos no se miden aquí.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-2-estimar-la-contribución-de-los-retrasos-a-una-ruta-corta---función-de-escenario"></a>
<a name="entry-api-uo-getwalkunmounttimer-2-estimar-la-contribución-de-los-retrasos-a-una-ruta-corta---función-de-escenario"></a>
#### 2. Estimar la contribución de los retrasos a una ruta corta - función de escenario

**Parámetros y flujo de ejecución:**

- pasos=5 es el número de pasos a evaluar, no un parámetro de comando. La multiplicación da sólo la contribución de los retrasos configurados; no es una promesa de hora de llegada ni de tiempo de espera de ruta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-3-eliminar-desaceleración-agregada-previamente---clase-de-script"></a>
<a name="entry-api-uo-getwalkunmounttimer-3-eliminar-desaceleración-agregada-previamente---clase-de-script"></a>
#### 3. Eliminar desaceleración agregada previamente - clase de script

**Parámetros y flujo de ejecución:**

- anterior se compara con 400 ms. Se establece el intervalo estándar, se guardan los otros tres modos. El personaje no se mueve más allá del desafío en sí.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-implementación-del-comando"></a>
<a name="entry-api-uo-getwalkunmounttimer-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
#### `UO.GetWalkUnmountTimer()` — `UO.GetWalkUnmountTimer()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-8a6f53c3b388b9ba).

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkunmounttimer-uo-ismoving"></a>


<a name="entry-api-uo-getweaponabilities"></a>

[Українська](UO-Commands-17#entry-api-uo-getweaponabilities) · [Русский](RU-UO-Commands-17#entry-api-uo-getweaponabilities) · [English](EN-UO-Commands-13#entry-api-uo-getweaponabilities) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweaponabilities) · [Français](FR-UO-Commands-15#entry-api-uo-getweaponabilities) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweaponabilities) · [Español](ES-UO-Commands-14#entry-api-uo-getweaponabilities) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweaponabilities) · [日本語](JA-UO-Commands-16#entry-api-uo-getweaponabilities) · [한국어](KO-UO-Commands-15#entry-api-uo-getweaponabilities)

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities"></a>
## UO.GetWeaponAbilities

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getweaponabilities-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge lee Player.Abilities, aplica el valor ((byte) y 0x7F), almacena ID positivo en el orden original.

<a name="entry-api-uo-getweaponabilities-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-getweaponabilities-valor-devuelto"></a>
### Valor devuelto

Conjunto de habilidades int ID positivas del arma actual. Se elimina la bandera alta 0x80; Se excluyen los valores cero. Sin jugador: una matriz vacía.

<a name="entry-api-uo-getweaponabilities-comportamiento"></a>
### Comportamiento

- Bridge lee Player.Abilities, aplica el valor ((byte) y 0x7F), almacena ID positivo en el orden original. Devuelve el ID disponible, no el hecho del modo activo ni los nombres.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

<a name="entry-api-uo-getweaponabilities-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getweaponabilities-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWeaponAbilities();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getweaponabilities-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Bridge lee Player.Abilities, aplica el valor ((byte) y 0x7F), almacena ID positivo en el orden original.

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

<a name="entry-api-uo-getweaponabilities-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge lee Player.Abilities, aplica el valor ((byte) y 0x7F), almacena ID positivo en el orden original. Devuelve el ID disponible, no el hecho del modo activo ni los nombres.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getweaponabilities-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweaponabilities-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities--uogetweaponabilities"></a>
#### `UO.GetWeaponAbilities()` — `UO.GetWeaponAbilities()`

**Parámetros:** Sin parámetros.

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`](ES-Runtime-Helpers-A#helper-a8c34f17abe1edec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`](ES-Runtime-Helpers-F#helper-f5a53279216a0ff4): `bridge.GetWeaponAbilities()`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getweight"></a>

[Українська](UO-Commands-17#entry-api-uo-getweight) · [Русский](RU-UO-Commands-17#entry-api-uo-getweight) · [English](EN-UO-Commands-13#entry-api-uo-getweight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweight) · [Français](FR-UO-Commands-15#entry-api-uo-getweight) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweight) · [Español](ES-UO-Commands-14#entry-api-uo-getweight) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweight) · [日本語](JA-UO-Commands-16#entry-api-uo-getweight) · [한국어](KO-UO-Commands-15#entry-api-uo-getweight)

<a name="entry-api-uo-getweight-uogetweight"></a>
## UO.GetWeight

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getweight-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetWeight();
```

Lee el contador de estado de tu personaje: peso actual en piedras.

<a name="entry-api-uo-getweight-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="entry-api-uo-getweight-valor-devuelto"></a>
### Valor devuelto

int — peso actual en piedras, 0...65535 en el modelo del cliente. 0 puede ser un valor real, sin datos o un jugador perdido/destruido. Esta es una cantidad, no bool, ID o type: 1 significa una unidad, no éxito. El comando no itera sobre objetos y no devuelve una matriz.

<a name="entry-api-uo-getweight-comportamiento"></a>
### Comportamiento

- El comando no acepta argumentos. Utilice las firmas exactas anteriores.
- La lectura del hilo del juego requiere Jugador.Weight si el Jugador actual existe y no ha sido destruido; en caso contrario 0. El equipo no se clasifica, las bonificaciones no se recalculan, no se solicita el estado y no hay que esperar actualizaciones. Un fantasma presente no es igual a un Jugador destruido.
- Weight lee el peso total reportado por el servidor en piedras. El peso del cuerpo, del equipo y de las bolsas incluidas en la cantidad está determinado por las reglas del casco. El equipo no revisa los contenedores, no suma el peso de los artículos ni actualiza las bolsas cerradas. Esta no es la propiedad Weight de un elemento individual, ni es el número de elementos.
- CharacterStatus verifica el cuerpo requerido antes de actualizar. Weight está disponible en su propio estado extendido, ranuras - desde type 3, Luck - desde type 4, servidor WeightMax - desde type 5. Un paquete compacto/antiguo sin contador opcional deja su caché anterior. El nuevo Jugador empieza desde cero; la llamada no prueba la recepción de un estado nuevo.
- Estas funciones registran la API. No se ejecutan de nuevo en cada llamada al comando. C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.
- Cada llamada lee los datos locales de nuevo. La variable almacena la instantánea; las lecturas individuales pueden recibir diferentes actualizaciones del servidor. Un resultado distinto de cero no prueba la conexión. Cero puede ser un valor o ningún dato.

<a name="entry-api-uo-getweight-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getweight-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetWeight();
UO.Print("GetWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-getweight-1-mostrar-contador-guardado---script-directo"></a>
#### 1. Mostrar contador guardado - script directo

**Parámetros y flujo de ejecución:**

- value almacena una llamada sin argumentos a su propio carácter; Convertir.ToString formatea el número del registro sin cambiar su significado.

```csharp
var value = UO.GetWeight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="entry-api-uo-getweight-2-observar-cambio-función-de-secuencia-de-comandos"></a>
#### 2. Observar cambio: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- UO.Wait(500) separa el antes y el después en 500 milisegundos. la diferencia puede ser positiva, cero o negativa; Es posible que se omitan las actualizaciones provisionales y los cambios de personajes. La pausa es un ejemplo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetWeight();
    await Delay(500);
    var after = UO.GetWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getweight-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- CanCarry(extra) gana peso extra en piedras; 10 es un ejemplo, no el número de pilas. Rechaza extra negativo, sin Jugador, o máximo <= 0, lee el peso y límite actual, luego devuelve bool: true o false por extra <= máximo - actual. La resta evita el desbordamiento actual + adicional. Cuando se sobrecarga, el resultado es false incluso para extra=0. Esta es una evaluación local, no una resolución del servidor; las lecturas no son atómicas y el peso cero puede ser desconocido.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetWeight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweight-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getweight-uogetweight--uogetweight"></a>
#### `UO.GetWeight()` — `UO.GetWeight()`

**Parámetros:** Sin parámetros.

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Weight`](ES-Runtime-Helpers-C#helper-c7580d9a1421cf06).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](ES-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public int Weight() => bridge.Weight;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getword"></a>

[Українська](UO-Commands-17#entry-api-uo-getword) · [Русский](RU-UO-Commands-18#entry-api-uo-getword) · [English](EN-UO-Commands-14#entry-api-uo-getword) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getword) · [Français](FR-UO-Commands-15#entry-api-uo-getword) · [Italiano](IT-UO-Commands-14#entry-api-uo-getword) · [Español](ES-UO-Commands-14#entry-api-uo-getword) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getword) · [日本語](JA-UO-Commands-16#entry-api-uo-getword) · [한국어](KO-UO-Commands-15#entry-api-uo-getword)

<a name="entry-api-uo-getword-uogetword"></a>
## UO.GetWord

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getword-firmas-de-c"></a>
### Firmas de C

```csharp
string UO.GetWord(object? value, object? wordIndex);
string UO.GetWord(object? value, object? wordIndex, object? delimiter);
```

Obtiene una sola palabra o campo del texto. Útil para analizar coordenadas, una lista de prioridades o configuraciones de script guardadas.

<a name="entry-api-uo-getword-parámetros"></a>
### Parámetros

- `value` — Cadena de origen. La función analiza exactamente el texto transmitido: no lee la revista, el archivo, el equipo o el mundo por sí solo.
- `wordIndex`: índice completo de la palabra de 0: 0 es la primera, 1 es la segunda. Un índice negativo y un índice no menor que el número de palabras devuelven una cadena vacía.
- `delimiter` — Delimitador opcional. Sin él, con "" o con un solo espacio " ", el texto se divide por cualquier carácter de espacio en blanco Unicode, incluidas tabulaciones y nuevas líneas. Otro delimitador es la secuencia exacta en su totalidad: "::" significa dos dos puntos seguidos, no cada dos puntos. Las piezas vacías se descartan; las partes no vacías no se recortan.

<a name="entry-api-uo-getword-valor-devuelto"></a>
### Valor devuelto

string: parte seleccionada que no está vacía, o "" si no hay índice. Esto es texto, no ID, type o un número: para un número, marque IsNumeric por separado y convierta el valor.

<a name="entry-api-uo-getword-comportamiento"></a>
### Comportamiento

- Funciona localmente, sin paquetes ni acciones de juego. GetWord y UO.GetWord llaman al mismo controlador; GetWordCount y UO.GetWordCount también son iguales. Cada llamada vuelve a dividir el texto completo. En el bucle, guarde la cantidad por adelantado; Para análisis repetidos de gran tamaño, es mejor almacenar los campos ya analizados en una matriz. Este no es un analizador CSV: las comillas no protegen los delimitadores, las columnas vacías se pierden.
- GetWord · GetWordCount · IsNumeric

<a name="entry-api-uo-getword-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getword-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetWord("red green blue", 1);
UO.Print("GetWord: " + Convert.ToString(result));
```

<a name="entry-api-uo-getword-1-uogetword---1---guión-directo"></a>
#### 1. UO.GetWord - 1 - guión directo

**Parámetros y flujo de ejecución:**

- ReadX recibe la cadena "mover 1445 1690". Prueba tres palabras y el nombre se mueve; índice 1 selecciona X. IsNumeric comprueba el texto, Convertir. ToInt32 devuelve 1445. Esto es sólo un desglose de la configuración; el personaje no se mueve. Si el formulario es incorrecto, se devuelve -1.
- ReadX también requiere el X completo en el rango 0...65535 antes de Convert.ToInt32; Se rechazan NaN, infinito y fraccionario X. Y no se prueba aquí.

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getword-2-uogetword--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.GetWord — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- PriorityAt obtiene la lista "mago||tanque|arquero|" e índice=1. Separador | descarta elementos vacíos, por lo que el resultado es tanque. Los nombres son arbitrarios; aquí no registran ClassMask ni revisan vestimenta. Utilice las mismas reglas de división al contar y seleccionar.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

<a name="entry-api-uo-getword-3-uogetword---3---clase-de-escenario"></a>
#### 3. UO.GetWord - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- ReadPlace divide "Britain::Bank:west" con el delimitador exacto ::. El índice 1 devuelve Bank:west, dejando los dos puntos interiores. Si no hay exactamente dos partes que no estén vacías, el ayudante devuelve "". Se conservan los espacios alrededor de las piezas.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getword-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getword-uogetwordvalue-wordindex--uogetwordstringinteger"></a>
#### `UO.GetWord(value, wordIndex)` — `UO.GetWord(String,Integer)`

**Parámetros:** `value` (String), `wordIndex` (Integer)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](ES-Runtime-Helpers-6#helper-62767f59c1ed5eff).
- [`InjectionScript.Runtime.InjectionApi.GetWord`](ES-Runtime-Helpers-4#helper-43a601d890170d61): `GetWord(value,wordIndex," ")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex) => GetWord(value,wordIndex," ");
```

<a name="entry-api-uo-getword-uogetwordvalue-wordindex-delimiter--uogetwordstringintegerstring"></a>
#### `UO.GetWord(value, wordIndex, delimiter)` — `UO.GetWord(String,Integer,String)`

**Parámetros:** `value` (String), `wordIndex` (Integer), `delimiter` (String)

**Resultado:** `string` / `String`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](ES-Runtime-Helpers-4#helper-43a601d890170d61).
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](ES-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getwordcount"></a>

[Українська](UO-Commands-17#entry-api-uo-getwordcount) · [Русский](RU-UO-Commands-18#entry-api-uo-getwordcount) · [English](EN-UO-Commands-14#entry-api-uo-getwordcount) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getwordcount) · [Français](FR-UO-Commands-15#entry-api-uo-getwordcount) · [Italiano](IT-UO-Commands-14#entry-api-uo-getwordcount) · [Español](ES-UO-Commands-14#entry-api-uo-getwordcount) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getwordcount) · [日本語](JA-UO-Commands-16#entry-api-uo-getwordcount) · [한국어](KO-UO-Commands-15#entry-api-uo-getwordcount)

<a name="entry-api-uo-getwordcount-uogetwordcount"></a>
## UO.GetWordCount

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getwordcount-firmas-de-c"></a>
### Firmas de C

```csharp
int UO.GetWordCount(object? value);
int UO.GetWordCount(object? value, object? delimiter);
```

Cuenta los campos de texto que no están vacíos. Le permite verificar el número de coordenadas antes de analizar y determinar los límites de enumeración de la lista.

<a name="entry-api-uo-getwordcount-parámetros"></a>
### Parámetros

- `value` — Cadena de origen. La función analiza exactamente el texto transmitido: no lee la revista, el archivo, el equipo o el mundo por sí solo.
- `delimiter` — Delimitador opcional. Sin él, con "" o con un solo espacio " ", el texto se divide por cualquier carácter de espacio en blanco Unicode, incluidas tabulaciones y nuevas líneas. Otro delimitador es la secuencia exacta en su totalidad: "::" significa dos dos puntos seguidos, no cada dos puntos. Las piezas vacías se descartan; las partes no vacías no se recortan.

<a name="entry-api-uo-getwordcount-valor-devuelto"></a>
### Valor devuelto

int: número de partes no vacías. Una cadena vacía y una cadena solo delimitada producen 0. Este es un contador, no un bool: 2 también es un resultado válido; verifique el recuento > 0 o la cantidad exacta que necesita.

<a name="entry-api-uo-getwordcount-comportamiento"></a>
### Comportamiento

- Funciona localmente, sin paquetes ni acciones de juego. GetWord y UO.GetWord llaman al mismo controlador; GetWordCount y UO.GetWordCount también son iguales. Cada llamada vuelve a dividir el texto completo. En el bucle, guarde la cantidad por adelantado; Para análisis repetidos de gran tamaño, es mejor almacenar los campos ya analizados en una matriz. Este no es un analizador CSV: las comillas no protegen los delimitadores, las columnas vacías se pierden.
- GetWord · GetWordCount · IsNumeric

<a name="entry-api-uo-getwordcount-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getwordcount-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetWordCount("red green blue");
UO.Print("GetWordCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getwordcount-1-uogetwordcount---1---guión-directo"></a>
#### 1. UO.GetWordCount - 1 - guión directo

**Parámetros y flujo de ejecución:**

- HasPoint acepta "1445 1690 0". Requiere exactamente tres palabras y texto numérico en cada una, luego devuelve 1; en caso contrario 0. Esto es sólo una verificación de la forma y no de la validez del mapa, los límites de las coordenadas o la transitabilidad. GetWordCount aquí devuelve 3 y bool devuelve nuestro ayudante.
- HasPoint además rechaza NaN e infinitos, que el propio IsNumeric puede aceptar. Se permiten números finitos fraccionarios; Antes del movimiento, se requiere una verificación separada de las coordenadas completas del juego.

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getwordcount-2-uogetwordcount--2--función-de-secuencia-de-comandos"></a>
#### 2. UO.GetWordCount — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- JoinPriorities obtiene "mago||tanque|arquero|". Cuenta tres elementos no vacíos una vez, itera a través de los índices 0..2 y devuelve "mago > tanque > arquero". Principio, final y repetición | no cree una prioridad separada.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getwordcount-3-uogetwordcount---3---clase-de-escenario"></a>
#### 3. UO.GetWordCount - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- CountPlaces obtiene "Britain::Bank:west::". El separador :: proporciona dos campos, el campo vacío final se elimina: el resultado es 2. Único: Bank:west no divide el texto. Esta no es una lista de ciudades del cliente, sino un ejemplo de su formato de configuración.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwordcount-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getwordcount-uogetwordcountvalue--uogetwordcountstring"></a>
#### `UO.GetWordCount(value)` — `UO.GetWordCount(String)`

**Parámetros:** `value` (String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](ES-Runtime-Helpers-8#helper-8114e5dcdc5389d5).
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](ES-Runtime-Helpers-F#helper-f9e5e3193e9db113): `GetWordCount(value," ")`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value) => GetWordCount(value," ");
```

<a name="entry-api-uo-getwordcount-uogetwordcountvalue-delimiter--uogetwordcountstringstring"></a>
#### `UO.GetWordCount(value, delimiter)` — `UO.GetWordCount(String,String)`

**Parámetros:** `value` (String), `delimiter` (String)

**Resultado:** `int` / `Integer`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](ES-Runtime-Helpers-F#helper-f9e5e3193e9db113).
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](ES-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value,string delimiter) => SplitWords(value,delimiter).Length;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getworldcell"></a>

[Українська](UO-Commands-17#entry-api-uo-getworldcell) · [Русский](RU-UO-Commands-18#entry-api-uo-getworldcell) · [English](EN-UO-Commands-14#entry-api-uo-getworldcell) · [Deutsch](DE-UO-Commands-15#entry-api-uo-getworldcell) · [Français](FR-UO-Commands-15#entry-api-uo-getworldcell) · [Italiano](IT-UO-Commands-14#entry-api-uo-getworldcell) · [Español](ES-UO-Commands-14#entry-api-uo-getworldcell) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getworldcell) · [日本語](JA-UO-Commands-16#entry-api-uo-getworldcell) · [한국어](KO-UO-Commands-15#entry-api-uo-getworldcell)

<a name="entry-api-uo-getworldcell-uogetworldcell"></a>
## UO.GetWorldCell

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

<a name="entry-api-uo-getworldcell-firmas-de-c"></a>
### Firmas de C

```csharp
dynamic UO.GetWorldCell(object? x, object? y);
dynamic UO.GetWorldCell(object? x, object? y, object? map);
```

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.

<a name="entry-api-uo-getworldcell-parámetros"></a>
### Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

<a name="entry-api-uo-getworldcell-valor-devuelto"></a>
### Valor devuelto

Conjunto de registros. Cada elemento result[i] tiene el siguiente formato:

Matriz de campos 11 de un registro; los índices comienzan con 0:

- `[0] kind` — string: "tierra", "estático" o "object".
- `[1] serial` - int: serial elemento dinámico; para tierra/estático es 0.
- `[2] graphic` - int: gráficos type.
- `[3] x`, `[4] y` - int: coordenadas mundiales de la celda.
- `[5] z` - int: la altura de la base en el mundo.
- `[6] hue` - int: color, cerca del suelo 0.
- `[7] flags` - int: bajo 32 bits de indicadores de datos de mosaico.
- `[8] name` - string: nombre de Tiledata.
- `[9] layer` - int: capa de equipo de Tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - int: altura graphic desde los datos del mosaico, cerca del suelo 0; no la coordenada Z.

ArrayLength(resultado): la cantidad de registros, no la cantidad de celdas ni la cantidad de pasos de ruta. El resultado puede estar vacío. Un x/y puede tener varias entradas con diferente Z. La entrada "object" tiene serial; la entrada "estática" no tiene un serial utilizable.

<a name="entry-api-uo-getworldcell-comportamiento"></a>
### Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.
- La parte estática usa GetStaticTiles: su selección actual también incluye Multi/Item. Un elemento mundial también puede aparecer como "object" con serial; No trate cada entrada como un elemento único.
- GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder las coordenadas fuera de 0…65535/mapa fuera de 0…255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

<a name="entry-api-uo-getworldcell-scripts-independientes-de-c"></a>
### Scripts independientes de C

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="entry-api-uo-getworldcell-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWorldCell(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getworldcell-1-contar-y-enumerar-registros-guión-directo"></a>
#### 1. Contar y enumerar registros: guión directo

**Parámetros y flujo de ejecución:**

- GetWorldCell lee una celda; GetWorldTilesArray en este ejemplo lee el cuadrado 3×3 con los bordes habilitados.
- celdas [i] es una matriz anidada. mosaico[0] - categoría, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldcell-2-mostrar-solo-entradas-con-el-elemento-serial---función-de-script"></a>
#### 2. Mostrar solo entradas con el elemento serial - función de script

**Parámetros y flujo de ejecución:**

- El área se selecciona por coordenadas, no por contenedor.
- La verificación kind="object" separa los artículos en serie de tierra/estático; [1] contiene serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getworldcell-3-seleccionar-registros-a-la-altura-de-los-caracteres-clase-de-secuencia-de-comandos"></a>
#### 3. Seleccionar registros a la altura de los caracteres: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Tile[5] y GetZ() se comparan en las mismas unidades de altura mundial.
- Igualdad Z filtra la base, pero no significa transitabilidad ni coincidencia de todo el suelo.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getworldcell-implementación-del-comando"></a>
### Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

<a name="entry-api-uo-getworldcell-uogetworldcellx-y--uogetworldcellanyany"></a>
#### `UO.GetWorldCell(x, y)` — `UO.GetWorldCell(Any,Any)`

**Parámetros:** `x` (Any), `y` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](ES-Runtime-Helpers-4#helper-4c708c8122e53c45).
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](ES-Runtime-Helpers-9#helper-978e46889e86680e): `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](ES-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

<a name="entry-api-uo-getworldcell-uogetworldcellx-y-map--uogetworldcellanyanyany"></a>
#### `UO.GetWorldCell(x, y, map)` — `UO.GetWorldCell(Any,Any,Any)`

**Parámetros:** `x` (Any), `y` (Any), `map` (Any)

**Resultado:** `dynamic` / `Any`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](ES-Runtime-Helpers-9#helper-978e46889e86680e).
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](ES-Runtime-Helpers-9#helper-91dd49cbf390ebea): `BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)

            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


