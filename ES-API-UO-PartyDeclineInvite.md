[Українська](API-UO-PartyDeclineInvite) · [Русский](RU-API-UO-PartyDeclineInvite) · [English](EN-API-UO-PartyDeclineInvite) · [Deutsch](DE-API-UO-PartyDeclineInvite) · [Français](FR-API-UO-PartyDeclineInvite) · [Italiano](IT-API-UO-PartyDeclineInvite) · [Español](ES-API-UO-PartyDeclineInvite) · [繁體中文](ZH-TW-API-UO-PartyDeclineInvite) · [日本語](JA-API-UO-PartyDeclineInvite) · [한국어](KO-API-UO-PartyDeclineInvite)

# UO.PartyDeclineInvite

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.PartyDeclineInvite();
```

Rechaza una invitación de grupo guardada.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- PartyDeclineInvite si Party.Inviter no es cero, envía Send_PartyDecline y borra Inviter. Sin invitación no hay acción.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Rechaza una invitación de grupo guardada.

```csharp
UO.PartyDeclineInvite();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- PartyDeclineInvite si Party.Inviter no es cero, envía Send_PartyDecline y borra Inviter. Sin invitación no hay acción.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyDeclineInvite();
    UO.Print(UO.InParty());
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```
