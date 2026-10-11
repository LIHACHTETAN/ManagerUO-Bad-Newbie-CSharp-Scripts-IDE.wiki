[Українська](API-UO-EUO2ID) · [Русский](RU-API-UO-EUO2ID) · [English](EN-API-UO-EUO2ID) · [Deutsch](DE-API-UO-EUO2ID) · [Français](FR-API-UO-EUO2ID) · [Italiano](IT-API-UO-EUO2ID) · [Español](ES-API-UO-EUO2ID) · [繁體中文](ZH-TW-API-UO-EUO2ID) · [日本語](JA-API-UO-EUO2ID) · [한국어](KO-API-UO-EUO2ID)

# UO.EUO2ID

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.EUO2ID(object? arg0);
```

Decodifica la notación literal EasyUO en base 26 con A=0.

## Parámetros

- `EUO` — Cadena/valor de EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

## Valor devuelto

int: el valor numérico de 32-bit resultante; Esta no es una cadena hexadecimal.

## Comportamiento

- Calcula secuencialmente valor=valor*26+(letra-A). El acumulador uint se ejecuta sin control, por lo que el desbordamiento envuelve los bits 32. La cadena vacía y la cadena sin letras dan 0. No busca ningún objeto en el mundo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Valor de una sola letra: guión directo

**Parámetros y flujo de ejecución:**

- B codifica el número 1.

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

### 2. Caracteres que no son letras: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El caso no es importante; Se omiten el guión y el signo de exclamación.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3. Entrada nula: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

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
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
