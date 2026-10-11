[Українська](API-UO-ConvertIntegerToFlags) · [Русский](RU-API-UO-ConvertIntegerToFlags) · [English](EN-API-UO-ConvertIntegerToFlags) · [Deutsch](DE-API-UO-ConvertIntegerToFlags) · [Français](FR-API-UO-ConvertIntegerToFlags) · [Italiano](IT-API-UO-ConvertIntegerToFlags) · [Español](ES-API-UO-ConvertIntegerToFlags) · [繁體中文](ZH-TW-API-UO-ConvertIntegerToFlags) · [日本語](JA-API-UO-ConvertIntegerToFlags) · [한국어](KO-API-UO-ConvertIntegerToFlags)

# UO.ConvertIntegerToFlags

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Analiza una máscara numérica de indicadores de mosaicos en una matriz de nombres de enumeración TileFlag.

## Parámetros

- `Group` - int: solo 1 o 2 habilitan la conversión; cualquier otro valor da como resultado una matriz vacía.
- `Value`: una máscara que Arg convierte en un int de bit 32 con signo, luego el puente conduce a ulong. Para indicadores de bits 64 altos, este formulario no conserva la máscara completa.

## Valor devuelto

Matriz de cadenas denominadas distintas de cero TileFlag cuyos bits están completamente presentes en la máscara. La máscara 0 produce una matriz vacía.

## Comportamiento

- Los grupos 1 y 2 usan el mismo Enum.GetValues<TileFlag> en lugar de directorios diferentes. Esta es una transformación de máscara local; Tiledata no se solicita.
- El registro API usa object?, pero el despachador Arg(1) envía int. El signo negativo int se extiende cuando se transmite a ulong. GetTileFlags también devuelve solo los bits 32 bajos con la firma int: este par compatible no proporciona el contrato completo de datos de mosaico de 64 bits.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Máscara nula - guión directo

**Parámetros y flujo de ejecución:**

- No hay ningún indicador distinto de cero en la máscara 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Máscara de bits bajos: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz contiene los nombres reales TileFlag de la máscara seleccionada.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Grupo no válido: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Este comando no acepta el grupo 0 y devuelve una matriz vacía.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
