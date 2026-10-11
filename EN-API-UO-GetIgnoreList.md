[Українська](API-UO-GetIgnoreList) · [Русский](RU-API-UO-GetIgnoreList) · [English](EN-API-UO-GetIgnoreList) · [Deutsch](DE-API-UO-GetIgnoreList) · [Français](FR-API-UO-GetIgnoreList) · [Italiano](IT-API-UO-GetIgnoreList) · [Español](ES-API-UO-GetIgnoreList) · [繁體中文](ZH-TW-API-UO-GetIgnoreList) · [日本語](JA-API-UO-GetIgnoreList) · [한국어](KO-API-UO-GetIgnoreList)

# UO.GetIgnoreList

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetIgnoreList();
```

Shows specific ID added to the serial filter via Ignore. Helps to check which items have already been processed and are excluded from the re-search. The named type/hue rules from AddIgnoreList are not included in this array.

## Parameters

There are no parameters.

## Return value

Array<int> — serial from the Ignore list in ascending numerical order ID. Empty Array when the list is empty. ID may no longer exist in the world; These are search rules, not a list of visible items.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- In the client, the set belongs to the general state of the profile scripts. The array is a copy: IgnoreOff(serial) clears one exception, IgnoreReset clears all serial. They do not disable selected type/hue rules; they require SelectIgnoreList, DeleteIgnoreList or ClearIgnoreList. GetContent/GetEquipment and GetWorldItems without arguments do not apply this filter themselves.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Get list size - direct script

**Parameters and execution flow:**

- There are no parameters; a snapshot of explicit serial exceptions is read. An empty array does not mean that there are no named type/hue rules.
- Length - number of records/ID. This is not the amount of Amount in stacks. The empty list gives 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Traverse all found ID - script function

**Parameters and execution flow:**

- There are no parameters; a snapshot of explicit serial exceptions is read. An empty array does not mean that there are no named type/hue rules.
- items[i] — numeric serial. Hex is used for output only. The loop does not access the last index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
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

- There are no parameters; a snapshot of explicit serial exceptions is read. An empty array does not mean that there are no named type/hue rules.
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
        var items = UO.GetIgnoreList();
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
