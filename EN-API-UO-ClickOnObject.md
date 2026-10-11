[Українська](API-UO-ClickOnObject) · [Русский](RU-API-UO-ClickOnObject) · [English](EN-API-UO-ClickOnObject) · [Deutsch](DE-API-UO-ClickOnObject) · [Français](FR-API-UO-ClickOnObject) · [Italiano](IT-API-UO-ClickOnObject) · [Español](ES-API-UO-ClickOnObject) · [繁體中文](ZH-TW-API-UO-ClickOnObject) · [日本語](JA-API-UO-ClickOnObject) · [한국어](KO-API-UO-ClickOnObject)

# UO.ClickOnObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.ClickOnObject(object? arg0);
```

Sends a single click on an object via GameActions.SingleClick.

## Parameters

- `ObjID` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.

## Return value

void - no return value.

## Behavior

- Click resolves the link via ObjectChecked. ClickOnObject first uses Arg for serial and calls Click(int). This is a request for the item's signature/information, not DoubleClick or use of the item. The server response comes asynchronously.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Click on character - direct script

**Parameters and execution flow:**

- A single click is sent to self.

```csharp
UO.ClickOnObject("self");
```

### 2. Click last target - script function

**Parameters and execution flow:**

- Before sending, the local existence of the target is checked.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. They will click on the backpack - script class

**Parameters and execution flow:**

- Single clicking on a backpack does not open it like double clicking it.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
