[Українська](API-UO-GetMobile) · [Русский](RU-API-UO-GetMobile) · [English](EN-API-UO-GetMobile) · [Deutsch](DE-API-UO-GetMobile) · [Français](FR-API-UO-GetMobile) · [Italiano](IT-API-UO-GetMobile) · [Español](ES-API-UO-GetMobile) · [繁體中文](ZH-TW-API-UO-GetMobile) · [日本語](JA-API-UO-GetMobile) · [한국어](KO-API-UO-GetMobile)

# UO.GetMobile

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetMobile(object? arg0);
```

Collects a compact record of properties one by one ID.

## Parameters

- `ID` — Serial/ID of a specific object: int, decimal/hex string or set alias self, backpack, lasttarget, lastobject or name AddObject. This is not a graphic/type.

## Return value

Array of 9 fields: [0] int serial, [1] string name, [2] int X, [3] int Y, [4] int Z, [5] int HP, [6] int MaxHP, [7] int notoriety, [8] int direction 0..7. For the unknown ID the array also has 9 fields: the passed ID is saved, the name is empty, the unavailable numeric properties are 0. This is not a complete Pascal record TMobile.

## Behavior

- Data already downloaded by the client is read. The command does not open the container, move items, or download objects from the entire server.
- Array - array with indices starting from 0. Store it in var, check ArrayLength before accessing. Elements may disappear from the world after taking a snapshot: check Exists(serial) before taking action.
- Having nine fields does not confirm the character's existence; use Exists. The command itself does not check that ID belongs to Mobile. The item's name/coordinates and zero character properties may be returned.
- HP/MaxHP of another character depends on the scale sent by the server. Z is the height, not the layer of equipment.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Read your character's name and health - direct script

**Parameters and execution flow:**

- ID=self. [1] is the name, [5]/[6] is the current and maximum HP, not Mana.
- The array has fixed nine fields. Empty name and 0/0 are possible before entering the world.

```csharp
var mobile = UO.GetMobile("self");
UO.Print(mobile[1] + ": " + Convert.ToString(mobile[5]) + "/" + Convert.ToString(mobile[6]));
```

### 2. Read the coordinates of the selected character - script function

**Parameters and execution flow:**

- lasttarget should point to the character. [2]/[3]/[4] - X/Y/Z of the world.
- First, the presence of the object is checked. If target is an item in the bag, the coordinates refer to its gump.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        var mobile = UO.GetMobile(target);
        UO.Print(Convert.ToString(mobile[2]) + "," + Convert.ToString(mobile[3]) + "," + Convert.ToString(mobile[4]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Check the status of the selected Mobile - script class

**Parameters and execution flow:**

- [7] - notoriety value, [8] - direction 0..7. No field is a type.
- The command reads known data, does not direct the character or switch combat mode.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(target)))
        {
            var mobile = UO.GetMobile(target);
            UO.Print("Notoriety: " + Convert.ToString(mobile[7]));
            UO.Print("Direction: " + Convert.ToString(mobile[8]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
