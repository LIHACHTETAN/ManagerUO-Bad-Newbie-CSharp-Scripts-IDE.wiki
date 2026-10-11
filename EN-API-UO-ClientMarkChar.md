[Українська](API-UO-ClientMarkChar) · [Русский](RU-API-UO-ClientMarkChar) · [English](EN-API-UO-ClientMarkChar) · [Deutsch](DE-API-UO-ClientMarkChar) · [Français](FR-API-UO-ClientMarkChar) · [Italiano](IT-API-UO-ClientMarkChar) · [Español](ES-API-UO-ClientMarkChar) · [繁體中文](ZH-TW-API-UO-ClientMarkChar) · [日本語](JA-API-UO-ClientMarkChar) · [한국어](KO-API-UO-ClientMarkChar)

# UO.ClientMarkChar

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ClientMarkChar(object? arg0, object? arg1);
```

Updates client labels LastTarget and/or LastAttack.

## Parameters

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 - both. Other values ​​print an error.
- `id` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.

## Return value

void - no return value.

## Behavior

- ClientMarkChar modifies saved targets without sending an attack or responding to the server target. Subsequent commands can use the new label.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Update LastTarget - direct script

**Parameters and execution flow:**

- The saved target becomes your own character.

```csharp
UO.ClientMarkChar(1,"self");
```

### 2. Update both labels - script function

**Parameters and execution flow:**

- The latter target is used for both client tags.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Incorrect Action - Script Class

**Parameters and execution flow:**

- Zero is not part of the action set and results in an error message.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```
