[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

Obtiene una sola palabra o campo del texto. Útil para analizar coordenadas, una lista de prioridades o configuraciones de script guardadas.

## Parámetros

- `value` — Cadena de origen. La función analiza exactamente el texto transmitido: no lee la revista, el archivo, el equipo o el mundo por sí solo.
- `wordIndex`: índice completo de la palabra de 0: 0 es la primera, 1 es la segunda. Un índice negativo y un índice no menor que el número de palabras devuelven una cadena vacía.
- `delimiter` — Delimitador opcional. Sin él, con "" o con un solo espacio " ", el texto se divide por cualquier carácter de espacio en blanco Unicode, incluidas tabulaciones y nuevas líneas. Otro delimitador es la secuencia exacta en su totalidad: "::" significa dos dos puntos seguidos, no cada dos puntos. Las piezas vacías se descartan; las partes no vacías no se recortan.

## Valor devuelto

string: parte seleccionada que no está vacía, o "" si no hay índice. Esto es texto, no ID, type o un número: para un número, marque IsNumeric por separado y convierta el valor.

## Comportamiento

- Funciona localmente, sin paquetes ni acciones de juego. GetWord y UO.GetWord llaman al mismo controlador; GetWordCount y UO.GetWordCount también son iguales. Cada llamada vuelve a dividir el texto completo. En el bucle, guarde la cantidad por adelantado; Para análisis repetidos de gran tamaño, es mejor almacenar los campos ya analizados en una matriz. Este no es un analizador CSV: las comillas no protegen los delimitadores, las columnas vacías se pierden.
- GetWord · GetWordCount · IsNumeric

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. UO.GetWord - 1 - guión directo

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

### 2. UO.GetWord — 2 — función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- PriorityAt obtiene la lista "mago||tanque|arquero|" e índice=1. Separador | descarta elementos vacíos, por lo que el resultado es tanque. Los nombres son arbitrarios; aquí no registran ClassMask ni revisan vestimenta. Utilice las mismas reglas de división al contar y seleccionar.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3. UO.GetWord - 3 - clase de escenario

**Parámetros y flujo de ejecución:**

- ReadPlace divide "Britain::Bank:west" con el delimitador exacto ::. El índice 1 devuelve Bank:west, dejando los dos puntos interiores. Si no hay exactamente dos partes que no estén vacías, el ayudante devuelve "". Se conservan los espacios alrededor de las piezas.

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
