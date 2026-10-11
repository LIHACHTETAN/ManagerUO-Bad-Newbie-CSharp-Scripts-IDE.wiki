[Українська](API-UO-ExtChangeProfile) · [Русский](RU-API-UO-ExtChangeProfile) · [English](EN-API-UO-ExtChangeProfile) · [Deutsch](DE-API-UO-ExtChangeProfile) · [Français](FR-API-UO-ExtChangeProfile) · [Italiano](IT-API-UO-ExtChangeProfile) · [Español](ES-API-UO-ExtChangeProfile) · [繁體中文](ZH-TW-API-UO-ExtChangeProfile) · [日本語](JA-API-UO-ExtChangeProfile) · [한국어](KO-API-UO-ExtChangeProfile)

# UO.ExtChangeProfile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.ExtChangeProfile(object? arg0);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1);
dynamic UO.ExtChangeProfile(object? arg0, object? arg1, object? arg2);
```

Changes the selected profile for the next self-client connection when the session is disconnected.

## Parameters

- `ProfileName` — Saved profile/character name resolved by TryResolveProfileCharacter for the selected shard. An empty/unknown name gives -4.
- `ShardName` — Optional shard name. An empty value uses CurrentProfile.ServerName, World.ServerName, or LastServerName.
- `CharName` - Optional character name. An empty value uses the saved profile name.

## Return value

int: 0 — selection is prepared; -2 — manager session or connection/game world is active; -3 — more than one script is executed; -4 - profile name/shard is not allowed.

## Behavior

- ChangeProfile passes empty shard/character; ExtChangeProfile allows explicit shard and character. In the manager session, you need to select another session in ClassicUO Manager - the running session saves its profile.
- If successful, saves and unloads the current profile, changes LastServerName, saves the settings and assigns the next character. The connection itself does not start; Connect is called for it separately.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Check failure code - direct script

**Parameters and execution flow:**

- Use the actual saved profile name; a negative code describes a failure.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

### 2. Empty name - script function

**Parameters and execution flow:**

- A disabled standalone client with no other violation returns -4 for an empty name.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

### 3. Connection after successful selection - script class

**Parameters and execution flow:**

- Connect is called only after the code 0; The server response has not yet been confirmed.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
