[Українська](UO-Topic-client-connection) · [Русский](RU-UO-Topic-client-connection) · [English](EN-UO-Topic-client-connection) · [Deutsch](DE-UO-Topic-client-connection) · [Français](FR-UO-Topic-client-connection) · [Italiano](IT-UO-Topic-client-connection) · [Español](ES-UO-Topic-client-connection) · [繁體中文](ZH-TW-UO-Topic-client-connection) · [日本語](JA-UO-Topic-client-connection) · [한국어](KO-UO-Topic-client-connection)

# Client & Connection

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Connection, world entry status, latency, server address and character list.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Connect | [UO.Connect](EN-UO-Topic-client-connection#uo-connect) |
| Disconnect | [UO.Disconnect](EN-UO-Topic-client-connection#uo-disconnect) |
| Connected | [UO.Connected](EN-UO-Topic-client-connection#uo-connected) |
| Online | [UO.Online](EN-UO-Topic-client-connection#uo-online) |
| Ping | [UO.GetPing](EN-UO-Topic-client-connection#uo-getping) |
| Server IP | [UO.GameServerIPString](EN-UO-Topic-client-connection#uo-gameserveripstring) |
| Shard Name | [UO.ShardName](EN-UO-Topic-client-connection#uo-shardname) |
| Shard Path | [UO.ShardPath](EN-UO-Topic-client-connection#uo-shardpath) |
| Characters List | [UO.GetCharsListForShard](EN-UO-Topic-client-connection#uo-getcharslistforshard) |
| Resend | [UO.Resend](EN-UO-Topic-client-connection#uo-resend) |
| CheckLag | [UO.CheckLag](EN-UO-Topic-client-connection#uo-checklag) |

<a id="все-команды-темы"></a>
## All theme commands

### Connection

[UO.Connect](EN-UO-Topic-client-connection#uo-connect) · [UO.Disconnect](EN-UO-Topic-client-connection#uo-disconnect) · [UO.Connected](EN-UO-Topic-client-connection#uo-connected) · [UO.Online](EN-UO-Topic-client-connection#uo-online) · [UO.IsOnline](EN-UO-Topic-client-connection#uo-isonline) · [UO.ConnectedTime](EN-UO-Topic-client-connection#uo-connectedtime) · [UO.DisconnectedTime](EN-UO-Topic-client-connection#uo-disconnectedtime) · [UO.GetPing](EN-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](EN-UO-Topic-client-connection#uo-checklag) · [UO.GameServerIPString](EN-UO-Topic-client-connection#uo-gameserveripstring) · [UO.ShardName](EN-UO-Topic-client-connection#uo-shardname) · [UO.ShardPath](EN-UO-Topic-client-connection#uo-shardpath) · [UO.GetCharsListForShard](EN-UO-Topic-client-connection#uo-getcharslistforshard) · [UO.Resend](EN-UO-Topic-client-connection#uo-resend) · [UO.CloseUO](EN-UO-Topic-client-connection#uo-closeuo)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Connected

[Parameters, result and all scenarios](EN-UO-Topic-client-connection#uo-connected)

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GameServerIPString

[Parameters, result and all scenarios](EN-UO-Topic-client-connection#uo-gameserveripstring)

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

## Complete command reference

---

<a name="uo-checklag"></a>
## UO.CheckLag

[Українська](UO-Topic-client-connection#uo-checklag) · [Русский](RU-UO-Topic-client-connection#uo-checklag) · [English](EN-UO-Topic-client-connection#uo-checklag) · [Deutsch](DE-UO-Topic-client-connection#uo-checklag) · [Français](FR-UO-Topic-client-connection#uo-checklag) · [Italiano](IT-UO-Topic-client-connection#uo-checklag) · [Español](ES-UO-Topic-client-connection#uo-checklag) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-checklag) · [日本語](JA-UO-Topic-client-connection#uo-checklag) · [한국어](KO-UO-Topic-client-connection#uo-checklag)

<a name="uo-checklag-c-signatures"></a>
### C# signatures

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? timeoutMS);
int UO.CheckLag(object? timeout, object? retries);
```

Checks whether a fresh response from the game server has been received within the allotted time. Convenient before continuing the script after a network delay.

<a name="uo-checklag-parameters"></a>
### Parameters

- `timeout` — timeout / timeoutMS — waiting time for one attempt in milliseconds, converted to int. A negative value is limited to zero. With 0 the request can be sent, but there is no expectation of a response; It's not an infinite timeout.
- `timeoutMS` — timeout / timeoutMS — waiting time for one attempt in milliseconds, converted to int. A negative value is limited to zero. With 0 the request can be sent, but there is no expectation of a response; It's not an infinite timeout.
- `retries` - retries - TOTAL number of attempts, not the number of additional repetitions. Converts to int and is limited from below to one. For example, (250, 3) - up to three attempts at 250 ms; a successful response completes the check early.

<a name="uo-checklag-return-value"></a>
### Return value

Numeric flag int: 1 (condition met) - fresh response received; 0 (condition not met) - the request is impossible or the time limit has expired. Single parameter registration object? actually returns this int. This is not the ping value or the number of attempts.

<a name="uo-checklag-behavior"></a>
### Behavior

- CheckLag() makes one attempt, waiting up to 10000 ms. CheckLag(timeoutMS) - one attempt with the specified expectation. CheckLag(timeout, retries) repeats the check until success or the total number of attempts is exhausted.
- Waiting delays the calling script rather than confirming the game action. The command does not reconnect and does not change network settings. The server may not respond to echo: failure in itself does not prove the connection has broken. The timing also depends on the flow scheduling; Don't call active checking on every frame. Stopping the script interrupts the wait.
- [UO.GetPing](EN-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](EN-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](EN-UO-Topic-client-connection#uo-isonline)

<a name="uo-checklag-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-checklag-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.CheckLag();
UO.Print("CheckLag: " + Convert.ToString(result));
```

<a name="uo-checklag-1-checklag---1---direct-script"></a>
#### 1. CheckLag - 1 - direct script

**Parameters and execution flow:**

- A form without parameters can wait up to 10 seconds. true means a fresh echo response. Hiding is called by a separate command and can be overridden by game mechanics.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-checklag-2-checklag--2--script-function"></a>
#### 2. CheckLag — 2 — script function

**Parameters and execution flow:**

- 250 — waiting for one attempt, 3 — total attempts. If successful, no further attempts are made; with 0 the script does not continue. This is not a 250 ms ping measurement or three additional repeats.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-checklag-3-checklag---3---scenario-class"></a>
#### 3. CheckLag - 3 - scenario class

**Parameters and execution flow:**

- CanContinue(timeoutMs, attempts) first checks UO.IsOnline, then the latest answer. false and 0 are equivalent for this predicate. 500 ms and 2 attempts are specified separately; The function does not trigger automatic reconnection.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-checklag-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-checklag-uochecklag--uochecklag"></a>
#### `UO.CheckLag()` — `UO.CheckLag()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](EN-Runtime-Helpers-5#helper-5b8ef4d5ca9a4cd5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](EN-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(10_000)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CheckLag() => bridge.CheckLag(10_000);
```

<a name="uo-checklag-uochecklagtimeoutms--uochecklagany"></a>
#### `UO.CheckLag(timeoutMS)` — `UO.CheckLag(Any)`

**Parameters:** `timeoutMS` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-8#helper-80a2a28531973060).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](EN-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(Arg(0, 10_000))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, 10_000)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "checklag": return new InjectionValue(bridge.CheckLag(Arg(0, 10_000)));
```

<a name="uo-checklag-uochecklagtimeout-retries--uochecklaganyany"></a>
#### `UO.CheckLag(timeout, retries)` — `UO.CheckLag(Any,Any)`

**Parameters:** `timeout` (Any), `retries` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.CheckLag`](EN-Runtime-Helpers-7#helper-756e27fce6e13197).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckLag`](EN-Runtime-Helpers-C#helper-c0511d537dcbec22): `bridge.CheckLag(timeoutMs)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int CheckLag(InjectionValue timeout, InjectionValue retries)

        {

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int attempts = Math.Max(1, NumberConversions.ToInt(retries));

            for (int attempt = 0; attempt < attempts; attempt++)

            {

                if (bridge.CheckLag(timeoutMs) != 0)

                    return 1;

            }

            return 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeuo"></a>
## UO.CloseUO

[Українська](UO-Topic-client-connection#uo-closeuo) · [Русский](RU-UO-Topic-client-connection#uo-closeuo) · [English](EN-UO-Topic-client-connection#uo-closeuo) · [Deutsch](DE-UO-Topic-client-connection#uo-closeuo) · [Français](FR-UO-Topic-client-connection#uo-closeuo) · [Italiano](IT-UO-Topic-client-connection#uo-closeuo) · [Español](ES-UO-Topic-client-connection#uo-closeuo) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-closeuo) · [日本語](JA-UO-Topic-client-connection#uo-closeuo) · [한국어](KO-UO-Topic-client-connection#uo-closeuo)

<a name="uo-closeuo-c-signatures"></a>
### C# signatures

```csharp
void UO.CloseUO();
```

Requests the current client application to exit via Client.Game.Exit.

<a name="uo-closeuo-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-closeuo-return-value"></a>
### Return value

void - no return value.

<a name="uo-closeuo-behavior"></a>
### Behavior

- CloseUO is sent to the same bridge.CloseHandle. Exit is executed on the game thread; if Client.Game is missing, there is no action. The command is not a shutdown of a separate gump.

<a name="uo-closeuo-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-closeuo-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="uo-closeuo-1-terminate-client---direct-script"></a>
#### 1. Terminate Client - Direct Script

**Parameters and execution flow:**

- The call requests termination of the client application.

```csharp
UO.CloseUO();
```

<a name="uo-closeuo-2-explicit-termination-condition---script-function"></a>
#### 2. Explicit termination condition - script function

**Parameters and execution flow:**

- The example shows a controlled condition; the value 0 keeps the client open.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeuo-3-completion-procedure---script-class"></a>
#### 3. Completion Procedure - Script Class

**Parameters and execution flow:**

- A fully declared helper allows for explicit exit enablement.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeuo-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](EN-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connect"></a>
## UO.Connect

[Українська](UO-Topic-client-connection#uo-connect) · [Русский](RU-UO-Topic-client-connection#uo-connect) · [English](EN-UO-Topic-client-connection#uo-connect) · [Deutsch](DE-UO-Topic-client-connection#uo-connect) · [Français](FR-UO-Topic-client-connection#uo-connect) · [Italiano](IT-UO-Topic-client-connection#uo-connect) · [Español](ES-UO-Topic-client-connection#uo-connect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connect) · [日本語](JA-UO-Topic-client-connection#uo-connect) · [한국어](KO-UO-Topic-client-connection#uo-connect)

<a name="uo-connect-c-signatures"></a>
### C# signatures

```csharp
void UO.Connect();
```

Requests connection or reconnection of the current client session.

<a name="uo-connect-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-connect-return-value"></a>
### Return value

void - no return value.

<a name="uo-connect-behavior"></a>
### Behavior

- In a manager session, calls SessionControl.RequestConnect. In the standalone client, the active/prepared connection is left unchanged.
- For GameScene plans a saved reconnection so as not to change the scene during its Update. In LoginScene uses the current account and saved password, turns on Reconnect and calls Connect with the remembered shard/character even when automatic reconnect is turned off.
- The team is not waiting to enter the world. Check UO.Connected after a separate wait if further actions require a connection.

<a name="uo-connect-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-connect-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

<a name="uo-connect-1-connect---direct-script"></a>
#### 1. Connect - direct script

**Parameters and execution flow:**

- The call only initiates a connection.

```csharp
UO.Connect();
```

<a name="uo-connect-2-connect-when-no-connection---script-function"></a>
#### 2. Connect when no connection - script function

**Parameters and execution flow:**

- Verification can avoid re-request.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connect-3-check-status-later---script-class"></a>
#### 3. Check Status Later - Script Class

**Parameters and execution flow:**

- Waiting 1000 ms does not guarantee entry; the output shows the actual current flag.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connect-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-connect-uoconnect--uoconnect"></a>
#### `UO.Connect()` — `UO.Connect()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](EN-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connected"></a>
## UO.Connected

[Українська](UO-Topic-client-connection#uo-connected) · [Русский](RU-UO-Topic-client-connection#uo-connected) · [English](EN-UO-Topic-client-connection#uo-connected) · [Deutsch](DE-UO-Topic-client-connection#uo-connected) · [Français](FR-UO-Topic-client-connection#uo-connected) · [Italiano](IT-UO-Topic-client-connection#uo-connected) · [Español](ES-UO-Topic-client-connection#uo-connected) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connected) · [日本語](JA-UO-Topic-client-connection#uo-connected) · [한국어](KO-UO-Topic-client-connection#uo-connected)

<a name="uo-connected-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.Connected();
```

Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.

<a name="uo-connected-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-connected-return-value"></a>
### Return value

int. 1 - there is a player, a loaded card and an active game socket at the same time; otherwise 0. An open client window, a list of characters, or a TCP connection at the login stage does not mean 1. Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-connected-behavior"></a>
### Behavior

- There are no parameters: serial, type, character name and IP cannot be passed. UO.Online(), UO.Connected() and UO.IsOnline() check the same thing. This is the state of the given session owner, not another manager profile.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

<a name="uo-connected-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-connected-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connected-1-do-not-perform-the-game-skill-offline---direct-script"></a>
#### 1. Do not perform the game skill offline - direct script

**Parameters and execution flow:**

- false is equivalent to 0. return terminates Main to UseSkill. Hiding is the only parameter of UseSkill, the name of the skill. With 1 the script only asks to use the skill; the result depends on the state of the character and the server.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-2-request-connection-when-no-connection---script-function"></a>
#### 2. Request connection when no connection - script function

**Parameters and execution flow:**

- Comparison with 0 checks the current connection, not the auto-reconnect setting. Connect without arguments uses the saved settings and does not wait for the login to complete. Repeating a command during a login that has already started should not create a second session.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connected-3-wait-for-world-to-be-ready-with-time-limit---scenario-class"></a>
#### 3. Wait for world to be ready with time limit - scenario class

**Parameters and execution flow:**

- WaitForWorld(timeoutMs) is a fully shown user-defined function, not a built-in command. 5000 — budget in ms, UO.Wait(50) — check interval. A negative value gives false; 0 only allows a ready-made world. Timer measures seconds, so the difference is multiplied by 1000. Autopause must be turned off in advance, otherwise Main exits. The function does not call Connect and does not cancel the started input when the time expires.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connected-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-connected-uoconnected--uoconnected"></a>
#### `UO.Connected()` — `UO.Connected()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-connectedtime"></a>
## UO.ConnectedTime

[Українська](UO-Topic-client-connection#uo-connectedtime) · [Русский](RU-UO-Topic-client-connection#uo-connectedtime) · [English](EN-UO-Topic-client-connection#uo-connectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-connectedtime) · [Français](FR-UO-Topic-client-connection#uo-connectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-connectedtime) · [Español](ES-UO-Topic-client-connection#uo-connectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-connectedtime) · [日本語](JA-UO-Topic-client-connection#uo-connectedtime) · [한국어](KO-UO-Topic-client-connection#uo-connectedtime)

<a name="uo-connectedtime-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ConnectedTime();
```

Returns the calendar stamp of the character's last successful entry into the world. Helps you understand if the connection has changed while waiting or pausing before continuing the same task.

<a name="uo-connectedtime-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-connectedtime-return-value"></a>
### Return value

double: number of days from 1899-12-30, fractional part - time of day (OLE Automation date). 0 means that this session owner has not yet entered the world. After disconnection, the last input mark is retained. This is not a bool or a duration in seconds.

<a name="uo-connectedtime-behavior"></a>
### Behavior

- There are no arguments. The history is common for scripts of the same session owner: late start, pause and close IDE do not change the marks. A new session process begins a new story; it is not a log of all connections.
- A failed login attempt without the character appearing in the world is not considered a successful login. Repeated offline checks do not change the shutdown time. For the current state, use UO.Connected() rather than a non-zero date.
- The clocks are taken from the computer's local clock. The difference multiplied by 86400 gives calendar seconds; Changing the clock/time zone may skew the results. For timeouts, use monotonic Timer(). Individual calls do not form an atomic snapshot; the same mark is not a unique ID connection.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

<a name="uo-connectedtime-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-connectedtime-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-connectedtime-1-request-the-very-first-input---direct-script"></a>
#### 1. Request the very first input - direct script

**Parameters and execution flow:**

- 0 checks for the absence of inputs in this particular process. Connect uses the saved profile and only asks for login. This example intentionally does not restore an already terminated connection.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-2-reset-expected-target-after-new-login---script-function"></a>
#### 2. Reset expected target after new login - script function

**Parameters and execution flow:**

- 30.0 — monitoring budget in Timer seconds; 250 — interval UO.Wait in ms. After changing the entry mark, CancelWaitTarget clears the previous deferred target. If there is no new input, the loop ends without this action.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-connectedtime-3-test-connection-before-continue---script-class"></a>
#### 3. Test Connection Before Continue - Script Class

**Parameters and execution flow:**

- SameConnection(login) returns bool. We save the mark, wait for 500 ms, then disable continuation if there is no connection or the input changes. This is a re-test and not a guarantee of future server availability.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-connectedtime-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](EN-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnect"></a>
## UO.Disconnect

[Українська](UO-Topic-client-connection#uo-disconnect) · [Русский](RU-UO-Topic-client-connection#uo-disconnect) · [English](EN-UO-Topic-client-connection#uo-disconnect) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnect) · [Français](FR-UO-Topic-client-connection#uo-disconnect) · [Italiano](IT-UO-Topic-client-connection#uo-disconnect) · [Español](ES-UO-Topic-client-connection#uo-disconnect) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnect) · [日本語](JA-UO-Topic-client-connection#uo-disconnect) · [한국어](KO-UO-Topic-client-connection#uo-disconnect)

<a name="uo-disconnect-c-signatures"></a>
### C# signatures

```csharp
void UO.Disconnect();
```

Disconnects the current or installed client transport and prepares scripts for reconnection.

<a name="uo-disconnect-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-disconnect-return-value"></a>
### Return value

void - no return value.

<a name="uo-disconnect-behavior"></a>
### Behavior

- If automatic reconnect is turned off, BeginScriptControlledDisconnect saves the worker making the call for later UO.Connect. The manager session receives RequestDisconnect.
- The standalone client calls Socket.Disconnect and PrepareForReconnect. When global reconnect is enabled, it explicitly schedules the saved scene transition. In LoginScene clears the popup and returns Main.
- Returning void does not report the result of the reconnection. The connection status is read separately; Auto reconnect settings can initiate a new login.

<a name="uo-disconnect-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-disconnect-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

<a name="uo-disconnect-1-disconnect-session---direct-script"></a>
#### 1. Disconnect session - direct script

**Parameters and execution flow:**

- The command cancels both the active and the installed transport.

```csharp
UO.Disconnect();
```

<a name="uo-disconnect-2-explicit-reconnection---script-function"></a>
#### 2. Explicit reconnection - script function

**Parameters and execution flow:**

- With AR turned off, the calling worker can reach Connect himself.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-disconnect-3-disable-connected-session-only---script-class"></a>
#### 3. Disable connected session only - script class

**Parameters and execution flow:**

- The condition uses a local flag for the current session.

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
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnect-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-disconnect-uodisconnect--uodisconnect"></a>
#### `UO.Disconnect()` — `UO.Disconnect()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](EN-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-disconnectedtime"></a>
## UO.DisconnectedTime

[Українська](UO-Topic-client-connection#uo-disconnectedtime) · [Русский](RU-UO-Topic-client-connection#uo-disconnectedtime) · [English](EN-UO-Topic-client-connection#uo-disconnectedtime) · [Deutsch](DE-UO-Topic-client-connection#uo-disconnectedtime) · [Français](FR-UO-Topic-client-connection#uo-disconnectedtime) · [Italiano](IT-UO-Topic-client-connection#uo-disconnectedtime) · [Español](ES-UO-Topic-client-connection#uo-disconnectedtime) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-disconnectedtime) · [日本語](JA-UO-Topic-client-connection#uo-disconnectedtime) · [한국어](KO-UO-Topic-client-connection#uo-disconnectedtime)

<a name="uo-disconnectedtime-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.DisconnectedTime();
```

Returns the calendar stamp of the last time the game connection was lost. It is needed to diagnose a break and estimate the duration of a completed connection, and not to determine the number of login attempts.

<a name="uo-disconnectedtime-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-disconnectedtime-return-value"></a>
### Return value

double: number of days from 1899-12-30 with fractional part of the day. After the break - the time when the client noticed the outage; before the first break is the time when the session owner was created. This is not an offline flag and not milliseconds.

<a name="uo-disconnectedtime-behavior"></a>
### Behavior

- There are no arguments. The history is common for scripts of the same session owner: late start, pause and close IDE do not change the marks. A new session process begins a new story; it is not a log of all connections.
- A failed login attempt without the character appearing in the world is not considered a successful login. Repeated offline checks do not change the shutdown time. For the current state, use UO.Connected() rather than a non-zero date.
- The clocks are taken from the computer's local clock. The difference multiplied by 86400 gives calendar seconds; Changing the clock/time zone may skew the results. For timeouts, use monotonic Timer(). Individual calls do not form an atomic snapshot; the same mark is not a unique ID connection.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

<a name="uo-disconnectedtime-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-disconnectedtime-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-disconnectedtime-1-estimate-the-duration-of-a-completed-connection---direct-script"></a>
#### 1. Estimate the duration of a completed connection - direct script

**Parameters and execution flow:**

- CompletedConnectionSeconds() returns seconds or -1 if there is no completed connection or the input has changed between reads. 86400 — seconds in a day. Only the last input/break pair is recalculated; The function does not summarize the history of all sessions.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-2-request-login-after-a-short-wait-offline---script-function"></a>
#### 2. Request login after a short wait offline - script function

**Parameters and execution flow:**

- When autopause is enabled, this controller exits immediately; To work offline it must be turned off in advance. After UO.Wait(1000) offline and the previous break mark are checked again. Connect does not guarantee success and does not replace the auto-reconnect setting.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-disconnectedtime-3-notice-the-break-between-checks---script-class"></a>
#### 3. Notice the break between checks - script class

**Parameters and execution flow:**

- Comparison with previousLoss notices a break even after re-entry has already taken place. 30 seconds limit monitoring while the script is running, WaitAsync(250) frees the thread between checks. Multiple interruptions can be combined into one notification.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-disconnectedtime-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-disconnectedtime-uodisconnectedtime--uodisconnectedtime"></a>
#### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](EN-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gameserveripstring"></a>
## UO.GameServerIPString

[Українська](UO-Topic-client-connection#uo-gameserveripstring) · [Русский](RU-UO-Topic-client-connection#uo-gameserveripstring) · [English](EN-UO-Topic-client-connection#uo-gameserveripstring) · [Deutsch](DE-UO-Topic-client-connection#uo-gameserveripstring) · [Français](FR-UO-Topic-client-connection#uo-gameserveripstring) · [Italiano](IT-UO-Topic-client-connection#uo-gameserveripstring) · [Español](ES-UO-Topic-client-connection#uo-gameserveripstring) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-gameserveripstring) · [日本語](JA-UO-Topic-client-connection#uo-gameserveripstring) · [한국어](KO-UO-Topic-client-connection#uo-gameserveripstring)

<a name="uo-gameserveripstring-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GameServerIPString();
```

Reads the configured server address from the client's global settings.

<a name="uo-gameserveripstring-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-gameserveripstring-return-value"></a>
### Return value

string — Settings.GlobalSettings.IP or an empty string if there is no value.

<a name="uo-gameserveripstring-behavior"></a>
### Behavior

- GameServerAddress in the current bridge reads the global setting IP. This is not a DNS/network request, nor is it checking the actual peer's address; a manager session can have its own connection parameters.

<a name="uo-gameserveripstring-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-gameserveripstring-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GameServerIPString();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gameserveripstring-1-read-address---direct-script"></a>
#### 1. Read address - direct script

**Parameters and execution flow:**

- The current global setting IP is returned.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

<a name="uo-gameserveripstring-2-check-for-empty-address---script-function"></a>
#### 2. Check for empty address - script function

**Parameters and execution flow:**

- A blank value indicates no configuration and not a measured network failure.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gameserveripstring-3-save-snapshot---script-class"></a>
#### 3. Save Snapshot - Script Class

**Parameters and execution flow:**

- The variable stores the string obtained by the first call.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gameserveripstring-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-gameserveripstring-uogameserveripstring--uogameserveripstring"></a>
#### `UO.GameServerIPString()` — `UO.GameServerIPString()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-b50592c00ec700c3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](EN-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcharslistforshard"></a>
## UO.GetCharsListForShard

[Українська](UO-Topic-client-connection#uo-getcharslistforshard) · [Русский](RU-UO-Topic-client-connection#uo-getcharslistforshard) · [English](EN-UO-Topic-client-connection#uo-getcharslistforshard) · [Deutsch](DE-UO-Topic-client-connection#uo-getcharslistforshard) · [Français](FR-UO-Topic-client-connection#uo-getcharslistforshard) · [Italiano](IT-UO-Topic-client-connection#uo-getcharslistforshard) · [Español](ES-UO-Topic-client-connection#uo-getcharslistforshard) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getcharslistforshard) · [日本語](JA-UO-Topic-client-connection#uo-getcharslistforshard) · [한국어](KO-UO-Topic-client-connection#uo-getcharslistforshard)

<a name="uo-getcharslistforshard-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetCharsListForShard();
```

Returns the character names of the current shard known to the client.

<a name="uo-getcharslistforshard-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getcharslistforshard-return-value"></a>
### Return value

Array of strings. There are no known names and the current character is an empty array.

<a name="uo-getcharslistforshard-behavior"></a>
### Behavior

- The manager session reads SessionControl.Characters. In standalone, LastCharacterManager is used first for account/server; if the list is empty, read LoginScene.Characters without empty names; then the current Player.Name is used as the only element.
- These are locally famous names; the command does not request a complete list from the server and does not guarantee the freshness of the cache.

<a name="uo-getcharslistforshard-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getcharslistforshard-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetCharsListForShard();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcharslistforshard-1-print-names---direct-script"></a>
#### 1. Print names - direct script

**Parameters and execution flow:**

- The loop operates on an actual array of known names.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getcharslistforshard-2-first-known-name---script-function"></a>
#### 2. First Known Name - Script Function

**Parameters and execution flow:**

- The index 0 is only used for a non-empty array.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcharslistforshard-3-number-of-names---script-class"></a>
#### 3. Number of names - script class

**Parameters and execution flow:**

- The list size does not indicate the number of account slots on the server.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcharslistforshard-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getcharslistforshard-uogetcharslistforshard--uogetcharslistforshard"></a>
#### `UO.GetCharsListForShard()` — `UO.GetCharsListForShard()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-5f02184f796848f3).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GetCharactersForCurrentShard())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetCharactersForCurrentShard`](EN-Runtime-Helpers-B#helper-b37c85b903c71b6b): `bridge.GetCharactersForCurrentShard()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getping"></a>
## UO.GetPing

[Українська](UO-Topic-client-connection#uo-getping) · [Русский](RU-UO-Topic-client-connection#uo-getping) · [English](EN-UO-Topic-client-connection#uo-getping) · [Deutsch](DE-UO-Topic-client-connection#uo-getping) · [Français](FR-UO-Topic-client-connection#uo-getping) · [Italiano](IT-UO-Topic-client-connection#uo-getping) · [Español](ES-UO-Topic-client-connection#uo-getping) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-getping) · [日本語](JA-UO-Topic-client-connection#uo-getping) · [한국어](KO-UO-Topic-client-connection#uo-getping)

<a name="uo-getping-c-signatures"></a>
### C# signatures

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

Reads the game server response delay. Without argument, uses the last dimension; with a timeout requests a fresh response.

<a name="uo-getping-parameters"></a>
### Parameters

- `timeout` — timeout / timeoutMS — waiting time for one attempt in milliseconds, converted to int. A negative value is limited to zero. With 0 the request can be sent, but there is no expectation of a response; It's not an infinite timeout.

<a name="uo-getping-return-value"></a>
### Return value

int, milliseconds. Value >= 0 – measurement; 0 ms are also acceptable. -1 - no measurement: for a form with an argument, the request was not completed or the response was not received on time. This is NOT bool; 0 cannot be considered a failure and -1 a success.

<a name="uo-getping-behavior"></a>
### Behavior

- GetPing() does not send anything and immediately reads the last ServerPing. The old value by itself does not prove that the connection is now working. This is the last server echo measurement, not the smoothed/backup TCP indicator ping and not the ICMP Ping(host). GetPing(timeout) waits for a new response and then reads the last server measurement.
- Waiting delays the calling script rather than confirming the game action. The command does not reconnect and does not change network settings. The server may not respond to echo: failure in itself does not prove the connection has broken. The timing also depends on the flow scheduling; Don't call active checking on every frame. Stopping the script interrupts the wait.
- [UO.GetPing](EN-UO-Topic-client-connection#uo-getping) · [UO.CheckLag](EN-UO-Topic-client-connection#uo-checklag) · [UO.IsOnline](EN-UO-Topic-client-connection#uo-isonline)

<a name="uo-getping-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getping-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="uo-getping-1-getping---1---direct-script"></a>
#### 1. GetPing - 1 - direct script

**Parameters and execution flow:**

- Read cache without new network request. The example selects 50 or 200 ms to wait for the script itself at a threshold of 250 ms. The unknown dimension is processed separately. These numbers are an example setting, not a universal server limit.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-2-getping--2--script-function"></a>
#### 2. GetPing — 2 — script function

**Parameters and execution flow:**

- 1000 — maximum wait for a fresh response in milliseconds. At -1 the procedure ends. If the measurement is successful, Hiding is requested; an echo response does not prove successful use of the skill.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getping-3-getping---3---scenario-class"></a>
#### 3. GetPing - 3 - scenario class

**Parameters and execution flow:**

- MeanPing(samples, timeoutMs) shown in full: 3 attempts at 500 ms; unsuccessful measurements are excluded from the average. If there are no successful ones, -1 is returned. samples limited to 1–10; UO.Wait(100) reduces the request rate between attempts.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getping-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](EN-Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](EN-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**Parameters:** `timeout` (Any)

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](EN-Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](EN-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isonline"></a>
## UO.IsOnline

[Українська](UO-Topic-client-connection#uo-isonline) · [Русский](RU-UO-Topic-client-connection#uo-isonline) · [English](EN-UO-Topic-client-connection#uo-isonline) · [Deutsch](DE-UO-Topic-client-connection#uo-isonline) · [Français](FR-UO-Topic-client-connection#uo-isonline) · [Italiano](IT-UO-Topic-client-connection#uo-isonline) · [Español](ES-UO-Topic-client-connection#uo-isonline) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-isonline) · [日本語](JA-UO-Topic-client-connection#uo-isonline) · [한국어](KO-UO-Topic-client-connection#uo-isonline)

<a name="uo-isonline-c-signatures"></a>
### C# signatures

```csharp
int UO.IsOnline();
```

Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.

<a name="uo-isonline-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-isonline-return-value"></a>
### Return value

int. 1 - there is a player, a loaded card and an active game socket at the same time; otherwise 0. An open client window, a list of characters, or a TCP connection at the login stage does not mean 1. Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-isonline-behavior"></a>
### Behavior

- There are no parameters: serial, type, character name and IP cannot be passed. UO.Online(), UO.Connected() and UO.IsOnline() check the same thing. This is the state of the given session owner, not another manager profile.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

<a name="uo-isonline-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-isonline-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="uo-isonline-1-do-not-perform-the-game-skill-offline---direct-script"></a>
#### 1. Do not perform the game skill offline - direct script

**Parameters and execution flow:**

- false is equivalent to 0. return terminates Main to UseSkill. Hiding is the only parameter of UseSkill, the name of the skill. With 1 the script only asks to use the skill; the result depends on the state of the character and the server.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-2-request-connection-when-no-connection---script-function"></a>
#### 2. Request connection when no connection - script function

**Parameters and execution flow:**

- Comparison with 0 checks the current connection, not the auto-reconnect setting. Connect without arguments uses the saved settings and does not wait for the login to complete. Repeating a command during a login that has already started should not create a second session.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isonline-3-wait-for-world-to-be-ready-with-time-limit---scenario-class"></a>
#### 3. Wait for world to be ready with time limit - scenario class

**Parameters and execution flow:**

- WaitForWorld(timeoutMs) is a fully shown user-defined function, not a built-in command. 5000 — budget in ms, UO.Wait(50) — check interval. A negative value gives false; 0 only allows a ready-made world. Timer measures seconds, so the difference is multiplied by 1000. Autopause must be turned off in advance, otherwise Main exits. The function does not call Connect and does not cancel the started input when the time expires.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isonline-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](EN-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-online"></a>
## UO.Online

[Українська](UO-Topic-client-connection#uo-online) · [Русский](RU-UO-Topic-client-connection#uo-online) · [English](EN-UO-Topic-client-connection#uo-online) · [Deutsch](DE-UO-Topic-client-connection#uo-online) · [Français](FR-UO-Topic-client-connection#uo-online) · [Italiano](IT-UO-Topic-client-connection#uo-online) · [Español](ES-UO-Topic-client-connection#uo-online) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-online) · [日本語](JA-UO-Topic-client-connection#uo-online) · [한국어](KO-UO-Topic-client-connection#uo-online)

<a name="uo-online-c-signatures"></a>
### C# signatures

```csharp
int UO.Online();
```

Checks if the current session is in the game world and if its game connection is open. Use before a character action or while waiting for entry.

<a name="uo-online-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-online-return-value"></a>
### Return value

int. 1 - there is a player, a loaded card and an active game socket at the same time; otherwise 0. An open client window, a list of characters, or a TCP connection at the login stage does not mean 1. Numeric flag int: 1 (condition met), 0 (condition not met). This is a numeric flag: in C# check result != 0 or result == 0. Direct comparison of int with true/false and if (result) is not allowed.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-online-behavior"></a>
### Behavior

- There are no parameters: serial, type, character name and IP cannot be passed. UO.Online(), UO.Connected() and UO.IsOnline() check the same thing. This is the state of the given session owner, not another manager profile.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.
- UO.Wait takes milliseconds. Autopause when the connection is lost and manual pause delay the execution of examples: the timeout check will continue only after the pause is removed. These commands do not unpause themselves and do not enable auto-reconnect.

<a name="uo-online-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-online-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.Online();
UO.Print("Online: " + Convert.ToString(result));
```

<a name="uo-online-1-do-not-perform-the-game-skill-offline---direct-script"></a>
#### 1. Do not perform the game skill offline - direct script

**Parameters and execution flow:**

- false is equivalent to 0. return terminates Main to UseSkill. Hiding is the only parameter of UseSkill, the name of the skill. With 1 the script only asks to use the skill; the result depends on the state of the character and the server.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

```csharp
if (Truth(Truth(UO.Online()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-2-request-connection-when-no-connection---script-function"></a>
#### 2. Request connection when no connection - script function

**Parameters and execution flow:**

- Comparison with 0 checks the current connection, not the auto-reconnect setting. Connect without arguments uses the saved settings and does not wait for the login to complete. Repeating a command during a login that has already started should not create a second session.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Online() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-online-3-wait-for-world-to-be-ready-with-time-limit---scenario-class"></a>
#### 3. Wait for world to be ready with time limit - scenario class

**Parameters and execution flow:**

- WaitForWorld(timeoutMs) is a fully shown user-defined function, not a built-in command. 5000 — budget in ms, UO.Wait(50) — check interval. A negative value gives false; 0 only allows a ready-made world. Timer measures seconds, so the difference is multiplied by 1000. Autopause must be turned off in advance, otherwise Main exits. The function does not call Connect and does not cancel the started input when the time expires.
- The command only reads the local state. It does not send a ping, does not connect, does not pause, and does not check the availability of the Internet. After reading, the connection may change; 1 does not guarantee the success of the next action.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Online())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-online-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-online-uoonline--uoonline"></a>
#### `UO.Online()` — `UO.Online()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Online]`](Runtime-Helpers-C.md#helper-ca87f1a438835003).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](EN-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

The call executes the stored handler delegate. The registration method creates this delegate while building the API.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsOnline()
```

**API creation:** These functions register the API. They do not run again for every command call.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](EN-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resend"></a>
## UO.Resend

[Українська](UO-Topic-client-connection#uo-resend) · [Русский](RU-UO-Topic-client-connection#uo-resend) · [English](EN-UO-Topic-client-connection#uo-resend) · [Deutsch](DE-UO-Topic-client-connection#uo-resend) · [Français](FR-UO-Topic-client-connection#uo-resend) · [Italiano](IT-UO-Topic-client-connection#uo-resend) · [Español](ES-UO-Topic-client-connection#uo-resend) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-resend) · [日本語](JA-UO-Topic-client-connection#uo-resend) · [한국어](KO-UO-Topic-client-connection#uo-resend)

<a name="uo-resend-c-signatures"></a>
### C# signatures

```csharp
void UO.Resend();
```

Sends a request to resync the world.

<a name="uo-resend-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-resend-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-resend-behavior"></a>
### Behavior

- Resync sends NetClient.Socket.Send_Resync on the game thread. This is an update request, not a reconnection, or an acknowledgment that data has been received.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="uo-resend-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-resend-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Resend");
UO.Resend();
```

<a name="uo-resend-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Sends a request to resync the world.

```csharp
UO.Resend();
```

<a name="uo-resend-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Resync sends NetClient.Socket.Send_Resync on the game thread. This is an update request, not a reconnection, or an acknowledgment that data has been received.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Resend();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-resend-3-full-helper-function---script-class"></a>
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
        UO.Resend();
        UO.Wait(500);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resend-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-resend-uoresend--uoresend"></a>
#### `UO.Resend()` — `UO.Resend()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-6#helper-6643cc21b6afb88c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Resync`](EN-Runtime-Helpers-D#helper-d2e129ec6a079fc8): `bridge.Resync()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "resend": bridge.Resync(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardname"></a>
## UO.ShardName

[Українська](UO-Topic-client-connection#uo-shardname) · [Русский](RU-UO-Topic-client-connection#uo-shardname) · [English](EN-UO-Topic-client-connection#uo-shardname) · [Deutsch](DE-UO-Topic-client-connection#uo-shardname) · [Français](FR-UO-Topic-client-connection#uo-shardname) · [Italiano](IT-UO-Topic-client-connection#uo-shardname) · [Español](ES-UO-Topic-client-connection#uo-shardname) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardname) · [日本語](JA-UO-Topic-client-connection#uo-shardname) · [한국어](KO-UO-Topic-client-connection#uo-shardname)

<a name="uo-shardname-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ShardName();
```

Reads the shard name.

<a name="uo-shardname-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-shardname-return-value"></a>
### Return value

string — text of the bridge field.ShardName; without available data, an empty string is possible. This is not a connection sign and is not a numeric ID.

<a name="uo-shardname-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility returns bridge.ShardName without changing the profile or server selection.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-shardname-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-shardname-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardname-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the shard name.

```csharp
var value = UO.ShardName();
UO.Print(value);
```

<a name="uo-shardname-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility returns bridge.ShardName without changing the profile or server selection.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardname-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var before = UO.ShardName();
        UO.Wait(500);
        var after = UO.ShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardname-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-shardname-uoshardname--uoshardname"></a>
#### `UO.ShardName()` — `UO.ShardName()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-9#helper-9ecd8c4659ef2bff).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](EN-Runtime-Helpers-5#helper-5684d2f5dc1b72c2): `bridge.ShardName`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shardpath"></a>
## UO.ShardPath

[Українська](UO-Topic-client-connection#uo-shardpath) · [Русский](RU-UO-Topic-client-connection#uo-shardpath) · [English](EN-UO-Topic-client-connection#uo-shardpath) · [Deutsch](DE-UO-Topic-client-connection#uo-shardpath) · [Français](FR-UO-Topic-client-connection#uo-shardpath) · [Italiano](IT-UO-Topic-client-connection#uo-shardpath) · [Español](ES-UO-Topic-client-connection#uo-shardpath) · [繁體中文](ZH-TW-UO-Topic-client-connection#uo-shardpath) · [日本語](JA-UO-Topic-client-connection#uo-shardpath) · [한국어](KO-UO-Topic-client-connection#uo-shardpath)

<a name="uo-shardpath-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ShardPath();
```

Reads the path of the current profile.

<a name="uo-shardpath-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-shardpath-return-value"></a>
### Return value

string — text of the bridge field.CurrentProfilePath; without available data, an empty string is possible. This is not a connection sign and is not a numeric ID.

<a name="uo-shardpath-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility returns bridge.CurrentProfilePath without changing the profile or server selection.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-shardpath-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-shardpath-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ShardPath();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-shardpath-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the path of the current profile.

```csharp
var value = UO.ShardPath();
UO.Print(value);
```

<a name="uo-shardpath-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility returns bridge.CurrentProfilePath without changing the profile or server selection.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ShardPath();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-shardpath-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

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
        var before = UO.ShardPath();
        UO.Wait(500);
        var after = UO.ShardPath();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shardpath-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-shardpath-uoshardpath--uoshardpath"></a>
#### `UO.ShardPath()` — `UO.ShardPath()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#helper-c573b56e1240b078).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](EN-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
