[Українська](API-UO-FillNewWindow) · [Русский](RU-API-UO-FillNewWindow) · [English](EN-API-UO-FillNewWindow) · [Deutsch](DE-API-UO-FillNewWindow) · [Français](FR-API-UO-FillNewWindow) · [Italiano](IT-API-UO-FillNewWindow) · [Español](ES-API-UO-FillNewWindow) · [繁體中文](ZH-TW-API-UO-FillNewWindow) · [日本語](JA-API-UO-FillNewWindow) · [한국어](KO-API-UO-FillNewWindow)

# UO.FillNewWindow

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.FillNewWindow(object? arg0);
```

Clears the text window, adds one line and shows it.

## Parameters

- `S` — Line text; the value is converted to string.

## Return value

void - no return value.

## Behavior

- Before TextPrint, TextClear is executed; previously accumulated rows are deleted.
- TextPrint adds a line and shows YokoTextWindowGump itself; TextOpen secures the open state. When the buffer overflows, the oldest lines are deleted. This is a separate text window, not a server gump and not UO.GetInfo.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Show line - direct script

**Parameters and execution flow:**

- The text is sent to the client text window.

```csharp
UO.FillNewWindow("Status ready");
```

### 2. Text from variable - script function

**Parameters and execution flow:**

- The string is formed from the local current HP.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

### 3. Two consecutive lines - script class

**Parameters and execution flow:**

- The second command replaces the contents: what remains is second.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```
