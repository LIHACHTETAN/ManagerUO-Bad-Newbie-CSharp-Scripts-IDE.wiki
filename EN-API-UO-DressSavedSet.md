[Українська](API-UO-DressSavedSet) · [Русский](RU-API-UO-DressSavedSet) · [English](EN-API-UO-DressSavedSet) · [Deutsch](DE-API-UO-DressSavedSet) · [Français](FR-API-UO-DressSavedSet) · [Italiano](IT-API-UO-DressSavedSet) · [Español](ES-API-UO-DressSavedSet) · [繁體中文](ZH-TW-API-UO-DressSavedSet) · [日本語](JA-API-UO-DressSavedSet) · [한국어](KO-API-UO-DressSavedSet)

# UO.DressSavedSet

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.DressSavedSet();
```

Restores a set of clothes saved by calling UO.SetDress() without a name.

## Parameters

There are no parameters.

## Return value

In fact, Numeric flag int: 1 (condition met) - all necessary requests are locally accepted or the necessary layers have already matched; 0 (condition not met) - no dialing, no connection, or at least one request was rejected. Registration object? allows this int. This is not ID, the number of items worn, or server confirmation.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- An exact match between the current and saved ID is skipped, without being used/raised again. A missing item is not replaced by a similar type. The failure of one operation does not cancel successful ones and does not interfere with the attempts of others; There is no automatic rollback. Need connection and loaded stuff. When removed, a real backpack is used.
- UO.Set("equipfordress", 0) selects the request to use the item (initial mode); non-zero value - pickup/equip. The desired wearable layer is checked in both modes. An item already worn cannot be switched by repeated use. DressSpeed is valid after the accepted request, withdrawal additionally respects DropDelay.
- Dress and Arm return null even on failure. The message that requests have been accepted does not mean confirmation by the server. For continuation dependent on donning, check actual layers with limited expectation.
- [UO.SetDress](EN-API-UO-SetDress) · [UO.Dress](EN-API-UO-Dress) · [UO.DressSavedSet](EN-API-UO-DressSavedSet) · [UO.SetArm](EN-API-UO-SetArm) · [UO.Arm](EN-API-UO-Arm) · [UO.DressSpeed](EN-API-UO-DressSpeed)

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct use - direct script

**Parameters and execution flow:**

- The required set must be saved earlier in the same runtime state. Don't call SetDress/SetArm just before each restore: this will overwrite the target with the current items.

```csharp
return UO.DressSavedSet();
```

### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- A non-zero equipfordress selects pickup/equip; 350 — milliseconds DressSpeed. These settings remain at runtime after the example. Removal and donning is decided by the server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- lasttarget — ID things that should be included in a previously saved set. The control layer 3 means shoes, 1 means right hand. AwaitSlot makes up to 20 checks with a 100 ms pause and does not repeat the command. This confirms only the selected item, not the entire set.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.DressSavedSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
