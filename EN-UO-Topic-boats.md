[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# Boats

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Controlling the movement and stopping of the boat; Team availability is determined by the current boat and server.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| MoveBoat | [UO.MoveBoat](EN-UO-Topic-boats#uo-moveboat) |
| StopBoat | [UO.StopBoat](EN-UO-Topic-boats#uo-stopboat) |

<a id="все-команды-темы"></a>
## All theme commands

### Boat Control

[UO.MoveBoat](EN-UO-Topic-boats#uo-moveboat) · [UO.StopBoat](EN-UO-Topic-boats#uo-stopboat)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.MoveBoat

[Parameters, result and all scenarios](EN-UO-Topic-boats#uo-moveboat)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[Parameters, result and all scenarios](EN-UO-Topic-boats#uo-stopboat)

```csharp
UO.StopBoat();
```

## Complete command reference

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uo-moveboat) · [Русский](RU-UO-Topic-boats#uo-moveboat) · [English](EN-UO-Topic-boats#uo-moveboat) · [Deutsch](DE-UO-Topic-boats#uo-moveboat) · [Français](FR-UO-Topic-boats#uo-moveboat) · [Italiano](IT-UO-Topic-boats#uo-moveboat) · [Español](ES-UO-Topic-boats#uo-moveboat) · [繁體中文](ZH-TW-UO-Topic-boats#uo-moveboat) · [日本語](JA-UO-Topic-boats#uo-moveboat) · [한국어](KO-UO-Topic-boats#uo-moveboat)

<a name="uo-moveboat-c-signatures"></a>
### C# signatures

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Requests the direction and speed of the boat.

<a name="uo-moveboat-parameters"></a>
### Parameters

- `Direction` - int, low 3 bits specify the direction 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, limited to 0..255 and reduced to byte; 0—stop request. Protocol code, not speed in cells/second.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uo-stopboat) · [Русский](RU-UO-Topic-boats#uo-stopboat) · [English](EN-UO-Topic-boats#uo-stopboat) · [Deutsch](DE-UO-Topic-boats#uo-stopboat) · [Français](FR-UO-Topic-boats#uo-stopboat) · [Italiano](IT-UO-Topic-boats#uo-stopboat) · [Español](ES-UO-Topic-boats#uo-stopboat) · [繁體中文](ZH-TW-UO-Topic-boats#uo-stopboat) · [日本語](JA-UO-Topic-boats#uo-stopboat) · [한국어](KO-UO-Topic-boats#uo-stopboat)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```
