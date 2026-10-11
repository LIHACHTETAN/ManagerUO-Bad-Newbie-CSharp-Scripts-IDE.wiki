[Українська](API-UO-GListSet) · [Русский](RU-API-UO-GListSet) · [English](EN-API-UO-GListSet) · [Deutsch](DE-API-UO-GListSet) · [Français](FR-API-UO-GListSet) · [Italiano](IT-API-UO-GListSet) · [Español](ES-API-UO-GListSet) · [繁體中文](ZH-TW-API-UO-GListSet) · [日本語](JA-API-UO-GListSet) · [한국어](KO-API-UO-GListSet)

# UO.GListSet

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.GListSet(object? arg0, object? arg1);
```

Writes a named value to a temporary list: for example, graphic loot rules or a counter for processed items.

## Parameters

- `nameValue` — object? is converted to a string. Names are compared case-insensitively: "bandage" and "BANDAGE" are one key. A non-empty string name is recommended; an empty name is also acceptable.

## Return value

void - no result; a separate command, without assignment.

## Behavior

- The list belongs to the runtime instance. Other script runs have their own lists. GList is not shared cross-profile storage; these commands do not write a file and do not enter a saved profile state. The new runtime gets an empty list. It is also not var/variable declaration and not UO.SetGlobal.
- The new name is added to the end. Repeating a case-insensitive name replaces the meaning and spelling of the name in its original place. Reading does not delete anything. You cannot clear or add records in the middle of a search if you need stable indexes.
- Operations are local: no packets, no object searches, no latency. Set/Get search for the name sequentially; for larger sets use Dictionary. There is no separate command for deleting one key in this family; Clear clears all entries.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. GListSet - 1 - direct script

**Parameters and execution flow:**

- bandage and gold are the names of the rules, numbers are graphic. BANDAGE replaces the first entry, does not create a third; the output shows the order.

```csharp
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

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListSet — 2 — script function

**Parameters and execution flow:**

- processed starts with 0. Three steps increment the stored counter to 3; game items do not move here.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

### 3. GListSet - 3 - scenario class

**Parameters and execution flow:**

- mode — string, limit — number 2. The mode selects the branch, the number limits the processing to two steps.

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
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
