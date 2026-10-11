[Українська](API-UO-NewMoveXY) · [Русский](RU-API-UO-NewMoveXY) · [English](EN-API-UO-NewMoveXY) · [Deutsch](DE-API-UO-NewMoveXY) · [Français](FR-API-UO-NewMoveXY) · [Italiano](IT-API-UO-NewMoveXY) · [Español](ES-API-UO-NewMoveXY) · [繁體中文](ZH-TW-API-UO-NewMoveXY) · [日本語](JA-API-UO-NewMoveXY) · [한국어](KO-API-UO-NewMoveXY)

# UO.NewMoveXY

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
```

Moves the character to X/Y, waits for the end and checks the achievement of the goal; supports additional restrictions and callbacks.

## Parameters

- `Xdst` — World X coordinate of destination, 0..65535. This is not serial and not a position inside the gump.
- `x` — World X coordinate of destination, 0..65535. This is not serial and not a position inside the gump.
- `Ydst` — World Y coordinate of destination, 0..65535.
- `y` — World Y coordinate of destination, 0..65535.
- `Optimized` - true - normal mode of searching and checking the path forward; false - reduced heuristics and closest step checking. false does not disable obstacle avoidance.
- `Accuracy` — Tolerance for X and Y in cells: both deviations must fit within it. The value is limited to the range 0..20; 0 requires precise X/Y.
- `Running` - true/1 - run request, false/0 - step. Server motion delays persist; It's not a speed multiplier.
- `timeout` — Optional wait limit in milliseconds; a missing argument, 0 and a negative value indicate the absence of this additional limit.
- `maxSteps` — Optional limit of observed position changes, not network packets. 0/negative/absent - without this limit. There may be several steps between polls, so this is not an accurate cell counter.
- `maxDistance` — Optional limit on the initial distance max(abs(dx),abs(dy)) to the target. 0/absence disables it. This is not the allowed deviation during the traversal and not the length of the found path.
- `AccuracyZ` — Height tolerance: abs(actual Z - required Z), limited by 0..255. Zero requires a precise altitude; 255 essentially disables the Z limit. For NewMoveXY the target Z is equal to the character's Z when summoned; default tolerance is 255.
- `avoidMobiles` — Optional flag: true prohibits passing through the characters being taken into account; false allows the attempt. Without an argument, moveThroughNPC is used. The server may still deny access.
- `openDoors` — Optional flag for opening doors along the way. Without an argument, moveOpenDoor is used; true does not provide access to locked doors.
- `stopOnStuck` - true completes the movement with 0, if after planning approximately 1000 ms X/Y/Z have not changed. Active search and recalculation portions reset this timer; the separate timeout continues to operate. Default is false.

## Return value

int 1 - at the end of the check the character is in the given X/Y/Z tolerance, including when he was already there before the challenge. int 0 - invalid coordinates, trigger failure, unreached point, or triggered stop condition. This is not a number of steps or serial; In case of emergency cancellation, the procedure is aborted instead of returning normally 0.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- The complete A* route is built before the first step, in short portions between client updates. When Optimized=true the next 4 cells of the path are checked; when false is the nearest step. This is a check of the already calculated path, and not the distance of the entire route and not the detour sliders when moving the mouse.
- Server failure DenyWalk or a new obstacle requests a recalculation from the current position after completing the queue of steps. The number of repetitions and recalculation frequency are limited; no path may end the movement with 0.
- The route belongs to the procedure that started it: its emergency stop cancels the remaining automatic path. If another run or user has already replaced the route, canceling the previous owner does not affect the new route. Steps already sent are not recalled.
- SetBadLocation and SetBadObject are used as a snapshot of the current runtime's prohibitions when the route is started. They are saved during its internal recalculation. Changing or clearing lists affects the next route, rather than overwriting one already in progress.
- After accepting the request, the call waits on the script thread. The initial search and recalculation are performed on the game stream in chunks: a maximum of 32 node expansion and a soft budget of about 1 ms per chunk. One complex cell check or card reading can exceed this budget. Between portions, the client continues to update; the total search limit remains 10000 nodes.
- timeout is counted after the request is accepted and includes subsequent portions of search and recalculation. stopOnStuck does not consider a running search to be a character stuck; After planning is completed, no position changes are taken into account again. The final 1/0 checks the actual coordinates, not just the readiness of the path.
- The result takes into account the local position of the client; subsequent server correction is still possible. Running competing movement commands from different routines changes the character's overall route.
- The settings moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost and moveBetweenTwoCorners affect the performance. Explicit avoidMobiles/openDoors override the corresponding values ​​for this call.
- Result 0 does not indicate the exact cause. Check coordinates, connection, stamina and log; do not repeat the movement endlessly without UO.Wait and a limit of attempts.
- The main bridge records the request number, player/Pathfinder/map instances, and map index. A new request, context change, or final refusal gives 0; the check is repeated after reading the coordinates and the last callback. Timeout, maxSteps and callback=0 only stop the saved request, not a new foreign route. Temporary Blocked, while recovery is still active, does not lose possession: the wait continues. For external legacy-bridge without IApiMovementOwnershipBridge, the previous compatible mechanism is retained.
- The general Pathfinder stores up to 8 temporary X/Y/Z directional prohibitions for 2000 ms, only on rejected movement of the corresponding active request. Rotation, unknown sequence, resynchronization and old/foreign request do not create such a prohibition. A new external request and loss of map/player context clears them. Loaded geometry search attempts to bypass the transition; it's not knowing all the server obstacles. Without changing the player's X/Y/Z, up to 8 internal recalculations are allowed with a pause of at least 40 ms. There is no complete path or this budget has been exhausted - the route ends. The coordinate task then completes after processing the submitted steps; mobile-Follow may try again due to its delay.

The step callback in C# is explicitly registered via RegisterStepCallback(name, Func<int,int,int,bool>) or Func<int,int,int,int>. The x/y/z coordinates are transmitted as int; false/0 stops the route, true/non-zero number continues. The registration is valid in the current execution and is released with it.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Reach the next point and check the result - direct script

**Parameters and execution flow:**

- x/y — world target; Optimized=true, Accuracy=0 require precise X/Y, Running=false specifies walking.
- ok — int 1 or 0, not the number of cells passed. The target must be available on the current map.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Running with Time and Distance Limit - Script Function

**Parameters and execution flow:**

- 1445/1690 - example of a goal; Accuracy=1 allows nearby parking. Running=true. StepCallback=0 disables callback.
- timeout=5000 ms; maxSteps=100 observed movements; maxDistance=30 is checked from the origin.
- AccuracyZ=255 does not require a floor; avoidMobiles=true, openDoors=true, stopOnStuck=true include these conditions.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

### 3. Test endurance in callback - script class

**Parameters and execution flow:**

- StepCallback="AfterStep" receives three coordinates. The RegisterStepCallback registration associates the name with the bool delegate. When Stamina <= 10 it returns false and stops moving; true continues the route.
- timeout=5000 ms limits the wait. Callback is called after a change is noticed, and is not guaranteed for every network step; Do not do a long wait or a new route in it.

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
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

### 4. GoToPoint: complete helper function code and Main - direct script

**Parameters and execution flow:**

- GoToPoint is a helper function for this example only. Its four parameters x/y/accuracy/running are described above the function declaration; the complete body of the function is in the same copied block.
- Main evaluates the target and calls GoToPoint. It adds optimized=true, callback=0, timeout=8000 and maxSteps=100, calls NewMoveXY once and passes the returned int back to Main.
- NewMoveXY is a built-in client command. Its A* search, patency check and processing of server steps are implemented in the client, and not in additional hidden procedures of this script.
- In this example, callback is disabled. If another example specifies a callback name or calls an additional script function, its definition must also be given in its entirety.
- In C# check if (reached != 0); a numerical result of 0 indicates failure. A direct comparison of int with bool is not acceptable. An emergency cancellation interrupts execution and is not required to return false.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
