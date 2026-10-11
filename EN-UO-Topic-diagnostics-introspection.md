[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnostics & Introspection

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Inspection of objects, tiles and gumps, checking names, parameters and signatures API. The presence of a signature does not confirm the possibility of a game action in the current state.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Help | [UO.Help](EN-UO-Topic-diagnostics-introspection#uo-help) |
| Dump | [UO.Dump](EN-UO-Topic-diagnostics-introspection#uo-dump) |
| Info | [UO.Info](EN-UO-Topic-diagnostics-introspection#uo-info) |
| InfoTile | [UO.InfoTile](EN-UO-Topic-diagnostics-introspection#uo-infotile) |
| InfoGump | [UO.InfoGump](EN-UO-Topic-diagnostics-introspection#uo-infogump) |
| API Name Exists | [UO.ApiNameExists](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) |
| API Signature Exists | [UO.ApiSignatureExists](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) |
| API Parameter Exists | [UO.ApiParameterExists](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) |
| Version | [UO.Version](EN-UO-Topic-diagnostics-introspection#uo-version) |

<a id="все-команды-темы"></a>
## All theme commands

### Inspection

[UO.Help](EN-UO-Topic-diagnostics-introspection#uo-help) · [UO.Dump](EN-UO-Topic-diagnostics-introspection#uo-dump) · [UO.Info](EN-UO-Topic-diagnostics-introspection#uo-info) · [UO.InfoColor](EN-UO-Topic-diagnostics-introspection#uo-infocolor) · [UO.GetInfo](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [UO.ExtendedInfo](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [UO.InfoTile](EN-UO-Topic-diagnostics-introspection#uo-infotile) · [UO.InfoGump](EN-UO-Topic-diagnostics-introspection#uo-infogump) · [UO.InfoGumps](EN-UO-Topic-diagnostics-introspection#uo-infogumps) · [UO.ApiNameExists](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) · [UO.ApiParameterExists](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [UO.ApiSignatureExists](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [UO.Version](EN-UO-Topic-diagnostics-introspection#uo-version) · [UO.ClientInfo](EN-UO-Topic-diagnostics-introspection#uo-clientinfo)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.InfoGump

[Parameters, result and all scenarios](EN-UO-Topic-diagnostics-introspection#uo-infogump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Parameters, result and all scenarios](EN-UO-Topic-diagnostics-introspection#uo-apinameexists)

```csharp
return UO.ApiNameExists("UO.GetType");
```

## Complete command reference

---

<a name="uo-apinameexists"></a>
## UO.ApiNameExists

[Українська](UO-Topic-diagnostics-introspection#uo-apinameexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apinameexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apinameexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apinameexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apinameexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apinameexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

<a name="uo-apinameexists-c-signatures"></a>
### C# signatures

```csharp
int UO.ApiNameExists(object? arg0);
```

Checks the registration of the name of the native function being called.

<a name="uo-apinameexists-parameters"></a>
### Parameters

- `name` — Required string: exact registered name, not a calling expression. Case and edge spaces are not important; UO. is not added automatically. An empty or unknown name gives 0. User procedures are not taken into account.

<a name="uo-apinameexists-return-value"></a>
### Return value

`int`: `1` means the name is registered; `0` means it is not. In C#, use `result != 0` or `result == 0`. Comparing `int` with `true` or `false` is invalid. Registration does not confirm a server action.

<a name="uo-apinameexists-behavior"></a>
### Behavior

<a name="uo-apinameexists-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-apinameexists-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="uo-apinameexists-1-uoapinameexists---1---direct-script"></a>
#### 1. UO.ApiNameExists - 1 - direct script

**Parameters and execution flow:**

- The first example tests the game name with an explicit UO. and returns 1. The exact name being tested and the number of arguments when it is required are visible in the call.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="uo-apinameexists-2-uoapinameexists--2--script-function"></a>
#### 2. UO.ApiNameExists — 2 — script function

This checks native name registration only. `Convert.ToInt32` is a .NET method, not a UO API entry, so `ApiNameExists` returns `0`. The method remains available in normal C#.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="uo-apinameexists-3-uoapinameexists---3---scenario-class"></a>
#### 3. UO.ApiNameExists - 3 - scenario class

Each numeric result is compared with `0`; `&&` then combines two `bool` values. For these names, the result is `false`.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

---

<a name="uo-apiparameterexists"></a>
## UO.ApiParameterExists

[Українська](UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apiparameterexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

<a name="uo-apiparameterexists-c-signatures"></a>
### C# signatures

```csharp
int UO.ApiParameterExists(object? arg0);
```

Checks whether a runtime value or named object is registered.

<a name="uo-apiparameterexists-parameters"></a>
### Parameters

- `name` — Required string: exact registered name, not a calling expression. Case and edge spaces are not important; UO. is not added automatically. An empty or unknown name gives 0. User procedures are not taken into account.

<a name="uo-apiparameterexists-return-value"></a>
### Return value

`int`: `1` means the name is registered; `0` means it is not. In C#, use `result != 0` or `result == 0`. Comparing `int` with `true` or `false` is invalid. Registration does not confirm a server action.

<a name="uo-apiparameterexists-behavior"></a>
### Behavior

<a name="uo-apiparameterexists-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-apiparameterexists-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="uo-apiparameterexists-1-uoapiparameterexists---1---direct-script"></a>
#### 1. UO.ApiParameterExists - 1 - direct script

**Parameters and execution flow:**

- The first example tests the game name with an explicit UO. and returns 1. The exact name being tested and the number of arguments when it is required are visible in the call.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="uo-apiparameterexists-2-uoapiparameterexists--2--script-function"></a>
#### 2. UO.ApiParameterExists — 2 — script function

The registered `backpack` selector is checked and returns `1`. This does not inspect C# method parameters or prove that a backpack exists in the game world.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="uo-apiparameterexists-3-uoapiparameterexists---3---scenario-class"></a>
#### 3. UO.ApiParameterExists - 3 - scenario class

**Parameters and execution flow:**

- The third example contains a complete helper function. It compares the removed short form or unsupported arity with the available form. The parameters name, first, second and count pass names/counts unchanged. The result is 0 for call checks and 0:1 for value checks.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

---

<a name="uo-apisignatureexists"></a>
## UO.ApiSignatureExists

[Українська](UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [English](EN-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Français](FR-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [Español](ES-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-apisignatureexists) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

<a name="uo-apisignatureexists-c-signatures"></a>
### C# signatures

```csharp
int UO.ApiSignatureExists(object? arg0, object? arg1);
```

Tests the registration of a name with the given number of arguments.

<a name="uo-apisignatureexists-parameters"></a>
### Parameters

- `name` — Required string: exact registered name, not a calling expression. Case and edge spaces are not important; UO. is not added automatically. An empty or unknown name gives 0. User procedures are not taken into account.
- `argumentCount` — Required int: the total number of positional arguments, including optional ones explicitly passed. A negative or unsupported quantity gives 0. The types of the arguments themselves are not checked.

<a name="uo-apisignatureexists-return-value"></a>
### Return value

`int`: `1` means the name is registered; `0` means it is not. In C#, use `result != 0` or `result == 0`. Comparing `int` with `true` or `false` is invalid. Registration does not confirm a server action.

<a name="uo-apisignatureexists-behavior"></a>
### Behavior

<a name="uo-apisignatureexists-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-apisignatureexists-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="uo-apisignatureexists-1-uoapisignatureexists---1---direct-script"></a>
#### 1. UO.ApiSignatureExists - 1 - direct script

**Parameters and execution flow:**

- The first example tests the game name with an explicit UO. and returns 1. The exact name being tested and the number of arguments when it is required are visible in the call.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="uo-apisignatureexists-2-uoapisignatureexists--2--script-function"></a>
#### 2. UO.ApiSignatureExists — 2 — script function

The one-argument and zero-argument forms of `UO.FindType` are checked. The result is the string `"1:0"`; the zero-argument form is not registered.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="uo-apisignatureexists-3-uoapisignatureexists---3---scenario-class"></a>
#### 3. UO.ApiSignatureExists - 3 - scenario class

**Parameters and execution flow:**

- The third example contains a complete helper function. It compares the removed short form or unsupported arity with the available form. The parameters name, first, second and count pass names/counts unchanged. The result is 0 for call checks and 0:1 for value checks.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

---

<a name="uo-clientinfo"></a>
## UO.ClientInfo

[Українська](UO-Topic-diagnostics-introspection#uo-clientinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-clientinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-clientinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-clientinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-clientinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-clientinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

<a name="uo-clientinfo-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ClientInfo();
```

Reads brief information about the running client.

<a name="uo-clientinfo-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clientinfo-return-value"></a>
### Return value

Array of three strings: [0] - product name, [1] - version of the running client, [2] - client directory. The indices start with 0. This is not the string JSON, nor is it a dictionary.

<a name="uo-clientinfo-behavior"></a>
### Behavior

- Data is read from RuntimeProductName, RuntimeProductVersion and ClientPath. The command does not change anything and does not send anything to the server.
- Use ArrayLength before indexing in a general helper function. Don't confuse client information with character stats or server version.
- Reads information about the current ClassicUO client.

<a name="uo-clientinfo-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clientinfo-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clientinfo-1-read-all-three-fields---direct-script"></a>
#### 1. Read all three fields - direct script

**Parameters and execution flow:**

- 0 - product, 1 - version, 2 - catalog. The version value is taken at startup; in the example it is not fixed.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="uo-clientinfo-2-loop-through-array---script-function"></a>
#### 2. Loop through array - script function

**Parameters and execution flow:**

- ArrayLength returns the number of fields. The last valid index is equal to the length minus 1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientinfo-3-complete-client-signature-retrieval-function---script-class"></a>
#### 3. Complete Client Signature Retrieval Function - Script Class

**Parameters and execution flow:**

- ClientCaption returns a string of title and version. The original array is not changed.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dump"></a>
## UO.Dump

[Українська](UO-Topic-diagnostics-introspection#uo-dump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-dump) · [English](EN-UO-Topic-diagnostics-introspection#uo-dump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-dump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-dump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-dump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-dump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-dump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-dump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-dump)

<a name="uo-dump-c-signatures"></a>
### C# signatures

```csharp
void UO.Dump();
void UO.Dump(object? arg0);
```

Prints a diagnostic snapshot of an object known to the client.

<a name="uo-dump-parameters"></a>
### Parameters

- `object` — Optional serial/link. Without an argument, bridge.LastTarget is used.

<a name="uo-dump-return-value"></a>
### Return value

void - no return value.

<a name="uo-dump-behavior"></a>
### Behavior

- The message contains serial as 0xXXXXXXXX, name, graphic/type, hue and X/Y/Z. The fields are read from the local model; a missing object gives an empty name and null fields. The command does not request the latest server properties.

<a name="uo-dump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-dump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Dump");
UO.Dump();
```

<a name="uo-dump-1-snapshot-of-the-last-target---direct-script"></a>
#### 1. Snapshot of the last target - direct script

**Parameters and execution flow:**

- A missing argument means LastTarget.

```csharp
UO.Dump();
```

<a name="uo-dump-2-self-shot---script-function"></a>
#### 2. Self-shot - script function

**Parameters and execution flow:**

- All fields are specific to your own character.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Dump("self");
    return null;
}
```

<a name="uo-dump-3-snapshot-of-inspected-object---script-class"></a>
#### 3. Snapshot of Inspected Object - Script Class

**Parameters and execution flow:**

- The Exists check separates a missing model from an object with null fields.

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

---

<a name="uo-extendedinfo"></a>
## UO.ExtendedInfo

[Українська](UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-extendedinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo)

<a name="uo-extendedinfo-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ExtendedInfo();
```

Returns four fields of the current client connection configuration.

<a name="uo-extendedinfo-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-extendedinfo-return-value"></a>
### Return value

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="uo-extendedinfo-behavior"></a>
### Behavior

- The order of the fields is fixed. ClientPath and CurrentProfilePath are client paths. GameServerAddress and GameServerPort read global Settings.GlobalSettings.IP/Port: This is the configured address, not checking the actual peer manager session. The list does not contain a password and does not prompt the server for information. Blank values ​​are possible before selecting a profile/connection.

<a name="uo-extendedinfo-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-extendedinfo-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extendedinfo-1-output-fields---direct-script"></a>
#### 1. Output fields - direct script

**Parameters and execution flow:**

- The array contains mixed types, so Convert.ToString is used.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-extendedinfo-2-print-address-and-port---script-function"></a>
#### 2. Print address and port - script function

**Parameters and execution flow:**

- The indices 2 and 3 are the address and port.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="uo-extendedinfo-3-read-profile-path---script-class"></a>
#### 3. Read Profile Path - Script Class

**Parameters and execution flow:**

- Index 1 — CurrentProfilePath, not ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

---

<a name="uo-getinfo"></a>
## UO.GetInfo

[Українська](UO-Topic-diagnostics-introspection#uo-getinfo) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-getinfo) · [English](EN-UO-Topic-diagnostics-introspection#uo-getinfo) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-getinfo) · [Français](FR-UO-Topic-diagnostics-introspection#uo-getinfo) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-getinfo) · [Español](ES-UO-Topic-diagnostics-introspection#uo-getinfo) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-getinfo) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-getinfo) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

<a name="uo-getinfo-c-signatures"></a>
### C# signatures

```csharp
string UO.GetInfo(object? arg0);
```

Returns the character name only for the exact character selector.

<a name="uo-getinfo-parameters"></a>
### Parameters

- `arg` — string. The exact case-sensitive value of character calls GetName("self"); any other value is not recognized.

<a name="uo-getinfo-return-value"></a>
### Return value

string — name of your character for character; string literal UNKNOWN for all other arguments. If there is no character, the name may be empty.

<a name="uo-getinfo-behavior"></a>
### Behavior

- The comparison StringComparison.Ordinal is case sensitive. Only the character selector is supported. The command does not make network requests: it reads the name from the local character model. Window FillInfoWindow is controlled separately.

<a name="uo-getinfo-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getinfo-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetInfo("character");
UO.Print("GetInfo: " + Convert.ToString(result));
```

<a name="uo-getinfo-1-character-name---direct-script"></a>
#### 1. Character name - direct script

**Parameters and execution flow:**

- The exact character literal reads self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

<a name="uo-getinfo-2-other-case---script-function"></a>
#### 2. Other Case - Script Function

**Parameters and execution flow:**

- Character does not match and returns UNKNOWN.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

<a name="uo-getinfo-3-unknown-selector---script-class"></a>
#### 3. Unknown selector - script class

**Parameters and execution flow:**

- profile is not supported by this implementation.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```

---

<a name="uo-help"></a>
## UO.Help

[Українська](UO-Topic-diagnostics-introspection#uo-help) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-help) · [English](EN-UO-Topic-diagnostics-introspection#uo-help) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-help) · [Français](FR-UO-Topic-diagnostics-introspection#uo-help) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-help) · [Español](ES-UO-Topic-diagnostics-introspection#uo-help) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-help) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-help) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-help)

<a name="uo-help-c-signatures"></a>
### C# signatures

```csharp
void UO.Help();
```

<a name="uo-help-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-help-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-help-behavior"></a>
### Behavior

- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="uo-help-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-help-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Help");
UO.Help();
```

<a name="uo-help-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Shows local hint about C# IDE.

```csharp
UO.Help();
```

<a name="uo-help-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias displays a line about UO.*, the configured chat prefix and Options > C# IDE > Manual via SystemMessage. A help request is not sent to the server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Help();
    UO.OpenIDE();
    return null;
}
```

<a name="uo-help-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.Help();
        UO.Print("Options > C# IDE > Manual");
        return null;
    }
}
```

---

<a name="uo-info"></a>
## UO.Info

[Українська](UO-Topic-diagnostics-introspection#uo-info) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-info) · [English](EN-UO-Topic-diagnostics-introspection#uo-info) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-info) · [Français](FR-UO-Topic-diagnostics-introspection#uo-info) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-info) · [Español](ES-UO-Topic-diagnostics-introspection#uo-info) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-info) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-info) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-info)

<a name="uo-info-c-signatures"></a>
### C# signatures

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

Shows information about the loaded item or character: serial, graphic/type, color, coordinates and properties of the object.

<a name="uo-info-parameters"></a>
### Parameters

- `object` — Serial of a specific item/character: number, hex/decimal string, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus or saved name AddObject. This is not type. The object must be loaded; check Exists before taking action. In no-argument form, the normal procedure uses lasttarget; The interactive command prompts you to select an object with the mouse.

<a name="uo-info-return-value"></a>
### Return value

void - no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.

<a name="uo-info-behavior"></a>
### Behavior

- The object type determines additional fields: the item has Container, Layer, Amount; the character has HP/Mana/Stamina, notoriety and other conditions. An inaccessible object gives a message, not information about another object.
- Info refers to objects; InfoGump/InfoGumps - to server windows, InfoTile - to ground/static.

<a name="uo-info-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-info-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Info");
UO.Info();
```

<a name="uo-info-1-information-about-yourself-from-the-script---direct-script"></a>
#### 1. Information about yourself from the script - direct script

**Parameters and execution flow:**

- object=self - own character.
- The text is output to the journal. Info does not have a return string.

```csharp
UO.Info("self");
```

<a name="uo-info-2-check-named-object---script-function"></a>
#### 2. Check Named Object - Script Function

**Parameters and execution flow:**

- chest must be specified via AddObject; this is the serial chest.
- Exists prevents querying for information about a missing object.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-info-3-the-last-target-and-separate-reading-type-is-the-script-class"></a>
#### 3. The last target and separate reading type is the script class

**Parameters and execution flow:**

- Info() in this procedure selects the lasttarget.
- GetGraphic separately returns a numeric graphic/type. Info itself does not return anything.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infocolor"></a>
## UO.InfoColor

[Українська](UO-Topic-diagnostics-introspection#uo-infocolor) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infocolor) · [English](EN-UO-Topic-diagnostics-introspection#uo-infocolor) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infocolor) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infocolor) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infocolor) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infocolor) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infocolor) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infocolor) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infocolor)

<a name="uo-infocolor-c-signatures"></a>
### C# signatures

```csharp
void UO.InfoColor();
void UO.InfoColor(object? arg0);
```

Prints the known hue of the object.

<a name="uo-infocolor-parameters"></a>
### Parameters

- `object` — Optional serial/alias. Without argument - bridge.LastTarget, not self.

<a name="uo-infocolor-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-infocolor-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias reads bridge.GetColor, formats 0x from X4 and outputs through SystemMessage. For int value use GetColor; the result of this command does not return hue.
- Local color is readable; the unknown object gives the value GetColor according to the bridge rules (usually 0). A null hue by itself does not prove the absence of an object.

<a name="uo-infocolor-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-infocolor-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.InfoColor");
UO.InfoColor();
```

<a name="uo-infocolor-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Prints the known hue of the object.

```csharp
UO.InfoColor();
```

<a name="uo-infocolor-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias reads bridge.GetColor, formats 0x from X4 and outputs through SystemMessage. For int value use GetColor; the result of this command does not return hue.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoColor("self");
    return null;
}
```

<a name="uo-infocolor-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Local color is readable; the unknown object gives the value GetColor according to the bridge rules (usually 0). A null hue by itself does not prove the absence of an object.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.InfoColor("lasttarget");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infogump"></a>
## UO.InfoGump

[Українська](UO-Topic-diagnostics-introspection#uo-infogump) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infogump) · [English](EN-UO-Topic-diagnostics-introspection#uo-infogump) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infogump) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infogump) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infogump) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infogump) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogump) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infogump) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infogump)

<a name="uo-infogump-c-signatures"></a>
### C# signatures

```csharp
void UO.InfoGump();
void UO.InfoGump(object? arg0);
```

Opens a detailed text inspector of the server gump.

<a name="uo-infogump-parameters"></a>
### Parameters

- `gump` - Optional window selector. int or numeric string: Looks for an exact GumpID/serial match first, then the index with 0. -1 is the gump selected by this script, and if it is not there, the last one in the current list. Other negative int retain the 32-bit ID. This is a selector, as opposed to the strict GumpIndex in NumGump*.

<a name="uo-infogump-return-value"></a>
### Return value

void - returns nothing. The result cannot be interpreted as server confirmation or bool.

<a name="uo-infogump-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The inspector shows serial/GumpID, position, dimensions, pages, buttons and their ButtonID, switches, input fields and control tree. Text can be selected and copied.
- InfoGump without arguments uses the selected/last window. InfoGumps without arguments shows the table of indices and ID of all windows. The argument for both commands opens a detailed inspector of one window.
- Opening the detailed inspector makes the gump being examined selected for SendGumpSelect(buttonId). If there is no window, a message is displayed; this does not return bool.

<a name="uo-infogump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-infogump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.InfoGump");
UO.InfoGump();
```

<a name="uo-infogump-1-open-inspector---direct-script"></a>
#### 1. Open inspector - direct script

**Parameters and execution flow:**

- There are no arguments: InfoGump shows the selected/last window, InfoGumps shows the list of windows.

```csharp
UO.InfoGump();
```

<a name="uo-infogump-2-explore-specific-id---script-function"></a>
#### 2. Explore specific ID - script function

**Parameters and execution flow:**

- 0x87654321 is an example of ID with the most significant bit. It is compared exactly and not replaced by the last window.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGump(0x87654321);
    return null;
}
```

<a name="uo-infogump-3-view-the-list-then-a-specific-window---script-class"></a>
#### 3. View the list, then a specific window - script class

**Parameters and execution flow:**

- The first call shows the list. Then the GumpID of the first window is read and the detailed inspector is opened; if ID are the same, the first match will be selected.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infogumps"></a>
## UO.InfoGumps

[Українська](UO-Topic-diagnostics-introspection#uo-infogumps) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infogumps) · [English](EN-UO-Topic-diagnostics-introspection#uo-infogumps) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infogumps) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infogumps) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infogumps) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infogumps) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infogumps) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infogumps) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infogumps)

<a name="uo-infogumps-c-signatures"></a>
### C# signatures

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Without an argument, opens a list of active server gumps; with an argument - a detailed inspector of the selected gump.

<a name="uo-infogumps-parameters"></a>
### Parameters

- `gump` - Optional window selector. int or numeric string: Looks for an exact GumpID/serial match first, then the index with 0. -1 is the gump selected by this script, and if it is not there, the last one in the current list. Other negative int retain the 32-bit ID. This is a selector, as opposed to the strict GumpIndex in NumGump*.

<a name="uo-infogumps-return-value"></a>
### Return value

void - returns nothing. The result cannot be interpreted as server confirmation or bool.

<a name="uo-infogumps-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The inspector shows serial/GumpID, position, dimensions, pages, buttons and their ButtonID, switches, input fields and control tree. Text can be selected and copied.
- InfoGump without arguments uses the selected/last window. InfoGumps without arguments shows the table of indices and ID of all windows. The argument for both commands opens a detailed inspector of one window.
- Opening the detailed inspector makes the gump being examined selected for SendGumpSelect(buttonId). If there is no window, a message is displayed; this does not return bool.

<a name="uo-infogumps-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-infogumps-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.InfoGumps");
UO.InfoGumps();
```

<a name="uo-infogumps-1-open-inspector---direct-script"></a>
#### 1. Open inspector - direct script

**Parameters and execution flow:**

- There are no arguments: InfoGump shows the selected/last window, InfoGumps shows the list of windows.

```csharp
UO.InfoGumps();
```

<a name="uo-infogumps-2-explore-specific-id---script-function"></a>
#### 2. Explore specific ID - script function

**Parameters and execution flow:**

- 0x87654321 is an example of ID with the most significant bit. It is compared exactly and not replaced by the last window.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

<a name="uo-infogumps-3-view-the-list-then-a-specific-window---script-class"></a>
#### 3. View the list, then a specific window - script class

**Parameters and execution flow:**

- The first call shows the list. Then the GumpID of the first window is read and the detailed inspector is opened; if ID are the same, the first match will be selected.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-infotile"></a>
## UO.InfoTile

[Українська](UO-Topic-diagnostics-introspection#uo-infotile) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-infotile) · [English](EN-UO-Topic-diagnostics-introspection#uo-infotile) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-infotile) · [Français](FR-UO-Topic-diagnostics-introspection#uo-infotile) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-infotile) · [Español](ES-UO-Topic-diagnostics-introspection#uo-infotile) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-infotile) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-infotile) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-infotile)

<a name="uo-infotile-c-signatures"></a>
### C# signatures

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Shows information about the current map's land/static object.

<a name="uo-infotile-parameters"></a>
### Parameters

- `x` — World coordinate X. In one-argument form, Y is taken from the character.
- `y` — World coordinate Y. Two arguments specify X/Y; This command has no Z or map parameters.

<a name="uo-infotile-return-value"></a>
### Return value

void - no return value. The result cannot be assigned as serial, graphic/type, quantity or true/false. The information is output to the interface/log rather than returned to the script.

<a name="uo-infotile-behavior"></a>
### Behavior

- An interactive command without arguments opens the target cursor for ground/static; The choice of item or character is rejected. The selected tile is shown in the window and journal.
- A regular script with no arguments reads the character's X/Y without a target cursor. Coordinate shapes look specifically for the Land of the specified cell: they do not select a static Z layer.
- In command mode, the found land is also shown in the window. In a normal script, information is output to the log. To read static records in an array, use GetStaticTileData/GetWorldCell.
- The map must be loaded. If there is no land, there is no returned object - a message is displayed.

<a name="uo-infotile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-infotile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.InfoTile");
UO.InfoTile();
```

<a name="uo-infotile-1-the-ground-under-the-character---direct-script"></a>
#### 1. The ground under the character - direct script

**Parameters and execution flow:**

- There are no arguments; in the procedure, X/Y is taken from the character.
- This is an output of information, not an Array or layer number.

```csharp
UO.InfoTile();
```

<a name="uo-infotile-2-a-given-cell-is-a-script-function"></a>
#### 2. A given cell is a script function

**Parameters and execution flow:**

- x=1445, y=1690 — cell of the current card.
- The command describes the ground of this cell; for a static object you need an interactive selection or API read static.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

<a name="uo-infotile-3-neighboring-cell-along-x---scenario-class"></a>
#### 3. Neighboring cell along X - scenario class

**Parameters and execution flow:**

- Only x is transmitted; Y remains the character's coordinate.
- Height and map are not specified as arguments.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```

---

<a name="uo-version"></a>
## UO.Version

[Українська](UO-Topic-diagnostics-introspection#uo-version) · [Русский](RU-UO-Topic-diagnostics-introspection#uo-version) · [English](EN-UO-Topic-diagnostics-introspection#uo-version) · [Deutsch](DE-UO-Topic-diagnostics-introspection#uo-version) · [Français](FR-UO-Topic-diagnostics-introspection#uo-version) · [Italiano](IT-UO-Topic-diagnostics-introspection#uo-version) · [Español](ES-UO-Topic-diagnostics-introspection#uo-version) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection#uo-version) · [日本語](JA-UO-Topic-diagnostics-introspection#uo-version) · [한국어](KO-UO-Topic-diagnostics-introspection#uo-version)

<a name="uo-version-c-signatures"></a>
### C# signatures

```csharp
void UO.Version();
```

Prints the name and runtime version of the product.

<a name="uo-version-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-version-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-version-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias outputs bridge.RuntimeProductName and bridge.RuntimeProductVersion via SystemMessage. This is a log string, not the version number returned.
- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="uo-version-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-version-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Version");
UO.Version();
```

<a name="uo-version-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Prints the name and runtime version of the product.

```csharp
UO.Version();
```

<a name="uo-version-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias outputs bridge.RuntimeProductName and bridge.RuntimeProductVersion via SystemMessage. This is a log string, not the version number returned.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Version();
    UO.Help();
    return null;
}
```

<a name="uo-version-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.Version();
        UO.Print(UO.GetUserCodepage());
        return null;
    }
}
```
