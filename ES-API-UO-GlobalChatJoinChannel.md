[Українська](API-UO-GlobalChatJoinChannel) · [Русский](RU-API-UO-GlobalChatJoinChannel) · [English](EN-API-UO-GlobalChatJoinChannel) · [Deutsch](DE-API-UO-GlobalChatJoinChannel) · [Français](FR-API-UO-GlobalChatJoinChannel) · [Italiano](IT-API-UO-GlobalChatJoinChannel) · [Español](ES-API-UO-GlobalChatJoinChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatJoinChannel) · [日本語](JA-API-UO-GlobalChatJoinChannel) · [한국어](KO-API-UO-GlobalChatJoinChannel)

# UO.GlobalChatJoinChannel

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.GlobalChatJoinChannel(object? arg0);
```

Solicita la entrada al canal de chat global.

## Parámetros

- `ChName` — Texto a través de ToString; guardado como transmitido.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Envía un Send_ChatJoinCommand con el nombre del canal proporcionado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita la entrada al canal de chat global.

```csharp
UO.GlobalChatJoinChannel("General");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Envía un Send_ChatJoinCommand con el nombre del canal proporcionado. La presencia de un canal y el permiso para ingresar lo determina el servidor. El nombre del canal activo local se lee por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
