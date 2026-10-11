[Українська](API-UO-PartyAcceptInvite) · [Русский](RU-API-UO-PartyAcceptInvite) · [English](EN-API-UO-PartyAcceptInvite) · [Deutsch](DE-API-UO-PartyAcceptInvite) · [Français](FR-API-UO-PartyAcceptInvite) · [Italiano](IT-API-UO-PartyAcceptInvite) · [Español](ES-API-UO-PartyAcceptInvite) · [繁體中文](ZH-TW-API-UO-PartyAcceptInvite) · [日本語](JA-API-UO-PartyAcceptInvite) · [한국어](KO-API-UO-PartyAcceptInvite)

# UO.PartyAcceptInvite

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.PartyAcceptInvite();
```

Accepts the saved invitation to the group.

## Parameters

There are no parameters.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartyAcceptInvite if Party.Inviter is non-zero, sends RequestPartyAccept, locally assigns Leader=Inviter and clears Inviter. Without an invitation there is no action.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Accepts the saved invitation to the group.

```csharp
UO.PartyAcceptInvite();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- PartyAcceptInvite if Party.Inviter is non-zero, sends RequestPartyAccept, locally assigns Leader=Inviter and clears Inviter. Without an invitation there is no action.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```
