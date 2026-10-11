[Українська](API-UO-GetUserCodepage) · [Русский](RU-API-UO-GetUserCodepage) · [English](EN-API-UO-GetUserCodepage) · [Deutsch](DE-API-UO-GetUserCodepage) · [Français](FR-API-UO-GetUserCodepage) · [Italiano](IT-API-UO-GetUserCodepage) · [Español](ES-API-UO-GetUserCodepage) · [繁體中文](ZH-TW-API-UO-GetUserCodepage) · [日本語](JA-API-UO-GetUserCodepage) · [한국어](KO-API-UO-GetUserCodepage)

# UO.GetUserCodepage

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.GetUserCodepage();
```

Returns Encoding.Default.CodePage without reading profile settings.

## Parameters

There are no parameters.

## Return value

int — Encoding.Default.CodePage of the current process. This is the .NET encoding, not the selected speech encoding UO.

## Behavior

- Returns Encoding.Default.CodePage without reading profile settings. Value depends on environment .NET; it cannot be considered guaranteed Windows ANSI.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Returns Encoding.Default.CodePage without reading profile settings.

```csharp
UO.Print(UO.GetUserCodepage());
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Returns Encoding.Default.CodePage without reading profile settings. Value depends on environment .NET; it cannot be considered guaranteed Windows ANSI.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
