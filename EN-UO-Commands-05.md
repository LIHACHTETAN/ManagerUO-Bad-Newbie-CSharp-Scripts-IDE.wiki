# UO commands 5

<a name="entry-api-uo-dir"></a>

<a name="entry-api-uo-dir-uodir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="entry-api-uo-dir-uo-dir-c-signatures"></a>
<a name="entry-api-uo-dir-c-signatures"></a>
### C# signatures

```csharp
int UO.Dir();
```

Reads the character direction from the client model.

<a name="entry-api-uo-dir-uo-dir-parameters"></a>
<a name="entry-api-uo-dir-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-dir-uo-dir-return-value"></a>
<a name="entry-api-uo-dir-return-value"></a>
### Return value

int — mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. For unknown mobile, 0 is returned, which also means north.

<a name="entry-api-uo-dir-uo-dir-behavior"></a>
<a name="entry-api-uo-dir-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dir-uo-dir-standalone-c-scripts"></a>
<a name="entry-api-uo-dir-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dir-uo-dir-simple-example"></a>
<a name="entry-api-uo-dir-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="entry-api-uo-dir-uo-dir-1-display-the-current-value-of-your-character---direct-script"></a>
<a name="entry-api-uo-dir-1-display-the-current-value-of-your-character---direct-script"></a>
#### 1. Display the current value of your character - direct script

**Parameters and execution flow:**

- A call without arguments refers to self. The character's direction is stored in value.
- Convert.ToString converts the number to be output and does not change the meaning of the result.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="entry-api-uo-dir-uo-dir-2-use-value-in-application-validation---script-function"></a>
<a name="entry-api-uo-dir-2-use-value-in-application-validation---script-function"></a>
#### 2. Use Value in Application Validation - Script Function

**Parameters and execution flow:**

- The value is read once without any arguments. The character's direction is used in the calculation or condition shown.
- Numerical thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Dir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dir-uo-dir-3-watch-change-in-one-second---script-class"></a>
<a name="entry-api-uo-dir-3-watch-change-in-one-second---script-class"></a>
#### 3. Watch change in one second - script class

**Parameters and execution flow:**

- Both calls without an argument read their current value. UO.Wait(1000) gives a pause in milliseconds between shots.
- Change compared: character direction. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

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
        var before = UO.Dir();
        await Delay(1000);
        var after = UO.Dir();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dir-uo-dir-command-implementation"></a>
<a name="entry-api-uo-dir-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dir-uo-dir-uodir--uodir"></a>
<a name="entry-api-uo-dir-uodir--uodir"></a>
#### `UO.Dir()` — `UO.Dir()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Dir]`](EN-Runtime-Helpers-3#helper-313e2091bc968b14).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](EN-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-dir-uo-direction"></a>


<a name="entry-api-uo-direction"></a>

<a name="entry-api-uo-direction-uodirection"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="entry-api-uo-direction-uo-direction-c-signatures"></a>
<a name="entry-api-uo-direction-c-signatures"></a>
### C# signatures

```csharp
int UO.Direction();
```

Reads the character direction from the client model.

<a name="entry-api-uo-direction-uo-direction-parameters"></a>
<a name="entry-api-uo-direction-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-direction-uo-direction-return-value"></a>
<a name="entry-api-uo-direction-return-value"></a>
### Return value

int — mobile direction without running bit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. For unknown mobile, 0 is returned, which also means north.

<a name="entry-api-uo-direction-uo-direction-behavior"></a>
<a name="entry-api-uo-direction-behavior"></a>
### Behavior

- Already received local data is read. The request does not open status and does not force the server to send an update. After death, map transition, or object deletion, the values ​​may change between two calls.
- C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-direction-uo-direction-standalone-c-scripts"></a>
<a name="entry-api-uo-direction-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-direction-uo-direction-simple-example"></a>
<a name="entry-api-uo-direction-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="entry-api-uo-direction-uo-direction-1-display-the-current-value-of-your-character---direct-script"></a>
<a name="entry-api-uo-direction-1-display-the-current-value-of-your-character---direct-script"></a>
#### 1. Display the current value of your character - direct script

**Parameters and execution flow:**

- A call without arguments refers to self. The character's direction is stored in value.
- Convert.ToString converts the number to be output and does not change the meaning of the result.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="entry-api-uo-direction-uo-direction-2-use-value-in-application-validation---script-function"></a>
<a name="entry-api-uo-direction-2-use-value-in-application-validation---script-function"></a>
#### 2. Use Value in Application Validation - Script Function

**Parameters and execution flow:**

- The value is read once without any arguments. The character's direction is used in the calculation or condition shown.
- Numerical thresholds are examples of script conditions and not new client limits. The field stores the server units and restrictions described above.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-direction-uo-direction-3-watch-change-in-one-second---script-class"></a>
<a name="entry-api-uo-direction-3-watch-change-in-one-second---script-class"></a>
#### 3. Watch change in one second - script class

**Parameters and execution flow:**

- Both calls without an argument read their current value. UO.Wait(1000) gives a pause in milliseconds between shots.
- Change compared: character direction. An example does not change anything in the world and does not wait endlessly. Events within this second may be missed.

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
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-direction-uo-direction-command-implementation"></a>
<a name="entry-api-uo-direction-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-direction-uo-direction-uodirection--uodirection"></a>
<a name="entry-api-uo-direction-uodirection--uodirection"></a>
#### `UO.Direction()` — `UO.Direction()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Direction]`](EN-Runtime-Helpers-2#helper-28f4310893d7bccc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDir`](EN-Runtime-Helpers-B#helper-b88c5366091aa999): `bridge.GetDir(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](EN-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetDir(bridge.Self)
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---


<a name="entry-api-uo-disarm"></a>

[Українська](UO-Commands-06#entry-api-uo-disarm) · [Русский](RU-UO-Commands-06#entry-api-uo-disarm) · [English](EN-UO-Commands-05#entry-api-uo-disarm) · [Deutsch](DE-UO-Commands-05#entry-api-uo-disarm) · [Français](FR-UO-Commands-05#entry-api-uo-disarm) · [Italiano](IT-UO-Commands-05#entry-api-uo-disarm) · [Español](ES-UO-Commands-05#entry-api-uo-disarm) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-disarm) · [日本語](JA-UO-Commands-05#entry-api-uo-disarm) · [한국어](KO-UO-Commands-05#entry-api-uo-disarm)

<a name="entry-api-uo-disarm-uodisarm"></a>
## UO.Disarm

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-disarm-c-signatures"></a>
### C# signatures

```csharp
int UO.Disarm();
```

Removes weapons and shields from hands: layers 1 and 2. Does not affect clothing.

<a name="entry-api-uo-disarm-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-disarm-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-disarm-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- For an array, 1 means that all listed operations are accepted; in case of any refusal, 0 is returned. The remaining elements are still processed, there is no rollback. An empty array produces 1 with no action. Disarm/Undress give 1 also when the required layers are already empty; partial failure gives 0.
- [UO.EquipItems](EN-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](EN-UO-Commands-23#entry-api-uo-unequipitems) · [UO.DressSpeed](EN-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](EN-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-disarm-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-disarm-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Disarm();
UO.Print("Disarm: " + Convert.ToString(result));
```

<a name="entry-api-uo-disarm-1-disarm---one-selected-item-or-layer---direct-script"></a>
#### 1. Disarm - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
return UO.Disarm();
```

<a name="entry-api-uo-disarm-2-disarm---two-items-and-saved-id---script-function"></a>
#### 2. Disarm - Two items and saved ID - script function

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
    return UO.Disarm();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-disarm-3-disarm---full-function-with-limited-wait---script-class"></a>
#### 3. Disarm - Full function with limited wait - script class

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
        if (!(Truth(UO.Disarm())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(1) + 1)];
        layers[0] = 1;
        layers[1] = 2;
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
<a name="entry-api-uo-disarm-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-disarm-uodisarm--uodisarm"></a>
#### `UO.Disarm()` — `UO.Disarm()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Disarm`](EN-Runtime-Helpers-B#helper-b6fdeabdeb9dfb7a).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](EN-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(weaponLayers, "Weapons disarmed.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Disarm()

            => Unequip(weaponLayers, "Weapons disarmed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dist"></a>

[Українська](UO-Commands-06#entry-api-uo-dist) · [Русский](RU-UO-Commands-06#entry-api-uo-dist) · [English](EN-UO-Commands-05#entry-api-uo-dist) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dist) · [Français](FR-UO-Commands-05#entry-api-uo-dist) · [Italiano](IT-UO-Commands-05#entry-api-uo-dist) · [Español](ES-UO-Commands-05#entry-api-uo-dist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-dist) · [日本語](JA-UO-Commands-05#entry-api-uo-dist) · [한국어](KO-UO-Commands-05#entry-api-uo-dist)

<a name="entry-api-uo-dist-uodist"></a>
## UO.Dist

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dist-c-signatures"></a>
### C# signatures

```csharp
int UO.Dist(object? xfrom, object? yfrom, object? xto, object? yto);
```

Calculates the distance in cells between two world points: the greatest of the absolute differences between X and Y.

<a name="entry-api-uo-dist-parameters"></a>
### Parameters

- `xfrom` — X coordinate of the starting point.
- `yfrom` — Y coordinate of the starting point.
- `xto` — X coordinate of destination.
- `yto` — Y coordinate of destination.

<a name="entry-api-uo-dist-return-value"></a>
### Return value

int — distance in cells, non-negative for valid coordinates. 0 means the same XY, 1 - one cell. This is a quantity, not a sign of success. A separate comparison distance <= 2 returns bool true or false; the distance itself remains int.

<a name="entry-api-uo-dist-behavior"></a>
### Behavior

- Calculate coordinates only: no batches, no waiting, no map loading, no obstacle checking, no Z, no world map. The team does not search for a passable route and does not guarantee the achievement of the goal. The points must belong to the same coordinate system; avoiding obstacles can lengthen the path.
- All four parameters are needed. Send world coordinates int in the documented range 0..65535. object? in the signature indicates a universal adapter, not the item's ID. These commands do not have default values, coordinates inside the chest, fifth Z and overload with one object.
- Formula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). When you rearrange the points, the result is the same. This is not the Euclidean distance, not the sum of the differences, and not the number of steps when going around an obstacle.

<a name="entry-api-uo-dist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Dist(100, 100, 103, 104);
UO.Print("Dist: " + Convert.ToString(result));
```

<a name="entry-api-uo-dist-1-direct-calculation---direct-script"></a>
#### 1. Direct calculation - direct script

**Parameters and execution flow:**

- From (100,100) to (103,104): the absolute differences are 3 and 4, with a maximum of 4. Main returns int 4.
- int — distance in cells, non-negative for valid coordinates. 0 means the same XY, 1 - one cell. This is a quantity, not a sign of success. A separate comparison distance <= 2 returns bool true or false; the distance itself remains int.
- Formula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). When you rearrange the points, the result is the same. This is not the Euclidean distance, not the sum of the differences, and not the number of steps when going around an obstacle.

```csharp
return UO.Dist(100,100,103,104);
```

<a name="entry-api-uo-dist-2-correctly-checking-the-result-is-a-function-of-the-script"></a>
#### 2. Correctly checking the result is a function of the script

**Parameters and execution flow:**

- From (100,100) to (101,99) the distance is 1. A separate comparison of distance<=2 gives true=1. Main returns "1:1": the first unit is the distance, the second is the logical result of the comparison.
- int — distance in cells, non-negative for valid coordinates. 0 means the same XY, 1 - one cell. This is a quantity, not a sign of success. A separate comparison distance <= 2 returns bool true or false; the distance itself remains int.
- Formula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). When you rearrange the points, the result is the same. This is not the Euclidean distance, not the sum of the differences, and not the number of steps when going around an obstacle.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

<a name="entry-api-uo-dist-3-full-script-parsing---script-class"></a>
#### 3. Full script parsing - script class

**Parameters and execution flow:**

- UO.Dist returns 4. RebuildTileDistance calculates the differences via Abs, compares them and returns the larger one, so does 4. Main returns "4:4". The assistant is fully shown in the example and is not another engine command.
- int — distance in cells, non-negative for valid coordinates. 0 means the same XY, 1 - one cell. This is a quantity, not a sign of success. A separate comparison distance <= 2 returns bool true or false; the distance itself remains int.
- Formula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). When you rearrange the points, the result is the same. This is not the Euclidean distance, not the sum of the differences, and not the number of steps when going around an obstacle.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dist-uodistxfrom-yfrom-xto-yto--uodistanyanyanyany"></a>
#### `UO.Dist(xfrom, yfrom, xto, yto)` — `UO.Dist(Any,Any,Any,Any)`

**Parameters:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-65b6dee44d64cb21).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](EN-Runtime-Helpers-8#helper-8ed60f2ac11541bb): `GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](EN-Runtime-Helpers-4#helper-49a0c99032e6375c): `bridge.GetDistance(Arg(0))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dist": return new InjectionValue(arguments.Length >= 4

                    ? GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))

                    : bridge.GetDistance(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drag"></a>

[Українська](UO-Commands-06#entry-api-uo-drag) · [Русский](RU-UO-Commands-06#entry-api-uo-drag) · [English](EN-UO-Commands-05#entry-api-uo-drag) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drag) · [Français](FR-UO-Commands-05#entry-api-uo-drag) · [Italiano](IT-UO-Commands-05#entry-api-uo-drag) · [Español](ES-UO-Commands-05#entry-api-uo-drag) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drag) · [日本語](JA-UO-Commands-05#entry-api-uo-drag) · [한국어](KO-UO-Commands-05#entry-api-uo-drag)

<a name="entry-api-uo-drag-uodrag"></a>
## UO.Drag

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-drag-c-signatures"></a>
### C# signatures

```csharp
int UO.Drag(object? id);
int UO.Drag(object? id, object? amount);
int UO.Drag(object? id, object? amount, object? timeout);
void UO.Drag(object? fromX, object? fromY, object? toX, object? toY);
```

Raises a specific item to the cursor; a separate four-argument form drags the mouse in a Windows window.

<a name="entry-api-uo-drag-parameters"></a>
### Parameters

- `id` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `amount` — Number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. If absent, equals 0.
- `timeout` - Optional third argument: wait for the observed Picking until the specified number of milliseconds; default is 0. A negative value is equivalent to 0.
- `fromX` — Four int form only: the initial X of the mouse in client window pixels.
- `fromY` — Initial mouse Y in client window pixels.
- `toX` — The ending X of the mouse in pixels.
- `toY` — The ending Y of the mouse in pixels.

<a name="entry-api-uo-drag-return-value"></a>
### Return value

With 1..3 int arguments: 1 — the lift request was accepted by the client (with timeout>0 a busy cursor was also observed); 0 — lift rejected or timeout expired. If four arguments are null: there is no return value. This is not a ID item.

<a name="entry-api-uo-drag-behavior"></a>
### Behavior

- For game transfer, the preferred form is id[,amount[,timeout]] followed by DropItem or a single MoveItem.
- The fromX/fromY/toX/toY form uses Windows mouse events: move, press, move, release. It has no server confirmation and depends on the actual content/focus of the window.
- A busy cursor does not equal a successful transfer to the destination. Capture and release are separate actions.

<a name="entry-api-uo-drag-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-drag-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="entry-api-uo-drag-1-pick-up-the-entire-stack-and-put-it-in-your-backpack---direct-script"></a>
#### 1. Pick up the entire stack and put it in your backpack - direct script

**Parameters and execution flow:**

- loot - serial via AddObject. amount=0 means the entire stack; -1/-1 sets the automatic place in the gump.
- DropItem finishes capturing the same runtime. One means the request was sent, not the server's confirmation.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-2-take-part-of-stack-with-limited-wait---script-function"></a>
#### 2. Take part of stack with limited wait - script function

**Parameters and execution flow:**

- amount=10 — up to ten units of one stack; timeout=500 ms.
- 44/55 - coordinates inside the backpack, not the map. If the item cannot be taken, DropItem is not called.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drag-3-check-busy-hands-before-grip---script-class"></a>
#### 3. Check busy hands before grip - script class

**Parameters and execution flow:**

- One Drag argument means the entire stack and timeout=0.
- Picking checks the client's shared cursor. Do not run two independent migrations at the same time.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-drag-4-four-mouse-coordinates---direct-script"></a>
#### 4. Four mouse coordinates - direct script

**Parameters and execution flow:**

- These are the window pixels: start (100,120), end (260,180). There is no serial, amount or timeout here.
- Use only when the desired elements are in these places; For items, serial addressing is more reliable.

```csharp
UO.Drag(100, 120, 260, 180);
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drag-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-drag-uodragid--uodragany"></a>
#### `UO.Drag(id)` — `UO.Drag(Any)`

**Parameters:** `id` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](EN-Runtime-Helpers-0#helper-0022a330bcac4c5c).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](EN-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount--uodraganyany"></a>
#### `UO.Drag(id, amount)` — `UO.Drag(Any,Any)`

**Parameters:** `id` (Any), `amount` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](EN-Runtime-Helpers-5#helper-550a8aec63d29d04).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](EN-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a name="entry-api-uo-drag-uodragid-amount-timeout--uodraganyanyany"></a>
#### `UO.Drag(id, amount, timeout)` — `UO.Drag(Any,Any,Any)`

**Parameters:** `id` (Any), `amount` (Any), `timeout` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](EN-Runtime-Helpers-F#helper-f319dd5066d7e4f9).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](EN-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](EN-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```

<a name="entry-api-uo-drag-uodragfromx-fromy-tox-toy--uodragintegerintegerintegerinteger"></a>
#### `UO.Drag(fromX, fromY, toX, toY)` — `UO.Drag(Integer,Integer,Integer,Integer)`

**Parameters:** `fromX` (Integer), `fromY` (Integer), `toX` (Integer), `toY` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](EN-Runtime-Helpers-1#helper-17fa6cdb215a19e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](EN-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dragitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dragitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dragitem) · [English](EN-UO-Commands-05#entry-api-uo-dragitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dragitem) · [Français](FR-UO-Commands-05#entry-api-uo-dragitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dragitem) · [Español](ES-UO-Commands-05#entry-api-uo-dragitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dragitem) · [日本語](JA-UO-Commands-05#entry-api-uo-dragitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dragitem)

<a name="entry-api-uo-dragitem-uodragitem"></a>
## UO.DragItem

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dragitem-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DragItem(object? objID, object? count);
```

Picks up a specific item and remembers it for DropItem this runtime.

<a name="entry-api-uo-dragitem-parameters"></a>
### Parameters

- `objID` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `count` — Number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove.

<a name="entry-api-uo-dragitem-return-value"></a>
### Return value

int 1 — the client accepted the rise; 0 - item not found or PickUp refused. Compatibility metadata object? does not mean an arbitrary result type. This is not serial.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-dragitem-behavior"></a>
### Behavior

- Both arguments are required. There is no built-in waiting for confirmation; the Drag(id,amount,timeout) form adds a wait for local Picking.
- After a successful capture, complete action DropItem. An item manually picked up by the mouse does not set the DragItem memory of this runtime.

<a name="entry-api-uo-dragitem-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dragitem-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dragitem-1-raise-the-entire-stack---direct-script"></a>
#### 1. Raise the entire stack - direct script

**Parameters and execution flow:**

- ObjID=loot via AddObject, Count=0 is the entire stack.
- The second team drops the same picked up item.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-2-raise-five-units---script-function"></a>
#### 2. Raise five units - script function

**Parameters and execution flow:**

- Replace ObjID with your serial. Count=5 refers to the units of one stack.
- The location 44/55 is inside the backpack gump.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dragitem-3-show-failed-capture---script-class"></a>
#### 3. Show Failed Capture - Script Class

**Parameters and execution flow:**

- picked — int 1/0.
- Don't call DropItem after a failed capture: the cursor may belong to another activity.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dragitem-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dragitem-uodragitemobjid-count--uodragitemanyany"></a>
#### `UO.DragItem(objID, count)` — `UO.DragItem(Any,Any)`

**Parameters:** `objID` (Any), `count` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-302da9162eb9d8ad).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](EN-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dress"></a>

[Українська](UO-Commands-06#entry-api-uo-dress) · [Русский](RU-UO-Commands-06#entry-api-uo-dress) · [English](EN-UO-Commands-05#entry-api-uo-dress) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dress) · [Français](FR-UO-Commands-05#entry-api-uo-dress) · [Italiano](IT-UO-Commands-05#entry-api-uo-dress) · [Español](ES-UO-Commands-05#entry-api-uo-dress) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dress) · [日本語](JA-UO-Commands-05#entry-api-uo-dress) · [한국어](KO-UO-Commands-05#entry-api-uo-dress)

<a name="entry-api-uo-dress-uodress"></a>
## UO.Dress

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dress-c-signatures"></a>
### C# signatures

```csharp
void UO.Dress(object? name);
```

Restores a previously saved named clothing set.

<a name="entry-api-uo-dress-parameters"></a>
### Parameters

- `name` — String name of the set, such as "travel" or "battle". Names are case insensitive. Clothing and weapon sets are kept separately: the same name is allowed in both. This is not a ID thing or a filename. Only SetDress allows the absence of a name: then a separate set is recorded for DressSavedSet/EquipDressSet.

<a name="entry-api-uo-dress-return-value"></a>
### Return value

void - no value. Call on a separate line; do not assign the result or compare it to true. Saving and deleting changes the entry, not the equipment.

<a name="entry-api-uo-dress-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- An exact match between the current and saved ID is skipped, without being used/raised again. A missing item is not replaced by a similar type. The failure of one operation does not cancel successful ones and does not interfere with the attempts of others; There is no automatic rollback. Need connection and loaded stuff. When removed, a real backpack is used.
- UO.Set("equipfordress", 0) selects the request to use the item (initial mode); non-zero value - pickup/equip. The desired wearable layer is checked in both modes. An item already worn cannot be switched by repeated use. DressSpeed is valid after the accepted request, withdrawal additionally respects DropDelay.
- Dress and Arm return void even on failure. The message that requests have been accepted does not mean confirmation by the server. For continuation dependent on donning, check actual layers with limited expectation.
- [UO.SetDress](EN-UO-Commands-21#entry-api-uo-setdress) · [UO.Dress](EN-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](EN-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](EN-UO-Commands-21#entry-api-uo-setarm) · [UO.Arm](EN-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](EN-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dress-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dress-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Dress");
UO.Dress("travel");
```

<a name="entry-api-uo-dress-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- The required set must be saved earlier in the same runtime state. Don't call SetDress/SetArm just before each restore: this will overwrite the target with the current items.

```csharp
UO.Dress("travel");
```

<a name="entry-api-uo-dress-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- A non-zero equipfordress selects pickup/equip; 350 — milliseconds DressSpeed. These settings remain at runtime after the example. Removal and donning is decided by the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

<a name="entry-api-uo-dress-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- lasttarget — ID things that should be included in a previously saved set. The control layer 3 means shoes, 1 means right hand. AwaitSlot makes up to 20 checks with a 100 ms pause and does not repeat the command. This confirms only the selected item, not the entire set.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dress-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dress-uodressname--uodressstring"></a>
#### `UO.Dress(name)` — `UO.Dress(String)`

**Parameters:** `name` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Dress`](EN-Runtime-Helpers-B#helper-b3be775c9379309e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Dress(string name)

            => Equip(name, dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dresssavedset"></a>

[Українська](UO-Commands-06#entry-api-uo-dresssavedset) · [Русский](RU-UO-Commands-06#entry-api-uo-dresssavedset) · [English](EN-UO-Commands-05#entry-api-uo-dresssavedset) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [Français](FR-UO-Commands-05#entry-api-uo-dresssavedset) · [Italiano](IT-UO-Commands-05#entry-api-uo-dresssavedset) · [Español](ES-UO-Commands-05#entry-api-uo-dresssavedset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dresssavedset) · [日本語](JA-UO-Commands-06#entry-api-uo-dresssavedset) · [한국어](KO-UO-Commands-05#entry-api-uo-dresssavedset)

<a name="entry-api-uo-dresssavedset-uodresssavedset"></a>
## UO.DressSavedSet

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dresssavedset-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DressSavedSet();
```

Restores a set of clothes saved by calling UO.SetDress() without a name.

<a name="entry-api-uo-dresssavedset-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-dresssavedset-return-value"></a>
### Return value

In fact, Numeric flag int: 1 (condition met) - all necessary requests are locally accepted or the necessary layers have already matched; 0 (condition not met) - no dialing, no connection, or at least one request was rejected. Registration object? allows this int. This is not ID, the number of items worn, or server confirmation.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-dresssavedset-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- An exact match between the current and saved ID is skipped, without being used/raised again. A missing item is not replaced by a similar type. The failure of one operation does not cancel successful ones and does not interfere with the attempts of others; There is no automatic rollback. Need connection and loaded stuff. When removed, a real backpack is used.
- UO.Set("equipfordress", 0) selects the request to use the item (initial mode); non-zero value - pickup/equip. The desired wearable layer is checked in both modes. An item already worn cannot be switched by repeated use. DressSpeed is valid after the accepted request, withdrawal additionally respects DropDelay.
- Dress and Arm return null even on failure. The message that requests have been accepted does not mean confirmation by the server. For continuation dependent on donning, check actual layers with limited expectation.
- [UO.SetDress](EN-UO-Commands-21#entry-api-uo-setdress) · [UO.Dress](EN-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](EN-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](EN-UO-Commands-21#entry-api-uo-setarm) · [UO.Arm](EN-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](EN-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dresssavedset-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dresssavedset-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DressSavedSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dresssavedset-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- The required set must be saved earlier in the same runtime state. Don't call SetDress/SetArm just before each restore: this will overwrite the target with the current items.

```csharp
return UO.DressSavedSet();
```

<a name="entry-api-uo-dresssavedset-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- A non-zero equipfordress selects pickup/equip; 350 — milliseconds DressSpeed. These settings remain at runtime after the example. Removal and donning is decided by the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.DressSavedSet();
    return null;
}
```

<a name="entry-api-uo-dresssavedset-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- lasttarget — ID things that should be included in a previously saved set. The control layer 3 means shoes, 1 means right hand. AwaitSlot makes up to 20 checks with a 100 ms pause and does not repeat the command. This confirms only the selected item, not the entire set.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dresssavedset-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dresssavedset-uodresssavedset--uodresssavedset"></a>
#### `UO.DressSavedSet()` — `UO.DressSavedSet()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-574baa3a98f5d093).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dressspeed"></a>

[Українська](UO-Commands-06#entry-api-uo-dressspeed) · [Русский](RU-UO-Commands-06#entry-api-uo-dressspeed) · [English](EN-UO-Commands-05#entry-api-uo-dressspeed) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dressspeed) · [Français](FR-UO-Commands-05#entry-api-uo-dressspeed) · [Italiano](IT-UO-Commands-05#entry-api-uo-dressspeed) · [Español](ES-UO-Commands-05#entry-api-uo-dressspeed) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dressspeed) · [日本語](JA-UO-Commands-06#entry-api-uo-dressspeed) · [한국어](KO-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-dressspeed-uodressspeed"></a>
## UO.DressSpeed

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dressspeed-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DressSpeed();
dynamic UO.DressSpeed(object? value);
```

Reads or sets the pause between dressing/undressing operations in the current runtime. Helps to avoid sending a series of actions too quickly for server rules.

<a name="entry-api-uo-dressspeed-parameters"></a>
### Parameters

- `value` - Optional milliseconds. Without argument - reading; with argument the value is limited to 10..10000. The initial value of runtime can be 0 if the delay has not yet been specified; You cannot write 0 using this command.

<a name="entry-api-uo-dressspeed-return-value"></a>
### Return value

No argument: int, current milliseconds. With argument: null, there is no return value; then read UO.DressSpeed() separately. This is not bool.

<a name="entry-api-uo-dressspeed-behavior"></a>
### Behavior

- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- [UO.EquipItems](EN-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](EN-UO-Commands-23#entry-api-uo-unequipitems) · [UO.DressSpeed](EN-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](EN-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-dressspeed-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dressspeed-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DressSpeed();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dressspeed-1-dressspeed---1---direct-script"></a>
#### 1. DressSpeed - 1 - direct script

**Parameters and execution flow:**

- Read the current pause and select the minimum for the next set; 0 means a delay that has not yet been specified.

```csharp
var delay = UO.DressSpeed();
if (Truth(delay < 350))
{
    UO.DressSpeed(350);
}
return UO.DressSpeed();

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dressspeed-2-dressspeed--2--script-function"></a>
#### 2. DressSpeed — 2 — script function

**Parameters and execution flow:**

- Set 350 ms and check the stored value separately. You cannot assign the result of a setter to a variable: setter returns Unit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DressSpeed(350);
    return UO.DressSpeed();
    return null;
}
```

<a name="entry-api-uo-dressspeed-3-dressspeed---3---scenario-class"></a>
#### 3. DressSpeed - 3 - scenario class

**Parameters and execution flow:**

- ConfigureDressDelay accepts the script setting. 15000 is limited to 10000 ms; The assistant returns the actual saved milliseconds.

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
        return ConfigureDressDelay(15000);
        return null;
    }

    dynamic ConfigureDressDelay(dynamic requested)
    {
        UO.DressSpeed(requested);
        return UO.DressSpeed();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dressspeed-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dressspeed-uodressspeed--uodressspeed"></a>
#### `UO.DressSpeed()` — `UO.DressSpeed()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](EN-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<a name="entry-api-uo-dressspeed-uodressspeedvalue--uodressspeedany"></a>
#### `UO.DressSpeed(value)` — `UO.DressSpeed(Any)`

**Parameters:** `value` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-1#helper-1a961101dc47b0c6).
- [`InjectionScript.Runtime.InjectionApiUO.SetDressSpeed`](EN-Runtime-Helpers-C#helper-c1620738aec3f638): `SetDressSpeed(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dressspeed":

                    if (arguments.Length > 0) { SetDressSpeed(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(state.DressSpeed);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drop"></a>

[Українська](UO-Commands-06#entry-api-uo-drop) · [Русский](RU-UO-Commands-06#entry-api-uo-drop) · [English](EN-UO-Commands-05#entry-api-uo-drop) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drop) · [Français](FR-UO-Commands-05#entry-api-uo-drop) · [Italiano](IT-UO-Commands-05#entry-api-uo-drop) · [Español](ES-UO-Commands-05#entry-api-uo-drop) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drop) · [日本語](JA-UO-Commands-06#entry-api-uo-drop) · [한국어](KO-UO-Commands-05#entry-api-uo-drop)

<a name="entry-api-uo-drop-uodrop"></a>
## UO.Drop

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-drop-c-signatures"></a>
### C# signatures

```csharp
int UO.Drop(object? @object);
int UO.Drop(object? @object, object? count);
int UO.Drop(object? @object, object? count, object? destination);
dynamic UO.Drop(object? objID, object? count, object? x, object? y, object? z);
```

Performs a complete transfer of the specified item, by default to the ground under the character.

<a name="entry-api-uo-drop-parameters"></a>
### Parameters

- `object` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `objID` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.
- `count` — Number of units inside one stack. 0 or a negative value means the entire stack; the positive is limited by the quantity available. It is NOT the number of stacks that limits MassMove. In short form without count is 0.
- `destination` - Only in the form with three arguments: Serial of the container or set name AddObject; backpack/self/my choose a backpack, receiving/catchbag - SetCatchBag, and without it a backpack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid when resolved to the correct container. ground or 0 explicitly selects land; -1—the same backpack selector. An unknown or unspecified name causes an error before the item is captured. Without a destination argument, the backpack is used.
- `x` - Only in five-argument form: world X destination on earth.
- `y` — World Y for five-argument form.
- `z` — World height for five-argument form.

<a name="entry-api-uo-drop-return-value"></a>
### Return value

int 1 — the full transfer request was accepted by the client; 0 - failed. The five-argument compatible form has a metadata object?, but actually also returns an int 1/0. This is not a reset of the previously taken DragItem: use DropItem for it.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-drop-behavior"></a>
### Behavior

- Forms with 1, 2, 3 and 5 arguments are registered. There is no form with four arguments.
- Drop(item) transfers the entire stack to the ground below it; Drop(item,count) specifies units; Drop(item,count,destination) allows the container.
- Drop(item,count,X,Y,Z) always means land. For a container with gump coordinates, use MoveItem.
- Lifting, DropCheckCoord and server check restrictions apply. The team does not wait for separate confirmation of delivery.

<a name="entry-api-uo-drop-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-drop-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="entry-api-uo-drop-1-the-whole-stack-is-under-your-feet---a-direct-script"></a>
#### 1. The whole stack is under your feet - a direct script

**Parameters and execution flow:**

- object=loot via AddObject, count=0 by default.
- Destination - the character's current point on the ground.

```csharp
var ok = UO.Drop("loot");
```

<a name="entry-api-uo-drop-2-five-units-in-a-backpack---script-function"></a>
#### 2. Five units in a backpack - script function

**Parameters and execution flow:**

- count=5 units of one stack; destination=backpack.
- The third argument here is a container, not X.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="entry-api-uo-drop-3-explicit-point-on-the-ground---scenario-class"></a>
#### 3. Explicit point on the ground - scenario class

**Parameters and execution flow:**

- Replace ObjID with your serial; Count=0 entire stack; X/Y/Z=1445/1690/0.
- For this shape, the third value is X. No pre-Drag is needed.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drop-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-drop-uodropobject--uodropany"></a>
#### `UO.Drop(object)` — `UO.Drop(Any)`

**Parameters:** `object` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count--uodropanyany"></a>
#### `UO.Drop(object, count)` — `UO.Drop(Any,Any)`

**Parameters:** `object` (Any), `count` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobject-count-destination--uodropanyanyany"></a>
#### `UO.Drop(object, count, destination)` — `UO.Drop(Any,Any,Any)`

**Parameters:** `object` (Any), `count` (Any), `destination` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="entry-api-uo-drop-uodropobjid-count-x-y-z--uodropanyanyanyanyany"></a>
#### `UO.Drop(objID, count, x, y, z)` — `UO.Drop(Any,Any,Any,Any,Any)`

**Parameters:** `objID` (Any), `count` (Any), `x` (Any), `y` (Any), `z` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-ab2cb9723154b58e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](EN-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropcheckcoord"></a>

[Українська](UO-Commands-06#entry-api-uo-dropcheckcoord) · [Русский](RU-UO-Commands-06#entry-api-uo-dropcheckcoord) · [English](EN-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Français](FR-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropcheckcoord) · [Español](ES-UO-Commands-05#entry-api-uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropcheckcoord) · [日本語](JA-UO-Commands-06#entry-api-uo-dropcheckcoord) · [한국어](KO-UO-Commands-05#entry-api-uo-dropcheckcoord)

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord"></a>
## UO.DropCheckCoord

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dropcheckcoord-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? value);
```

Reads or changes the coordinate range check when dropping items on the ground.

<a name="entry-api-uo-dropcheckcoord-parameters"></a>
### Parameters

- `value` — Optional value: 0 disables, nonzero int enables. Without an argument, the state is only read.

<a name="entry-api-uo-dropcheckcoord-return-value"></a>
### Return value

int 0/1 — current state after possible recording; both forms return a number.

<a name="entry-api-uo-dropcheckcoord-behavior"></a>
### Behavior

- MoveItemChecked when assigned to a ground and the flag is turned on, rejects the Chebyshev X/Y distance greater than 2 cells from the character. The check does not change the coordinates and does not check the server permission to transfer. Container assignments are not limited to this flag.

<a name="entry-api-uo-dropcheckcoord-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dropcheckcoord-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropcheckcoord-1-read-flag---direct-script"></a>
#### 1. Read flag - direct script

**Parameters and execution flow:**

- Read returns the current normalized setting.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-dropcheckcoord-2-enable-range-protection---script-function"></a>
#### 2. Enable range protection - script function

**Parameters and execution flow:**

- Ground transfers through MoveItemChecked are now limited to two squares.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="entry-api-uo-dropcheckcoord-3-restore-setting---script-class"></a>
#### 3. Restore Setting - Script Class

**Parameters and execution flow:**

- The original value is saved and restored explicitly.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropcheckcoord-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoord--uodropcheckcoord"></a>
#### `UO.DropCheckCoord()` — `UO.DropCheckCoord()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a name="entry-api-uo-dropcheckcoord-uodropcheckcoordvalue--uodropcheckcoordany"></a>
#### `UO.DropCheckCoord(value)` — `UO.DropCheckCoord(Any)`

**Parameters:** `value` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropdelay"></a>

[Українська](UO-Commands-06#entry-api-uo-dropdelay) · [Русский](RU-UO-Commands-06#entry-api-uo-dropdelay) · [English](EN-UO-Commands-05#entry-api-uo-dropdelay) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropdelay) · [Français](FR-UO-Commands-05#entry-api-uo-dropdelay) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropdelay) · [Español](ES-UO-Commands-05#entry-api-uo-dropdelay) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropdelay) · [日本語](JA-UO-Commands-06#entry-api-uo-dropdelay) · [한국어](KO-UO-Commands-05#entry-api-uo-dropdelay)

<a name="entry-api-uo-dropdelay-uodropdelay"></a>
## UO.DropDelay

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dropdelay-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? value);
```

Reads or changes the GrabDelay runtime delay used by item transfers.

<a name="entry-api-uo-dropdelay-parameters"></a>
### Parameters

- `value` — Optional delay in milliseconds; bridge limits to 50..10000.

<a name="entry-api-uo-dropdelay-return-value"></a>
### Return value

Without int argument with current GrabDelay. The entry form returns null even though both forms' metadata contains object?.

<a name="entry-api-uo-dropdelay-behavior"></a>
### Behavior

- SetDropDelay and GetDropDelay use State. GrabDelay. The setting specifies the client delay of transfers, rather than confirmation of their completion by the server.

<a name="entry-api-uo-dropdelay-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dropdelay-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropdelay-1-read-delay---direct-script"></a>
#### 1. Read delay - direct script

**Parameters and execution flow:**

- Read returns milliseconds.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="entry-api-uo-dropdelay-2-set-delay---script-function"></a>
#### 2. Set Delay - Script Function

**Parameters and execution flow:**

- The entry sets 250 ms.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="entry-api-uo-dropdelay-3-border-bottom---script-class"></a>
#### 3. Border Bottom - Script Class

**Parameters and execution flow:**

- Zero is limited to 50 ms, after which it is restored to its previous value.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropdelay-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dropdelay-uodropdelay--uodropdelay"></a>
#### `UO.DropDelay()` — `UO.DropDelay()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](EN-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](EN-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a name="entry-api-uo-dropdelay-uodropdelayvalue--uodropdelayany"></a>
#### `UO.DropDelay(value)` — `UO.DropDelay(Any)`

**Parameters:** `value` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](EN-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](EN-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-drophere"></a>

[Українська](UO-Commands-06#entry-api-uo-drophere) · [Русский](RU-UO-Commands-06#entry-api-uo-drophere) · [English](EN-UO-Commands-05#entry-api-uo-drophere) · [Deutsch](DE-UO-Commands-05#entry-api-uo-drophere) · [Français](FR-UO-Commands-05#entry-api-uo-drophere) · [Italiano](IT-UO-Commands-05#entry-api-uo-drophere) · [Español](ES-UO-Commands-05#entry-api-uo-drophere) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-drophere) · [日本語](JA-UO-Commands-06#entry-api-uo-drophere) · [한국어](KO-UO-Commands-05#entry-api-uo-drophere)

<a name="entry-api-uo-drophere-uodrophere"></a>
## UO.DropHere

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-drophere-c-signatures"></a>
### C# signatures

```csharp
int UO.DropHere(object? @object);
```

Transfers the entire specified item/stack to the ground at the character's current point.

<a name="entry-api-uo-drophere-parameters"></a>
### Parameters

- `object` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action.

<a name="entry-api-uo-drophere-return-value"></a>
### Return value

int 1 — transfer request accepted by the client; 0 - not completed. This is not serial or server confirmation.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-drophere-behavior"></a>
### Behavior

- A form has been registered with exactly one argument. For part of the stack, use Drop(item,count) or MoveItem.
- X/Y/Z are taken from the character during the call. No prior DragItem is required.

<a name="entry-api-uo-drophere-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-drophere-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="entry-api-uo-drophere-1-throw-a-known-item---direct-script"></a>
#### 1. Throw a known item - direct script

**Parameters and execution flow:**

- object - serial, replace with real.
- The entire stack is transferred to the character.

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="entry-api-uo-drophere-2-use-saved-name---script-function"></a>
#### 2. Use Saved Name - Script Function

**Parameters and execution flow:**

- loot is specified via AddObject.
- Exists checks availability, not the server's permission to migrate.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-drophere-3-handle-client-failure---script-class"></a>
#### 3. Handle Client Failure - Script Class

**Parameters and execution flow:**

- ok — int 1/0.
- To confirm the server result, check the position and container of the item separately.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-drophere-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-drophere-uodrophereobject--uodrophereany"></a>
#### `UO.DropHere(object)` — `UO.DropHere(Any)`

**Parameters:** `object` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-9#helper-9209528cf2afebe5).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](EN-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](EN-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](EN-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](EN-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dropitem"></a>

[Українська](UO-Commands-06#entry-api-uo-dropitem) · [Русский](RU-UO-Commands-06#entry-api-uo-dropitem) · [English](EN-UO-Commands-05#entry-api-uo-dropitem) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dropitem) · [Français](FR-UO-Commands-05#entry-api-uo-dropitem) · [Italiano](IT-UO-Commands-05#entry-api-uo-dropitem) · [Español](ES-UO-Commands-05#entry-api-uo-dropitem) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dropitem) · [日本語](JA-UO-Commands-06#entry-api-uo-dropitem) · [한국어](KO-UO-Commands-05#entry-api-uo-dropitem)

<a name="entry-api-uo-dropitem-uodropitem"></a>
## UO.DropItem

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dropitem-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DropItem(object? moveIntoID, object? x, object? y, object? z);
```

Resets an item previously successfully picked up by Drag/DragItem in the same runtime.

<a name="entry-api-uo-dropitem-parameters"></a>
### Parameters

- `moveIntoID` — Serial destination, backpack or set name AddObject. The number 0 means earth. Use backpack rather than self: This low-level argument resolves self to the character's serial.
- `x` — For a container — place inside the gump (-1/65535 automatically); for the earth - world X.
- `y` — For a container — place inside the gump (-1/65535 automatically); for the earth - world Y.
- `z` — Reset height; in the container usually 0, on the ground the actual Z point.

<a name="entry-api-uo-dropitem-return-value"></a>
### Return value

int 1 - the reset has been sent and the cursor is marked Dropped; 0 - There was no successful DragItem, the cursor has changed/not accessible or the assignment is invalid. Metadata object? compatibility does not change this result. This is not a quantity or serial.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-dropitem-behavior"></a>
### Behavior

- All four arguments are required. This option does not retake the item; Drop and MoveItem perform a complete transfer over serial.
- It is checked that it is the item memorized by this runtime that is being held. An item taken by someone else or taken by hand should not be dropped accidentally.
- After sending, the capture memory is cleared. Setting GrabDelay adds a pause to the script flow. Server failure is possible after return.

<a name="entry-api-uo-dropitem-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dropitem-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-dropitem-1-automatic-backpack-space---direct-script"></a>
#### 1. Automatic backpack space - direct script

**Parameters and execution flow:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Successful capture is verified before release.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-2-space-inside-the-chest---script-function"></a>
#### 2. Space inside the chest - script function

**Parameters and execution flow:**

- chest is specified via AddObject. X=60/Y=70 — coordinates in his gump.
- amount=10 refers to Drag, DropItem does not have its own amount.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dropitem-3-place-on-the-ground-under-the-character---scenario-class"></a>
#### 3. Place on the ground under the character - scenario class

**Parameters and execution flow:**

- MoveIntoID=0 clearly selects land.
- X/Y/Z is the world point, not the coordinates of the container.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dropitem-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dropitem-uodropitemmoveintoid-x-y-z--uodropitemanyanyanyany"></a>
#### `UO.DropItem(moveIntoID, x, y, z)` — `UO.DropItem(Any,Any,Any,Any)`

**Parameters:** `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-3#helper-37f9ac3837ce0734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](EN-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dump"></a>

[Українська](UO-Commands-06#entry-api-uo-dump) · [Русский](RU-UO-Commands-06#entry-api-uo-dump) · [English](EN-UO-Commands-05#entry-api-uo-dump) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dump) · [Français](FR-UO-Commands-05#entry-api-uo-dump) · [Italiano](IT-UO-Commands-05#entry-api-uo-dump) · [Español](ES-UO-Commands-05#entry-api-uo-dump) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dump) · [日本語](JA-UO-Commands-06#entry-api-uo-dump) · [한국어](KO-UO-Commands-05#entry-api-uo-dump)

<a name="entry-api-uo-dump-uodump"></a>
## UO.Dump

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dump-c-signatures"></a>
### C# signatures

```csharp
void UO.Dump();
void UO.Dump(object? @object);
```

Prints a diagnostic snapshot of an object known to the client.

<a name="entry-api-uo-dump-parameters"></a>
### Parameters

- `object` — Optional serial/link. Without an argument, bridge.LastTarget is used.

<a name="entry-api-uo-dump-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-dump-behavior"></a>
### Behavior

- The message contains serial as 0xXXXXXXXX, name, graphic/type, hue and X/Y/Z. The fields are read from the local model; a missing object gives an empty name and null fields. The command does not request the latest server properties.

<a name="entry-api-uo-dump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="entry-api-uo-dump-1-snapshot-of-the-last-target---direct-script"></a>
#### 1. Snapshot of the last target - direct script

**Parameters and execution flow:**

- A missing argument means LastTarget.

```csharp
UO.Dump();
```

<a name="entry-api-uo-dump-2-self-shot---script-function"></a>
#### 2. Self-shot - script function

**Parameters and execution flow:**

- All fields are specific to your own character.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Dump("self");
    return null;
}
```

<a name="entry-api-uo-dump-3-snapshot-of-inspected-object---script-class"></a>
#### 3. Snapshot of Inspected Object - Script Class

**Parameters and execution flow:**

- The Exists check separates a missing model from an object with null fields.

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
        var id = UO.LastTarget();
        if (Truth(UO.Exists(id)))
        {
            UO.Dump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dump-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dump-uodump--uodump"></a>
#### `UO.Dump()` — `UO.Dump()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](EN-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](EN-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](EN-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](EN-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](EN-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<a name="entry-api-uo-dump-uodumpobject--uodumpany"></a>
#### `UO.Dump(object)` — `UO.Dump(Any)`

**Parameters:** `object` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-5#helper-5878b956269590c4).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](EN-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](EN-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](EN-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](EN-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](EN-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](EN-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](EN-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dump":

                {

                    int id = Arg(0, bridge.LastTarget);

                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-dye"></a>

[Українська](UO-Commands-06#entry-api-uo-dye) · [Русский](RU-UO-Commands-06#entry-api-uo-dye) · [English](EN-UO-Commands-05#entry-api-uo-dye) · [Deutsch](DE-UO-Commands-05#entry-api-uo-dye) · [Français](FR-UO-Commands-05#entry-api-uo-dye) · [Italiano](IT-UO-Commands-05#entry-api-uo-dye) · [Español](ES-UO-Commands-05#entry-api-uo-dye) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-dye) · [日本語](JA-UO-Commands-06#entry-api-uo-dye) · [한국어](KO-UO-Commands-06#entry-api-uo-dye)

<a name="entry-api-uo-dye-uodye"></a>
## UO.Dye

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-dye-c-signatures"></a>
### C# signatures

```csharp
void UO.Dye(object? dyeObject);
void UO.Dye(object? dyeObject, object? target);
```

Uses the transferred coloring item; the second argument presets the object UO.Wait-target.

<a name="entry-api-uo-dye-parameters"></a>
### Parameters

- `dyeObject` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.
- `target` — Optional object/serial of the next target. Without the second argument, a new goal is not set.

<a name="entry-api-uo-dye-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-dye-behavior"></a>
### Behavior

- The two-argument form first calls WaitTargetObject(target), then UseObject(dyeObject). The one-argument form only uses the subject. This is sending actions; color, coloring right and total are determined by the server.

<a name="entry-api-uo-dye-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-dye-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="entry-api-uo-dye-1-use-dye-item---direct-script"></a>
#### 1. Use Dye Item - Direct Script

**Parameters and execution flow:**

- A one-argument call does not specify a target.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-2-color-selected-target---script-function"></a>
#### 2. Color selected target - script function

**Parameters and execution flow:**

- Target is placed before double clicking on dye.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-dye-3-saved-names---script-class"></a>
#### 3. Saved Names - Script Class

**Parameters and execution flow:**

- The example uses the previously saved names dye and cloth.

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-dye-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-dye-uodyedyeobject--uodyeany"></a>
#### `UO.Dye(dyeObject)` — `UO.Dye(Any)`

**Parameters:** `dyeObject` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](EN-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](EN-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a name="entry-api-uo-dye-uodyedyeobject-target--uodyeanyany"></a>
#### `UO.Dye(dyeObject, target)` — `UO.Dye(Any,Any)`

**Parameters:** `dyeObject` (Any), `target` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](EN-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](EN-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](EN-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2id"></a>

[Українська](UO-Commands-06#entry-api-uo-euo2id) · [Русский](RU-UO-Commands-06#entry-api-uo-euo2id) · [English](EN-UO-Commands-05#entry-api-uo-euo2id) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2id) · [Français](FR-UO-Commands-06#entry-api-uo-euo2id) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2id) · [Español](ES-UO-Commands-05#entry-api-uo-euo2id) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2id) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2id) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2id)

<a name="entry-api-uo-euo2id-uoeuo2id"></a>
## UO.EUO2ID

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-euo2id-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.EUO2ID(object? euo);
```

Decodes the EasyUO literal notation in radix 26 with A=0.

<a name="entry-api-uo-euo2id-parameters"></a>
### Parameters

- `euo` — EasyUO string/value. Letters are converted to upper case; non-letter characters are skipped.

<a name="entry-api-uo-euo2id-return-value"></a>
### Return value

int — the resulting 32-bit numeric value; this is not a hex string.

<a name="entry-api-uo-euo2id-behavior"></a>
### Behavior

- Sequentially calculates value=value*26+(letter-A). The uint accumulator runs unchecked, so the overflow wraps around the 32 bits. The empty string and the string without letters give 0. Doesn't look for any objects in the world.

<a name="entry-api-uo-euo2id-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-euo2id-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.EUO2ID("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2id-1-single-letter-value---direct-script"></a>
#### 1. Single letter value - direct script

**Parameters and execution flow:**

- B encodes the number 1.

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2id-2-non-letter-characters---script-function"></a>
#### 2. Non-letter characters - script function

**Parameters and execution flow:**

- Case is not important; The hyphen and exclamation mark are skipped.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2ID("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2id-3-null-entry---script-class"></a>
#### 3. Null Entry - Script Class

**Parameters and execution flow:**

- A codes zero; the result does not indicate the object found.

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
        var value = UO.EUO2ID("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2id-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-euo2id-uoeuo2ideuo--uoeuo2idany"></a>
#### `UO.EUO2ID(euo)` — `UO.EUO2ID(Any)`

**Parameters:** `euo` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-b32bf6513d81c2d9).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](EN-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2inj"></a>

[Українська](UO-Commands-06#entry-api-uo-euo2inj) · [Русский](RU-UO-Commands-06#entry-api-uo-euo2inj) · [English](EN-UO-Commands-05#entry-api-uo-euo2inj) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2inj) · [Français](FR-UO-Commands-06#entry-api-uo-euo2inj) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2inj) · [Español](ES-UO-Commands-05#entry-api-uo-euo2inj) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2inj) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2inj) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2inj)

<a name="entry-api-uo-euo2inj-uoeuo2inj"></a>
## UO.EUO2Inj

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-euo2inj-c-signatures"></a>
### C# signatures

```csharp
string UO.EUO2Inj(object? easyValue);
```

Decodes the EasyUO literal notation in radix 26 with A=0.

<a name="entry-api-uo-euo2inj-parameters"></a>
### Parameters

- `easyValue` — EasyUO string/value. Letters are converted to upper case; non-letter characters are skipped.

<a name="entry-api-uo-euo2inj-return-value"></a>
### Return value

string is the hex-string of the Injection of the resulting serial.

<a name="entry-api-uo-euo2inj-behavior"></a>
### Behavior

- Sequentially calculates value=value*26+(letter-A). The uint accumulator runs unchecked, so the overflow wraps around the 32 bits. The empty string and the string without letters give 0. Doesn't look for any objects in the world.

<a name="entry-api-uo-euo2inj-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-euo2inj-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.EUO2Inj("B");
UO.Print("EUO2Inj: " + Convert.ToString(result));
```

<a name="entry-api-uo-euo2inj-1-single-letter-value---direct-script"></a>
#### 1. Single letter value - direct script

**Parameters and execution flow:**

- B encodes the number 1.

```csharp
var value = UO.EUO2Inj("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2inj-2-non-letter-characters---script-function"></a>
#### 2. Non-letter characters - script function

**Parameters and execution flow:**

- Case is not important; The hyphen and exclamation mark are skipped.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Inj("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2inj-3-null-entry---script-class"></a>
#### 3. Null Entry - Script Class

**Parameters and execution flow:**

- A codes zero; the result does not indicate the object found.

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
        var value = UO.EUO2Inj("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2inj-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-euo2inj-uoeuo2injeasyvalue--uoeuo2injany"></a>
#### `UO.EUO2Inj(easyValue)` — `UO.EUO2Inj(Any)`

**Parameters:** `easyValue` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.EUO2Inj`](EN-Runtime-Helpers-7#helper-799f5b754d15a611).
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `easyValue.ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToHex`](EN-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(unchecked((int)value))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string EUO2Inj(InjectionValue easyValue)

        {

            uint value = 0;

            foreach (char c in easyValue.ToString().ToUpperInvariant())

            {

                if (c < 'A' || c > 'Z')

                    continue;

                value = unchecked(value * 26 + (uint)(c - 'A'));

            }

            return NumberConversions.ToHex(unchecked((int)value));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-euo2type"></a>

[Українська](UO-Commands-07#entry-api-uo-euo2type) · [Русский](RU-UO-Commands-07#entry-api-uo-euo2type) · [English](EN-UO-Commands-05#entry-api-uo-euo2type) · [Deutsch](DE-UO-Commands-05#entry-api-uo-euo2type) · [Français](FR-UO-Commands-06#entry-api-uo-euo2type) · [Italiano](IT-UO-Commands-05#entry-api-uo-euo2type) · [Español](ES-UO-Commands-05#entry-api-uo-euo2type) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-euo2type) · [日本語](JA-UO-Commands-06#entry-api-uo-euo2type) · [한국어](KO-UO-Commands-06#entry-api-uo-euo2type)

<a name="entry-api-uo-euo2type-uoeuo2type"></a>
## UO.EUO2Type

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-euo2type-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.EUO2Type(object? euo);
```

Decodes the EasyUO literal notation in radix 26 with A=0.

<a name="entry-api-uo-euo2type-parameters"></a>
### Parameters

- `euo` — EasyUO string/value. Letters are converted to upper case; non-letter characters are skipped.

<a name="entry-api-uo-euo2type-return-value"></a>
### Return value

int — the resulting 32-bit numeric value; this is not a hex string.

<a name="entry-api-uo-euo2type-behavior"></a>
### Behavior

- Sequentially calculates value=value*26+(letter-A). The uint accumulator runs unchecked, so the overflow wraps around the 32 bits. The empty string and the string without letters give 0. Doesn't look for any objects in the world.

<a name="entry-api-uo-euo2type-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-euo2type-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.EUO2Type("B");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-euo2type-1-single-letter-value---direct-script"></a>
#### 1. Single letter value - direct script

**Parameters and execution flow:**

- B encodes the number 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-euo2type-2-non-letter-characters---script-function"></a>
#### 2. Non-letter characters - script function

**Parameters and execution flow:**

- Case is not important; The hyphen and exclamation mark are skipped.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

<a name="entry-api-uo-euo2type-3-null-entry---script-class"></a>
#### 3. Null Entry - Script Class

**Parameters and execution flow:**

- A codes zero; the result does not indicate the object found.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-euo2type-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-euo2type-uoeuo2typeeuo--uoeuo2typeany"></a>
#### `UO.EUO2Type(euo)` — `UO.EUO2Type(Any)`

**Parameters:** `euo` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#helper-ce33b78a55472106).
- [`InjectionScript.Runtime.InjectionApiUO.DecodeEasyUoId`](EN-Runtime-Helpers-7#helper-7e2f3bcc3adc75c3): `DecodeEasyUoId(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "euo2id":

                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-easyobject"></a>

[Українська](UO-Commands-07#entry-api-uo-easyobject) · [Русский](RU-UO-Commands-07#entry-api-uo-easyobject) · [English](EN-UO-Commands-05#entry-api-uo-easyobject) · [Deutsch](DE-UO-Commands-05#entry-api-uo-easyobject) · [Français](FR-UO-Commands-06#entry-api-uo-easyobject) · [Italiano](IT-UO-Commands-05#entry-api-uo-easyobject) · [Español](ES-UO-Commands-05#entry-api-uo-easyobject) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-easyobject) · [日本語](JA-UO-Commands-06#entry-api-uo-easyobject) · [한국어](KO-UO-Commands-06#entry-api-uo-easyobject)

<a name="entry-api-uo-easyobject-uoeasyobject"></a>
## UO.EasyObject

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-easyobject-c-signatures"></a>
### C# signatures

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
```

Stores the object name without an interactive target query.

<a name="entry-api-uo-easyobject-parameters"></a>
### Parameters

- `name` — The name of the runtime Objects entry, converted to string.
- `object` — Optional serial/link. Without it, GetLastObject is preserved.

<a name="entry-api-uo-easyobject-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-easyobject-behavior"></a>
### Behavior

- State.Objects.Set replaces the name entry. The one-argument form uses the last object used rather than LastTarget. The presence of an object in the world is not separately checked by this branch.

<a name="entry-api-uo-easyobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-easyobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-1-save-last-object---direct-script"></a>
#### 1. Save last object - direct script

**Parameters and execution flow:**

- The name is given to the current LastObject.

```csharp
UO.EasyObject("last-used");
```

<a name="entry-api-uo-easyobject-2-save-yourself---script-function"></a>
#### 2. Save yourself - script function

**Parameters and execution flow:**

- The two-argument form saves the passed serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="entry-api-uo-easyobject-3-delete-temporary-entry---script-class"></a>
#### 3. Delete Temporary Entry - Script Class

**Parameters and execution flow:**

- Forget deletes only the stored name association.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-easyobject-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**Parameters:** `name` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](EN-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](EN-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="entry-api-uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**Parameters:** `name` (Any), `object` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](EN-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](EN-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emoteaction"></a>

[Українська](UO-Commands-07#entry-api-uo-emoteaction) · [Русский](RU-UO-Commands-07#entry-api-uo-emoteaction) · [English](EN-UO-Commands-05#entry-api-uo-emoteaction) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emoteaction) · [Français](FR-UO-Commands-06#entry-api-uo-emoteaction) · [Italiano](IT-UO-Commands-05#entry-api-uo-emoteaction) · [Español](ES-UO-Commands-06#entry-api-uo-emoteaction) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emoteaction) · [日本語](JA-UO-Commands-06#entry-api-uo-emoteaction) · [한국어](KO-UO-Commands-06#entry-api-uo-emoteaction)

<a name="entry-api-uo-emoteaction-uoemoteaction"></a>
## UO.EmoteAction

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-emoteaction-c-signatures"></a>
### C# signatures

```csharp
void UO.EmoteAction(object? action);
```

Sends the character action/animation string name to GameActions.EmoteAction.

<a name="entry-api-uo-emoteaction-parameters"></a>
### Parameters

- `action` — Action name, such as bow or salute; is converted to string. Action recognition is performed by GameActions.

<a name="entry-api-uo-emoteaction-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-emoteaction-behavior"></a>
### Behavior

- This is a character action, not printing a phrase into a journal. The command does not return a server confirmation and does not wait for animation.

<a name="entry-api-uo-emoteaction-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-emoteaction-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-1-bow---direct-script"></a>
#### 1. Bow - direct script

**Parameters and execution flow:**

- The action name is bow.

```csharp
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-2-welcome--script-function"></a>
#### 2. Welcome — script function

**Parameters and execution flow:**

- The action name salute is passed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="entry-api-uo-emoteaction-3-name-from-variable---script-class"></a>
#### 3. Name from variable - script class

**Parameters and execution flow:**

- The action string is passed without assigning an object target.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emoteaction-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**Parameters:** `action` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](EN-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emptycontainer"></a>

[Українська](UO-Commands-07#entry-api-uo-emptycontainer) · [Русский](RU-UO-Commands-07#entry-api-uo-emptycontainer) · [English](EN-UO-Commands-05#entry-api-uo-emptycontainer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emptycontainer) · [Français](FR-UO-Commands-06#entry-api-uo-emptycontainer) · [Italiano](IT-UO-Commands-06#entry-api-uo-emptycontainer) · [Español](ES-UO-Commands-06#entry-api-uo-emptycontainer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emptycontainer) · [日本語](JA-UO-Commands-06#entry-api-uo-emptycontainer) · [한국어](KO-UO-Commands-06#entry-api-uo-emptycontainer)

<a name="entry-api-uo-emptycontainer-uoemptycontainer"></a>
## UO.EmptyContainer

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-emptycontainer-c-signatures"></a>
### C# signatures

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

Transfers all direct contents of a chest, bag, or corpse to the specified container. The first parameter is always the delay in milliseconds. If no source is specified, a local target cursor appears: select the source container. The default destination is the current character's backpack.

<a name="entry-api-uo-emptycontainer-parameters"></a>
### Parameters

- `delay` — First required parameter: delay between transfers, in milliseconds. For example 350 - 0,35 seconds. Integer values ​​are used; negative ones are reduced to 0. GrabDelay is not added separately to this delay. The last pause is saved so that the next line does not overtake the last request.
- `source` — Second optional parameter: serial of the source container, a numeric/hex string or saved object name. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my are supported. If the parameter is missing or equal to 0, a crosshair appears. Select a container item or a corpse; Esc cancels the action.
- `destination` - The third optional parameter is serial or the saved name of the destination container. backpack/self/my select the character's backpack. receiving/catchbag select the installed SetCatchBag container (or backpack if not installed). lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus are valid if they resolve to an accessible container. An unknown or unset alias gives an error. If the parameter is not specified, the backpack is used; the receiving container setting does not change this choice. Destination must exist and be different from source. Ground/0 is not a valid destination container here.

<a name="entry-api-uo-emptycontainer-return-value"></a>
### Return value

int: 1 if the source was non-empty and a transfer request could be sent for each selected direct item; 0 when source is empty, target cursor cancelled, destination is incorrect, download timeout or partial/complete send failure. This is the result of client requests, not a guarantee of server-confirmed emptying.

<a name="entry-api-uo-emptycontainer-behavior"></a>
### Behavior

- Exact forms: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). In game chat with the standard prefix: ,emptycontainer 350; from the script: UO.EmptyContainer(350).
- When aiming, the command waits for selection, cancellation, or emergency stop. The client continues to update the image and network. Esc does not send any carries, does not use the old object, and returns 0. If another sight replaces this selection, the action is also canceled.
- If the content has not yet been downloaded, the client opens the source and waits until 3000 ms for the server to respond. Content that is hidden from the client cannot be transferred without obtaining the server data. An inaccessible/too far away chest or a server ban will result in failure rather than selecting another container.
- After receiving the data, a list of direct items is created. Each stack is migrated in its entirety, with one capture and reset request at a time. The enclosed bag is carried entirely; its contents are not searched separately. New items added later are not included in the current list.
- Before each request, it is re-checked that the item is still in the original container. You cannot nest a container within itself or its own child. If the cursor is occupied by another item, the command does not reset it on your behalf.
- A missing destination container is not replaced by a backpack. A result of 1 does not mean that the server has accepted all actions: if necessary, check the contents after updating the server. An emergency stop interrupts the wait; Actions already sent are not rolled back.
- An unknown stored name or invalid argument format causes a API error rather than a 0 return. Distinguish this from a valid serial missing object: for this the operation returns 0.

<a name="entry-api-uo-emptycontainer-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-emptycontainer-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-emptycontainer-1-select-a-chest-or-corpse-with-a-sight-and-transfer-it-to-the-backpack---direct-script"></a>
#### 1. Select a chest or corpse with a sight and transfer it to the backpack - direct script

**Parameters and execution flow:**

- The only parameter delay=350 specifies the interval 350 ms. source is missing, so the crosshair appears.
- destination is also missing: the contents go to the character’s backpack. Choose the container/corpse itself, not just one item inside it.
- sent receives 1 or 0. The meaning of 0 combines cancellation, emptiness and failure; See also the journal for details.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-emptycontainer-2-from-a-famous-chest-to-a-backpack-without-a-target-cursor---script-function"></a>
#### 2. From a famous chest to a backpack without a target cursor - script function

**Parameters and execution flow:**

- delay=350; source - the real serial of the chest, replace the approximate ID with yours. The sight does not appear.
- The third parameter is not specified, so destination=backpack. All types of direct items and full stacks are included in the carryover.
- Print prints the client's send result, not the number of items or the server's confirmation.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="entry-api-uo-emptycontainer-3-between-two-selected-containers---script-class"></a>
#### 3. Between two selected containers - script class

**Parameters and execution flow:**

- AddObject with one parameter prompts you to select an object and saves its name. The two selections are made sequentially.
- U EmptyContainer delay=350; source=source_bag; destination=destination_bag. The third parameter specifies a specific bag instead of a backpack.
- The names must refer to different containers. The canceled AddObject removes the previous meaning of its name, so the old bag is not accidentally used.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="entry-api-uo-emptycontainer-4-from-the-last-opened-container-to-a-given-chest---direct-script"></a>
#### 4. From the last opened container to a given chest - direct script

**Parameters and execution flow:**

- delay=500 — half-second interval. source=lastcontainer - the last container opened by the server in this client.
- destination - explicit ID of your chest; replace example. lastcontainer and lastobject have different meanings: the last container opened and the last object used.
- Before starting, make sure that the last source you opened was the one you need. The carry does not open its nested bags recursively.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="entry-api-uo-emptycontainer-5-select-a-source-by-sight-specify-the-destination-in-advance---script-function"></a>
#### 5. Select a source by sight, specify the destination in advance - script function

**Parameters and execution flow:**

- delay=350; source=0 specifically calls the target cursor, while retaining the ability to pass a third parameter.
- destination=storage points to a previously saved chest. Once you select a source, the content is transferred there.
- Esc returns sent=0 without wrapping. If storage is unknown or does not exist, another container is not automatically selected.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emptycontainer-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**Parameters:** `delay` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](EN-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**Parameters:** `delay` (Any), `source` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](EN-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**Parameters:** `delay` (Any), `source` (Any), `destination` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](EN-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-energyresist"></a>

[Українська](UO-Commands-07#entry-api-uo-energyresist) · [Русский](RU-UO-Commands-07#entry-api-uo-energyresist) · [English](EN-UO-Commands-05#entry-api-uo-energyresist) · [Deutsch](DE-UO-Commands-06#entry-api-uo-energyresist) · [Français](FR-UO-Commands-06#entry-api-uo-energyresist) · [Italiano](IT-UO-Commands-06#entry-api-uo-energyresist) · [Español](ES-UO-Commands-06#entry-api-uo-energyresist) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-energyresist) · [日本語](JA-UO-Commands-06#entry-api-uo-energyresist) · [한국어](KO-UO-Commands-06#entry-api-uo-energyresist)

<a name="entry-api-uo-energyresist-uoenergyresist"></a>
## UO.EnergyResist

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-energyresist-c-signatures"></a>
### C# signatures

```csharp
int UO.EnergyResist();
```

Reads the current character's resistance field: energy.

<a name="entry-api-uo-energyresist-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-energyresist-return-value"></a>
### Return value

int — signed status value, -32768..32767 in the client model. The negative value is retained. 0 can be real resistance, lack of data or missing/destroyed Player; GetResist also gives 0 for an unknown selector. This is not a bool, ID, skill or resistance limit. 1 means one point, not success.

<a name="entry-api-uo-energyresist-behavior"></a>
### Behavior

- The command takes no arguments. Use the exact signatures above.
- Reading on the game thread takes Player.EnergyResistance if the current Player exists and has not been destroyed; otherwise 0. Equipment is not sorted, bonuses are not recalculated, status is not requested, and there is no waiting for updates. A present ghost is not equal to a destroyed Player.
- Elemental fields come in extended CharacterStatus (0x11), type >= 4. The command itself does not check the server epoch. Compact/old status without these fields leaves the previous cache; The new Player is originally 0. Poison Resistance is not a Poisoned flag; It's also not a Resisting Spells skill.
- CharacterStatus checks the required body before changing the name, health and own characteristics, then translates each resistance word into a signed Int16. A trimmed mandatory body does not change the previous data. The optional tail type 6 retains the same rules; resistance commands do not read maximum limits from it.
- Each call reads the local data anew. The variable stores the snapshot; individual reads may receive different server updates. A non-zero result does not test the connection. Zero can be a value or no data.
- These functions register the API. They do not run again for every command call. C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-energyresist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-energyresist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-energyresist-1-print-saved-value---direct-script"></a>
#### 1. Print saved value - direct script

**Parameters and execution flow:**

- value stores the result of one call. Convert.ToString formats the number for the log. There are no arguments: you can read your own character.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-energyresist-2-compare-two-images---script-function"></a>
#### 2. Compare two images - script function

**Parameters and execution flow:**

- Between before and after there are UO.Wait(500) milliseconds; difference can be negative. Interim updates may be missed. The pause refers to the example, not the delay API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.EnergyResist();
    await Delay(500);
    var after = UO.EnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-energyresist-3-complete-minimum-resistance-test-function---script-class"></a>
#### 3. Complete Minimum Resistance Test Function - Script Class

**Parameters and execution flow:**

- minimum=50 is an example of a requirement, not a client limit. ResistanceAtLeast rejects the missing Player, reads one value and returns bool: true or false if value >= minimum. The resistance itself is not bool. The function is fully declared below.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.EnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-energyresist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](EN-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equip"></a>

[Українська](UO-Commands-07#entry-api-uo-equip) · [Русский](RU-UO-Commands-07#entry-api-uo-equip) · [English](EN-UO-Commands-05#entry-api-uo-equip) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equip) · [Français](FR-UO-Commands-06#entry-api-uo-equip) · [Italiano](IT-UO-Commands-06#entry-api-uo-equip) · [Español](ES-UO-Commands-06#entry-api-uo-equip) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equip) · [日本語](JA-UO-Commands-06#entry-api-uo-equip) · [한국어](KO-UO-Commands-06#entry-api-uo-equip)

<a name="entry-api-uo-equip-uoequip"></a>
## UO.Equip

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-equip-c-signatures"></a>
### C# signatures

```csharp
int UO.Equip(object? layer, object? id);
```

Equips the selected item to the specified layer of your character.

<a name="entry-api-uo-equip-parameters"></a>
### Parameters

- `layer` - Layer number, for example 1 - right hand, 2 - left. Equip and Unequip also accept a layer name, such as "Rhand". WearItem uses a number layer. The layer must match the wearable layer of the item; it is not graphic and not ID.
- `id` - ID of the specific thing loaded: integer, hex string, "lasttarget" or name AddObject. This is not type. The example with 0x0F5E first looks for the sword of this graphic and gets it ID.

<a name="entry-api-uo-equip-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-equip-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- [UO.EquipItems](EN-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](EN-UO-Commands-23#entry-api-uo-unequipitems) · [UO.DressSpeed](EN-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](EN-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equip-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-equip-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="entry-api-uo-equip-1-equip---one-selected-item-or-layer---direct-script"></a>
#### 1. Equip - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.Equip(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-2-equip---two-items-and-saved-id---script-function"></a>
#### 2. Equip - Two items and saved ID - script function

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
    var firstOk = UO.Equip(1, first);
    var secondOk = UO.Equip(2, second);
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

<a name="entry-api-uo-equip-3-equip---full-function-with-limited-wait---script-class"></a>
#### 3. Equip - Full function with limited wait - script class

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

        if (!(Truth(UO.Equip(layer, item))))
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
<a name="entry-api-uo-equip-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**Parameters:** `layer` (Any/String), `id` (Any/Integer/String)

**Result:** `int` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**Parameters:** `layer` (Any/String), `id` (Any/Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](EN-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**Parameters:** `layer` (Any/String), `id` (Any/Integer/String)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipdressset"></a>

[Українська](UO-Commands-07#entry-api-uo-equipdressset) · [Русский](RU-UO-Commands-07#entry-api-uo-equipdressset) · [English](EN-UO-Commands-05#entry-api-uo-equipdressset) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipdressset) · [Français](FR-UO-Commands-06#entry-api-uo-equipdressset) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipdressset) · [Español](ES-UO-Commands-06#entry-api-uo-equipdressset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipdressset) · [日本語](JA-UO-Commands-06#entry-api-uo-equipdressset) · [한국어](KO-UO-Commands-06#entry-api-uo-equipdressset)

<a name="entry-api-uo-equipdressset-uoequipdressset"></a>
## UO.EquipDressSet

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-equipdressset-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.EquipDressSet();
```

Alternate name DressSavedSet: Restores the same unnamed set of clothes.

<a name="entry-api-uo-equipdressset-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-equipdressset-return-value"></a>
### Return value

In fact, Numeric flag int: 1 (condition met) - all necessary requests are locally accepted or the necessary layers have already matched; 0 (condition not met) - no dialing, no connection, or at least one request was rejected. Registration object? allows this int. This is not ID, the number of items worn, or server confirmation.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-equipdressset-behavior"></a>
### Behavior

- Clothing: layers 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Weapons: 1 and 2 only. Hair, beard, backpack, animal and bank are not included in these sets.
- Specific serial already loaded things are recorded in their own layers. Saving the same name again replaces the entry. Empty layers also make sense: when restored, the corresponding occupied layer will be released into its own backpack. Therefore, a saved completely empty set removes things from its layers.
- The set is stored in the runtime state. The call itself does not create a file and does not guarantee that the set will be transferred to another profile or a new runtime. First, save the desired set in its used state. Loading/saving the general state of the client is a separate mechanism.
- An exact match between the current and saved ID is skipped, without being used/raised again. A missing item is not replaced by a similar type. The failure of one operation does not cancel successful ones and does not interfere with the attempts of others; There is no automatic rollback. Need connection and loaded stuff. When removed, a real backpack is used.
- UO.Set("equipfordress", 0) selects the request to use the item (initial mode); non-zero value - pickup/equip. The desired wearable layer is checked in both modes. An item already worn cannot be switched by repeated use. DressSpeed is valid after the accepted request, withdrawal additionally respects DropDelay.
- Dress and Arm return null even on failure. The message that requests have been accepted does not mean confirmation by the server. For continuation dependent on donning, check actual layers with limited expectation.
- [UO.SetDress](EN-UO-Commands-21#entry-api-uo-setdress) · [UO.Dress](EN-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](EN-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](EN-UO-Commands-21#entry-api-uo-setarm) · [UO.Arm](EN-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](EN-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-equipdressset-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-equipdressset-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipdressset-1-direct-use---direct-script"></a>
#### 1. Direct use - direct script

**Parameters and execution flow:**

- The required set must be saved earlier in the same runtime state. Don't call SetDress/SetArm just before each restore: this will overwrite the target with the current items.

```csharp
return UO.EquipDressSet();
```

<a name="entry-api-uo-equipdressset-2-names-and-query-mode---script-function"></a>
#### 2. Names and Query Mode - Script Function

**Parameters and execution flow:**

- A non-zero equipfordress selects pickup/equip; 350 — milliseconds DressSpeed. These settings remain at runtime after the example. Removal and donning is decided by the server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="entry-api-uo-equipdressset-3-complete-helper-script---script-class"></a>
#### 3. Complete Helper Script - Script Class

**Parameters and execution flow:**

- lasttarget — ID things that should be included in a previously saved set. The control layer 3 means shoes, 1 means right hand. AwaitSlot makes up to 20 checks with a 100 ms pause and does not repeat the command. This confirms only the selected item, not the entire set.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipDressSet())))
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipdressset-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipitems"></a>

[Українська](UO-Commands-07#entry-api-uo-equipitems) · [Русский](RU-UO-Commands-07#entry-api-uo-equipitems) · [English](EN-UO-Commands-05#entry-api-uo-equipitems) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipitems) · [Français](FR-UO-Commands-06#entry-api-uo-equipitems) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipitems) · [Español](ES-UO-Commands-06#entry-api-uo-equipitems) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [日本語](JA-UO-Commands-06#entry-api-uo-equipitems) · [한국어](KO-UO-Commands-06#entry-api-uo-equipitems)

<a name="entry-api-uo-equipitems-uoequipitems"></a>
## UO.EquipItems

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-equipitems-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.EquipItems(object? items);
```

Equip one item or an array of items. The layer of each item is determined by its wearable data, so the item can be put on from a backpack.

<a name="entry-api-uo-equipitems-parameters"></a>
### Parameters

- `items` - Required ID or array ID of items. Array elements are numbers or numeric hex strings. The single argument also accepts "lasttarget"/name AddObject. For an array, use the variable declaration items[1] for two elements at indexes 0 and 1. Things are transmitted, not layer numbers and not type.

<a name="entry-api-uo-equipitems-return-value"></a>
### Return value

Numerical flag int: 1 (condition met) - local operation accepted, 0 (condition not met) - refusal. This is not a server confirmation, not ID, and not a quantity. The server may fail later; check the actual equipment after answering.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="entry-api-uo-equipitems-behavior"></a>
### Behavior

- Need loaded items and free hand dragging. When removed, a real self backpack is required: the spare GrabBag is not used. Unknown, destroyed and unsuitable items are rejected. Other people's items cannot be removed via UnequipItems. A set is not an atomic transaction.
- EquipItems/UnequipItems apply DressSpeed after the accepted operation before the next element; Disarm/Undress - after each occupied layer. The withdrawal additionally respects DropDelay when the carry is accepted. The same settings of other runtimes do not change; acceleration does not override server limitations.
- An incorrect call form, an unknown layer name, or a value that is not convertible to a number may cause a script error instead of 0. The equipment snapshot only contains data that has already been loaded. In the assistant, ChangeAndConfirm layer=1 is the right hand: for another thing, pass its real layer.
- For an array, 1 means that all listed operations are accepted; in case of any refusal, 0 is returned. The remaining elements are still processed, there is no rollback. An empty array produces 1 with no action. Disarm/Undress give 1 also when the required layers are already empty; partial failure gives 0.
- [UO.EquipItems](EN-UO-Commands-05#entry-api-uo-equipitems) · [UO.UnequipItems](EN-UO-Commands-23#entry-api-uo-unequipitems) · [UO.DressSpeed](EN-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](EN-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](EN-UO-Commands-18#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equipitems-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-equipitems-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipitems-1-equipitems---one-selected-item-or-layer---direct-script"></a>
#### 1. EquipItems - One selected item or layer - direct script

**Parameters and execution flow:**

- First, select the appropriate item in the game: lasttarget - its ID. In the Equip/WearItem example, the 1 layer requires an off-hand weapon. Unequip(1) removes the right hand; Disarm/Undress work with their own fixed layers. There are no automatic replays after a refusal.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-2-equipitems---two-items-and-saved-id---script-function"></a>
#### 2. EquipItems - Two items and saved ID - script function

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
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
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

<a name="entry-api-uo-equipitems-3-equipitems---full-function-with-limited-wait---script-class"></a>
#### 3. EquipItems - Full function with limited wait - script class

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

        if (!(Truth(UO.EquipItems(item))))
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
<a name="entry-api-uo-equipitems-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**Parameters:** `items` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](EN-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](EN-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equiplastweapon"></a>

[Українська](UO-Commands-07#entry-api-uo-equiplastweapon) · [Русский](RU-UO-Commands-07#entry-api-uo-equiplastweapon) · [English](EN-UO-Commands-05#entry-api-uo-equiplastweapon) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equiplastweapon) · [Français](FR-UO-Commands-06#entry-api-uo-equiplastweapon) · [Italiano](IT-UO-Commands-06#entry-api-uo-equiplastweapon) · [Español](ES-UO-Commands-06#entry-api-uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equiplastweapon) · [日本語](JA-UO-Commands-06#entry-api-uo-equiplastweapon) · [한국어](KO-UO-Commands-06#entry-api-uo-equiplastweapon)

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon"></a>
## UO.EquipLastWeapon

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-equiplastweapon-c-signatures"></a>
### C# signatures

```csharp
void UO.EquipLastWeapon();
```

Requests re-equipment of the last saved right and left hand items.

<a name="entry-api-uo-equiplastweapon-parameters"></a>
### Parameters

There are no parameters.

<a name="entry-api-uo-equiplastweapon-return-value"></a>
### Return value

void - no return value.

<a name="entry-api-uo-equiplastweapon-behavior"></a>
### Behavior

- Bridge stores _lastRightHand and _lastLeftHand. A non-zero right serial is transmitted Equip(OneHanded), a non-zero left - Equip(TwoHanded). Empty entries are skipped. These are two possible requests, not an atomic confirmed recovery by the server.

<a name="entry-api-uo-equiplastweapon-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-equiplastweapon-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-1-restore-weapon---direct-script"></a>
#### 1. Restore weapon - direct script

**Parameters and execution flow:**

- Only saved bridge serial hands are used.

```csharp
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-2-if-there-is-a-connection---script-function"></a>
#### 2. If there is a connection - script function

**Parameters and execution flow:**

- Connection testing is performed before requests are sent.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equiplastweapon-3-recovery-procedure---script-class"></a>
#### 3. Recovery Procedure - Script Class

**Parameters and execution flow:**

- A fully declared helper causes one set of hands to be restored.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equiplastweapon-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](EN-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt) · [English](EN-UO-Commands-05#entry-api-uo-equipt) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt) · [Français](FR-UO-Commands-06#entry-api-uo-equipt) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt) · [Español](ES-UO-Commands-06#entry-api-uo-equipt) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt)

<a name="entry-api-uo-equipt-uoequipt"></a>
## UO.EquipT

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-equipt-c-signatures"></a>
### C# signatures

```csharp
void UO.EquipT(object? layer, object? @type);
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-parameters"></a>
### Parameters

- `layer` — Equipment layer. The line "Rhand" is the right hand (1), "Lhand" is the left hand (2); a numeric number is also acceptable. All recognized names are listed in the layer table. The string "1" does not replace the number 1: an unknown string name causes an error. Select the actual layer of the thing itself: the command does not change its valid slot.
- `type` - One graphic item, for example 0x0F51 - dagger. This is not a serial of a specific thing and not a graphic of a mobile body. A number or numeric hex string. Color is not specified: any hue is searched; the search recursively includes the loaded subcontainers of the knapsack. -1/0xFFFF as wildcard searches here are practically useless for choosing weapons: the first thing that may not match the layer will be taken.

<a name="entry-api-uo-equipt-return-value"></a>
### Return value

void: This C# form does not return a value. Don't assign its call to a variable and don't use it in if. To test for acceptance of a request with two integer arguments, use UO.Equipt. In both cases, check the actual equipment after the server responds via ObjAtLayer and GetType.

<a name="entry-api-uo-equipt-behavior"></a>
### Behavior

- Both arguments are required. First, FindType looks for an item in the backpack, then Equip checks its suitability. The search updates the overall results FindItem/FindCount/GetFoundItems. If there are multiple matches, the first item suitable for the search is selected; There is no separate choice for quality, hue or name.
- The client checks the wearable flag, the actual layer of the item (1..29) and the ability to lift it. The item must be loaded. The server additionally decides whether it is allowed to be worn; an accepted local request does not prove success.
- If there is no item, the void form displays the message No item found; the numeric form returns 0. If you need to select a specific item by color/serial, use separate FindType and Equip. [UO.Equip](EN-UO-Commands-05#entry-api-uo-equip) takes ID of the found item.
- While waiting for a response, do not start another item transfer at the same time. Check the layer changes rather than repeating the action endlessly.

<a name="entry-api-uo-equipt-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-equipt-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="entry-api-uo-equipt-1-equip-dagger-by-string-layer-name---direct-script"></a>
#### 1. Equip dagger by string layer name - direct script

**Parameters and execution flow:**

- The Rhand line selects the right hand layer. The dagger must be accessible in a loaded backpack. Any color; the number of arguments is always two.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-2-handle-number-form-failure---script-function"></a>
#### 2. Handle Number Form Failure - Script Function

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

<a name="entry-api-uo-equipt-3-full-function-put-on-and-wait-for-the-desired-type---script-class"></a>
#### 3. Full function: put on and wait for the desired type - script class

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**Parameters:** `layer` (Any), `type` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](EN-Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](EN-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](EN-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt-integer"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt-integer) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt-integer) · [English](EN-UO-Commands-05#entry-api-uo-equipt-integer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt-integer) · [Français](FR-UO-Commands-06#entry-api-uo-equipt-integer) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt-integer) · [Español](ES-UO-Commands-06#entry-api-uo-equipt-integer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt-integer) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt-integer) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt-integer)

<a name="entry-api-uo-equipt-integer-uoequipt"></a>
## UO.Equipt

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

<a name="entry-api-uo-equipt-integer-c-signatures"></a>
### C# signatures

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-integer-parameters"></a>
### Parameters

- `layer` / layer - integer number of the equipment layer. Right hand - 1, left - 2. Choose a real item slot.
- `type` / type - a whole graphic of an item, for example 0x0F51 for a dagger. This is not serial. Searches for any hue in the loaded contents of the backpack and nested containers.

<a name="entry-api-uo-equipt-integer-return-value"></a>
### Return value

This C# form returns int: 1 if the client accepted the outfit request, 0 otherwise. Pass two integers (layer number and graphic); string values ​​select a different runtime contract and are not suitable for this form. The call does not wait for server confirmation. For a string layer name, use [UO.EquipT](EN-UO-Commands-05#entry-api-uo-equipt), which returns void.

<a name="entry-api-uo-equipt-integer-behavior"></a>
### Behavior

- Both arguments are required. First, FindType looks for an item in the backpack, then Equip checks its suitability. The search updates the overall results FindItem/FindCount/GetFoundItems. If there are multiple matches, the first item suitable for the search is selected; There is no separate choice for quality, hue or name.
- The client checks the wearable flag, the actual layer of the item (1..29) and the ability to lift it. The item must be loaded. The server additionally decides whether it is allowed to be worn; an accepted local request does not prove success.
- If there is no item, the null form displays the message No item found; the numeric form returns 0. If you need to select a specific item by color/serial, use separate FindType and Equip. [UO.Equip](EN-UO-Commands-05#entry-api-uo-equip) takes ID of the found item.
- While waiting for a response, do not start another item transfer at the same time. Check the layer changes rather than repeating the action endlessly.

<a name="entry-api-uo-equipt-integer-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="entry-api-uo-equipt-integer-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="entry-api-uo-equipt-integer-1-request-dagger-equipment-by-graphic---direct-script"></a>
#### 1. Request dagger equipment by graphic - direct script

**Parameters and execution flow:**

- Both arguments are integers: the layer 1 and the dagger graphic. The value 1 confirms that the request was accepted by the client rather than the server.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="entry-api-uo-equipt-integer-2-check-slot-after-request---script-function"></a>
#### 2. Check slot after request - script function

**Parameters and execution flow:**

- Waiting is not a substitute for checking: the actual thing on the layer is read. The script does not repeat the transfer endlessly.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

<a name="entry-api-uo-equipt-integer-3-wear-only-when-the-required-item-is-not-available---scenario-class"></a>
#### 3. Wear only when the required item is not available - scenario class

**Parameters and execution flow:**

- First, the current equipment is checked; After one request, verification is limited to twenty attempts.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-integer-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="entry-api-uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**Parameters:** `layer` (Integer), `type` (Integer)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](EN-Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](EN-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](EN-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](EN-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


