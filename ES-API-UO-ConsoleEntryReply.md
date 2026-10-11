[Українська](API-UO-ConsoleEntryReply) · [Русский](RU-API-UO-ConsoleEntryReply) · [English](EN-API-UO-ConsoleEntryReply) · [Deutsch](DE-API-UO-ConsoleEntryReply) · [Français](FR-API-UO-ConsoleEntryReply) · [Italiano](IT-API-UO-ConsoleEntryReply) · [Español](ES-API-UO-ConsoleEntryReply) · [繁體中文](ZH-TW-API-UO-ConsoleEntryReply) · [日本語](JA-API-UO-ConsoleEntryReply) · [한국어](KO-API-UO-ConsoleEntryReply)

# UO.ConsoleEntryReply

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ConsoleEntryReply(object? arg0);
```

Responde con texto al mensaje del servidor activo a través de MessageManager.SendServerPromptResponse.

## Parámetros

- `Text`: el valor que se convertirá en una cadena. Se envía una cadena vacía como respuesta vacía.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Ambos equipos se dirigen a ReplyServerPrompt. El tipo de paquete ASCII/Unicode se selecciona según el estado del mensaje del servidor guardado; El nombre del comando no fuerza una codificación separada. Si no hay ningún mensaje activo, el administrador no envía una respuesta.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Respuesta al mensaje: guión directo

**Parámetros y flujo de ejecución:**

- El envío se refiere a la solicitud de entrada del servidor actual.

```csharp
UO.ConsoleEntryReply("reply");
```

### 2. Respuesta vacía: función de script

**Parámetros y flujo de ejecución:**

- El texto vacío se envía al administrador como respuesta vacía.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

### 3. Respuesta de variable - clase de script

**Parámetros y flujo de ejecución:**

- El nombre de la variable no afecta el formato de solicitud del servidor seleccionado.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```
