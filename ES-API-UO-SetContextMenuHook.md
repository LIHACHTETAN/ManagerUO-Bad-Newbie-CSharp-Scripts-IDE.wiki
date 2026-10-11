[Українська](API-UO-SetContextMenuHook) · [Русский](RU-API-UO-SetContextMenuHook) · [English](EN-API-UO-SetContextMenuHook) · [Deutsch](DE-API-UO-SetContextMenuHook) · [Français](FR-API-UO-SetContextMenuHook) · [Italiano](IT-API-UO-SetContextMenuHook) · [Español](ES-API-UO-SetContextMenuHook) · [繁體中文](ZH-TW-API-UO-SetContextMenuHook) · [日本語](JA-API-UO-SetContextMenuHook) · [한국어](KO-API-UO-SetContextMenuHook)

# UO.SetContextMenuHook

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetContextMenuHook(object? arg0, object? arg1);
```

Registra una selección única de un elemento del menú contextual.

## Parámetros

- `MenuID` — Serie del objeto de menú, reducida a uint; 0 se adapta a cualquier serial. Esto no es un servidor gump ID.
- `EntryNumber` — Índice de punto cero; un valor negativo desactiva el enlace de contexto pendiente. 0..GetArrayLength(UO.GetContextMenu())-1.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge pasa datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks espera un menú contextual coincidente existente.
- Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este configurador no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Registra una selección única de un elemento del menú contextual.

```csharp
UO.SetContextMenuHook(0, 0);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Bridge pasa datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks espera un menú contextual coincidente existente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("lasttarget");
    UO.SetContextMenuHook(UO.Hex2Int(id), 0);
    UO.RequestContextMenu(id);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este configurador no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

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
        UO.SetContextMenuHook(0, -1);
        UO.Print(UO.GetContextMenu());
        return null;
    }
}
```
