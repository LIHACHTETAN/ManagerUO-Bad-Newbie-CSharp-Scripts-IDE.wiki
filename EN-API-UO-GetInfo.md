[Українська](API-UO-GetInfo) · [Русский](RU-API-UO-GetInfo) · [English](EN-API-UO-GetInfo) · [Deutsch](DE-API-UO-GetInfo) · [Français](FR-API-UO-GetInfo) · [Italiano](IT-API-UO-GetInfo) · [Español](ES-API-UO-GetInfo) · [繁體中文](ZH-TW-API-UO-GetInfo) · [日本語](JA-API-UO-GetInfo) · [한국어](KO-API-UO-GetInfo)

# UO.GetInfo

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GetInfo(object? arg0);
```

Returns the character name only for the exact character selector.

## Parameters

- `arg` — string. The exact case-sensitive value of character calls GetName("self"); any other value is not recognized.

## Return value

string — name of your character for character; string literal UNKNOWN for all other arguments. If there is no character, the name may be empty.

## Behavior

- The comparison StringComparison.Ordinal is case sensitive. Only the character selector is supported. The command does not make network requests: it reads the name from the local character model. Window FillInfoWindow is controlled separately.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Character name - direct script

**Parameters and execution flow:**

- The exact character literal reads self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

### 2. Other Case - Script Function

**Parameters and execution flow:**

- Character does not match and returns UNKNOWN.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

### 3. Unknown selector - script class

**Parameters and execution flow:**

- profile is not supported by this implementation.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```
