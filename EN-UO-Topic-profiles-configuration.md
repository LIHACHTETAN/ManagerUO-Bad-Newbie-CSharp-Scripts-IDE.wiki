[Українська](UO-Topic-profiles-configuration) · [Русский](RU-UO-Topic-profiles-configuration) · [English](EN-UO-Topic-profiles-configuration) · [Deutsch](DE-UO-Topic-profiles-configuration) · [Français](FR-UO-Topic-profiles-configuration) · [Italiano](IT-UO-Topic-profiles-configuration) · [Español](ES-UO-Topic-profiles-configuration) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration) · [日本語](JA-UO-Topic-profiles-configuration) · [한국어](KO-UO-Topic-profiles-configuration)

# Profiles & Configuration

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Detailed command pages: [UO.ProfileName](EN-API-UO-ProfileName) · [UO.ProfileShardName](EN-API-UO-ProfileShardName)

Profiles, saving settings, global values ​​and hotkeys. The global runtime value and the local procedure variable have different lifetimes.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| GetProfile | [UO.GetProfile](EN-UO-Topic-profiles-configuration#uogetprofile) |
| ProfileName | [UO.ProfileName](EN-UO-Topic-profiles-configuration#uoprofilename) |
| ProfileShardName | [UO.ProfileShardName](EN-UO-Topic-profiles-configuration#uoprofileshardname) |
| ChangeProfile | [UO.ChangeProfile](EN-UO-Topic-profiles-configuration#uochangeprofile) |
| ExtChangeProfile | [UO.ExtChangeProfile](EN-UO-Topic-profiles-configuration#uoextchangeprofile) |
| ResetProfile | [UO.ResetProfile](EN-UO-Topic-profiles-configuration#uoresetprofile) |
| SaveConfig | [UO.SaveConfig](EN-UO-Topic-profiles-configuration#uosaveconfig) |
| Global Variables | [UO.GetGlobal](EN-UO-Topic-profiles-configuration#uogetglobal-1) · [UO.SetGlobal](EN-UO-Topic-profiles-configuration#uosetglobal-1) · [UO.GListGet](EN-UO-Topic-profiles-configuration#uoglistget) · [UO.GListSet](EN-UO-Topic-profiles-configuration#uoglistset) · [UO.GListSize](EN-UO-Topic-profiles-configuration#uoglistsize) |
| EasyUO Variables | [UO.GetEasyUO](EN-UO-Topic-profiles-configuration#uogeteasyuo) · [UO.SetEasyUO](EN-UO-Topic-profiles-configuration#uoseteasyuo) |
| MUL Path | [UO.SetMulPath](EN-UO-Topic-profiles-configuration#uosetmulpath) |

<a id="все-команды-темы"></a>
## All theme commands

### Profiles

[UO.GetProfile](EN-UO-Topic-profiles-configuration#uogetprofile) · [UO.ProfileName](EN-UO-Topic-profiles-configuration#uoprofilename) · [UO.ProfileShardName](EN-UO-Topic-profiles-configuration#uoprofileshardname) · [UO.ChangeProfile](EN-UO-Topic-profiles-configuration#uochangeprofile) · [UO.ExtChangeProfile](EN-UO-Topic-profiles-configuration#uoextchangeprofile) · [UO.ResetProfile](EN-UO-Topic-profiles-configuration#uoresetprofile) · [UO.SaveConfig](EN-UO-Topic-profiles-configuration#uosaveconfig) · [UO.ReqProfile](EN-UO-Topic-profiles-configuration#uoreqprofile) · [UO.ClientProfilePath](EN-UO-Topic-profiles-configuration#uoclientprofilepath) · [UO.ClientPath](EN-UO-Topic-profiles-configuration#uoclientpath) · [UO.SetMulPath](EN-UO-Topic-profiles-configuration#uosetmulpath)

### Global Variables

[UO.GetGlobal](EN-UO-Topic-profiles-configuration#uogetglobal-1) · [UO.SetGlobal](EN-UO-Topic-profiles-configuration#uosetglobal-1) · [UO.GetEasyUO](EN-UO-Topic-profiles-configuration#uogeteasyuo) · [UO.SetEasyUO](EN-UO-Topic-profiles-configuration#uoseteasyuo) · [UO.GListClear](EN-UO-Topic-profiles-configuration#uoglistclear) · [UO.GListGet](EN-UO-Topic-profiles-configuration#uoglistget) · [UO.GListPosName](EN-UO-Topic-profiles-configuration#uoglistposname) · [UO.GListPosValue](EN-UO-Topic-profiles-configuration#uoglistposvalue) · [UO.GListSet](EN-UO-Topic-profiles-configuration#uoglistset) · [UO.GListSize](EN-UO-Topic-profiles-configuration#uoglistsize)

### Hotkeys / Settings

[UO.LoadHotkeys](EN-UO-Topic-profiles-configuration#uoloadhotkeys) · [UO.SaveHotkeys](EN-UO-Topic-profiles-configuration#uosavehotkeys) · [UO.Set](EN-UO-Topic-profiles-configuration#uoset) · [UO.SetDefault](EN-UO-Topic-profiles-configuration#uosetdefault)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetGlobal

[Parameters, result and all scenarios](EN-UO-Topic-profiles-configuration#uogetglobal-1)

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### UO.SetGlobal

[Parameters, result and all scenarios](EN-UO-Topic-profiles-configuration#uosetglobal-1)

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

## Complete command reference

---

<a name="uo-changeprofile"></a>
## UO.ChangeProfile

[Українська](UO-Topic-profiles-configuration#uochangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uochangeprofile) · [English](EN-UO-Topic-profiles-configuration#uochangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uochangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uochangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uochangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uochangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uochangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uochangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uochangeprofile)

<a name="uo-changeprofile-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ChangeProfile(object? name);
```

Changes the selected profile for the next self-client connection when the session is disconnected.

<a name="uo-changeprofile-parameters"></a>
### Parameters

- `name` — Saved profile/character name resolved by TryResolveProfileCharacter for the selected shard. An empty/unknown name gives -4.

<a name="uo-changeprofile-return-value"></a>
### Return value

int: 0 — selection is prepared; -2 — manager session or connection/game world is active; -3 — more than one script is executed; -4 - profile name/shard is not allowed.

<a name="uo-changeprofile-behavior"></a>
### Behavior

- ChangeProfile passes empty shard/character; ExtChangeProfile allows explicit shard and character. In the manager session, you need to select another session in ClassicUO Manager - the running session saves its profile.
- If successful, saves and unloads the current profile, changes LastServerName, saves the settings and assigns the next character. The connection itself does not start; Connect is called for it separately.

<a name="uo-changeprofile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-changeprofile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-changeprofile-1-check-failure-code---direct-script"></a>
#### 1. Check failure code - direct script

**Parameters and execution flow:**

- Use the actual saved profile name; a negative code describes a failure.

```csharp
var status = UO.ChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-changeprofile-2-empty-name---script-function"></a>
#### 2. Empty name - script function

**Parameters and execution flow:**

- A disabled standalone client with no other violation returns -4 for an empty name.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-changeprofile-3-connection-after-successful-selection---script-class"></a>
#### 3. Connection after successful selection - script class

**Parameters and execution flow:**

- Connect is called only after the code 0; The server response has not yet been confirmed.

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
        var status = UO.ChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-changeprofile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-changeprofile-uochangeprofilename--uochangeprofileany"></a>
#### `UO.ChangeProfile(name)` — `UO.ChangeProfile(Any)`

**Parameters:** `name` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "changeprofile":

                    return new InjectionValue(bridge.ChangeProfileSelection(Text(0), string.Empty, string.Empty));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientpath"></a>
## UO.ClientPath

[Українська](UO-Topic-profiles-configuration#uoclientpath) · [Русский](RU-UO-Topic-profiles-configuration#uoclientpath) · [English](EN-UO-Topic-profiles-configuration#uoclientpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uoclientpath) · [Français](FR-UO-Topic-profiles-configuration#uoclientpath) · [Italiano](IT-UO-Topic-profiles-configuration#uoclientpath) · [Español](ES-UO-Topic-profiles-configuration#uoclientpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoclientpath) · [日本語](JA-UO-Topic-profiles-configuration#uoclientpath) · [한국어](KO-UO-Topic-profiles-configuration#uoclientpath)

<a name="uo-clientpath-c-signatures"></a>
### C# signatures

```csharp
string UO.ClientPath();
```

Returns the client installation/executable directory.

<a name="uo-clientpath-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clientpath-return-value"></a>
### Return value

string — path to the directory. It's not a bool, it's not an array, and it's not ID. An empty path means the value is not available; don't use it as your default current working folder.

<a name="uo-clientpath-behavior"></a>
### Behavior

- Read CUOEnviroment.ExecutablePath. This is not a driving route, a list of waypoints, a script folder, or a path to game data.
- The command only reads the path, does not open, create or save anything. The trailing delimiter should not be assumed; the helper example adds it if necessary.
- The name is the game/client name API and is spelled with UO. ClientPath returns the client directory, ClientProfilePath returns the active profile directory.

<a name="uo-clientpath-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clientpath-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="uo-clientpath-1-read-path---direct-script"></a>
#### 1. Read path - direct script

**Parameters and execution flow:**

- There are no arguments. folder - string; an empty value is processed separately.

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-2-compare-client-folder-to-profile-folder---script-function"></a>
#### 2. Compare Client Folder to Profile Folder - Script Function

**Parameters and execution flow:**

- These folders have different purposes. The script outputs both lines without changing the configuration or profile.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientpath-3-complete-function-for-building-the-path-to-your-file---script-class"></a>
#### 3. Complete function for building the path to your file - script class

**Parameters and execution flow:**

- ChildPath is shown in its entirety: folder is the resulting directory, leaf is the file name. This is a string concatenation for a given name, not a universal path normalizer.
- The file is not created or read; First you can check the resulting string.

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
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientpath-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**Parameters:** No parameters.

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](EN-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientpath): `bridge.ClientPath`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprofilepath"></a>
## UO.ClientProfilePath

[Українська](UO-Topic-profiles-configuration#uoclientprofilepath) · [Русский](RU-UO-Topic-profiles-configuration#uoclientprofilepath) · [English](EN-UO-Topic-profiles-configuration#uoclientprofilepath) · [Deutsch](DE-UO-Topic-profiles-configuration#uoclientprofilepath) · [Français](FR-UO-Topic-profiles-configuration#uoclientprofilepath) · [Italiano](IT-UO-Topic-profiles-configuration#uoclientprofilepath) · [Español](ES-UO-Topic-profiles-configuration#uoclientprofilepath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoclientprofilepath) · [日本語](JA-UO-Topic-profiles-configuration#uoclientprofilepath) · [한국어](KO-UO-Topic-profiles-configuration#uoclientprofilepath)

<a name="uo-clientprofilepath-c-signatures"></a>
### C# signatures

```csharp
string UO.ClientProfilePath();
```

Returns the current client profile directory.

<a name="uo-clientprofilepath-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clientprofilepath-return-value"></a>
### Return value

string — path to the directory. It's not a bool, it's not an array, and it's not ID. An empty path means the value is not available; don't use it as your default current working folder.

<a name="uo-clientprofilepath-behavior"></a>
### Behavior

- Read ProfileManager.ProfilePath; if the profile has not yet been selected, an empty string is returned. The call itself does not create a profile and does not transfer settings.
- The command only reads the path, does not open, create or save anything. The trailing delimiter should not be assumed; the helper example adds it if necessary.
- The name is the game/client name API and is spelled with UO. ClientPath returns the client directory, ClientProfilePath returns the active profile directory.

<a name="uo-clientprofilepath-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clientprofilepath-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="uo-clientprofilepath-1-read-path---direct-script"></a>
#### 1. Read path - direct script

**Parameters and execution flow:**

- There are no arguments. folder - string; an empty value is processed separately.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-2-compare-client-folder-to-profile-folder---script-function"></a>
#### 2. Compare Client Folder to Profile Folder - Script Function

**Parameters and execution flow:**

- These folders have different purposes. The script outputs both lines without changing the configuration or profile.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprofilepath-3-complete-function-for-building-the-path-to-your-file---script-class"></a>
#### 3. Complete function for building the path to your file - script class

**Parameters and execution flow:**

- ChildPath is shown in its entirety: folder is the resulting directory, leaf is the file name. This is a string concatenation for a given name, not a universal path normalizer.
- The file is not created or read; First you can check the resulting string.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprofilepath-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**Parameters:** No parameters.

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgecurrentprofilepath): `bridge.CurrentProfilePath`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-extchangeprofile"></a>
## UO.ExtChangeProfile

[Українська](UO-Topic-profiles-configuration#uoextchangeprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoextchangeprofile) · [English](EN-UO-Topic-profiles-configuration#uoextchangeprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoextchangeprofile) · [Français](FR-UO-Topic-profiles-configuration#uoextchangeprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoextchangeprofile) · [Español](ES-UO-Topic-profiles-configuration#uoextchangeprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoextchangeprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoextchangeprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoextchangeprofile)

<a name="uo-extchangeprofile-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

Changes the selected profile for the next self-client connection when the session is disconnected.

<a name="uo-extchangeprofile-parameters"></a>
### Parameters

- `profileName` — Saved profile/character name resolved by TryResolveProfileCharacter for the selected shard. An empty/unknown name gives -4.
- `shardName` — Optional shard name. An empty value uses CurrentProfile.ServerName, World.ServerName, or LastServerName.
- `charName` - Optional character name. An empty value uses the saved profile name.

<a name="uo-extchangeprofile-return-value"></a>
### Return value

int: 0 — selection is prepared; -2 — manager session or connection/game world is active; -3 — more than one script is executed; -4 - profile name/shard is not allowed.

<a name="uo-extchangeprofile-behavior"></a>
### Behavior

- ChangeProfile passes empty shard/character; ExtChangeProfile allows explicit shard and character. In the manager session, you need to select another session in ClassicUO Manager - the running session saves its profile.
- If successful, saves and unloads the current profile, changes LastServerName, saves the settings and assigns the next character. The connection itself does not start; Connect is called for it separately.

<a name="uo-extchangeprofile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-extchangeprofile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-extchangeprofile-1-check-failure-code---direct-script"></a>
#### 1. Check failure code - direct script

**Parameters and execution flow:**

- Use the actual saved profile name; a negative code describes a failure.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="uo-extchangeprofile-2-empty-name---script-function"></a>
#### 2. Empty name - script function

**Parameters and execution flow:**

- A disabled standalone client with no other violation returns -4 for an empty name.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="uo-extchangeprofile-3-connection-after-successful-selection---script-class"></a>
#### 3. Connection after successful selection - script class

**Parameters and execution flow:**

- Connect is called only after the code 0; The server response has not yet been confirmed.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-extchangeprofile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**Parameters:** `profileName` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**Parameters:** `profileName` (Any), `shardName` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**Parameters:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-7).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgechangeprofileselection): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistclear"></a>
## UO.GListClear

[Українська](UO-Topic-profiles-configuration#uoglistclear) · [Русский](RU-UO-Topic-profiles-configuration#uoglistclear) · [English](EN-UO-Topic-profiles-configuration#uoglistclear) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistclear) · [Français](FR-UO-Topic-profiles-configuration#uoglistclear) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistclear) · [Español](ES-UO-Topic-profiles-configuration#uoglistclear) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistclear) · [日本語](JA-UO-Topic-profiles-configuration#uoglistclear) · [한국어](KO-UO-Topic-profiles-configuration#uoglistclear)

<a name="uo-glistclear-c-signatures"></a>
### C# signatures

```csharp
void UO.GListClear();
```

Clears the entire temporary list before a new series of actions.

<a name="uo-glistclear-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-glistclear-return-value"></a>
### Return value

void - no result. After clearing, GListSize() returns 0.

<a name="uo-glistclear-behavior"></a>
### Behavior

- The list belongs to the runtime instance. Other script runs have their own lists. GList is not shared cross-profile storage; these commands do not write a file and do not enter a saved profile state. The new runtime gets an empty list. It is also not var/variable declaration and not UO.SetGlobal.
- The new name is added to the end. Repeating a case-insensitive name replaces the meaning and spelling of the name in its original place. Reading does not delete anything. You cannot clear or add records in the middle of a search if you need stable indexes.
- Operations are local: no packets, no object searches, no latency. Set/Get search for the name sequentially; for larger sets use Dictionary. There is no separate command for deleting one key in this family; Clear clears all entries.

<a name="uo-glistclear-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-glistclear-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GListClear");
UO.GListClear();
```

<a name="uo-glistclear-1-glistclear---1---direct-script"></a>
#### 1. GListClear - 1 - direct script

**Parameters and execution flow:**

- Clear removes both rules, Size confirms emptiness. The character's items remain in place.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("Batch rules cleared");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-2-glistclear--2--script-function"></a>
#### 2. GListClear — 2 — script function

**Parameters and execution flow:**

- Old rules are removed before ore is added; search only shows the new rule with graphic 0x19B9.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    UO.GListClear();
    UO.GListSet("ore", 0x19B9);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistclear-3-glistclear---3---scenario-class"></a>
#### 3. GListClear - 3 - scenario class

**Parameters and execution flow:**

- A number previously read into retained remains available after the list is cleared. The list already contains 0 entries.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var retained = UO.GListGet("bandage");
        UO.GListClear();
        UO.Print("Retained graphic: " + Convert.ToString(retained));
        UO.Print("Remaining entries: " + Convert.ToString(UO.GListSize()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistclear-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-glistclear-uoglistclear--uoglistclear"></a>
#### `UO.GListClear()` — `UO.GListClear()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GListClear`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoglistclear).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void GListClear() => globalList.Clear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistget"></a>
## UO.GListGet

[Українська](UO-Topic-profiles-configuration#uoglistget) · [Русский](RU-UO-Topic-profiles-configuration#uoglistget) · [English](EN-UO-Topic-profiles-configuration#uoglistget) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistget) · [Français](FR-UO-Topic-profiles-configuration#uoglistget) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistget) · [Español](ES-UO-Topic-profiles-configuration#uoglistget) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistget) · [日本語](JA-UO-Topic-profiles-configuration#uoglistget) · [한국어](KO-UO-Topic-profiles-configuration#uoglistget)

<a name="uo-glistget-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GListGet(object? nameValue);
```

Reads a value from a temporary list by rule or counter name.

<a name="uo-glistget-parameters"></a>
### Parameters

- `nameValue` — object? is converted to a string. Names are compared case-insensitively: "bandage" and "BANDAGE" are one key. A non-empty string name is recommended; an empty name is also acceptable.

<a name="uo-glistget-return-value"></a>
### Return value

object? — saved value with the same type. If there is no key, int 0. A stored 0 is indistinguishable from a missing one GListGet; check the names.

<a name="uo-glistget-behavior"></a>
### Behavior

- The list belongs to the runtime instance. Other script runs have their own lists. GList is not shared cross-profile storage; these commands do not write a file and do not enter a saved profile state. The new runtime gets an empty list. It is also not var/variable declaration and not UO.SetGlobal.
- The new name is added to the end. Repeating a case-insensitive name replaces the meaning and spelling of the name in its original place. Reading does not delete anything. You cannot clear or add records in the middle of a search if you need stable indexes.
- Operations are local: no packets, no object searches, no latency. Set/Get search for the name sequentially; for larger sets use Dictionary. There is no separate command for deleting one key in this family; Clear clears all entries.

<a name="uo-glistget-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-glistget-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.GListSet("simple_value", 42);
object? result = UO.GListGet("simple_value");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistget-1-glistget---1---direct-script"></a>
#### 1. GListGet - 1 - direct script

**Parameters and execution flow:**

- BANDAGE finds the bandage key. 0x0E21 — graphic of the bandage, not its unique serial.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-2-glistget--2--script-function"></a>
#### 2. GListGet — 2 — script function

**Parameters and execution flow:**

- The complete function HasEntry iterates through names; so 0 in processed is different from missing. For own keys, ASCII-names are used here.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistget-3-glistget---3---scenario-class"></a>
#### 3. GListGet - 3 - scenario class

**Parameters and execution flow:**

- delay — number of milliseconds; UO.Wait is called only for a value in the range 50–5000. The example waits for 350 ms.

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistget-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-glistget-uoglistgetnamevalue--uoglistgetany"></a>
#### `UO.GListGet(nameValue)` — `UO.GListGet(Any)`

**Parameters:** `nameValue` (Any)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GListGet`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoglistget).
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `nameValue.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListGet(InjectionValue nameValue)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            return index >= 0 ? globalList[index].Value : InjectionValue.Zero;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposname"></a>
## UO.GListPosName

[Українська](UO-Topic-profiles-configuration#uoglistposname) · [Русский](RU-UO-Topic-profiles-configuration#uoglistposname) · [English](EN-UO-Topic-profiles-configuration#uoglistposname) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistposname) · [Français](FR-UO-Topic-profiles-configuration#uoglistposname) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistposname) · [Español](ES-UO-Topic-profiles-configuration#uoglistposname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistposname) · [日本語](JA-UO-Topic-profiles-configuration#uoglistposname) · [한국어](KO-UO-Topic-profiles-configuration#uoglistposname)

<a name="uo-glistposname-c-signatures"></a>
### C# signatures

```csharp
string UO.GListPosName(object? index);
```

Reads the record name by its position to enumerate the rules.

<a name="uo-glistposname-parameters"></a>
### Parameters

- `index` - int: index from 0 to GListSize()-1 inclusive. It's not serial, graphic, or the number of units in a stack.

<a name="uo-glistposname-return-value"></a>
### Return value

string is the name in the last recorded form of the register. Invalid index returns ""; an empty key also returns "".

<a name="uo-glistposname-behavior"></a>
### Behavior

- The list belongs to the runtime instance. Other script runs have their own lists. GList is not shared cross-profile storage; these commands do not write a file and do not enter a saved profile state. The new runtime gets an empty list. It is also not var/variable declaration and not UO.SetGlobal.
- The new name is added to the end. Repeating a case-insensitive name replaces the meaning and spelling of the name in its original place. Reading does not delete anything. You cannot clear or add records in the middle of a search if you need stable indexes.
- Operations are local: no packets, no object searches, no latency. Set/Get search for the name sequentially; for larger sets use Dictionary. There is no separate command for deleting one key in this family; Clear clears all entries.

<a name="uo-glistposname-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-glistposname-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
var result = UO.GListPosName(0);
UO.Print("GListPosName: " + Convert.ToString(result));
```

<a name="uo-glistposname-1-glistposname---1---direct-script"></a>
#### 1. GListPosName - 1 - direct script

**Parameters and execution flow:**

- The index 0 means the first rule. Before reading, it is checked that the list is not empty.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
if (Truth(UO.GListSize() > 0))
{
    var first = UO.GListPosName(0);
    UO.Print("First rule: " + first);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-2-glistposname--2--script-function"></a>
#### 2. GListPosName — 2 — script function

**Parameters and execution flow:**

- HasEntry returns true for a null counter written and false for a missing name.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposname-3-glistposname---3---scenario-class"></a>
#### 3. GListPosName - 3 - scenario class

**Parameters and execution flow:**

- Repeating BANDAGE changes the spelling of the name in the first position; gold remains second.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        UO.GListSet("BANDAGE", 0x0E21);
        var i = 0;
        while (Truth(i < UO.GListSize()))
        {
            var name = UO.GListPosName(i);
            var graphic = UO.GListPosValue(i);
            UO.Print(name + " | graphic: " + Convert.ToString(graphic));
            i = i + 1;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposname-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-glistposname-uoglistposnameindex--uoglistposnameinteger"></a>
#### `UO.GListPosName(index)` — `UO.GListPosName(Integer)`

**Parameters:** `index` (Integer)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosName`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoglistposname).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GListPosName(int index) => index >= 0 && index < globalList.Count ? globalList[index].Key : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistposvalue"></a>
## UO.GListPosValue

[Українська](UO-Topic-profiles-configuration#uoglistposvalue) · [Русский](RU-UO-Topic-profiles-configuration#uoglistposvalue) · [English](EN-UO-Topic-profiles-configuration#uoglistposvalue) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistposvalue) · [Français](FR-UO-Topic-profiles-configuration#uoglistposvalue) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistposvalue) · [Español](ES-UO-Topic-profiles-configuration#uoglistposvalue) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistposvalue) · [日本語](JA-UO-Topic-profiles-configuration#uoglistposvalue) · [한국어](KO-UO-Topic-profiles-configuration#uoglistposvalue)

<a name="uo-glistposvalue-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GListPosValue(object? index);
```

Reads the value of an entry by position, for example graphic, from a pre-populated list.

<a name="uo-glistposvalue-parameters"></a>
### Parameters

- `index` - int: index from 0 to GListSize()-1 inclusive. It's not serial, graphic, or the number of units in a stack.

<a name="uo-glistposvalue-return-value"></a>
### Return value

object? — value with preserved type; invalid index returns int 0. Check the boundaries, as true 0 is acceptable.

<a name="uo-glistposvalue-behavior"></a>
### Behavior

- The list belongs to the runtime instance. Other script runs have their own lists. GList is not shared cross-profile storage; these commands do not write a file and do not enter a saved profile state. The new runtime gets an empty list. It is also not var/variable declaration and not UO.SetGlobal.
- The new name is added to the end. Repeating a case-insensitive name replaces the meaning and spelling of the name in its original place. Reading does not delete anything. You cannot clear or add records in the middle of a search if you need stable indexes.
- Operations are local: no packets, no object searches, no latency. Set/Get search for the name sequentially; for larger sets use Dictionary. There is no separate command for deleting one key in this family; Clear clears all entries.

<a name="uo-glistposvalue-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-glistposvalue-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
UO.GListClear();
UO.GListSet("simple_value", 42);
object? result = UO.GListPosValue(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-glistposvalue-1-glistposvalue---1---direct-script"></a>
#### 1. GListPosValue - 1 - direct script

**Parameters and execution flow:**

- Index 1 selects the second rule gold. Bounds checking precedes reading the value.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var index = 1;
if (Truth(index >= 0) && Truth(index < UO.GListSize()))
{
    var graphic = UO.GListPosValue(index);
    UO.Print("Second rule graphic: " + Convert.ToString(graphic));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-2-glistposvalue--2--script-function"></a>
#### 2. GListPosValue — 2 — script function

**Parameters and execution flow:**

- The search looks for a graphic bandage in the rules, not an object in the world; no game requests are sent.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var total = UO.GListSize();
    var i = 0;
    while (Truth(i < total))
    {
        var graphic = UO.GListPosValue(i);
        if (Truth(graphic == 0x0E21))
        {
            UO.Print("Bandage rule at index " + Convert.ToString(i));
        }

        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistposvalue-3-glistposvalue---3---scenario-class"></a>
#### 3. GListPosValue - 3 - scenario class

**Parameters and execution flow:**

- The index 0 exists, so the value 0 is a valid counter; checking the value for non-null would be an error here.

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
        UO.GListClear();
        UO.GListSet("processed", 0);
        var index = 0;
        if (Truth(index < UO.GListSize()))
        {
            var count = UO.GListPosValue(index);
            UO.Print("Valid zero count: " + Convert.ToString(count));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistposvalue-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-glistposvalue-uoglistposvalueindex--uoglistposvalueinteger"></a>
#### `UO.GListPosValue(index)` — `UO.GListPosValue(Integer)`

**Parameters:** `index` (Integer)

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GListPosValue`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoglistposvalue).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GListPosValue(int index) => index >= 0 && index < globalList.Count ? globalList[index].Value : InjectionValue.Zero;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistset"></a>
## UO.GListSet

[Українська](UO-Topic-profiles-configuration#uoglistset) · [Русский](RU-UO-Topic-profiles-configuration#uoglistset) · [English](EN-UO-Topic-profiles-configuration#uoglistset) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistset) · [Français](FR-UO-Topic-profiles-configuration#uoglistset) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistset) · [Español](ES-UO-Topic-profiles-configuration#uoglistset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistset) · [日本語](JA-UO-Topic-profiles-configuration#uoglistset) · [한국어](KO-UO-Topic-profiles-configuration#uoglistset)

<a name="uo-glistset-c-signatures"></a>
### C# signatures

```csharp
void UO.GListSet(object? nameValue, object? value);
```

Writes a named value to a temporary list: for example, graphic loot rules or a counter for processed items.

<a name="uo-glistset-parameters"></a>
### Parameters

- `nameValue` — object? is converted to a string. Names are compared case-insensitively: "bandage" and "BANDAGE" are one key. A non-empty string name is recommended; an empty name is also acceptable.

<a name="uo-glistset-return-value"></a>
### Return value

void - no result; a separate command, without assignment.

<a name="uo-glistset-behavior"></a>
### Behavior

- The list belongs to the runtime instance. Other script runs have their own lists. GList is not shared cross-profile storage; these commands do not write a file and do not enter a saved profile state. The new runtime gets an empty list. It is also not var/variable declaration and not UO.SetGlobal.
- The new name is added to the end. Repeating a case-insensitive name replaces the meaning and spelling of the name in its original place. Reading does not delete anything. You cannot clear or add records in the middle of a search if you need stable indexes.
- Operations are local: no packets, no object searches, no latency. Set/Get search for the name sequentially; for larger sets use Dictionary. There is no separate command for deleting one key in this family; Clear clears all entries.

<a name="uo-glistset-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-glistset-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GListSet");
UO.GListSet("gold", 0x0EED);
```

<a name="uo-glistset-1-glistset---1---direct-script"></a>
#### 1. GListSet - 1 - direct script

**Parameters and execution flow:**

- bandage and gold are the names of the rules, numbers are graphic. BANDAGE replaces the first entry, does not create a third; the output shows the order.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
UO.GListSet("BANDAGE", 0x0E21);
var i = 0;
while (Truth(i < UO.GListSize()))
{
    var name = UO.GListPosName(i);
    var graphic = UO.GListPosValue(i);
    UO.Print(name + " | graphic: " + Convert.ToString(graphic));
    i = i + 1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistset-2-glistset--2--script-function"></a>
#### 2. GListSet — 2 — script function

**Parameters and execution flow:**

- processed starts with 0. Three steps increment the stored counter to 3; game items do not move here.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    for (int i = (int)(1); i <= 3; i += (int)(1))
    {
        UO.GListSet("processed", UO.GListGet("processed") + 1);
    }

    UO.Print("Recorded count: " + Convert.ToString(UO.GListGet("processed")));
    return null;
}
```

<a name="uo-glistset-3-glistset---3---scenario-class"></a>
#### 3. GListSet - 3 - scenario class

**Parameters and execution flow:**

- mode — string, limit — number 2. The mode selects the branch, the number limits the processing to two steps.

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
        UO.GListClear();
        UO.GListSet("mode", "inspect");
        UO.GListSet("limit", 2);
        if (Truth(UO.GListGet("mode") == "inspect"))
        {
            for (int i = (int)(1); i <= UO.GListGet("limit"); i += (int)(1))
            {
                UO.Print("Inspect batch: " + Convert.ToString(i));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistset-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-glistset-uoglistsetnamevalue-value--uoglistsetanyany"></a>
#### `UO.GListSet(nameValue, value)` — `UO.GListSet(Any,Any)`

**Parameters:** `nameValue` (Any), `value` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSet`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoglistset).
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `nameValue.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void GListSet(InjectionValue nameValue, InjectionValue value)

        {

            string name = nameValue.ToString();

            int index = globalList.FindIndex(pair => pair.Key.Equals(name, StringComparison.OrdinalIgnoreCase));

            var entry = new KeyValuePair<string, InjectionValue>(name, value);

            if (index >= 0)

                globalList[index] = entry;

            else

                globalList.Add(entry);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-glistsize"></a>
## UO.GListSize

[Українська](UO-Topic-profiles-configuration#uoglistsize) · [Русский](RU-UO-Topic-profiles-configuration#uoglistsize) · [English](EN-UO-Topic-profiles-configuration#uoglistsize) · [Deutsch](DE-UO-Topic-profiles-configuration#uoglistsize) · [Français](FR-UO-Topic-profiles-configuration#uoglistsize) · [Italiano](IT-UO-Topic-profiles-configuration#uoglistsize) · [Español](ES-UO-Topic-profiles-configuration#uoglistsize) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoglistsize) · [日本語](JA-UO-Topic-profiles-configuration#uoglistsize) · [한국어](KO-UO-Topic-profiles-configuration#uoglistsize)

<a name="uo-glistsize-c-signatures"></a>
### C# signatures

```csharp
int UO.GListSize();
```

Counts named entries in a temporary list to check for emptiness or limit brute force.

<a name="uo-glistsize-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-glistsize-return-value"></a>
### Return value

int >= 0 — the number of unique names, not the number of items or units in the stacks.

<a name="uo-glistsize-behavior"></a>
### Behavior

- The list belongs to the runtime instance. Other script runs have their own lists. GList is not shared cross-profile storage; these commands do not write a file and do not enter a saved profile state. The new runtime gets an empty list. It is also not var/variable declaration and not UO.SetGlobal.
- The new name is added to the end. Repeating a case-insensitive name replaces the meaning and spelling of the name in its original place. Reading does not delete anything. You cannot clear or add records in the middle of a search if you need stable indexes.
- Operations are local: no packets, no object searches, no latency. Set/Get search for the name sequentially; for larger sets use Dictionary. There is no separate command for deleting one key in this family; Clear clears all entries.

<a name="uo-glistsize-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-glistsize-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GListSize();
UO.Print("GListSize: " + Convert.ToString(result));
```

<a name="uo-glistsize-1-glistsize---1---direct-script"></a>
#### 1. GListSize - 1 - direct script

**Parameters and execution flow:**

- An empty set stops the procedure before the rules are processed.

```csharp
UO.GListClear();
if (Truth(UO.GListSize() == 0))
{
    UO.Print("No batch rules; stop here");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-2-glistsize--2--script-function"></a>
#### 2. GListSize — 2 — script function

**Parameters and execution flow:**

- The two rules are iterated over the indices 0 and 1; the condition i < Size does not allow access to the index 2.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.GListClear();
    UO.GListSet("bandage", 0x0E21);
    UO.GListSet("gold", 0x0EED);
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        var name = UO.GListPosName(i);
        var graphic = UO.GListPosValue(i);
        UO.Print(name + " | graphic: " + Convert.ToString(graphic));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-glistsize-3-glistsize---3---scenario-class"></a>
#### 3. GListSize - 3 - scenario class

**Parameters and execution flow:**

- Substitution BANDAGE does not increase the number of names; before and after Size is 2.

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
        UO.GListClear();
        UO.GListSet("bandage", 0x0E21);
        UO.GListSet("gold", 0x0EED);
        var before = UO.GListSize();
        UO.GListSet("BANDAGE", 0x0E21);
        if (Truth(UO.GListSize() == before))
        {
            UO.Print("Existing rule updated without an extra entry");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-glistsize-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-glistsize-uoglistsize--uoglistsize"></a>
#### `UO.GListSize()` — `UO.GListSize()`

**Parameters:** No parameters.

**Result:** `int` / `Integer`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GListSize`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoglistsize).

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public int GListSize() => globalList.Count;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-geteasyuo"></a>
## UO.GetEasyUO

[Українська](UO-Topic-profiles-configuration#uogeteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uogeteasyuo) · [English](EN-UO-Topic-profiles-configuration#uogeteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uogeteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uogeteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uogeteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uogeteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uogeteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uogeteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uogeteasyuo)

<a name="uo-geteasyuo-c-signatures"></a>
### C# signatures

```csharp
string UO.GetEasyUO(object? number);
```

Reads a string from the user's Windows registry EasyUO.

<a name="uo-geteasyuo-parameters"></a>
### Parameters

- `number` is the int/value to be converted by NumberConversions.ToInt. Forms the decimal name registry value.

<a name="uo-geteasyuo-return-value"></a>
### Return value

string — value HKCU\Software\EasyUO\<number>; if it is not present, the name *<number> is checked. If the key/value is missing or outside of Windows, an empty string is returned.

<a name="uo-geteasyuo-behavior"></a>
### Behavior

- Reading does not create a key or access the game world. The legacy registry interface is different from GetGlobal. System registry access error may spread; there is no separate catch in bridge.

<a name="uo-geteasyuo-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-geteasyuo-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetEasyUO(1);
UO.Print("GetEasyUO: " + Convert.ToString(result));
```

<a name="uo-geteasyuo-1-read-entry-1---direct-script"></a>
#### 1. Read entry 1 - direct script

**Parameters and execution flow:**

- The name is read first 1, then *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

<a name="uo-geteasyuo-2-check-for-empty-result---script-function"></a>
#### 2. Check for empty result - script function

**Parameters and execution flow:**

- An empty string can be no value or stored empty text.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-geteasyuo-3-saved-number---script-class"></a>
#### 3. Saved number - script class

**Parameters and execution flow:**

- The number determines the registry value, not the serial of the object.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-geteasyuo-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-geteasyuo-uogeteasyuonumber--uogeteasyuoany"></a>
#### `UO.GetEasyUO(number)` — `UO.GetEasyUO(Any)`

**Parameters:** `number` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetEasyUO`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogeteasyuo).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetEasyUO`](EN-Runtime-Helpers-8#classicuogamemanagersclassicuoinjectionapibridgegeteasyuo): `bridge.GetEasyUO(NumberConversions.ToInt(number))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(number)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getglobal"></a>
## UO.GetGlobal

## C# signatures

```csharp
string UO.GetGlobal(object? name);
dynamic UO.GetGlobal(object? globalRegion, object? varName);
```

### Behavior and result

SetGlobal and GetGlobal share one namespace across every script/profile, including separate Full Client and Client processes. Values are strings; an absent key returns "N/A". Keys are case sensitive; region overloads identify a region/name pair. Manager/Game Manager/CSharp/globals.json is read fresh under a process-shared lock and survives restart. Shared forms explicitly alias this same store.

### Parameters

- `globalRegion` — Namespace combined with the key name.
- `name` — Case-sensitive shared key name.
- `varName` — Case-sensitive shared key name.

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

### Chat commands

```text
#getglobal team.target
#get global team.message
```

### Complete C# examples

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

### 1

```csharp
string value = UO.GetGlobal("team.target");
UO.Print(value);
```

### 2

```csharp
string value = UO.GetGlobal("team.delay");
if (int.TryParse(value, out int milliseconds))
    UO.Print(milliseconds.ToString());
```

### 3

```csharp
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string value = api.GetGlobal("team.target");
        api.Print(value);
    }
}
```

### Internal calls

```text
CSharpGameApi.GetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.GetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```

<a name="uo-getglobal-c-signatures"></a>
<a name="uo-getglobal-parameters"></a>
<a name="uo-getglobal-return-value"></a>
<a name="uo-getglobal-behavior"></a>
<a name="uo-getglobal-standalone-c-scripts"></a>
<a name="uo-getglobal-simple-example"></a>
<a name="uo-getglobal-1-getglobal---1---direct-script"></a>
<a name="uo-getglobal-2-getglobal--2--script-function"></a>
<a name="uo-getglobal-3-getglobal---3---scenario-class"></a>
<a name="uo-getglobal-command-implementation"></a>
<a name="uo-getglobal-uogetglobalname--uogetglobalstring"></a>
<a name="uo-getglobal-uogetglobalglobalregion-varname--uogetglobalanyany"></a>

---

<a name="uo-getprofile"></a>
## UO.GetProfile

[Українська](UO-Topic-profiles-configuration#uogetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uogetprofile) · [English](EN-UO-Topic-profiles-configuration#uogetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uogetprofile) · [Français](FR-UO-Topic-profiles-configuration#uogetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uogetprofile) · [Español](ES-UO-Topic-profiles-configuration#uogetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uogetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uogetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uogetprofile)

<a name="uo-getprofile-c-signatures"></a>
### C# signatures

```csharp
string UO.GetProfile(object? serial);
```

Reads the public character description that the server sends for the Profile window. Useful for reading notes or searching for text in the description of the selected character. These are not manager profile settings.

<a name="uo-getprofile-parameters"></a>
### Parameters

- `serial` — Character Serial: a number, a string with ID 0x... or an object selector such as "self" or "lasttarget". This is not a body type, a file name, or a manager profile.

<a name="uo-getprofile-return-value"></a>
### Return value

string — text of the main description, without title and signature. Empty description is legal; an empty result is also possible if there is no response in 3 seconds. It's not true/false. A request is sent on every call; if the description is already saved in the session, it is returned immediately, including a draft of the open window. This is not a guarantee of a fresh server response.

<a name="uo-getprofile-behavior"></a>
### Behavior

- The description and its draft belong to the session. Closing the game window saves them without publishing them, opening them restores the Profile window. Explicitly closing your own Profile sends the modified text once; someone else's text is not sent. The new server response replaces the old data, disconnecting the connection clears it. GetProfile does not edit anything itself.

<a name="uo-getprofile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getprofile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="uo-getprofile-1-direct-application---direct-script"></a>
#### 1. Direct application - direct script

**Parameters and execution flow:**

- "self" - description of your character; not account configuration. The text received from the server or already saved in the session is displayed.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprofile-2-game-condition---scenario-function"></a>
#### 2. Game condition - scenario function

**Parameters and execution flow:**

- Requires an existing lasttarget. FindText searches for the case-sensitive word "Healer" in free text. If there is a match, AddObject saves the selected serial under the name healerNote. This is a user note, not proof of profession NPC.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="uo-getprofile-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The entire function HasPublicNote is given below. Checks the existence of an object and a substring, returns true/false. "Guild" - demo text; an empty response does not confirm the absence of such a record on the server.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprofile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**Parameters:** `serial` (Any)

**Result:** `string` / `String`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgegetprofile): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](EN-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(serial)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-loadhotkeys"></a>
## UO.LoadHotkeys

[Українська](UO-Topic-profiles-configuration#uoloadhotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uoloadhotkeys) · [English](EN-UO-Topic-profiles-configuration#uoloadhotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uoloadhotkeys) · [Français](FR-UO-Topic-profiles-configuration#uoloadhotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uoloadhotkeys) · [Español](ES-UO-Topic-profiles-configuration#uoloadhotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoloadhotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uoloadhotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uoloadhotkeys)

<a name="uo-loadhotkeys-c-signatures"></a>
### C# signatures

```csharp
void UO.LoadHotkeys();
```

Loads saved macros and hotkeys.

<a name="uo-loadhotkeys-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-loadhotkeys-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-loadhotkeys-behavior"></a>
### Behavior

- LoadHotkeys calls _world.Macros.Load via Invoke. The current macro table is replaced with local profile data.
- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="uo-loadhotkeys-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-loadhotkeys-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Loads saved macros and hotkeys.

```csharp
UO.LoadHotkeys();
```

<a name="uo-loadhotkeys-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- LoadHotkeys calls _world.Macros.Load via Invoke. The current macro table is replaced with local profile data.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="uo-loadhotkeys-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-loadhotkeys-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](EN-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeloadhotkeys): `bridge.LoadHotkeys()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profilename"></a>
## UO.ProfileName

[Українська](UO-Topic-profiles-configuration#uoprofilename) · [Русский](RU-UO-Topic-profiles-configuration#uoprofilename) · [English](EN-UO-Topic-profiles-configuration#uoprofilename) · [Deutsch](DE-UO-Topic-profiles-configuration#uoprofilename) · [Français](FR-UO-Topic-profiles-configuration#uoprofilename) · [Italiano](IT-UO-Topic-profiles-configuration#uoprofilename) · [Español](ES-UO-Topic-profiles-configuration#uoprofilename) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoprofilename) · [日本語](JA-UO-Topic-profiles-configuration#uoprofilename) · [한국어](KO-UO-Topic-profiles-configuration#uoprofilename)

<a name="uo-profilename-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ProfileName();
```

Reads the name of the current profile.

<a name="uo-profilename-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-profilename-return-value"></a>
### Return value

string — text of the bridge field.ProfileName; without available data, an empty string is possible. This is not a connection sign and is not a numeric ID.

<a name="uo-profilename-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility returns bridge.ProfileName without changing the profile or server selection.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-profilename-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-profilename-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ProfileName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profilename-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the name of the current profile.

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

<a name="uo-profilename-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility returns bridge.ProfileName without changing the profile or server selection.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profilename-3-full-helper-function---script-class"></a>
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
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profilename-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-profilename-uoprofilename--uoprofilename"></a>
#### `UO.ProfileName()` — `UO.ProfileName()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ProfileName`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeprofilename): `bridge.ProfileName`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "profilename": return new InjectionValue(bridge.ProfileName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-profileshardname"></a>
## UO.ProfileShardName

[Українська](UO-Topic-profiles-configuration#uoprofileshardname) · [Русский](RU-UO-Topic-profiles-configuration#uoprofileshardname) · [English](EN-UO-Topic-profiles-configuration#uoprofileshardname) · [Deutsch](DE-UO-Topic-profiles-configuration#uoprofileshardname) · [Français](FR-UO-Topic-profiles-configuration#uoprofileshardname) · [Italiano](IT-UO-Topic-profiles-configuration#uoprofileshardname) · [Español](ES-UO-Topic-profiles-configuration#uoprofileshardname) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoprofileshardname) · [日本語](JA-UO-Topic-profiles-configuration#uoprofileshardname) · [한국어](KO-UO-Topic-profiles-configuration#uoprofileshardname)

<a name="uo-profileshardname-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.ProfileShardName();
```

Reads the shard name.

<a name="uo-profileshardname-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-profileshardname-return-value"></a>
### Return value

string — text of the bridge field.ShardName; without available data, an empty string is possible. This is not a connection sign and is not a numeric ID.

<a name="uo-profileshardname-behavior"></a>
### Behavior

- ExecuteClientApiCompatibility returns bridge.ShardName without changing the profile or server selection.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-profileshardname-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-profileshardname-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.ProfileShardName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-profileshardname-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads the shard name.

```csharp
var value = UO.ProfileShardName();
UO.Print(value);
```

<a name="uo-profileshardname-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteClientApiCompatibility returns bridge.ShardName without changing the profile or server selection.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.ProfileShardName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-profileshardname-3-full-helper-function---script-class"></a>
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
        var before = UO.ProfileShardName();
        UO.Wait(500);
        var after = UO.ProfileShardName();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-profileshardname-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-profileshardname-uoprofileshardname--uoprofileshardname"></a>
#### `UO.ProfileShardName()` — `UO.ProfileShardName()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-26).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShardName`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeshardname): `bridge.ShardName`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "shardname":

                case "profileshardname": return new InjectionValue(bridge.ShardName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqprofile"></a>
## UO.ReqProfile

[Українська](UO-Topic-profiles-configuration#uoreqprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoreqprofile) · [English](EN-UO-Topic-profiles-configuration#uoreqprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoreqprofile) · [Français](FR-UO-Topic-profiles-configuration#uoreqprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoreqprofile) · [Español](ES-UO-Topic-profiles-configuration#uoreqprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoreqprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoreqprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoreqprofile)

<a name="uo-reqprofile-c-signatures"></a>
### C# signatures

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? mobile);
```

Prints the character's known profile text.

<a name="uo-reqprofile-parameters"></a>
### Parameters

- `mobile` — Optional serial/alias. Without argument - "lasttarget". This is not a local ClassicUO settings profile.

<a name="uo-reqprofile-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-reqprofile-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then up to 3 seconds checks CharacterPanels.Profile.CurrentText with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.
- For string value use UO.GetProfile. The presence of text is not proof of successful renaming or character status.

<a name="uo-reqprofile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-reqprofile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ReqProfile");
UO.ReqProfile();
```

<a name="uo-reqprofile-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Prints the character's known profile text.

```csharp
UO.ReqProfile();
```

<a name="uo-reqprofile-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias calls GetProfile, then SystemMessage. Bridge.GetProfile sends RequestProfile, then up to 3 seconds checks CharacterPanels.Profile.CurrentText with pauses 25 ms. Already existing text can be returned immediately; with timeout it displays a message and gives an empty line. This command prints the text but does not return it.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ReqProfile("self");
    return null;
}
```

<a name="uo-reqprofile-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- For string value use UO.GetProfile. The presence of text is not proof of successful renaming or character status.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqprofile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-reqprofile-uoreqprofile--uoreqprofile"></a>
#### `UO.ReqProfile()` — `UO.ReqProfile()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<a name="uo-reqprofile-uoreqprofilemobile--uoreqprofileany"></a>
#### `UO.ReqProfile(mobile)` — `UO.ReqProfile(Any)`

**Parameters:** `mobile` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](EN-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuogetprofile): `GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget"))`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "reqprofile":

                    SystemMessage(GetProfile(arguments.Length > 0 ? arguments[0] : new InjectionValue("lasttarget")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-resetprofile"></a>
## UO.ResetProfile

[Українська](UO-Topic-profiles-configuration#uoresetprofile) · [Русский](RU-UO-Topic-profiles-configuration#uoresetprofile) · [English](EN-UO-Topic-profiles-configuration#uoresetprofile) · [Deutsch](DE-UO-Topic-profiles-configuration#uoresetprofile) · [Français](FR-UO-Topic-profiles-configuration#uoresetprofile) · [Italiano](IT-UO-Topic-profiles-configuration#uoresetprofile) · [Español](ES-UO-Topic-profiles-configuration#uoresetprofile) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoresetprofile) · [日本語](JA-UO-Topic-profiles-configuration#uoresetprofile) · [한국어](KO-UO-Topic-profiles-configuration#uoresetprofile)

<a name="uo-resetprofile-c-signatures"></a>
### C# signatures

```csharp
void UO.ResetProfile();
```

Resets the active profile to default values.

<a name="uo-resetprofile-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-resetprofile-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-resetprofile-behavior"></a>
### Behavior

- ResetProfile calls ProfileManager.ResetCurrentProfileToDefault; if there is no active profile, an error is displayed. Changes local settings, so saved user values ​​may be lost.
- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="uo-resetprofile-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-resetprofile-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ResetProfile");
UO.ResetProfile();
```

<a name="uo-resetprofile-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Resets the active profile to default values.

```csharp
UO.ResetProfile();
```

<a name="uo-resetprofile-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ResetProfile calls ProfileManager.ResetCurrentProfileToDefault; if there is no active profile, an error is displayed. Changes local settings, so saved user values ​​may be lost.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

<a name="uo-resetprofile-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-resetprofile-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-resetprofile-uoresetprofile--uoresetprofile"></a>
#### `UO.ResetProfile()` — `UO.ResetProfile()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResetProfile`](EN-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgeresetprofile): `bridge.ResetProfile()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "resetprofile": bridge.ResetProfile(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-saveconfig"></a>
## UO.SaveConfig

[Українська](UO-Topic-profiles-configuration#uosaveconfig) · [Русский](RU-UO-Topic-profiles-configuration#uosaveconfig) · [English](EN-UO-Topic-profiles-configuration#uosaveconfig) · [Deutsch](DE-UO-Topic-profiles-configuration#uosaveconfig) · [Français](FR-UO-Topic-profiles-configuration#uosaveconfig) · [Italiano](IT-UO-Topic-profiles-configuration#uosaveconfig) · [Español](ES-UO-Topic-profiles-configuration#uosaveconfig) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosaveconfig) · [日本語](JA-UO-Topic-profiles-configuration#uosaveconfig) · [한국어](KO-UO-Topic-profiles-configuration#uosaveconfig)

<a name="uo-saveconfig-c-signatures"></a>
### C# signatures

```csharp
void UO.SaveConfig();
```

Saves the current ClassicUO profile.

<a name="uo-saveconfig-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-saveconfig-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-saveconfig-behavior"></a>
### Behavior

- SaveConfig calls ProfileManager.SaveCurrentProfile via Invoke. The command writes the local profile settings; the path is taken from ProfileManager.
- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="uo-saveconfig-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-saveconfig-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SaveConfig");
UO.SaveConfig();
```

<a name="uo-saveconfig-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Saves the current ClassicUO profile.

```csharp
UO.SaveConfig();
```

<a name="uo-saveconfig-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- SaveConfig calls ProfileManager.SaveCurrentProfile via Invoke. The command writes the local profile settings; the path is taken from ProfileManager.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

<a name="uo-saveconfig-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-saveconfig-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-saveconfig-uosaveconfig--uosaveconfig"></a>
#### `UO.SaveConfig()` — `UO.SaveConfig()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.SaveConfig`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosaveconfig).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveConfig`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgesaveconfig): `bridge.SaveConfig()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SaveConfig() => bridge.SaveConfig();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-savehotkeys"></a>
## UO.SaveHotkeys

[Українська](UO-Topic-profiles-configuration#uosavehotkeys) · [Русский](RU-UO-Topic-profiles-configuration#uosavehotkeys) · [English](EN-UO-Topic-profiles-configuration#uosavehotkeys) · [Deutsch](DE-UO-Topic-profiles-configuration#uosavehotkeys) · [Français](FR-UO-Topic-profiles-configuration#uosavehotkeys) · [Italiano](IT-UO-Topic-profiles-configuration#uosavehotkeys) · [Español](ES-UO-Topic-profiles-configuration#uosavehotkeys) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosavehotkeys) · [日本語](JA-UO-Topic-profiles-configuration#uosavehotkeys) · [한국어](KO-UO-Topic-profiles-configuration#uosavehotkeys)

<a name="uo-savehotkeys-c-signatures"></a>
### C# signatures

```csharp
void UO.SaveHotkeys();
```

Saves macros and hotkeys.

<a name="uo-savehotkeys-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-savehotkeys-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-savehotkeys-behavior"></a>
### Behavior

- SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.
- Modifies or displays only the specified local data. This command does not have server confirmation.

<a name="uo-savehotkeys-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-savehotkeys-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SaveHotkeys");
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Saves macros and hotkeys.

```csharp
UO.SaveHotkeys();
```

<a name="uo-savehotkeys-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- SaveHotkeys calls _world.Macros.Save via Invoke. The local macro table of the current profile is saved.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.SaveHotkeys();
    return null;
}
```

<a name="uo-savehotkeys-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Modifies or displays only the specified local data. This command does not have server confirmation.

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
        UO.SaveHotkeys();
        UO.LoadHotkeys();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-savehotkeys-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-savehotkeys-uosavehotkeys--uosavehotkeys"></a>
#### `UO.SaveHotkeys()` — `UO.SaveHotkeys()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SaveHotkeys`](EN-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgesavehotkeys): `bridge.SaveHotkeys()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "savehotkeys": bridge.SaveHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-set"></a>
## UO.Set

[Українська](UO-Topic-profiles-configuration#uoset) · [Русский](RU-UO-Topic-profiles-configuration#uoset) · [English](EN-UO-Topic-profiles-configuration#uoset) · [Deutsch](DE-UO-Topic-profiles-configuration#uoset) · [Français](FR-UO-Topic-profiles-configuration#uoset) · [Italiano](IT-UO-Topic-profiles-configuration#uoset) · [Español](ES-UO-Topic-profiles-configuration#uoset) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoset) · [日本語](JA-UO-Topic-profiles-configuration#uoset) · [한국어](KO-UO-Topic-profiles-configuration#uoset)

<a name="uo-set-c-signatures"></a>
### C# signatures

```csharp
void UO.Set(object? name, object? value);
```

Changes one of three legacy settings.

<a name="uo-set-parameters"></a>
### Parameters

- `name` — Case insensitive string: "finddistance", "grabdelay" or "equipfordress". The unknown name is silently ignored.
- `value` — int or double/0x-text. For the string form TryStr2Int; incorrect text becomes 0, not an error.

<a name="uo-set-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-set-behavior"></a>
### Behavior

- finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There is no universal setter for arbitrary properties.
- The string value is first converted TryStr2Int with fallback=0. Therefore, a typo may write 0 into the recognized setting. Set itself does not look for objects and does not change clothes.

<a name="uo-set-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-set-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Set");
UO.Set("finddistance", 10);
```

<a name="uo-set-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes one of three legacy settings.

```csharp
UO.Set("finddistance", 10);
```

<a name="uo-set-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- finddistance calls bridge.SetFindDistance, grabdelay calls bridge.SetGrabDelay, equipfordress assigns state.UseEquipForDress. These are three separate settings; There is no universal setter for arbitrary properties.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

<a name="uo-set-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The string value is first converted TryStr2Int with fallback=0. Therefore, a typo may write 0 into the recognized setting. Set itself does not look for objects and does not change clothes.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-set-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-set-uosetname-value--uosetstringinteger"></a>
#### `UO.Set(name, value)` — `UO.Set(String,Integer)`

**Parameters:** `name` (String), `value` (Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoset).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](EN-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgesetfinddistance): `bridge.SetFindDistance(value)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetGrabDelay`](EN-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgesetgrabdelay): `bridge.SetGrabDelay(value)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, int value)

        {

            if (name.Equals("finddistance", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetFindDistance(value);

            }

            else if (name.Equals("grabdelay", StringComparison.OrdinalIgnoreCase))

            {

                bridge.SetGrabDelay(value);

            }

            else if (name.Equals("equipfordress", StringComparison.OrdinalIgnoreCase))

            {

                state.UseEquipForDress = value;

            }

        }
```

<a name="uo-set-uosetname-value--uosetstringstring"></a>
#### `UO.Set(name, value)` — `UO.Set(String,String)`

**Parameters:** `name` (String), `value` (Integer/String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Set`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoset).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](EN-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(valueStr, out var value)`.
- [`InjectionScript.Runtime.InjectionApiUO.Set`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoset): `Set(name, valueInt)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Set(string name, string valueStr)

        {

            int valueInt = NumberConversions.TryStr2Int(valueStr, out var value) ? value : 0;

            Set(name, valueInt);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setdefault"></a>
## UO.SetDefault

[Українська](UO-Topic-profiles-configuration#uosetdefault) · [Русский](RU-UO-Topic-profiles-configuration#uosetdefault) · [English](EN-UO-Topic-profiles-configuration#uosetdefault) · [Deutsch](DE-UO-Topic-profiles-configuration#uosetdefault) · [Français](FR-UO-Topic-profiles-configuration#uosetdefault) · [Italiano](IT-UO-Topic-profiles-configuration#uosetdefault) · [Español](ES-UO-Topic-profiles-configuration#uosetdefault) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosetdefault) · [日本語](JA-UO-Topic-profiles-configuration#uosetdefault) · [한국어](KO-UO-Topic-profiles-configuration#uosetdefault)

<a name="uo-setdefault-c-signatures"></a>
### C# signatures

```csharp
void UO.SetDefault(object? name, object? @object);
```

Saves the named alias serial in the runtime state.

<a name="uo-setdefault-parameters"></a>
### Parameters

- `name` — Name alias as text, case handles Objects dictionary.
- `object` — Serial/alias via Arg/GetObject. Name and serial come in that order.

<a name="uo-setdefault-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-setdefault-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias calls state.Objects.Set(Text(0),Arg(1)). There is no interactive choice; the existence of serial is not checked.
- This is recording the object name, not resetting the profile or changing all settings to defaults. On subsequent calls, the alias is resolved again.
- The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope. A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

<a name="uo-setdefault-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setdefault-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetDefault");
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Saves the named alias serial in the runtime state.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

<a name="uo-setdefault-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias calls state.Objects.Set(Text(0),Arg(1)). There is no interactive choice; the existence of serial is not checked.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

<a name="uo-setdefault-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is recording the object name, not resetting the profile or changing all settings to defaults. On subsequent calls, the alias is resolved again.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setdefault-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setdefault-uosetdefaultname-object--uosetdefaultanyany"></a>
#### `UO.SetDefault(name, object)` — `UO.SetDefault(Any,Any)`

**Parameters:** `name` (Any), `object` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](EN-Runtime-Helpers-7#injectionscriptruntimestateruntimedictionaryset): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "setdefault":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-seteasyuo"></a>
## UO.SetEasyUO

[Українська](UO-Topic-profiles-configuration#uoseteasyuo) · [Русский](RU-UO-Topic-profiles-configuration#uoseteasyuo) · [English](EN-UO-Topic-profiles-configuration#uoseteasyuo) · [Deutsch](DE-UO-Topic-profiles-configuration#uoseteasyuo) · [Français](FR-UO-Topic-profiles-configuration#uoseteasyuo) · [Italiano](IT-UO-Topic-profiles-configuration#uoseteasyuo) · [Español](ES-UO-Topic-profiles-configuration#uoseteasyuo) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uoseteasyuo) · [日本語](JA-UO-Topic-profiles-configuration#uoseteasyuo) · [한국어](KO-UO-Topic-profiles-configuration#uoseteasyuo)

<a name="uo-seteasyuo-c-signatures"></a>
### C# signatures

```csharp
void UO.SetEasyUO(object? number, object? value);
```

Writes a string value to the Windows registry EasyUO.

<a name="uo-seteasyuo-parameters"></a>
### Parameters

- `number` — int value number, formatted double without *-prefix.
- `value` — Text through ToString; saved as transmitted.

<a name="uo-seteasyuo-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-seteasyuo-behavior"></a>
### Behavior

- On Windows, opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.string). On other OSes it displays a message and does not record it.
- This is an external permanent entry in the registry of the current user, not scoped global runtime and not game serial. Registry access errors are not hidden by this function.

<a name="uo-seteasyuo-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-seteasyuo-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetEasyUO");
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Writes a string value to the Windows registry EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

<a name="uo-seteasyuo-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- On Windows, opens/creates HKCU\Software\EasyUO with write permission, SetValue(decimalNumber,value,RegistryValueKind.String). On other OSes it displays a message and does not record it.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

<a name="uo-seteasyuo-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is an external permanent entry in the registry of the current user, not scoped global runtime and not game serial. Registry access errors are not hidden by this function.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-seteasyuo-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-seteasyuo-uoseteasyuonumber-value--uoseteasyuoanyany"></a>
#### `UO.SetEasyUO(number, value)` — `UO.SetEasyUO(Any,Any)`

**Parameters:** `number` (Any), `value` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.SetEasyUO`](EN-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoseteasyuo).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetEasyUO`](EN-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeseteasyuo): `bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](EN-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(number)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `value.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetEasyUO(InjectionValue number, InjectionValue value)

            => bridge.SetEasyUO(NumberConversions.ToInt(number), value.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setglobal"></a>
## UO.SetGlobal

## C# signatures

```csharp
void UO.SetGlobal(object? name, object? value);
void UO.SetGlobal(object? globalRegion, object? varName, object? varValue);
```

### Behavior and result

SetGlobal and GetGlobal share one namespace across every script/profile, including separate Full Client and Client processes. Values are strings; an absent key returns "N/A". Keys are case sensitive; region overloads identify a region/name pair. Manager/Game Manager/CSharp/globals.json is read fresh under a process-shared lock and survives restart. Shared forms explicitly alias this same store.

### Parameters

- `globalRegion` — Namespace combined with the key name.
- `name` — Case-sensitive shared key name.
- `value` — Value stored as text.
- `varName` — Case-sensitive shared key name.
- `varValue` — Value stored as text.

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

### Chat commands

```text
#setglobal team.target 0x40001234
#set global team.message Привіт усім
```

### Complete C# examples

Each block is a complete standalone .csx. Replace demonstration serials, types and coordinates. Arguments follow the signature order; named C# arguments make their roles explicit.

### 1

```csharp
UO.SetGlobal("team.target", 0x40001234);
UO.Print(UO.GetGlobal("team.target"));
```

### 2

```csharp
UO.SetGlobal("team.message", "Привіт");
UO.Print(UO.GetGlobal("team.message"));
```

### 3

```csharp
UO.SetGlobal("team", "delay", "350");
UO.Print(Convert.ToString(UO.GetGlobal("team", "delay")));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.SetGlobal("team.target", 0x40001234);
        api.Print(api.GetGlobal("team.target"));
    }
}
```

### Internal calls

```text
CSharpGameApi.SetGlobal
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.RegisterClientApiCompatibility
  -> InjectionScript.Runtime.State.Globals.SetGlobal
```

```text
Globals -> SharedGlobalStore -> named mutex -> atomic JSON replacement
```

<a name="uo-setglobal-c-signatures"></a>
<a name="uo-setglobal-parameters"></a>
<a name="uo-setglobal-return-value"></a>
<a name="uo-setglobal-behavior"></a>
<a name="uo-setglobal-standalone-c-scripts"></a>
<a name="uo-setglobal-simple-example"></a>
<a name="uo-setglobal-1-setglobal---1---direct-script"></a>
<a name="uo-setglobal-2-setglobal--2--script-function"></a>
<a name="uo-setglobal-3-setglobal---3---scenario-class"></a>
<a name="uo-setglobal-command-implementation"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringdecimal"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringinteger"></a>
<a name="uo-setglobal-uosetglobalname-value--uosetglobalstringstring"></a>
<a name="uo-setglobal-uosetglobalglobalregion-varname-varvalue--uosetglobalanyanyany"></a>

---

<a name="uo-setmulpath"></a>
## UO.SetMulPath

[Українська](UO-Topic-profiles-configuration#uosetmulpath) · [Русский](RU-UO-Topic-profiles-configuration#uosetmulpath) · [English](EN-UO-Topic-profiles-configuration#uosetmulpath) · [Deutsch](DE-UO-Topic-profiles-configuration#uosetmulpath) · [Français](FR-UO-Topic-profiles-configuration#uosetmulpath) · [Italiano](IT-UO-Topic-profiles-configuration#uosetmulpath) · [Español](ES-UO-Topic-profiles-configuration#uosetmulpath) · [繁體中文](ZH-TW-UO-Topic-profiles-configuration#uosetmulpath) · [日本語](JA-UO-Topic-profiles-configuration#uosetmulpath) · [한국어](KO-UO-Topic-profiles-configuration#uosetmulpath)

<a name="uo-setmulpath-c-signatures"></a>
### C# signatures

```csharp
void UO.SetMulPath(object? pathValue);
```

Saves the path string mulPath at runtime.

<a name="uo-setmulpath-parameters"></a>
### Parameters

- `pathValue` — Text through ToString; saved as transmitted.

<a name="uo-setmulpath-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-setmulpath-behavior"></a>
### Behavior

- Assigns mulPath = ToString or the empty string. The file does not open, map data is not reloaded, and path availability is not checked by this function.
- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reload assets or change the height display.

<a name="uo-setmulpath-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setmulpath-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetMulPath");
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Saves the path string mulPath at runtime.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

<a name="uo-setmulpath-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Assigns mulPath = ToString or the empty string. The file does not open, map data is not reloaded, and path availability is not checked by this function.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetMulPath("");
    return null;
}
```

<a name="uo-setmulpath-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- This is the compatibility storage of the current runtime. There are no consumers in the project private mulPath/showZ; the change does not reload assets or change the height display.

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setmulpath-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-setmulpath-uosetmulpathpathvalue--uosetmulpathany"></a>
#### `UO.SetMulPath(pathValue)` — `UO.SetMulPath(Any)`

**Parameters:** `pathValue` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.SetMulPath`](EN-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuosetmulpath).
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `pathValue.ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void SetMulPath(InjectionValue pathValue) => mulPath = pathValue.ToString() ?? string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
