[Українська](API-UO-Resend) · [Русский](RU-API-UO-Resend) · [English](EN-API-UO-Resend) · [Deutsch](DE-API-UO-Resend) · [Français](FR-API-UO-Resend) · [Italiano](IT-API-UO-Resend) · [Español](ES-API-UO-Resend) · [繁體中文](ZH-TW-API-UO-Resend) · [日本語](JA-API-UO-Resend) · [한국어](KO-API-UO-Resend)

# UO.Resend

Hide hides a loaded object locally without using Hiding. Resend/Resync clears this local hiding and restores the previous drawing state of loaded objects, including after repeated Hide. Object data is retained; the server Hidden flag is unchanged.


[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Resend();
```

Sends a request to resync the world.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Resync sends NetClient.Socket.Send_Resync on the game thread. This is an update request, not a reconnection, or an acknowledgment that data has been received.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<!-- CLIENT-SERVER-RESEND -->
## Server command in chat

In regular game chat, enter `resend` with your server’s command prefix. For example, enter `'resend` if your server uses an apostrophe. The client recognizes one or more punctuation or symbol characters immediately before `resend`, regardless of case. After the message is sent successfully, the standalone client or SessionHost restores loaded objects that were locally hidden with `Hide`. This happens immediately, without waiting for server acknowledgement. The server still controls visibility for objects hidden on its side.

See [UO.Hide](EN-API-UO-Hide) for local hiding.

**Implementation** `Project_Full/src/ClassicUO.Client/Game/GameActions.cs:369` · `Project_Full/src/ClassicUO.Client/Game/Sessions/DetachedSessionGameView.cs:755` · `Project_Full/src/ClassicUO.Client/Game/LocalEntityVisibility.cs:41` · `Project_Full/src/ClassicUO.Client/Game/LocalEntityVisibility.cs:80`

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

### 1. Direct call - direct script

**Parameters and execution flow:**

- Sends a request to resync the world.

```csharp
UO.Resend();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Resync sends NetClient.Socket.Send_Resync on the game thread. This is an update request, not a reconnection, or an acknowledgment that data has been received.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

### `UO.Resend()` — `UO.Resend()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](EN-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
