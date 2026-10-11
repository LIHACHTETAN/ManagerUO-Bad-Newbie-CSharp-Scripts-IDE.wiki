[Українська](API-UO-CloseClientGump) · [Русский](RU-API-UO-CloseClientGump) · [English](EN-API-UO-CloseClientGump) · [Deutsch](DE-API-UO-CloseClientGump) · [Français](FR-API-UO-CloseClientGump) · [Italiano](IT-API-UO-CloseClientGump) · [Español](ES-API-UO-CloseClientGump) · [繁體中文](ZH-TW-API-UO-CloseClientGump) · [日本語](JA-API-UO-CloseClientGump) · [한국어](KO-API-UO-CloseClientGump)

# UO.CloseClientGump

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.CloseClientGump(object? arg0);
```

Removes local server gumps whose ServerSerial matches the passed ID.

## Parameters

- `ID` is an int/numeric ID gump compared to ServerSerial. This is not a list index and not a local serial.

## Return value

void - no return value.

## Behavior

- Iterates through ServerGumpsUnsafe, creates a snapshot of all matches and calls Dispose. Does not send the 0 button or form result to the server. If there are no matches, nothing changes.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Close first gump by ID - direct script

**Parameters and execution flow:**

- GetGumpID provides server ID; CloseClientGump removes matched local windows.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. ID from variable - script function

**Parameters and execution flow:**

- Specify ID of the desired server gump; no matches are acceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

### 3. Reclose - Script Class

**Parameters and execution flow:**

- After the first Dispose, the second close usually no longer finds the window.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
