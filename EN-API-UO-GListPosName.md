[Українська](API-UO-GListPosName) · [Русский](RU-API-UO-GListPosName) · [English](EN-API-UO-GListPosName) · [Deutsch](DE-API-UO-GListPosName) · [Français](FR-API-UO-GListPosName) · [Italiano](IT-API-UO-GListPosName) · [Español](ES-API-UO-GListPosName) · [繁體中文](ZH-TW-API-UO-GListPosName) · [日本語](JA-API-UO-GListPosName) · [한국어](KO-API-UO-GListPosName)

# UO.GListPosName

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
string UO.GListPosName(object? arg0);
```

Reads the record name by its position to enumerate the rules.

## Parameters

- `index` - int: index from 0 to GListSize()-1 inclusive. It's not serial, graphic, or the number of units in a stack.

## Return value

string is the name in the last recorded form of the register. Invalid index returns ""; an empty key also returns "".

## Behavior

- The list belongs to the runtime instance. Other script runs have their own lists. GList is not shared cross-profile storage; these commands do not write a file and do not enter a saved profile state. The new runtime gets an empty list. It is also not var/variable declaration and not UO.SetGlobal.
- The new name is added to the end. Repeating a case-insensitive name replaces the meaning and spelling of the name in its original place. Reading does not delete anything. You cannot clear or add records in the middle of a search if you need stable indexes.
- Operations are local: no packets, no object searches, no latency. Set/Get search for the name sequentially; for larger sets use Dictionary. There is no separate command for deleting one key in this family; Clear clears all entries.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. GListPosName - 1 - direct script

**Parameters and execution flow:**

- The index 0 means the first rule. Before reading, it is checked that the list is not empty.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListPosName — 2 — script function

**Parameters and execution flow:**

- HasEntry returns true for a null counter written and false for a missing name.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListPosName - 3 - scenario class

**Parameters and execution flow:**

- Repeating BANDAGE changes the spelling of the name in the first position; gold remains second.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
