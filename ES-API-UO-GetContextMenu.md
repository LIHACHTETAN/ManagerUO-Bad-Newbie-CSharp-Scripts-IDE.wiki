[Українська](API-UO-GetContextMenu) · [Русский](RU-API-UO-GetContextMenu) · [English](EN-API-UO-GetContextMenu) · [Deutsch](DE-API-UO-GetContextMenu) · [Français](FR-API-UO-GetContextMenu) · [Italiano](IT-API-UO-GetContextMenu) · [Español](ES-API-UO-GetContextMenu) · [繁體中文](ZH-TW-API-UO-GetContextMenu) · [日本語](JA-API-UO-GetContextMenu) · [한국어](KO-API-UO-GetContextMenu)

# UO.GetContextMenu

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetContextMenu();
```

Lee las cadenas de elementos del modelo de menú contextual actual.

## Parámetros

No hay parámetros.

## Valor devuelto

Matriz de cadenas de ServerMenus.Context.GetYokoItems(); si no hay modelo, una matriz vacía.

## Comportamiento

- No envía RequestContextMenu y no espera una respuesta del servidor. Para obtener un nuevo menú, primero solicítalo por separado y espera a que aparezca el modelo. ClearContextMenu elimina el modelo después de leerlo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer menú actual - guión directo

**Parámetros y flujo de ejecución:**

- Se lee el modelo existente.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Solicitar y leer más tarde: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 500 ms: pausa de ejemplo, no garantiza una respuesta del servidor; una matriz vacía es aceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Instantánea antes de la limpieza: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz guardada no desaparece después de borrar el modelo de menú.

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
