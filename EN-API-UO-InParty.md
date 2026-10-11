[Українська](API-UO-InParty) · [Русский](RU-API-UO-InParty) · [English](EN-API-UO-InParty) · [Deutsch](DE-API-UO-InParty) · [Français](FR-API-UO-InParty) · [Italiano](IT-API-UO-InParty) · [Español](ES-API-UO-InParty) · [繁體中文](ZH-TW-API-UO-InParty) · [日本語](JA-API-UO-InParty) · [한국어](KO-API-UO-InParty)

# UO.InParty

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.InParty();
```

Checks the presence of a current group based on the client's Party status.

## Parameters

There are no parameters.

## Return value

int 1 — non-zero serial of the leader is known in Party. int 0 - there is no leader. This is not the number of participants or the index of your own character in the list.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- The local client model is read; There are no requests to the server, no waiting or moving.
- The result refers to the moment of reading. After UO.Wait or other action, the object and its flags may change.
- This client checks Party.Leader, not just the number of non-empty list lines. If the invitation is accepted, the status will change after the server update.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Fork script based on group presence - direct script

**Parameters and execution flow:**

- There are no arguments. The current character's group is checked.
- The team does not create a group and does not accept the invitation.

```csharp
if (Truth(UO.InParty()))
{
    UO.Print("Party is active");
}
else
{
    UO.Print("No active party");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Save State Once - Script Function

**Parameters and execution flow:**

- inParty is a bool number, not the number of participants.
- Reusing a variable does not reread the changed group.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var inParty = UO.InParty();
    UO.Print("Party 1/0: " + Convert.ToString(inParty));
    return null;
}
```

### 3. Wait for an update no more than a few checks - script class

**Parameters and execution flow:**

- No more than 10 pauses for 200 ms; The cycle is limited to approximately two seconds plus command execution.
- Waiting does not send invitations or guarantee membership in the group.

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
        var attempts = 0;
        while (Truth(UO.InParty() == 0) && Truth(attempts < 10))
        {
            await Delay(200);
            attempts = attempts + 1;
        }

        if (Truth(UO.InParty()))
        {
            UO.Print("Party state received");
        }
        else
        {
            UO.Print("Party still absent");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
