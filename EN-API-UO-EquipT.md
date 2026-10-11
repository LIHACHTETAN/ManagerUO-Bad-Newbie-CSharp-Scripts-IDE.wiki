[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## Parameters

- `layer` — Equipment layer. The line "Rhand" is the right hand (1), "Lhand" is the left hand (2); a numeric number is also acceptable. All recognized names are listed in the layer table. The string "1" does not replace the number 1: an unknown string name causes an error. Select the actual layer of the thing itself: the command does not change its valid slot.
- `type` - One graphic item, for example 0x0F51 - dagger. This is not a serial of a specific thing and not a graphic of a mobile body. A number or numeric hex string. Color is not specified: any hue is searched; the search recursively includes the loaded subcontainers of the knapsack. -1/0xFFFF as wildcard searches here are practically useless for choosing weapons: the first thing that may not match the layer will be taken.

## Return value

void: This C# form does not return a value. Don't assign its call to a variable and don't use it in if. To test for acceptance of a request with two integer arguments, use UO.Equipt. In both cases, check the actual equipment after the server responds via ObjAtLayer and GetType.

## Behavior

- Both arguments are required. First, FindType looks for an item in the backpack, then Equip checks its suitability. The search updates the overall results FindItem/FindCount/GetFoundItems. If there are multiple matches, the first item suitable for the search is selected; There is no separate choice for quality, hue or name.
- The client checks the wearable flag, the actual layer of the item (1..29) and the ability to lift it. The item must be loaded. The server additionally decides whether it is allowed to be worn; an accepted local request does not prove success.
- If there is no item, the void form displays the message No item found; the numeric form returns 0. If you need to select a specific item by color/serial, use separate FindType and Equip. [UO.Equip](EN-API-UO-Equip) takes ID of the found item.
- While waiting for a response, do not start another item transfer at the same time. Check the layer changes rather than repeating the action endlessly.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Equip dagger by string layer name - direct script

**Parameters and execution flow:**

- The Rhand line selects the right hand layer. The dagger must be accessible in a loaded backpack. Any color; the number of arguments is always two.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Handle Number Form Failure - Script Function

**Parameters and execution flow:**

- 1 - layer, 0x0F51 - type. The string C# form EquipT returns void; The acceptance of a request cannot be verified by its result. 300 ms - short wait for example; the absence of a thing after it does not prove definitive server failure.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Full function: put on and wait for the desired type - script class

**Parameters and execution flow:**

- timeoutMs=2000 specifies the maximum wait in milliseconds. Checking every 50 ms does not send re-equipment. true of this custom function means that the client already sees the desired type on the layer; this is a stronger check than Equipt's acceptance of the request.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
