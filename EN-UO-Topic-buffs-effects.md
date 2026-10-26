[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Buffs & Effects

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Effects and status check panel. A negative status check does not mean that all possible effects are absent.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1) |
| Poison | [UO.Poisoned](EN-UO-Topic-character-Part-4#uopoisoned) |
| Paralyze | [UO.Paralyzed](EN-UO-Topic-character-Part-4#uoparalyzed) |
| Frozen | [UO.Frozen](EN-UO-Topic-character#uofrozen) |
| Flying | [UO.Flying](EN-UO-Topic-character#uoflying) |
| Resistance | [UO.GetResist](EN-UO-Topic-character-Part-2#uogetresist) · [UO.GetPhysicalResist](EN-UO-Topic-character-Part-2#uogetphysicalresist) · [UO.GetFireResist](EN-UO-Topic-character-Part-2#uogetfireresist) · [UO.GetColdResist](EN-UO-Topic-character#uogetcoldresist) · [UO.GetPoisonResist](EN-UO-Topic-character-Part-2#uogetpoisonresist) · [UO.GetEnergyResist](EN-UO-Topic-character#uogetenergyresist) |

<a id="все-команды-темы"></a>
## All theme commands

### Buff Bar

[UO.GetBuffBarInfo](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetBuffBarInfo

[Parameters, result and all scenarios](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Parameters, result and all scenarios](EN-UO-Topic-character-Part-4#uoparalyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Complete command reference

---

<a name="uo-getbuffbarinfo"></a>
## UO.GetBuffBarInfo

[Українська](UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Русский](RU-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [English](EN-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Deutsch](DE-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Français](FR-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Italiano](IT-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [Español](ES-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [繁體中文](ZH-TW-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [日本語](JA-UO-Topic-buffs-effects#uogetbuffbarinfo-1) · [한국어](KO-UO-Topic-buffs-effects#uogetbuffbarinfo-1)

<a name="uo-getbuffbarinfo-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetBuffBarInfo();
```

Returns a snapshot of the current character's buff icons.

<a name="uo-getbuffbarinfo-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getbuffbarinfo-return-value"></a>
### Return value

Array of strings of format type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 for Timer=uint.MaxValue; else max(0,Timer-Time.Ticks). No character/icons - empty array.

<a name="uo-getbuffbarinfo-behavior"></a>
### Behavior

- The data is taken from Player.BuffIcons.Values, without a request to the server. The value remainingMilliseconds refers to the client timer and may be out of date; -1 denotes an indefinite timer, not an error. Text can contain | characters, so it is not expected to have exactly four simple words.

<a name="uo-getbuffbarinfo-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getbuffbarinfo-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetBuffBarInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getbuffbarinfo-1-display-a-snapshot-of-buff-bar---direct-script"></a>
#### 1. Display a snapshot of buff bar - direct script

**Parameters and execution flow:**

- Each line contains type, graphic, timer remainder, and text.

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-2-number-of-known-buffs---script-function"></a>
#### 2. Number of known buffs - script function

**Parameters and execution flow:**

- The size reflects the current client icons.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var buffs = UO.GetBuffBarInfo();
    UO.Print(Convert.ToString(ArrayLength(buffs)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getbuffbarinfo-3-fresh-shot-after-a-break---script-class"></a>
#### 3. Fresh shot after a break - script class

**Parameters and execution flow:**

- The new call rereads the current set; the old array remains a snapshot.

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
        var before = UO.GetBuffBarInfo();
        await Delay(1000);
        var after = UO.GetBuffBarInfo();
        UO.Print(Convert.ToString(ArrayLength(before)) + " " + Convert.ToString(ArrayLength(after)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getbuffbarinfo-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getbuffbarinfo-uogetbuffbarinfo--uogetbuffbarinfo"></a>
#### `UO.GetBuffBarInfo()` — `UO.GetBuffBarInfo()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#helper-02a5ab52bd6b37e4).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetBuffBarInfo())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetBuffBarInfo`](EN-Runtime-Helpers-3#helper-37c73cf1b3760623): `bridge.GetBuffBarInfo()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
