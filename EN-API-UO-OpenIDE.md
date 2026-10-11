[Українська](API-UO-OpenIDE) · [Русский](RU-API-UO-OpenIDE) · [English](EN-API-UO-OpenIDE) · [Deutsch](DE-API-UO-OpenIDE) · [Français](FR-API-UO-OpenIDE) · [Italiano](IT-API-UO-OpenIDE) · [Español](ES-API-UO-OpenIDE) · [繁體中文](ZH-TW-API-UO-OpenIDE) · [日本語](JA-API-UO-OpenIDE) · [한국어](KO-API-UO-OpenIDE)

# UO.OpenIDE

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? arg0);
```

## Parameters

- `filePath` — Optional path. Blank/whitespace—open the editor without selecting a file; relative is resolved from _manager.AutoloadPath, absolute is preserved.

## Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Bridge.OpenIDE prepares the requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.
- The editor is a graphical window, not an external Launch application. Reading/displaying the file depends on the existence of the path and editor logic.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct call - direct script

**Parameters and execution flow:**

- Opens the graphic editor C# IDE.

```csharp
UO.OpenIDE();
```

### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.OpenIDE prepares the requested path, then Invoke calls YokoScriptEditorGump.Open(_world,requested). The script from the file is not run by the OpenIDE command.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The editor is a graphical window, not an external Launch application. Reading/displaying the file depends on the existence of the path and editor logic.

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```
