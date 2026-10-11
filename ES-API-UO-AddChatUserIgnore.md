[Українська](API-UO-AddChatUserIgnore) · [Русский](RU-API-UO-AddChatUserIgnore) · [English](EN-API-UO-AddChatUserIgnore) · [Deutsch](DE-API-UO-AddChatUserIgnore) · [Français](FR-API-UO-AddChatUserIgnore) · [Italiano](IT-API-UO-AddChatUserIgnore) · [Español](ES-API-UO-AddChatUserIgnore) · [繁體中文](ZH-TW-API-UO-AddChatUserIgnore) · [日本語](JA-API-UO-AddChatUserIgnore) · [한국어](KO-API-UO-AddChatUserIgnore)

# UO.AddChatUserIgnore

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

Agrega el nombre del remitente a la lista de filtrado de mensajes del registro local. El filtro opera en este cliente y no envía una solicitud al servidor.

## Parámetros

- `UserName` es el nombre del remitente del registro. Se ignora un valor que está vacío o contiene espacios; Se eliminan los espacios de los bordes.

## Valor devuelto

`void`. El comando no devuelve una adición exitosa.

## Comportamiento

- La comparación del nombre del remitente no distingue entre mayúsculas y minúsculas. Los mensajes de un nombre coincidente se ocultan mediante un filtro de registro local; Esto no bloquea a un jugador en el servidor. `UO.ClearChatUserIgnore()` borra toda la lista local de nombres. Borrar el filtro no restaura los registros que ya han sido excluidos de la visualización.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Oculte nuevas entradas de registro con este nombre en el inquilino actual. - guión directo

**Parámetros y flujo de ejecución:**

- Oculte nuevas entradas de registro con este nombre en el inquilino actual.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

### 2. Pase el nombre a través de una variable de cadena. - función de guión

**Parámetros y flujo de ejecución:**

- Pase el nombre a través de una variable de cadena.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

### 3. Agregue dos nombres al filtro local; la llamada no los bloquea en el servidor. - clase de guión

**Parámetros y flujo de ejecución:**

- Agregue dos nombres al filtro local; la llamada no los bloquea en el servidor.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```
