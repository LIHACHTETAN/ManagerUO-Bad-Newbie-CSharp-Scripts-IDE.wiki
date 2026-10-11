[Українська](API-UO-GetFindedList) · [Русский](RU-API-UO-GetFindedList) · [English](EN-API-UO-GetFindedList) · [Deutsch](DE-API-UO-GetFindedList) · [Français](FR-API-UO-GetFindedList) · [Italiano](IT-API-UO-GetFindedList) · [Español](ES-API-UO-GetFindedList) · [繁體中文](ZH-TW-API-UO-GetFindedList) · [日本語](JA-API-UO-GetFindedList) · [한국어](KO-API-UO-GetFindedList)

# UO.GetFindedList

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetFindedList(object? arg0);
```

Creates a copy of the list ID of the last normal search.

## Parameters

- `UserList` — Required compatibility argument. In the current implementation, it is not populated or modified: the list is returned as the result of the command. You can pass 0. For a form without arguments, use GetFoundItems.

## Return value

Array<int> is a separate array of serial/ID in last search order. An empty Array if there were no matches. Does not contain graphic, hue or Amount. Changing the returned array does not edit the saved search list.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- The data belongs to the last normal search of this script. FindType with 1–5 arguments, FindTypeEx, Count/CountEx/CountGround replace the results. Advanced filtered character commands are not required to change this snapshot.
- A new search with no matches clears FindItem, FindCount and FindFullQuantity and clears GetFoundItems. Reading a result by itself does not trigger a new search.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Get list size - direct script

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. UserList=0 is not an output parameter.
- Length - number of records/ID. This is not the amount of Amount in stacks. The empty list gives 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Traverse all found ID - script function

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. UserList=0 is not an output parameter.
- items[i] — numeric serial. Hex is used for output only. The loop does not access the last index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check First Record Before Reading - Script Class

**Parameters and execution flow:**

- The usual FindType for gold in the backpack is pre-made. UserList=0 is not an output parameter.
- Two different things are checked: the record in the snapshot and the existence of the object now. Order without explicit sorting does not mean closeness.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
