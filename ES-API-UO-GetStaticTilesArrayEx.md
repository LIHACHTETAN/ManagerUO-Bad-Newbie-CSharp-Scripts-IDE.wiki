[Українська](API-UO-GetStaticTilesArrayEx) · [Русский](RU-API-UO-GetStaticTilesArrayEx) · [English](EN-API-UO-GetStaticTilesArrayEx) · [Deutsch](DE-API-UO-GetStaticTilesArrayEx) · [Français](FR-API-UO-GetStaticTilesArrayEx) · [Italiano](IT-API-UO-GetStaticTilesArrayEx) · [Español](ES-API-UO-GetStaticTilesArrayEx) · [繁體中文](ZH-TW-API-UO-GetStaticTilesArrayEx) · [日本語](JA-API-UO-GetStaticTilesArrayEx) · [한국어](KO-API-UO-GetStaticTilesArrayEx)

# UO.GetStaticTilesArrayEx

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Busca entradas estáticas/multielementos/elementos por graphic/type en un rectángulo.

## Parámetros

- `Xmin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Xmax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `WorldNum` — Mapa/faceta 0..255; utilice UO.WorldNum(). Otro mapa muestra una matriz vacía. Si el mapa cambia entre fragmentos, el resultado parcial se descarta.
- `TileTypes` — Matriz de números graphic/type; cada type coincidente está activado. Repetir type no duplica las entradas. El escalar también se toma como uno type. Matriz vacía lo significa todo type; una matriz de uno 0 busca solo 0.

## Valor devuelto

Entradas de matriz [graphic, X, Y, Z, hue]; todos los campos int. graphic - type, Z - base, hue - color. Varias entradas de celda permanecen separadas. No hay coincidencias: matriz vacía. La cantidad es ArrayLength(resultado), no el resultado en sí. Los subíndices comienzan con 0. Este no es un registro bool, serial o Pascal; no hay un séptimo parámetro de salida.

## Comportamiento

- Se leen los datos locales. La búsqueda no cambia FindItem/FindCount y no realiza un movimiento, objetivo o comando de red.
- Orden: X ascendente, dentro de X - Y ascendente. Los registros de una celda conservan el orden del puente; no está ordenado por distancia o altura.
- La búsqueda se procesa en fragmentos de hasta 32 celdas con un presupuesto flexible de aproximadamente 1 ms. La cancelación se comprueba entre raciones. Una celda compleja o una lectura en frío pueden exceder el presupuesto. Es mejor dividir un área grande; El mundo puede cambiar mientras se lee.
- La rama Estática del cliente actual incluye Estática, Multi y Elemento desde la celda, incluidos los elementos cargados en el suelo; Fijos y Móviles no están incluidos. Es más amplia que la selección clásica de archivos estáticos únicamente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Buscar cerca de un personaje - guión directo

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

### 2. Ángulos reorganizados y salida de todos los campos: función de script

**Parámetros y flujo de ejecución:**

- La región 2×2 se transfiere del ángulo mayor al menor. El propio algoritmo normaliza los límites. fila - un registro; PrintTile se declara en su totalidad y solo formatea números, sin mover nada. graphic - type, x/y - coordenadas, z - altura, hue - color. Para terrenos se pasa un condicional hue=0: no hay campo de color en el registro de terrenos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Volver a sondear con límite de reintentos: clase de secuencia de comandos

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
