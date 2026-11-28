[Українська](UO-Topic-mouse-keyboard) · [Русский](RU-UO-Topic-mouse-keyboard) · [English](EN-UO-Topic-mouse-keyboard) · [Deutsch](DE-UO-Topic-mouse-keyboard) · [Français](FR-UO-Topic-mouse-keyboard) · [Italiano](IT-UO-Topic-mouse-keyboard) · [Español](ES-UO-Topic-mouse-keyboard) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard) · [日本語](JA-UO-Topic-mouse-keyboard) · [한국어](KO-UO-Topic-mouse-keyboard)

# Mouse & Keyboard

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Mouse and keyboard input. Screen coordinates, world cells, and coordinates inside a gump have different meanings.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Click | [UO.Click](EN-UO-Topic-mouse-keyboard#uo-click) |
| LClick | [UO.LClick](EN-UO-Topic-mouse-keyboard#uo-lclick) |
| RClick | [UO.RClick](EN-UO-Topic-mouse-keyboard#uo-rclick) |
| DoubleClick | [UO.LDblClick](EN-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](EN-UO-Topic-mouse-keyboard#uo-rdblclick) |
| KeyPress | [UO.KeyPress](EN-UO-Topic-mouse-keyboard#uo-keypress) |
| Press | [UO.Press](EN-UO-Topic-mouse-keyboard#uo-press) |

<a id="все-команды-темы"></a>
## All theme commands

### Input

[UO.Click](EN-UO-Topic-mouse-keyboard#uo-click) · [UO.LClick](EN-UO-Topic-mouse-keyboard#uo-lclick) · [UO.RClick](EN-UO-Topic-mouse-keyboard#uo-rclick) · [UO.LDblClick](EN-UO-Topic-mouse-keyboard#uo-ldblclick) · [UO.RDblClick](EN-UO-Topic-mouse-keyboard#uo-rdblclick) · [UO.KeyPress](EN-UO-Topic-mouse-keyboard#uo-keypress) · [UO.Press](EN-UO-Topic-mouse-keyboard#uo-press)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.LClick

[Parameters, result and all scenarios](EN-UO-Topic-mouse-keyboard#uo-lclick)

```csharp
UO.LClick(100, 100);
```

### UO.KeyPress

[Parameters, result and all scenarios](EN-UO-Topic-mouse-keyboard#uo-keypress)

```csharp
UO.KeyPress(0x70);
```

## Complete command reference

---

<a name="uo-click"></a>
## UO.Click

[Українська](UO-Topic-mouse-keyboard#uo-click) · [Русский](RU-UO-Topic-mouse-keyboard#uo-click) · [English](EN-UO-Topic-mouse-keyboard#uo-click) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-click) · [Français](FR-UO-Topic-mouse-keyboard#uo-click) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-click) · [Español](ES-UO-Topic-mouse-keyboard#uo-click) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-click) · [日本語](JA-UO-Topic-mouse-keyboard#uo-click) · [한국어](KO-UO-Topic-mouse-keyboard#uo-click)

<a name="uo-click-c-signatures"></a>
### C# signatures

```csharp
void UO.Click(object? name);
```

Sends a single click on an object via GameActions.SingleClick.

<a name="uo-click-parameters"></a>
### Parameters

- `name` — Serial of the object or supported name of self/backpack/lasttarget/saved object; numeric strings and 0x strings are resolved by runtime.

<a name="uo-click-return-value"></a>
### Return value

void - no return value.

<a name="uo-click-behavior"></a>
### Behavior

- Click resolves the link via ObjectChecked. ClickOnObject first uses Arg for serial and calls Click(int). This is a request for the item's signature/information, not DoubleClick or use of the item. The server response comes asynchronously.

<a name="uo-click-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-click-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="uo-click-1-click-on-character---direct-script"></a>
#### 1. Click on character - direct script

**Parameters and execution flow:**

- A single click is sent to self.

```csharp
UO.Click("self");
```

<a name="uo-click-2-click-last-target---script-function"></a>
#### 2. Click last target - script function

**Parameters and execution flow:**

- Before sending, the local existence of the target is checked.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-click-3-they-will-click-on-the-backpack---script-class"></a>
#### 3. They will click on the backpack - script class

**Parameters and execution flow:**

- Single clicking on a backpack does not open it like double clicking it.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-click-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**Parameters:** `name` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](EN-Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](EN-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](EN-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-keypress"></a>
## UO.KeyPress

[Українська](UO-Topic-mouse-keyboard#uo-keypress) · [Русский](RU-UO-Topic-mouse-keyboard#uo-keypress) · [English](EN-UO-Topic-mouse-keyboard#uo-keypress) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-keypress) · [Français](FR-UO-Topic-mouse-keyboard#uo-keypress) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-keypress) · [Español](ES-UO-Topic-mouse-keyboard#uo-keypress) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-keypress) · [日本語](JA-UO-Topic-mouse-keyboard#uo-keypress) · [한국어](KO-UO-Topic-mouse-keyboard#uo-keypress)

<a name="uo-keypress-c-signatures"></a>
### C# signatures

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

Synthesizes one or more virtual-key presses.

<a name="uo-keypress-parameters"></a>
### Parameters

- `key` - int virtual-key Windows, converted to byte. It is not a character string, nor is it a ID target.
- `count` — Optional number of repetitions, default 1. 0/negative - no pressing or waiting.
- `delay` - Optional pause of milliseconds after each press, including the last one; default is 105. Passed bridge.Wait without further restriction by this function.

<a name="uo-keypress-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-keypress-behavior"></a>
### Behavior

- Press forwards all forms to KeyPress. KeyPress executes a loop count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.
- Requires open Graphics ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

<a name="uo-keypress-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-keypress-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="uo-keypress-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes one or more virtual-key presses.

```csharp
UO.KeyPress(0x70);
```

<a name="uo-keypress-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Press forwards all forms to KeyPress. KeyPress executes a loop count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="uo-keypress-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires open Graphics ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-keypress-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**Parameters:** `key` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**Parameters:** `key` (Integer), `count` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**Parameters:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](EN-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](EN-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lclick"></a>
## UO.LClick

[Українська](UO-Topic-mouse-keyboard#uo-lclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-lclick) · [English](EN-UO-Topic-mouse-keyboard#uo-lclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-lclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-lclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-lclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-lclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-lclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-lclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-lclick)

<a name="uo-lclick-c-signatures"></a>
### C# signatures

```csharp
void UO.LClick(object? x, object? y);
```

Synthesizes a single mouse click: left button.

<a name="uo-lclick-parameters"></a>
### Parameters

- `x` — int X in ClassicUO window pixels, not world coordinate.
- `y` — int Y in ClassicUO window pixels, not world coordinate.

<a name="uo-lclick-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-lclick-behavior"></a>
### Behavior

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.
- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

<a name="uo-lclick-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-lclick-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="uo-lclick-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes a single mouse click: left button.

```csharp
UO.LClick(100, 100);
```

<a name="uo-lclick-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="uo-lclick-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lclick-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**Parameters:** `x` (Integer), `y` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](EN-Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](EN-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ldblclick"></a>
## UO.LDblClick

[Українська](UO-Topic-mouse-keyboard#uo-ldblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-ldblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-ldblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-ldblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-ldblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-ldblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-ldblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-ldblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-ldblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-ldblclick)

<a name="uo-ldblclick-c-signatures"></a>
### C# signatures

```csharp
void UO.LDblClick(object? x, object? y);
```

Synthesizes a double mouse click: left button.

<a name="uo-ldblclick-parameters"></a>
### Parameters

- `x` — int X in ClassicUO window pixels, not world coordinate.
- `y` — int Y in ClassicUO window pixels, not world coordinate.

<a name="uo-ldblclick-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-ldblclick-behavior"></a>
### Behavior

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up twice. There is no pause between double clicks.
- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

<a name="uo-ldblclick-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-ldblclick-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes a double mouse click: left button.

```csharp
UO.LDblClick(100, 100);
```

<a name="uo-ldblclick-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up twice. There is no pause between double clicks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="uo-ldblclick-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ldblclick-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**Parameters:** `x` (Integer), `y` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](EN-Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](EN-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-press"></a>
## UO.Press

[Українська](UO-Topic-mouse-keyboard#uo-press) · [Русский](RU-UO-Topic-mouse-keyboard#uo-press) · [English](EN-UO-Topic-mouse-keyboard#uo-press) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-press) · [Français](FR-UO-Topic-mouse-keyboard#uo-press) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-press) · [Español](ES-UO-Topic-mouse-keyboard#uo-press) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-press) · [日本語](JA-UO-Topic-mouse-keyboard#uo-press) · [한국어](KO-UO-Topic-mouse-keyboard#uo-press)

<a name="uo-press-c-signatures"></a>
### C# signatures

```csharp
void UO.Press(object? key);
void UO.Press(object? key, object? count);
void UO.Press(object? key, object? count, object? delay);
```

Synthesizes one or more virtual-key presses.

<a name="uo-press-parameters"></a>
### Parameters

- `key` - int virtual-key Windows, converted to byte. It is not a character string, nor is it a ID target.
- `count` — Optional number of repetitions, default 1. 0/negative - no pressing or waiting.
- `delay` - Optional pause of milliseconds after each press, including the last one; default is 105. Passed bridge.Wait without further restriction by this function.

<a name="uo-press-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-press-behavior"></a>
### Behavior

- Press forwards all forms to KeyPress. KeyPress executes a loop count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.
- Requires open Graphics ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

<a name="uo-press-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-press-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Press");
UO.Press(0x70);
```

<a name="uo-press-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes one or more virtual-key presses.

```csharp
UO.Press(0x70);
```

<a name="uo-press-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Press forwards all forms to KeyPress. KeyPress executes a loop count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sends user32 keybd_event down/up.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Press(0x70, 2, 250);
    return null;
}
```

<a name="uo-press-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires open Graphics ClassicUO with input focus; otherwise RequireGameInput throws an error. The click processes the current interface/macro, the result of the server command is not returned.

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
        UO.Press(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-press-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-press-uopresskey--uopressinteger"></a>
#### `UO.Press(key)` — `UO.Press(Integer)`

**Parameters:** `key` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](EN-Runtime-Helpers-8#helper-86c1ba7c248bd5b3).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-B#helper-bf13ca12b8aed727): `KeyPress(key)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Press(int key) => KeyPress(key);
```

<a name="uo-press-uopresskey-count--uopressintegerinteger"></a>
#### `UO.Press(key, count)` — `UO.Press(Integer,Integer)`

**Parameters:** `key` (Integer), `count` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](EN-Runtime-Helpers-4#helper-49017d38d65f4f75).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, count)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count) => KeyPress(key, count);
```

<a name="uo-press-uopresskey-count-delay--uopressintegerintegerinteger"></a>
#### `UO.Press(key, count, delay)` — `UO.Press(Integer,Integer,Integer)`

**Parameters:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Press`](EN-Runtime-Helpers-A#helper-a21a08da92d099ca).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](EN-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, delay)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Press(int key, int count, int delay) => KeyPress(key, count, delay);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-rclick"></a>
## UO.RClick

[Українська](UO-Topic-mouse-keyboard#uo-rclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rclick)

<a name="uo-rclick-c-signatures"></a>
### C# signatures

```csharp
void UO.RClick(object? x, object? y);
```

Synthesizes a single mouse click: right button.

<a name="uo-rclick-parameters"></a>
### Parameters

- `x` — int X in ClassicUO window pixels, not world coordinate.
- `y` — int Y in ClassicUO window pixels, not world coordinate.

<a name="uo-rclick-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-rclick-behavior"></a>
### Behavior

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.
- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

<a name="uo-rclick-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-rclick-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.RClick");
UO.RClick(100, 100);
```

<a name="uo-rclick-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes a single mouse click: right button.

```csharp
UO.RClick(100, 100);
```

<a name="uo-rclick-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up once. There is no pause between double clicks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RClick(x, y);
    return null;
}
```

<a name="uo-rclick-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rclick-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-rclick-uorclickx-y--uorclickintegerinteger"></a>
#### `UO.RClick(x, y)` — `UO.RClick(Integer,Integer)`

**Parameters:** `x` (Integer), `y` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RClick`](EN-Runtime-Helpers-E#helper-edca463230848e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RClick`](EN-Runtime-Helpers-3#helper-37aafedad230a938): `bridge.RClick(x, y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void RClick(int x, int y) => bridge.RClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-rdblclick"></a>
## UO.RDblClick

[Українська](UO-Topic-mouse-keyboard#uo-rdblclick) · [Русский](RU-UO-Topic-mouse-keyboard#uo-rdblclick) · [English](EN-UO-Topic-mouse-keyboard#uo-rdblclick) · [Deutsch](DE-UO-Topic-mouse-keyboard#uo-rdblclick) · [Français](FR-UO-Topic-mouse-keyboard#uo-rdblclick) · [Italiano](IT-UO-Topic-mouse-keyboard#uo-rdblclick) · [Español](ES-UO-Topic-mouse-keyboard#uo-rdblclick) · [繁體中文](ZH-TW-UO-Topic-mouse-keyboard#uo-rdblclick) · [日本語](JA-UO-Topic-mouse-keyboard#uo-rdblclick) · [한국어](KO-UO-Topic-mouse-keyboard#uo-rdblclick)

<a name="uo-rdblclick-c-signatures"></a>
### C# signatures

```csharp
void UO.RDblClick(object? x, object? y);
```

Synthesizes a double mouse click: right button.

<a name="uo-rdblclick-parameters"></a>
### Parameters

- `x` — int X in ClassicUO window pixels, not world coordinate.
- `y` — int Y in ClassicUO window pixels, not world coordinate.

<a name="uo-rdblclick-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-rdblclick-behavior"></a>
### Behavior

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up twice. There is no pause between double clicks.
- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

<a name="uo-rdblclick-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-rdblclick-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.RDblClick");
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Synthesizes a double mouse click: right button.

```csharp
UO.RDblClick(100, 100);
```

<a name="uo-rdblclick-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge calls WarpMouse(x,y), updates Mouse.Position and SDL_WarpMouseInWindow, then MouseButton down/up twice. There is no pause between double clicks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.RDblClick(x, y);
    return null;
}
```

<a name="uo-rdblclick-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Requires an open ClassicUO graphics window with input focus; otherwise RequireGameInput throws InvalidOperationException. user32 mouse_event is available on Windows. The button/object under the dot depends on the current interface.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.RDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-rdblclick-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-rdblclick-uordblclickx-y--uordblclickintegerinteger"></a>
#### `UO.RDblClick(x, y)` — `UO.RDblClick(Integer,Integer)`

**Parameters:** `x` (Integer), `y` (Integer)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RDblClick`](EN-Runtime-Helpers-6#helper-6a68a1150730bca4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RDblClick`](EN-Runtime-Helpers-E#helper-e9d0cde1421da7f8): `bridge.RDblClick(x, y)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void RDblClick(int x, int y) => bridge.RDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
