[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Quests & Virtues

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

General client requests for quests and virtues. Age of Power server missions are described in a separate section of the Wiki.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| QuestRequest | [UO.QuestRequest](EN-UO-Topic-quests-virtues#uoquestrequest) |
| Quest Arrow | [UO.GetQuestArrow](EN-UO-Topic-quests-virtues#uogetquestarrow-1) |
| Virtues Gump | [UO.ReqVirtuesGump](EN-UO-Topic-quests-virtues#uoreqvirtuesgump) |
| UseVirtue | [UO.UseVirtue](EN-UO-Topic-quests-virtues#uousevirtue-1) |

<a id="все-команды-темы"></a>
## All theme commands

### Quests / Virtues

[UO.QuestRequest](EN-UO-Topic-quests-virtues#uoquestrequest) · [UO.GetQuestArrow](EN-UO-Topic-quests-virtues#uogetquestarrow-1) · [UO.ReqVirtuesGump](EN-UO-Topic-quests-virtues#uoreqvirtuesgump) · [UO.UseVirtue](EN-UO-Topic-quests-virtues#uousevirtue-1)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetQuestArrow

[Parameters, result and all scenarios](EN-UO-Topic-quests-virtues#uogetquestarrow-1)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Parameters, result and all scenarios](EN-UO-Topic-quests-virtues#uousevirtue-1)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

## Complete command reference

---

<a name="uo-getquestarrow"></a>
## UO.GetQuestArrow

[Українська](UO-Topic-quests-virtues#uogetquestarrow-1) · [Русский](RU-UO-Topic-quests-virtues#uogetquestarrow-1) · [English](EN-UO-Topic-quests-virtues#uogetquestarrow-1) · [Deutsch](DE-UO-Topic-quests-virtues#uogetquestarrow-1) · [Français](FR-UO-Topic-quests-virtues#uogetquestarrow-1) · [Italiano](IT-UO-Topic-quests-virtues#uogetquestarrow-1) · [Español](ES-UO-Topic-quests-virtues#uogetquestarrow-1) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uogetquestarrow-1) · [日本語](JA-UO-Topic-quests-virtues#uogetquestarrow-1) · [한국어](KO-UO-Topic-quests-virtues#uogetquestarrow-1)

<a name="uo-getquestarrow-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? point);
```

Reads the position of the server task arrow. Allows the script to know where the arrow received from the server is pointing; She doesn't read the Track command.

<a name="uo-getquestarrow-parameters"></a>
### Parameters

- `point` - Deprecated optional placeholder. The UO.GetQuestArrow(point) form is retained for compatibility; the argument is not read or modified. Use UO.GetQuestArrow() and its return array.

<a name="uo-getquestarrow-return-value"></a>
### Return value

Array [exists, x, y], exactly three integers. [0] - 1 (true), if there is a server arrow, otherwise 0 (false); [1] - X, [2] - Y. Without arrow [0, 0, 0]. Only the [0] field is a logical attribute; the entire array is not bool. If there are several arrows, the first saved one is read, there is no choice by ID.

<a name="uo-getquestarrow-behavior"></a>
### Behavior

- Server and local arrows are stored separately. Track(0) does not remove the server arrow. Without graphics, the marker is saved and appears when the window is opened. Closing the game window does not remove markers; breaking the connection clears them. The server can move or remove its arrow. Coordinates do not prove that the goal is achievable.
- Cell coordinates on the current map, not window pixels. Z and map number are not accepted. Select an existing point on your map; the team does not check terrain, plot a route, or follow a moving target.
- Deprecated optional placeholder. The UO.GetQuestArrow(point) form is retained for compatibility; the argument is not read or modified. Use UO.GetQuestArrow() and its return array.

<a name="uo-getquestarrow-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getquestarrow-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetQuestArrow();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getquestarrow-1-direct-application---direct-script"></a>
#### 1. Direct application - direct script

**Parameters and execution flow:**

- First, [0] is checked; then [1]/[2] can be read as X/Y. Don't pass the entire array as serial or bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquestarrow-2-game-condition---scenario-function"></a>
#### 2. Game condition - scenario function

**Parameters and execution flow:**

- Copies the coordinates of the server arrow to the local Track marker. This is not a movement. If the server later moves the arrow, the local one will remain at the same point.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquestarrow-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- ArrowDistance returns the distance UO.GetDistance(x,y) to the server point or −1 if there is no arrow. At a distance of up to two cells, only the local Track is removed, the server arrow remains.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getquestarrow-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getquestarrow-uogetquestarrow--uogetquestarrow"></a>
#### `UO.GetQuestArrow()` — `UO.GetQuestArrow()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Array`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](EN-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a name="uo-getquestarrow-uogetquestarrowpoint--uogetquestarrowany"></a>
#### `UO.GetQuestArrow(point)` — `UO.GetQuestArrow(Any)`

**Parameters:** `point` (Any)

**Result:** `dynamic` / `Array`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](EN-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-questrequest"></a>
## UO.QuestRequest

[Українська](UO-Topic-quests-virtues#uoquestrequest) · [Русский](RU-UO-Topic-quests-virtues#uoquestrequest) · [English](EN-UO-Topic-quests-virtues#uoquestrequest) · [Deutsch](DE-UO-Topic-quests-virtues#uoquestrequest) · [Français](FR-UO-Topic-quests-virtues#uoquestrequest) · [Italiano](IT-UO-Topic-quests-virtues#uoquestrequest) · [Español](ES-UO-Topic-quests-virtues#uoquestrequest) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uoquestrequest) · [日本語](JA-UO-Topic-quests-virtues#uoquestrequest) · [한국어](KO-UO-Topic-quests-virtues#uoquestrequest)

<a name="uo-questrequest-c-signatures"></a>
### C# signatures

```csharp
void UO.QuestRequest();
```

Requests the server task menu.

<a name="uo-questrequest-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-questrequest-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-questrequest-behavior"></a>
### Behavior

- QuestRequest passes GameActions.RequestQuestMenu(_world) to the game thread. The team does not read or create tasks.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="uo-questrequest-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-questrequest-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.QuestRequest");
UO.QuestRequest();
```

<a name="uo-questrequest-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the server task menu.

```csharp
UO.QuestRequest();
```

<a name="uo-questrequest-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- QuestRequest passes GameActions.RequestQuestMenu(_world) to the game thread. The team does not read or create tasks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.QuestRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-questrequest-3-full-helper-function---script-class"></a>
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
        UO.QuestRequest();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-questrequest-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-questrequest-uoquestrequest--uoquestrequest"></a>
#### `UO.QuestRequest()` — `UO.QuestRequest()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-ff20f15b59b31eb1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`](EN-Runtime-Helpers-D#helper-da6b3ab7c1fdb4cf): `bridge.QuestRequest()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "questrequest": bridge.QuestRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqvirtuesgump"></a>
## UO.ReqVirtuesGump

[Українська](UO-Topic-quests-virtues#uoreqvirtuesgump) · [Русский](RU-UO-Topic-quests-virtues#uoreqvirtuesgump) · [English](EN-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Deutsch](DE-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Français](FR-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Italiano](IT-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Español](ES-UO-Topic-quests-virtues#uoreqvirtuesgump) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uoreqvirtuesgump) · [日本語](JA-UO-Topic-quests-virtues#uoreqvirtuesgump) · [한국어](KO-UO-Topic-quests-virtues#uoreqvirtuesgump)

<a name="uo-reqvirtuesgump-c-signatures"></a>
### C# signatures

```csharp
void UO.ReqVirtuesGump();
```

Requests a character's virtues window.

<a name="uo-reqvirtuesgump-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-reqvirtuesgump-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-reqvirtuesgump-behavior"></a>
### Behavior

- RequestVirtuesGump, if there is a Player, calls ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="uo-reqvirtuesgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-reqvirtuesgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ReqVirtuesGump");
UO.ReqVirtuesGump();
```

<a name="uo-reqvirtuesgump-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests a character's virtues window.

```csharp
UO.ReqVirtuesGump();
```

<a name="uo-reqvirtuesgump-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- RequestVirtuesGump, if there is a Player, calls ReplyGump with gumpID=0x1CD, button=1 and serial character. Without Player there is no request.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-reqvirtuesgump-3-full-helper-function---script-class"></a>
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
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqvirtuesgump-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-reqvirtuesgump-uoreqvirtuesgump--uoreqvirtuesgump"></a>
#### `UO.ReqVirtuesGump()` — `UO.ReqVirtuesGump()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-a6d8fc3e1551d9d6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`](EN-Runtime-Helpers-6#helper-6289b0b09ce205e6): `bridge.RequestVirtuesGump()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "reqvirtuesgump": bridge.RequestVirtuesGump(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-usevirtue"></a>
## UO.UseVirtue

[Українська](UO-Topic-quests-virtues#uousevirtue-1) · [Русский](RU-UO-Topic-quests-virtues#uousevirtue-1) · [English](EN-UO-Topic-quests-virtues#uousevirtue-1) · [Deutsch](DE-UO-Topic-quests-virtues#uousevirtue-1) · [Français](FR-UO-Topic-quests-virtues#uousevirtue-1) · [Italiano](IT-UO-Topic-quests-virtues#uousevirtue-1) · [Español](ES-UO-Topic-quests-virtues#uousevirtue-1) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uousevirtue-1) · [日本語](JA-UO-Topic-quests-virtues#uousevirtue-1) · [한국어](KO-UO-Topic-quests-virtues#uousevirtue-1)

<a name="uo-usevirtue-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.UseVirtue(object? virtueName);
```

Requests the application of virtue.

<a name="uo-usevirtue-parameters"></a>
### Parameters

- `virtueName` — The name honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality is case insensitive, with outer spaces removed, or double text ID 1..8.

<a name="uo-usevirtue-return-value"></a>
### Return value

Numeric flag int: 1 - valid ID 1..8 sent via Send_InvokeVirtueRequest; 0 - unknown name/invalid ID. This is not confirmation of the server effect.

<a name="uo-usevirtue-behavior"></a>
### Behavior

- The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing of this function uses int.TryParse, not 0x conversion.
- The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.

<a name="uo-usevirtue-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-usevirtue-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.UseVirtue("Honor");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-usevirtue-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the application of virtue.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

<a name="uo-usevirtue-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- The names correspond to ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing of this function uses int.TryParse, not 0x conversion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

<a name="uo-usevirtue-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The team itself does not set a follow-up goal or check virtue points/availability; this is determined by the server.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-usevirtue-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-usevirtue-uousevirtuevirtuename--uousevirtueany"></a>
#### `UO.UseVirtue(virtueName)` — `UO.UseVirtue(Any)`

**Parameters:** `virtueName` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#helper-4b1bdd32ce5382e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](EN-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
