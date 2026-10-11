[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Excludes from the following routes and queries the paths of cells around loaded world objects selected by graphic and hue.

## Parameters

- `ObjType` - Graphic/type of the item, 0..65535. 0xFFFF or -1 allows any type. This is not a serial specific instance.
- `Color` — Hue of the item, 0..65535. 0xFFFF or -1 allows any color; 0 means exactly hue 0.
- `Radius` — Radius in cells, 0..255 inclusive. 0 excludes an item cell. R excludes the square max(abs(dx),abs(dy)) <= R around it, including the diagonal cells.

## Return value

void - no return value. Call on a separate line; it's not true/false or number of steps.

## Behavior

- Parameters are required. An inappropriate range causes a script error rather than silent number truncation.
- The rules are accumulated in the current runtime. Matching rules are combined: the largest radius is applied to one item. ClearBadObjectList removes all these rules.
- Loaded dynamic items with Container=0 are taken into account, including doors accessible to the client. Items inside containers, NPC and map statics are not selected by this filter. For characters use avoidMobiles, for individual cells use SetBadLocation.
- When you start MoveXY/NewMoveXY/MoveXYZ/PMove or GetPathArray/GetPathArray3D, a snapshot of the rules and positions of the items is created. Further changes to the world and list do not change this snapshot; a new launch receives new data.
- The filter does not send anything to the server, does not force the closed container to load content, and does not change manual movement. X/Y rules do not have a separate Z limit.
- In a regular client host, this state data is taken from the GetPersistentState manager and is common to scripts/chat/macros of the same world/profile, and does not belong to one script. Another process or an apparently separate InjectionRuntimeState has a different state. Loading/clearing a profile can replace it; saved serial are still checked against the loaded world.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Bypass objects of a certain type - direct script

**Parameters and execution flow:**

- ObjType=0x398C — graphic example: replace with the type of obstacle on your server. Color=0xFFFF selects any color; Radius=1 eliminates a 3×3 square around each matching item.
- NewMoveXY goes five cells to the east, with exact X/Y, on foot, without callback and with timeout=5000 ms. ok=1 means achieving the goal; 0 does not confirm bypass.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2. Check path with exact color without movement - script function

**Parameters and execution flow:**

- Color=0x0044 selects only that hue, and Radius=0 excludes only the cell occupied by the item. ClearBadObjectList removes the previous type and color rules.
- GetPathArray returns the entries [x,y,z], including the origin. An empty array means there is no full path given the current constraints. The character remains in place.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Temporarily exclude cells of any objects in the world - script class

**Parameters and execution flow:**

- ObjType=-1 and Color=-1 are both wildcards. Radius=0 excludes the cells of all loaded world items, but not NPC or the contents of the bags.
- The cleanup applies to future requests. The already received path is saved; this is an array of coordinates, not an active route.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
