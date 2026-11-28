[Українська](UO-Topic-character-Part-5) · [Русский](RU-UO-Topic-character-Part-5) · [English](EN-UO-Topic-character-Part-5) · [Deutsch](DE-UO-Topic-character-Part-5) · [Français](FR-UO-Topic-character-Part-5) · [Italiano](IT-UO-Topic-character-Part-5) · [Español](ES-UO-Topic-character-Part-5) · [繁體中文](ZH-TW-UO-Topic-character-Part-5) · [日本語](JA-UO-Topic-character-Part-5) · [한국어](KO-UO-Topic-character-Part-5)

# Character — 5

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## Reference parts

[1](EN-UO-Topic-character) · [2](EN-UO-Topic-character-Part-2) · [3](EN-UO-Topic-character-Part-3) · [4](EN-UO-Topic-character-Part-4) · [5](EN-UO-Topic-character-Part-5)

## Complete command reference

---

<a name="uo-undress"></a>
## UO.Undress

[Українська](UO-Topic-character-Part-5#uo-undress) · [Русский](RU-UO-Topic-character-Part-5#uo-undress) · [English](EN-UO-Topic-character-Part-5#uo-undress) · [Deutsch](DE-UO-Topic-character-Part-5#uo-undress) · [Français](FR-UO-Topic-character-Part-5#uo-undress) · [Italiano](IT-UO-Topic-character-Part-5#uo-undress) · [Español](ES-UO-Topic-character-Part-5#uo-undress) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-undress) · [日本語](JA-UO-Topic-character-Part-5#uo-undress) · [한국어](KO-UO-Topic-character-Part-5#uo-undress)

<a name="uo-undress-c-signatures"></a>
### C# signatures

```csharp
int UO.Undress();
```

Removes clothing and armor from layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hands, hair, beard, backpack, mount and bank are not affected.

<a name="uo-undress-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-undress-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-undress-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- For an array, 1 means that all listed operations are accepted; in case of any refusal, 0 is returned. The remaining elements are still processed, there is no rollback. An empty array produces 1 with no action. Disarm/Undress give 1 also when the required layers are already empty; partial failure gives 0.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-undress-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-undress-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Undress();
UO.Print("Undress: " + Convert.ToString(result));
```

<a name="uo-undress-1-undress---one-selected-item-or-layer---direct-script"></a>
#### 1. Undress - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
return UO.Undress();
```

<a name="uo-undress-2-undress---two-items-and-saved-id---script-function"></a>
#### 2. Undress - Two items and saved ID - script function

**Parameters and execution flow:**

- To equip, 0x0F5E is an example of a sword, 0x1B76 is an example of a shield. FindType looks for them among the loaded items of the backpack, ASC converts the returned hex-ID. For removal, the own current layers are read. If the required item is not available, the script ends. The array stores two ID; Each item is transferred entirely.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(5, UO.Self());
    var second = UO.ObjAtLayerEx(4, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Undress();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-undress-3-undress---full-function-with-limited-wait---script-class"></a>
#### 3. Undress - Full function with limited wait - script class

**Parameters and execution flow:**

- ChangeAndConfirm executes the command once. Then checks the actual state up to 20 times with a pause of 100 ms. 1 - the check saw the expected state, 0 - failure or expired wait. This is the result of our helper, not a new built-in command. Calling the operation itself may also take time.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Undress())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(16) + 1)];
        layers[0] = 3;
        layers[1] = 4;
        layers[2] = 5;
        layers[3] = 6;
        layers[4] = 7;
        layers[5] = 8;
        layers[6] = 10;
        layers[7] = 12;
        layers[8] = 13;
        layers[9] = 14;
        layers[10] = 17;
        layers[11] = 18;
        layers[12] = 19;
        layers[13] = 20;
        layers[14] = 22;
        layers[15] = 23;
        layers[16] = 24;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-undress-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-undress-uoundress--uoundress"></a>
#### `UO.Undress()` — `UO.Undress()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Undress`](EN-Runtime-Helpers-F#helper-f0d77fe7952b4f1e).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](EN-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(dressLayers, "Clothing removed.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Undress()

            => Unequip(dressLayers, "Clothing removed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unequip"></a>
## UO.Unequip

[Українська](UO-Topic-character-Part-5#uo-unequip) · [Русский](RU-UO-Topic-character-Part-5#uo-unequip) · [English](EN-UO-Topic-character-Part-5#uo-unequip) · [Deutsch](DE-UO-Topic-character-Part-5#uo-unequip) · [Français](FR-UO-Topic-character-Part-5#uo-unequip) · [Italiano](IT-UO-Topic-character-Part-5#uo-unequip) · [Español](ES-UO-Topic-character-Part-5#uo-unequip) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-unequip) · [日本語](JA-UO-Topic-character-Part-5#uo-unequip) · [한국어](KO-UO-Topic-character-Part-5#uo-unequip)

<a name="uo-unequip-c-signatures"></a>
### C# signatures

```csharp
int UO.Unequip(object? layer);
```

Removes his item from the specified layer into his own backpack.

<a name="uo-unequip-parameters"></a>
### Parameters

- `layer` - Layer number, for example 1 - right hand, 2 - left. Equip and Unequip also accept a layer name, such as "Rhand". WearItem uses a number layer. The layer must match the wearable layer of the item; it is not graphic and not ID.

<a name="uo-unequip-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-unequip-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-unequip-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-unequip-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Unequip(1);
UO.Print("Unequip: " + Convert.ToString(result));
```

<a name="uo-unequip-1-unequip---one-selected-item-or-layer---direct-script"></a>
#### 1. Unequip - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
return UO.Unequip(1);
```

<a name="uo-unequip-2-unequip---two-items-and-saved-id---script-function"></a>
#### 2. Unequip - Two items and saved ID - script function

**Parameters and execution flow:**

- To equip, 0x0F5E is an example of a sword, 0x1B76 is an example of a shield. FindType looks for them among the loaded items of the backpack, ASC converts the returned hex-ID. For removal, the own current layers are read. If the required item is not available, the script ends. The array stores two ID; Each item is transferred entirely.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Unequip(1);
    var secondOk = UO.Unequip(2);
    return firstOk != 0 && secondOk != 0;
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequip-3-unequip---full-function-with-limited-wait---script-class"></a>
#### 3. Unequip - Full function with limited wait - script class

**Parameters and execution flow:**

- ChangeAndConfirm executes the command once. Then checks the actual state up to 20 times with a pause of 100 ms. 1 - the check saw the expected state, 0 - failure or expired wait. This is the result of our helper, not a new built-in command. Calling the operation itself may also take time.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = UO.ObjAtLayerEx(1, UO.Self());
        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.Unequip(layer))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-unequip-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-unequip-uounequiplayer--uounequipany"></a>
#### `UO.Unequip(layer)` — `UO.Unequip(Any)`

**Parameters:** `layer` (Any/String)

**Result:** `int` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-5d39f42d4dfb3cb8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](EN-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](EN-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "unequip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)));
```

<a name="uo-unequip-uounequiplayer--uounequipstring"></a>
#### `UO.Unequip(layer)` — `UO.Unequip(String)`

**Parameters:** `layer` (Any/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](EN-Runtime-Helpers-A#helper-a5cd17d603d3b216).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](EN-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](EN-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Unequip(string layer) => bridge.Unequip(ConvertLayer(layer));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unequipitems"></a>
## UO.UnequipItems

[Українська](UO-Topic-character-Part-5#uo-unequipitems) · [Русский](RU-UO-Topic-character-Part-5#uo-unequipitems) · [English](EN-UO-Topic-character-Part-5#uo-unequipitems) · [Deutsch](DE-UO-Topic-character-Part-5#uo-unequipitems) · [Français](FR-UO-Topic-character-Part-5#uo-unequipitems) · [Italiano](IT-UO-Topic-character-Part-5#uo-unequipitems) · [Español](ES-UO-Topic-character-Part-5#uo-unequipitems) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-unequipitems) · [日本語](JA-UO-Topic-character-Part-5#uo-unequipitems) · [한국어](KO-UO-Topic-character-Part-5#uo-unequipitems)

<a name="uo-unequipitems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.UnequipItems(object? items);
```

Takes the listed personal items into the backpack. ID of someone else's item does not remove your item from the same layer.

<a name="uo-unequipitems-parameters"></a>
### Parameters

- `items` - Required ID or array ID of items. Array elements are numbers or numeric hex strings. The single argument also accepts "lasttarget"/name AddObject. For an array, use the variable declaration items[1] for two elements at indexes 0 and 1. Things are transmitted, not layer numbers and not type.

<a name="uo-unequipitems-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-unequipitems-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- For an array, 1 means that all listed operations are accepted; in case of any refusal, 0 is returned. The remaining elements are still processed, there is no rollback. An empty array produces 1 with no action. Disarm/Undress give 1 also when the required layers are already empty; partial failure gives 0.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-unequipitems-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-unequipitems-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.UnequipItems(UO.ObjAtLayerEx(1, "self"));
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-unequipitems-1-unequipitems---one-selected-item-or-layer---direct-script"></a>
#### 1. UnequipItems - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.UnequipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequipitems-2-unequipitems---two-items-and-saved-id---script-function"></a>
#### 2. UnequipItems - Two items and saved ID - script function

**Parameters and execution flow:**

- To equip, 0x0F5E is an example of a sword, 0x1B76 is an example of a shield. FindType looks for them among the loaded items of the backpack, ASC converts the returned hex-ID. For removal, the own current layers are read. If the required item is not available, the script ends. The array stores two ID; Each item is transferred entirely.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.UnequipItems(items);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequipitems-3-unequipitems---full-function-with-limited-wait---script-class"></a>
#### 3. UnequipItems - Full function with limited wait - script class

**Parameters and execution flow:**

- ChangeAndConfirm executes the command once. Then checks the actual state up to 20 times with a pause of 100 ms. 1 - the check saw the expected state, 0 - failure or expired wait. This is the result of our helper, not a new built-in command. Calling the operation itself may also take time.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.UnequipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-unequipitems-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-unequipitems-uounequipitemsitems--uounequipitemsany"></a>
#### `UO.UnequipItems(items)` — `UO.UnequipItems(Any)`

**Parameters:** `items` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-3681766f89a6de1f).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](EN-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](EN-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetarm"></a>
## UO.UnsetArm

[Українська](UO-Topic-character-Part-5#uo-unsetarm) · [Русский](RU-UO-Topic-character-Part-5#uo-unsetarm) · [English](EN-UO-Topic-character-Part-5#uo-unsetarm) · [Deutsch](DE-UO-Topic-character-Part-5#uo-unsetarm) · [Français](FR-UO-Topic-character-Part-5#uo-unsetarm) · [Italiano](IT-UO-Topic-character-Part-5#uo-unsetarm) · [Español](ES-UO-Topic-character-Part-5#uo-unsetarm) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-unsetarm) · [日本語](JA-UO-Topic-character-Part-5#uo-unsetarm) · [한국어](KO-UO-Topic-character-Part-5#uo-unsetarm)

<a name="uo-unsetarm-c-signatures"></a>
### C# signatures

```csharp
void UO.UnsetArm(object? name);
```

Removes an entry for a named weapon set without disarming the character.

<a name="uo-unsetarm-parameters"></a>
### Parameters

- `name` — String name of the set, such as "travel" or "battle". Names are case insensitive. Clothing and weapon sets are kept separately: the same name is allowed in both. This is not a ID thing or a filename. Only SetDress allows the absence of a name: then a separate set is recorded for DressSavedSet/EquipDressSet.

<a name="uo-unsetarm-return-value"></a>
### Return value

void - no value. Call on a separate line; do not assign the result or compare it to true. Saving and deleting changes the entry, not the equipment.

<a name="uo-unsetarm-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- The deletion only affects the entry of the selected name. Items remain on the character, other names and other types of sets are not affected. Re-deleting a missing entry is acceptable. UnsetDress and UnsetArm have a name required.
- [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](EN-UO-Topic-character#uo-dress) · [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](EN-UO-Topic-character#uo-arm) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed)
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-unsetarm-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-unsetarm-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UnsetArm");
UO.UnsetArm("battle");
```

<a name="uo-unsetarm-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- Only the specified entry is deleted. Clothes/weapons cannot be removed.

```csharp
UO.UnsetArm("battle");
```

<a name="uo-unsetarm-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- The names travel and battle are deleted separately. The same name of a different type of set is retained.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

<a name="uo-unsetarm-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- CleanupSets is a fully declared procedure for cleaning up two proper names. prefix generates entry names, not file paths.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-unsetarm-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-unsetarm-uounsetarmname--uounsetarmstring"></a>
#### `UO.UnsetArm(name)` — `UO.UnsetArm(String)`

**Parameters:** `name` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetArm`](EN-Runtime-Helpers-E#helper-e9e9969b9c5d6118).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](EN-Runtime-Helpers-C#helper-c398e54996674988): `armSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Arm set removed.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UnsetArm(string name)

        {

            armSets.Remove(name);

            SystemMessage("Arm set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-unsetdress"></a>
## UO.UnsetDress

[Українська](UO-Topic-character-Part-5#uo-unsetdress) · [Русский](RU-UO-Topic-character-Part-5#uo-unsetdress) · [English](EN-UO-Topic-character-Part-5#uo-unsetdress) · [Deutsch](DE-UO-Topic-character-Part-5#uo-unsetdress) · [Français](FR-UO-Topic-character-Part-5#uo-unsetdress) · [Italiano](IT-UO-Topic-character-Part-5#uo-unsetdress) · [Español](ES-UO-Topic-character-Part-5#uo-unsetdress) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-unsetdress) · [日本語](JA-UO-Topic-character-Part-5#uo-unsetdress) · [한국어](KO-UO-Topic-character-Part-5#uo-unsetdress)

<a name="uo-unsetdress-c-signatures"></a>
### C# signatures

```csharp
void UO.UnsetDress(object? name);
```

Deletes an entry for a named set of clothes without removing the items.

<a name="uo-unsetdress-parameters"></a>
### Parameters

- `name` — String name of the set, such as "travel" or "battle". Names are case insensitive. Clothing and weapon sets are kept separately: the same name is allowed in both. This is not a ID thing or a filename. Only SetDress allows the absence of a name: then a separate set is recorded for DressSavedSet/EquipDressSet.

<a name="uo-unsetdress-return-value"></a>
### Return value

void - no value. Call on a separate line; do not assign the result or compare it to true. Saving and deleting changes the entry, not the equipment.

<a name="uo-unsetdress-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- The deletion only affects the entry of the selected name. Items remain on the character, other names and other types of sets are not affected. Re-deleting a missing entry is acceptable. UnsetDress and UnsetArm have a name required.
- [UO.SetDress](EN-UO-Topic-character-Part-4#uo-setdress) · [UO.Dress](EN-UO-Topic-character#uo-dress) · [UO.DressSavedSet](EN-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](EN-UO-Topic-character-Part-4#uo-setarm) · [UO.Arm](EN-UO-Topic-character#uo-arm) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed)
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-unsetdress-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-unsetdress-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UnsetDress");
UO.UnsetDress("travel");
```

<a name="uo-unsetdress-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- Only the specified entry is deleted. Clothes/weapons cannot be removed.

```csharp
UO.UnsetDress("travel");
```

<a name="uo-unsetdress-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- The names travel and battle are deleted separately. The same name of a different type of set is retained.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

<a name="uo-unsetdress-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- CleanupSets is a fully declared procedure for cleaning up two proper names. prefix generates entry names, not file paths.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-unsetdress-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-unsetdress-uounsetdressname--uounsetdressstring"></a>
#### `UO.UnsetDress(name)` — `UO.UnsetDress(String)`

**Parameters:** `name` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetDress`](EN-Runtime-Helpers-4#helper-49cbd857b7f6fb4b).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](EN-Runtime-Helpers-C#helper-c398e54996674988): `dressSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Dress set removed.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[Українська](UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [Русский](RU-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [English](EN-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [Français](FR-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [Italiano](IT-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [Español](ES-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [日本語](JA-UO-Topic-character-Part-5#uo-useotherpaperdollscroll) · [한국어](KO-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

<a name="uo-useotherpaperdollscroll-c-signatures"></a>
### C# signatures

```csharp
void UO.UseOtherPaperdollScroll(object? objID);
```

Uses the specified serial via bridge.UseObject, usually opening the character's paperdoll.

<a name="uo-useotherpaperdollscroll-parameters"></a>
### Parameters

- `objID` — Serial/ID object: int, numeric/hex string or set alias, for example "lasttarget". This is not a graphic/type. Check the loaded object before taking action.

<a name="uo-useotherpaperdollscroll-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-useotherpaperdollscroll-behavior"></a>
### Behavior

- ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to open.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-useotherpaperdollscroll-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-useotherpaperdollscroll-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseOtherPaperdollScroll");
UO.UseOtherPaperdollScroll(UO.GetSerial("lasttarget"));
```

<a name="uo-useotherpaperdollscroll-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Uses the specified serial via bridge.UseObject, usually opening the character's paperdoll.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useotherpaperdollscroll-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ObjID refers to the character, not the ID scroll button. The call does not read the paperdoll structure and does not wait for it to open.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useotherpaperdollscroll-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useotherpaperdollscroll-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-useotherpaperdollscroll-uouseotherpaperdollscrollobjid--uouseotherpaperdollscrollany"></a>
#### `UO.UseOtherPaperdollScroll(objID)` — `UO.UseOtherPaperdollScroll(Any)`

**Parameters:** `objID` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-e26a29101106942c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[Українська](UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [Русский](RU-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [English](EN-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [Français](FR-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [Italiano](IT-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [Español](ES-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [日本語](JA-UO-Topic-character-Part-5#uo-useselfpaperdollscroll) · [한국어](KO-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

<a name="uo-useselfpaperdollscroll-c-signatures"></a>
### C# signatures

```csharp
void UO.UseSelfPaperdollScroll();
```

Uses the current character, usually opening a paperdoll.

<a name="uo-useselfpaperdollscroll-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-useselfpaperdollscroll-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-useselfpaperdollscroll-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or clicking of the paperdoll element; this is a normal UseObject request for self.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="uo-useselfpaperdollscroll-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-useselfpaperdollscroll-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UseSelfPaperdollScroll");
UO.UseSelfPaperdollScroll();
```

<a name="uo-useselfpaperdollscroll-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Uses the current character, usually opening a paperdoll.

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="uo-useselfpaperdollscroll-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility calls bridge.UseObject(bridge.Self). There is no separate reading or clicking of the paperdoll element; this is a normal UseObject request for self.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useselfpaperdollscroll-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useselfpaperdollscroll-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-useselfpaperdollscroll-uouseselfpaperdollscroll--uouseselfpaperdollscroll"></a>
#### `UO.UseSelfPaperdollScroll()` — `UO.UseSelfPaperdollScroll()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#helper-2ac8d003e9261d3a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-wearitem"></a>
## UO.WearItem

[Українська](UO-Topic-character-Part-5#uo-wearitem) · [Русский](RU-UO-Topic-character-Part-5#uo-wearitem) · [English](EN-UO-Topic-character-Part-5#uo-wearitem) · [Deutsch](DE-UO-Topic-character-Part-5#uo-wearitem) · [Français](FR-UO-Topic-character-Part-5#uo-wearitem) · [Italiano](IT-UO-Topic-character-Part-5#uo-wearitem) · [Español](ES-UO-Topic-character-Part-5#uo-wearitem) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-wearitem) · [日本語](JA-UO-Topic-character-Part-5#uo-wearitem) · [한국어](KO-UO-Topic-character-Part-5#uo-wearitem)

<a name="uo-wearitem-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.WearItem(object? layer, object? objID);
```

Equips the selected item to your character's number layer.

<a name="uo-wearitem-parameters"></a>
### Parameters

- `layer` - Layer number, for example 1 - right hand, 2 - left. Equip and Unequip also accept a layer name, such as "Rhand". WearItem uses a number layer. The layer must match the wearable layer of the item; it is not graphic and not ID.
- `objID` - ID of the specific thing loaded: integer, hex string, "lasttarget" or name AddObject. This is not type. The example with 0x0F5E first looks for the sword of this graphic and gets it ID.

<a name="uo-wearitem-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-wearitem-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- [UO.EquipItems](EN-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](EN-UO-Topic-character-Part-5#uo-unequipitems) · [UO.DressSpeed](EN-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](EN-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Topic-character-Part-4#uo-objatlayerex)

<a name="uo-wearitem-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-wearitem-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + Convert.ToString(UO.WearItem(1, item)));
```

<a name="uo-wearitem-1-wearitem---one-selected-item-or-layer---direct-script"></a>
#### 1. WearItem - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.WearItem(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-wearitem-2-wearitem---two-items-and-saved-id---script-function"></a>
#### 2. WearItem - Two items and saved ID - script function

**Parameters and execution flow:**

- To equip, 0x0F5E is an example of a sword, 0x1B76 is an example of a shield. FindType looks for them among the loaded items of the backpack, ASC converts the returned hex-ID. For removal, the own current layers are read. If the required item is not available, the script ends. The array stores two ID; Each item is transferred entirely.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.WearItem(1, first);
    var secondOk = UO.WearItem(2, second);
    return firstOk != 0 && secondOk != 0;
    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-wearitem-3-wearitem---full-function-with-limited-wait---script-class"></a>
#### 3. WearItem - Full function with limited wait - script class

**Parameters and execution flow:**

- ChangeAndConfirm executes the command once. Then checks the actual state up to 20 times with a pause of 100 ms. 1 - the check saw the expected state, 0 - failure or expired wait. This is the result of our helper, not a new built-in command. Calling the operation itself may also take time.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.WearItem(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-wearitem-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-wearitem-uowearitemlayer-objid--uowearitemanyany"></a>
#### `UO.WearItem(layer, objID)` — `UO.WearItem(Any,Any)`

**Parameters:** `layer` (Any), `objID` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a3af1f402d37b20e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "wearitem": return new InjectionValue(bridge.Equip(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-weight"></a>
## UO.Weight

[Українська](UO-Topic-character-Part-5#uo-weight) · [Русский](RU-UO-Topic-character-Part-5#uo-weight) · [English](EN-UO-Topic-character-Part-5#uo-weight) · [Deutsch](DE-UO-Topic-character-Part-5#uo-weight) · [Français](FR-UO-Topic-character-Part-5#uo-weight) · [Italiano](IT-UO-Topic-character-Part-5#uo-weight) · [Español](ES-UO-Topic-character-Part-5#uo-weight) · [繁體中文](ZH-TW-UO-Topic-character-Part-5#uo-weight) · [日本語](JA-UO-Topic-character-Part-5#uo-weight) · [한국어](KO-UO-Topic-character-Part-5#uo-weight)

<a name="uo-weight-c-signatures"></a>
### C# signatures

```csharp
int UO.Weight();
```

Reads your character's status counter: current weight in stones.

<a name="uo-weight-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-weight-return-value"></a>
### Return value

int — current weight in stones, 0..65535 in the client model. 0 can be a real value, no data, or a missing/destroyed Player. This is quantity, not bool, ID or type: 1 means one unit, not success. The command does not iterate over objects and does not return an array.

<a name="uo-weight-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.Weight if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Weight reads the total weight reported by the server, in stones. What weights of the body, equipment and enclosed bags are included in the amount are determined by the rules of the shard. The team does not walk through containers, add up item weights, or update closed bags. This is not the Weight property of an individual item, nor is it the number of items.
- CharacterStatus checks the required body before updating. Weight is in its own extended status, slots are with type 3, Luck - with type 4, server slots WeightMax - with type 5. A compact/old package without an optional counter leaves its previous cache. The new Player starts from scratch; the call does not prove receipt of a fresh status.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.

<a name="uo-weight-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-weight-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Weight();
UO.Print("Weight: " + Convert.ToString(result));
```

<a name="uo-weight-1-display-saved-counter---direct-script"></a>
#### 1. Display saved counter - direct script

**Parameters and execution flow:**

- value stores one no-argument call to its own character; Convert.ToString formats the number for the log without changing its meaning.

```csharp
var value = UO.Weight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="uo-weight-2-observe-change---script-function"></a>
#### 2. Observe Change - Script Function

**Parameters and execution flow:**

- UO.Wait(500) separates before and after by 500 milliseconds. difference can be positive, zero or negative; Interim updates and character changes may be skipped. Pause is an example.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Weight();
    await Delay(500);
    var after = UO.Weight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-weight-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- CanCarry(extra) gets extra weight in stones; 10 is an example, not the number of stacks. Rejects negative extra, no Player, or maximum <= 0, reads the current weight and limit, then returns bool: true or false by extra <= maximum - current. Subtraction avoids current + extra overflow. When overloaded, the result is false even for extra=0. This is a local assessment, not a server resolution; reads are not atomic, and the zero weight may be unknown.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-weight-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-weight-uoweight--uoweight"></a>
#### `UO.Weight()` — `UO.Weight()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-6e37075a9fed271e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](EN-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "weight": return new InjectionValue(bridge.Weight);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
