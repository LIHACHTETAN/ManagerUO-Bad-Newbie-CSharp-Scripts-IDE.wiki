[Українська](API-UO-ReqProfile) · [Русский](RU-API-UO-ReqProfile) · [English](EN-API-UO-ReqProfile) · [Deutsch](DE-API-UO-ReqProfile) · [Français](FR-API-UO-ReqProfile) · [Italiano](IT-API-UO-ReqProfile) · [Español](ES-API-UO-ReqProfile) · [繁體中文](ZH-TW-API-UO-ReqProfile) · [日本語](JA-API-UO-ReqProfile) · [한국어](KO-API-UO-ReqProfile)

# UO.ReqProfile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? arg0);
```

Prints the character's known profile text.

## Parameters

- `mobile` — Optional serial/alias. Without argument - "lasttarget". This is not a local ClassicUO settings profile.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then up to 3 seconds checks CharacterPanels.Profile.CurrentText with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.
- For string value use UO.GetProfile. The presence of text is not proof of successful renaming or character status.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Prints the character's known profile text.

```csharp
UO.ReqProfile();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then up to 3 seconds checks CharacterPanels.Profile.CurrentText with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ReqProfile("self");
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- For string value use UO.GetProfile. The presence of text is not proof of successful renaming or character status.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
