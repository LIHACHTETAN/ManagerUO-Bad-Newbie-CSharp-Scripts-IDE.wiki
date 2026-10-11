[Українська](API-UO-GetContent) · [Русский](RU-API-UO-GetContent) · [English](EN-API-UO-GetContent) · [Deutsch](DE-API-UO-GetContent) · [Français](FR-API-UO-GetContent) · [Italiano](IT-API-UO-GetContent) · [Español](ES-API-UO-GetContent) · [繁體中文](ZH-TW-API-UO-GetContent) · [日本語](JA-API-UO-GetContent) · [한국어](KO-API-UO-GetContent)

# UO.GetContent

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetContent(object? arg0);
```

Reads the direct contents of a container or loaded items on the ground.

## Parameters

- `ID` — Serial/ID of a specific object: int, decimal/hex string or set alias self, backpack, lasttarget, lastobject or name AddObject. This is not graphic/type. The lines my/backpack select the backpack. Only explicit 0, "0" or "ground" select land. An unknown alias, a missing backpack, a negative ID, or an inappropriate value type results in an empty array.

## Return value

Array<int> - serial of each direct child. For ground/0 - items outside containers; Both normal ground marks 0 and 0xFFFFFFFF are taken into account. Without entries, an empty Array is returned. The list contains ID, not type and no layers.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- There is no recursive traversal of nested bags, sorting by distance, Ignore filter, or FindDistance/FindVertical. The regular FindType snapshot remains unchanged.
- An unopened chest may appear empty: the absence of received data does not prove the server is empty. First use open container and wait for its contents.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Get list size - direct script

**Parameters and execution flow:**

- ID="backpack" - current character’s backpack, direct nested items only.
- Length - number of records/ID. This is not the amount of Amount in stacks. The empty list gives 0.

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Traverse all found ID - script function

**Parameters and execution flow:**

- ID="backpack" - current character’s backpack, direct nested items only.
- items[i] — numeric serial. Hex is used for output only. The loop does not access the last index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetContent("backpack");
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

- ID="backpack" - current character’s backpack, direct nested items only.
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
        var items = UO.GetContent("backpack");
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

### 4. Get all downloaded land items - direct script

**Parameters and execution flow:**

- ID="ground" clearly selects land. NPC/players are not included in this list.
- The search radius here is not limited to FindDistance. For the type and distance filter there is GetWorldItems(type,color,distance).

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```
