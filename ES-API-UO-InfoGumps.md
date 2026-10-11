[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Sin argumento, abre una lista de servidores activos; con un argumento: un inspector detallado del gump seleccionado.

## Parámetros

- `gump` - Selector de ventana opcional. int o cadena numérica: primero busca una coincidencia exacta de GumpID/serial y luego el índice con 0. -1 es el gump seleccionado por este script, y si no está, el último en la lista actual. Otros int negativos conservan el bit 32 ID. Este es un selector, a diferencia del estricto GumpIndex en NumGump*.

## Valor devuelto

void - no devuelve nada. El resultado no debe interpretarse como una confirmación del servidor o bool.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- El inspector muestra serial/GumpID, posición, dimensiones, páginas, botones y su ID de botón, interruptores, campos de entrada y árbol de control. El texto se puede seleccionar y copiar.
- InfoGump sin argumentos usa la última ventana seleccionada. InfoGumps sin argumentos muestra la tabla de índices y ID de todas las ventanas. El argumento de ambos comandos abre un inspector detallado de una ventana.
- Al abrir el inspector detallado, la goma que se está examinando se selecciona para SendGumpSelect(buttonId). Si no hay ventana, se muestra un mensaje; esto no devuelve bool.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Inspector abierto - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos: InfoGump muestra la última ventana seleccionada/, InfoGumps muestra la lista de ventanas.

```csharp
UO.InfoGumps();
```

### 2. Explorar ID específico - función de script

**Parámetros y flujo de ejecución:**

- 0x87654321 es un ejemplo de ID con el bit más significativo. Se compara exactamente y no se reemplaza con la última ventana.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

### 3. Ver la lista, luego una ventana específica - clase de script

**Parámetros y flujo de ejecución:**

- La primera llamada muestra la lista. Luego se lee el GumpID de la primera ventana y se abre el inspector detallado; si ID son iguales, se seleccionará la primera coincidencia.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
