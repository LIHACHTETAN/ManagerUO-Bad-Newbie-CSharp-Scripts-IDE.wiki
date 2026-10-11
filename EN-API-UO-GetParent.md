[Українська](API-UO-GetParent) · [Русский](RU-API-UO-GetParent) · [English](EN-API-UO-GetParent) · [Deutsch](DE-API-UO-GetParent) · [Français](FR-API-UO-GetParent) · [Italiano](IT-API-UO-GetParent) · [Español](ES-API-UO-GetParent) · [繁體中文](ZH-TW-API-UO-GetParent) · [日本語](JA-API-UO-GetParent) · [한국어](KO-API-UO-GetParent)

# UO.GetParent

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetParent(object? arg0);
```

Reads the item's immediate parent.

## Parameters

- `ObjID` — Serial/ID of a specific object: int, decimal/hex string or set alias self, backpack, lasttarget, lastobject or name AddObject. This is not a graphic/type.

## Return value

int — serial of the container/owner character. For an item on the ground, it is 0 or -1 (bits 0xFFFFFFFF), depending on the client's entry. For an unknown object or Mobile - 0. This is not the graphic of the container, not the ID of the item itself, and not the root owner of the nested bag.

## Behavior

- The Container field of a local item is read, without recursive traversal and calling the server. Check Exists before interpreting a null result. Ground uses two valid representations.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Find out the container of an item - direct script

**Parameters and execution flow:**

- item — serial of the found stack. type=0x0EED is transmitted only FindType.
- parent denotes the actual backpack, not the character that contains the backpack.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.GetParent(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Find out the owner of the backpack - script function

**Parameters and execution flow:**

- The argument is the backpack itself.
- The parent of the equipped backpack will be the character's serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.GetParent(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check Item on Ground - Script Class

**Parameters and execution flow:**

- GetContent("ground") gives ID items outside containers.
- Both representations of land are valid. One null parent without Exists is not enough to infer the position of an item.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.GetParent(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
