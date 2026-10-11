[Українська](API-UO-PartyLeave) · [Русский](RU-API-UO-PartyLeave) · [English](EN-API-UO-PartyLeave) · [Deutsch](DE-API-UO-PartyLeave) · [Français](FR-API-UO-PartyLeave) · [Italiano](IT-API-UO-PartyLeave) · [Español](ES-API-UO-PartyLeave) · [繁體中文](ZH-TW-API-UO-PartyLeave) · [日本語](JA-API-UO-PartyLeave) · [한국어](KO-API-UO-PartyLeave)

# UO.PartyLeave

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.PartyLeave();
```

Requests the current character to leave the group.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartyLeave if there is a Player, calls GameActions.RequestPartyQuit(_world.Player); without Player it does not send anything.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the current character to leave the group.

```csharp
UO.PartyLeave();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- PartyLeave if there is a Player, calls GameActions.RequestPartyQuit(_world.Player); without Player it does not send anything.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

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
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```
