[Українська](API-UO-CancelGump) · [Русский](RU-API-UO-CancelGump) · [English](EN-API-UO-CancelGump) · [Deutsch](DE-API-UO-CancelGump) · [Français](FR-API-UO-CancelGump) · [Italiano](IT-API-UO-CancelGump) · [Español](ES-API-UO-CancelGump) · [繁體中文](ZH-TW-API-UO-CancelGump) · [日本語](JA-API-UO-CancelGump) · [한국어](KO-API-UO-CancelGump)

# UO.CancelGump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

Cierra el servidor seleccionado mediante un solucionador compatible CloseSimpleGump.

## Parámetros

- `gumpId` - Opcional int/valor numérico. El solucionador primero busca un servidor/local coincidente serial, luego el índice de gump del servidor. Sin argumento, se pasa -1 y se selecciona el último gump.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Un argumento llamado gumpId no garantiza buscar solo ID. CloseGumpUnsafe para el botón de envío de gump del servidor 0, luego elimina la ventana local. Si no se encuentra gump, no se realiza ninguna acción. Esto no es CancelMenu, ni borra el WaitGump pendiente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Cerrar el último golpe - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona el último servidor disponible.

```csharp
UO.CancelGump();
```

### 2. Cerrar gump mediante ID conocido - función de script

**Parámetros y flujo de ejecución:**

- Se utiliza el ID real del primer gump; la lista puede cambiar entre llamadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Último índice explícito: clase de script

**Parámetros y flujo de ejecución:**

- El valor -1 selecciona explícitamente el último gump en el solucionador.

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
        UO.CancelGump(-1);
        return null;
    }
}
```
