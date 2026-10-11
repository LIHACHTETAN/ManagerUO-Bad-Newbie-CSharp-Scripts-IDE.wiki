[Українська](API-UO-InviteToParty) · [Русский](RU-API-UO-InviteToParty) · [English](EN-API-UO-InviteToParty) · [Deutsch](DE-API-UO-InviteToParty) · [Français](FR-API-UO-InviteToParty) · [Italiano](IT-API-UO-InviteToParty) · [Español](ES-API-UO-InviteToParty) · [繁體中文](ZH-TW-API-UO-InviteToParty) · [日本語](JA-API-UO-InviteToParty) · [한국어](KO-API-UO-InviteToParty)

# UO.InviteToParty

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.InviteToParty(object? arg0);
```

Solicita una invitación para que un personaje se una al grupo.

## Parámetros

- `id` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyInvite pasa el serial a través de _manager.QueueTarget, luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.
- Bridge envía la solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita una invitación para que un personaje se una al grupo.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.InviteToParty(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- PartyInvite pasa el serial a través de _manager.QueueTarget, luego llama a RequestPartyInviteByTarget. Primero, se prepara la cola del objetivo y luego se envía la solicitud de invitación.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.InviteToParty(id);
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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.InviteToParty(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
