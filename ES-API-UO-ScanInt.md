[Українська](API-UO-ScanInt) · [Русский](RU-API-UO-ScanInt) · [English](EN-API-UO-ScanInt) · [Deutsch](DE-API-UO-ScanInt) · [Français](FR-API-UO-ScanInt) · [Italiano](IT-API-UO-ScanInt) · [Español](ES-API-UO-ScanInt) · [繁體中文](ZH-TW-API-UO-ScanInt) · [日本語](JA-API-UO-ScanInt) · [한국어](KO-API-UO-ScanInt)

# UO.ScanInt

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

Encuentra el primer número double/hexadecimal con signo en la cadena, comenzando en la posición.

## Parámetros

- `textValue`: envía un mensaje de texto a través de ToString. Busca la primera coincidencia de la expresión regular [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — int, posición cero UTF-16. Limitado a 0..text.Length; no indexar desde 1.

## Valor devuelto

int es el primer número de bit 32 reconocido. No hay coincidencia o el número no encaja - 0; un cero real también da 0.

## Comportamiento

- Regex.Match se aplica a la subcadena (inicio). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.
- Un inicio negativo se convierte en 0, un inicio más allá del final de la línea se convierte en texto.Longitud y el resultado es 0. La línea original no cambia.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Encuentra el primer número double/hexadecimal con signo en la cadena, comenzando en la posición.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Regex.Match se aplica a la subcadena (inicio). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Un inicio negativo se convierte en 0, un inicio más allá del final de la línea se convierte en texto.Longitud y el resultado es 0. La línea original no cambia.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```
