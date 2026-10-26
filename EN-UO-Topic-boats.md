[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# Boats

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Controlling the movement and stopping of the boat; Team availability is determined by the current boat and server.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| MoveBoat | [UO.MoveBoat](EN-UO-Topic-boats#uomoveboat-1) |
| StopBoat | [UO.StopBoat](EN-UO-Topic-boats#uostopboat-1) |

<a id="все-команды-темы"></a>
## All theme commands

### Boat Control

[UO.MoveBoat](EN-UO-Topic-boats#uomoveboat-1) · [UO.StopBoat](EN-UO-Topic-boats#uostopboat-1)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.MoveBoat

[Parameters, result and all scenarios](EN-UO-Topic-boats#uomoveboat-1)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[Parameters, result and all scenarios](EN-UO-Topic-boats#uostopboat-1)

```csharp
UO.StopBoat();
```

## Complete command reference

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uomoveboat-1) · [Русский](RU-UO-Topic-boats#uomoveboat-1) · [English](EN-UO-Topic-boats#uomoveboat-1) · [Deutsch](DE-UO-Topic-boats#uomoveboat-1) · [Français](FR-UO-Topic-boats#uomoveboat-1) · [Italiano](IT-UO-Topic-boats#uomoveboat-1) · [Español](ES-UO-Topic-boats#uomoveboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uomoveboat-1) · [日本語](JA-UO-Topic-boats#uomoveboat-1) · [한국어](KO-UO-Topic-boats#uomoveboat-1)

<a name="uo-moveboat-c-signatures"></a>
### C# signatures

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

Requests the direction and speed of the boat.

<a name="uo-moveboat-parameters"></a>
### Parameters

- `direction` - int, low 3 bits specify the direction 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` - int, limited to 0..255 and reduced to byte; 0—stop request. Protocol code, not speed in cells/second.

<a name="uo-moveboat-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-moveboat-behavior"></a>
### Behavior

- Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.
- Does not move the character through Pathfinder, does not wait for a step, and does not return boat coordinates. The server may reject the request.

<a name="uo-moveboat-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-moveboat-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the direction and speed of the boat.

```csharp
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.MoveBoat calls BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). The current boat and control rights are determined by the client/server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="uo-moveboat-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Does not move the character through Pathfinder, does not wait for a step, and does not return boat coordinates. The server may reject the request.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveboat-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**Parameters:** `direction` (Any), `speed` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](EN-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uostopboat-1) · [Русский](RU-UO-Topic-boats#uostopboat-1) · [English](EN-UO-Topic-boats#uostopboat-1) · [Deutsch](DE-UO-Topic-boats#uostopboat-1) · [Français](FR-UO-Topic-boats#uostopboat-1) · [Italiano](IT-UO-Topic-boats#uostopboat-1) · [Español](ES-UO-Topic-boats#uostopboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uostopboat-1) · [日本語](JA-UO-Topic-boats#uostopboat-1) · [한국어](KO-UO-Topic-boats#uostopboat-1)

<a name="uo-stopboat-c-signatures"></a>
### C# signatures

```csharp
void UO.StopBoat();
```

Requests the boat to stop moving.

<a name="uo-stopboat-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-stopboat-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-stopboat-behavior"></a>
### Behavior

- StopBoat calls BoatMovingManager.MoveRequest with Player.Direction (or North without Player) and speed=0. The request does not return the server position of the boat.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="uo-stopboat-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-stopboat-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="uo-stopboat-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests the boat to stop moving.

```csharp
UO.StopBoat();
```

<a name="uo-stopboat-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- StopBoat calls BoatMovingManager.MoveRequest with Player.Direction (or North without Player) and speed=0. The request does not return the server position of the boat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stopboat-3-full-helper-function---script-class"></a>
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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stopboat-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](EN-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
