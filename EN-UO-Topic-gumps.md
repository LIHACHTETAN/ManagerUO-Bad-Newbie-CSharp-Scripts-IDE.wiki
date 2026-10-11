[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Gump windows

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Reading server windows and sending responses: buttons, checkboxes, radio buttons and fields. ID window, serial owner and open window index are not interchangeable.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| GetGump | [UO.GetGump](EN-UO-Topic-gumps#uo-getgump) |
| GetGumpInfo | [UO.GetGumpInfo](EN-UO-Topic-gumps#uo-getgumpinfo) |
| Gump ID / Serial | [UO.GetGumpID](EN-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](EN-UO-Topic-gumps#uo-getgumpserial) |
| Text Lines | [UO.GetGumpTextLines](EN-UO-Topic-gumps#uo-getgumptextlines) · [UO.GetGumpFullLines](EN-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](EN-UO-Topic-gumps#uo-getgumpshortlines) |
| Buttons | [UO.GetGumpButtonsDescription](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.NumGumpButton](EN-UO-Topic-gumps#uo-numgumpbutton) |
| CheckBox | [UO.NumGumpCheckBox](EN-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.GumpAutoCheckBox](EN-UO-Topic-gumps#uo-gumpautocheckbox) |
| RadioButton | [UO.NumGumpRadiobutton](EN-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.GumpAutoRadiobutton](EN-UO-Topic-gumps#uo-gumpautoradiobutton) |
| TextEntry | [UO.NumGumpTextEntry](EN-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoTextEntry](EN-UO-Topic-gumps#uo-gumpautotextentry) |
| WaitGump | [UO.WaitGump](EN-UO-Topic-gumps#uo-waitgump) |
| SelectGump | [UO.SelectGump](EN-UO-Topic-gumps#uo-selectgump) |
| SendGumpSelect | [UO.SendGumpSelect](EN-UO-Topic-gumps#uo-sendgumpselect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](EN-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](EN-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](EN-UO-Topic-gumps#uo-cleargumpsignore) |
| Close Gump | [UO.IsGumpCanBeClosed](EN-UO-Topic-gumps#uo-isgumpcanbeclosed) · [UO.CloseClientGump](EN-UO-Topic-gumps#uo-closeclientgump) · [UO.CancelGump](EN-UO-Topic-gumps#uo-cancelgump) |

<a id="все-команды-темы"></a>
## All theme commands

### Gump Information

[UO.GetGump](EN-UO-Topic-gumps#uo-getgump) · [UO.GetGumpID](EN-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](EN-UO-Topic-gumps#uo-getgumpserial) · [UO.GetGumpCount](EN-UO-Topic-gumps#uo-getgumpcount) · [UO.GetGumpsCount](EN-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](EN-UO-Topic-gumps#uo-getgumpinfo) · [UO.GetGumpButtonsDescription](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.GetGumpFullLines](EN-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](EN-UO-Topic-gumps#uo-getgumpshortlines) · [UO.GetGumpTextLines](EN-UO-Topic-gumps#uo-getgumptextlines) · [UO.GumpObject](EN-UO-Topic-gumps#uo-gumpobject) · [UO.LastGump](EN-UO-Topic-gumps#uo-lastgump) · [UO.IsGump](EN-UO-Topic-gumps#uo-isgump) · [UO.GumpExists](EN-UO-Topic-gumps#uo-gumpexists) · [UO.IsGumpCanBeClosed](EN-UO-Topic-gumps#uo-isgumpcanbeclosed)

### Responses

[UO.NumGumpButton](EN-UO-Topic-gumps#uo-numgumpbutton) · [UO.NumGumpCheckBox](EN-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.NumGumpRadiobutton](EN-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.NumGumpTextEntry](EN-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoCheckBox](EN-UO-Topic-gumps#uo-gumpautocheckbox) · [UO.GumpAutoRadiobutton](EN-UO-Topic-gumps#uo-gumpautoradiobutton) · [UO.GumpAutoTextEntry](EN-UO-Topic-gumps#uo-gumpautotextentry) · [UO.WaitGump](EN-UO-Topic-gumps#uo-waitgump) · [UO.WaitGumpCheck](EN-UO-Topic-gumps#uo-waitgumpcheck) · [UO.WaitGumpEntry](EN-UO-Topic-gumps#uo-waitgumpentry) · [UO.SelectGump](EN-UO-Topic-gumps#uo-selectgump) · [UO.SendGumpSelect](EN-UO-Topic-gumps#uo-sendgumpselect) · [UO.SetGump](EN-UO-Topic-gumps#uo-setgump)

### Ignore / Close

[UO.AddGumpIgnoreByID](EN-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](EN-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](EN-UO-Topic-gumps#uo-cleargumpsignore) · [UO.CancelGump](EN-UO-Topic-gumps#uo-cancelgump) · [UO.CloseClientGump](EN-UO-Topic-gumps#uo-closeclientgump)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.GetGumpInfo

[Parameters, result and all scenarios](EN-UO-Topic-gumps#uo-getgumpinfo)

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitGump

[Parameters, result and all scenarios](EN-UO-Topic-gumps#uo-waitgump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

## Complete command reference

---

<a name="uo-addgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[Українська](UO-Topic-gumps#uo-addgumpignorebyid) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyid) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyid) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyid) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyid) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyid) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyid) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyid) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyid)

<a name="uo-addgumpignorebyid-c-signatures"></a>
### C# signatures

```csharp
void UO.AddGumpIgnoreByID(object? arg0);
```

Adds the numeric ID gump to the local exception list used by `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyid-parameters"></a>
### Parameters

- `ID` is a numeric ID gump that returns `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyid-return-value"></a>
### Return value

`void`. Adding ID does not close the window or confirm that the server has processed it.

<a name="uo-addgumpignorebyid-behavior"></a>
### Behavior

<a name="uo-addgumpignorebyid-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-addgumpignorebyid-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-1-eliminate-gump-with-id-123-from-the-result-of-uogetgumpinfo---direct-script"></a>
#### 1. Eliminate gump with ID 123 from the result of UO.GetGumpInfo. - direct script

**Parameters and execution flow:**

- Eliminate gump with ID 123 from the result of UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-2-store-id-in-a-variable-before-throwing-the-exception---script-function"></a>
#### 2. Store ID in a variable before throwing the exception. - script function

**Parameters and execution flow:**

- Store ID in a variable before throwing the exception.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="uo-addgumpignorebyid-3-add-some-id-each-exception-affects-getgumpinfo---script-class"></a>
#### 3. Add some ID; each exception affects GetGumpInfo. - script class

**Parameters and execution flow:**

- Add some ID; each exception affects GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

---

<a name="uo-addgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[Українська](UO-Topic-gumps#uo-addgumpignorebyserial) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyserial) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyserial) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyserial) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyserial) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyserial) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyserial) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyserial) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyserial)

<a name="uo-addgumpignorebyserial-c-signatures"></a>
### C# signatures

```csharp
void UO.AddGumpIgnoreBySerial(object? arg0);
```

Adds serial gump to the local exception list used by `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyserial-parameters"></a>
### Parameters

- `Serial` is a numeric serial gump that returns `UO.GetGumpInfo`.

<a name="uo-addgumpignorebyserial-return-value"></a>
### Return value

`void`. Adding serial does not close the window or confirm that the server has processed it.

<a name="uo-addgumpignorebyserial-behavior"></a>
### Behavior

<a name="uo-addgumpignorebyserial-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-addgumpignorebyserial-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-1-eliminate-gump-with-serial-1073741824-from-the-result-uogetgumpinfo---direct-script"></a>
#### 1. Eliminate gump with serial 1073741824 from the result UO.GetGumpInfo. - direct script

**Parameters and execution flow:**

- Eliminate gump with serial 1073741824 from the result UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-2-pass-serial-from-a-variable---script-function"></a>
#### 2. Pass serial from a variable. - script function

**Parameters and execution flow:**

- Pass serial from a variable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="uo-addgumpignorebyserial-3-exclude-two-serial-gumps-from-getgumpinfo-output---script-class"></a>
#### 3. Exclude two serial gumps from GetGumpInfo output. - script class

**Parameters and execution flow:**

- Exclude two serial gumps from GetGumpInfo output.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

---

<a name="uo-cancelgump"></a>
## UO.CancelGump

[Українська](UO-Topic-gumps#uo-cancelgump) · [Русский](RU-UO-Topic-gumps#uo-cancelgump) · [English](EN-UO-Topic-gumps#uo-cancelgump) · [Deutsch](DE-UO-Topic-gumps#uo-cancelgump) · [Français](FR-UO-Topic-gumps#uo-cancelgump) · [Italiano](IT-UO-Topic-gumps#uo-cancelgump) · [Español](ES-UO-Topic-gumps#uo-cancelgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cancelgump) · [日本語](JA-UO-Topic-gumps#uo-cancelgump) · [한국어](KO-UO-Topic-gumps#uo-cancelgump)

<a name="uo-cancelgump-c-signatures"></a>
### C# signatures

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

Closes the selected server gump via a compatible resolver CloseSimpleGump.

<a name="uo-cancelgump-parameters"></a>
### Parameters

- `gumpId` — Optional int/numeric value. The resolver first looks for a matching server/local serial, then the server gump index. Without an argument, -1 is passed and the last gump is selected.

<a name="uo-cancelgump-return-value"></a>
### Return value

void - no return value.

<a name="uo-cancelgump-behavior"></a>
### Behavior

- An argument named gumpId does not guarantee to search only ID. CloseGumpUnsafe for server gump sends button 0, then deletes the local window. If gump is not found, there is no action. This is not CancelMenu, nor is it clearing the pending WaitGump.

<a name="uo-cancelgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-cancelgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CancelGump");
UO.CancelGump();
```

<a name="uo-cancelgump-1-close-last-gump---direct-script"></a>
#### 1. Close last gump - direct script

**Parameters and execution flow:**

- The form without an argument selects the latest available server gump.

```csharp
UO.CancelGump();
```

<a name="uo-cancelgump-2-close-gump-by-known-id---script-function"></a>
#### 2. Close gump by known ID - script function

**Parameters and execution flow:**

- The actual ID of the first gump is used; the list may change between calls.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cancelgump-3-explicit-last-index---script-class"></a>
#### 3. Explicit last index - script class

**Parameters and execution flow:**

- The value -1 explicitly selects the last gump in the resolver.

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
        UO.CancelGump(-1);
        return null;
    }
}
```

---

<a name="uo-cleargumpsignore"></a>
## UO.ClearGumpsIgnore

[Українська](UO-Topic-gumps#uo-cleargumpsignore) · [Русский](RU-UO-Topic-gumps#uo-cleargumpsignore) · [English](EN-UO-Topic-gumps#uo-cleargumpsignore) · [Deutsch](DE-UO-Topic-gumps#uo-cleargumpsignore) · [Français](FR-UO-Topic-gumps#uo-cleargumpsignore) · [Italiano](IT-UO-Topic-gumps#uo-cleargumpsignore) · [Español](ES-UO-Topic-gumps#uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cleargumpsignore) · [日本語](JA-UO-Topic-gumps#uo-cleargumpsignore) · [한국어](KO-UO-Topic-gumps#uo-cleargumpsignore)

<a name="uo-cleargumpsignore-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearGumpsIgnore();
```

Clears both sets of ignored gump ID and gump serial runtime.

<a name="uo-cleargumpsignore-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-cleargumpsignore-return-value"></a>
### Return value

void - no return value.

<a name="uo-cleargumpsignore-behavior"></a>
### Behavior

- Doesn't close the windows. Once cleared, GetGumpInfo can again return a snapshot of the previously ignored gump.

<a name="uo-cleargumpsignore-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-cleargumpsignore-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-1-clear-state---direct-script"></a>
#### 1. Clear state - direct script

**Parameters and execution flow:**

- Clears both sets of ignored gump ID and gump serial runtime.

```csharp
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-2-clear-after-setup---script-function"></a>
#### 2. Clear after setup - script function

**Parameters and execution flow:**

- Remove the added ignore rule.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="uo-cleargumpsignore-3-re-purge---script-class"></a>
#### 3. Re-Purge - Script Class

**Parameters and execution flow:**

- Clearing an empty set is acceptable and does not create a new setting.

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

---

<a name="uo-closeclientgump"></a>
## UO.CloseClientGump

[Українська](UO-Topic-gumps#uo-closeclientgump) · [Русский](RU-UO-Topic-gumps#uo-closeclientgump) · [English](EN-UO-Topic-gumps#uo-closeclientgump) · [Deutsch](DE-UO-Topic-gumps#uo-closeclientgump) · [Français](FR-UO-Topic-gumps#uo-closeclientgump) · [Italiano](IT-UO-Topic-gumps#uo-closeclientgump) · [Español](ES-UO-Topic-gumps#uo-closeclientgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-closeclientgump) · [日本語](JA-UO-Topic-gumps#uo-closeclientgump) · [한국어](KO-UO-Topic-gumps#uo-closeclientgump)

<a name="uo-closeclientgump-c-signatures"></a>
### C# signatures

```csharp
void UO.CloseClientGump(object? arg0);
```

Removes local server gumps whose ServerSerial matches the passed ID.

<a name="uo-closeclientgump-parameters"></a>
### Parameters

- `ID` is an int/numeric ID gump compared to ServerSerial. This is not a list index and not a local serial.

<a name="uo-closeclientgump-return-value"></a>
### Return value

void - no return value.

<a name="uo-closeclientgump-behavior"></a>
### Behavior

- Iterates through ServerGumpsUnsafe, creates a snapshot of all matches and calls Dispose. Does not send the 0 button or form result to the server. If there are no matches, nothing changes.

<a name="uo-closeclientgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-closeclientgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="uo-closeclientgump-1-close-first-gump-by-id---direct-script"></a>
#### 1. Close first gump by ID - direct script

**Parameters and execution flow:**

- GetGumpID provides server ID; CloseClientGump removes matched local windows.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientgump-2-id-from-variable---script-function"></a>
#### 2. ID from variable - script function

**Parameters and execution flow:**

- Specify ID of the desired server gump; no matches are acceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="uo-closeclientgump-3-reclose---script-class"></a>
#### 3. Reclose - Script Class

**Parameters and execution flow:**

- After the first Dispose, the second close usually no longer finds the window.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getgump"></a>
## UO.GetGump

[Українська](UO-Topic-gumps#uo-getgump) · [Русский](RU-UO-Topic-gumps#uo-getgump) · [English](EN-UO-Topic-gumps#uo-getgump) · [Deutsch](DE-UO-Topic-gumps#uo-getgump) · [Français](FR-UO-Topic-gumps#uo-getgump) · [Italiano](IT-UO-Topic-gumps#uo-getgump) · [Español](ES-UO-Topic-gumps#uo-getgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgump) · [日本語](JA-UO-Topic-gumps#uo-getgump) · [한국어](KO-UO-Topic-gumps#uo-getgump)

<a name="uo-getgump-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetGump(object? arg0);
dynamic UO.GetGump(object? arg0, object? arg1);
dynamic UO.GetGump(object? arg0, object? arg1, object? arg2);
```

Reads one field of the selected server gump. Allows you to explicitly set the window selector.

<a name="uo-getgump-parameters"></a>
### Parameters

- `gumpId` - Optional first int in the forms (gumpId,identifier) ​​and (gumpId,identifier,key). int or numeric string: Looks for an exact GumpID/serial match first, then the index with 0. -1 is the gump selected by this script, and if it is not there, the last one in the current list. Other negative int retain 32-bit ID. This is a selector, as opposed to the strict GumpIndex in NumGump*.
- `identifier` - string case insensitive. All supported values ​​and result types are listed in the Returns section. Unknown name returns an empty string.
- `key` — Optional int, default - 1. Index with 0 for button/text/object/command; this is not ID control. A negative index and out-of-bounds result in 0 for button or an empty string for text fields. Other identifiers do not use key.

<a name="uo-getgump-return-value"></a>
### Return value

The type of the result depends on the identifier. int: buttonlen — number of regular buttons; button — ButtonID by index key; textlen — number of available text elements; injid — current window index; replyed — 0 (response history is not stored); inclient — 1 for a found live window, 0 if absent; objectcount — number of live controls, including nested ones. string: serial and gumpid - hex strings 0xXXXXXXXX; text — element text at index key; object — control type name; command — description of the control (type, page, ID, coordinates, dimensions and supported fields). If there is no window, numeric identifiers give 0, string identifiers give an empty string. injid=0 is also a valid first index: 0 by itself does not prove the absence of a window. This is not Array or Pascal TGumpInfo.

<a name="uo-getgump-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- SelectGump/InfoGump specifies the selected window only in the current runtime. If the selected window is closed, the last item in the current list is used, which is not necessarily the most recent item in time.
- textlen/text refer to the available text controls, not the server package's original string pool. object/command refer to the entire tree of live controls. Indexes from different lists cannot be mixed.
- Each call reads the current state separately. For matched serial, GumpID and lists, use GetGumpInfo.

<a name="uo-getgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgump-1-read-id-of-the-selected-window---direct-script"></a>
#### 1. Read ID of the selected window - direct script

**Parameters and execution flow:**

- gumpid and serial return strings already formatted in hex; no additional Hex needed. Empty lines mean there is no window when reading.

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-getgump-2-enumerate-buttonid---script-function"></a>
#### 2. Enumerate ButtonID - Script Function

**Parameters and execution flow:**

- buttonlen — number of buttons; i is the index of the row from 0 to count-1. button - ID for answer, not graphics or index. When changing windows, re-read the list.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.GetGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgump-3-read-text-after-selection---script-class"></a>
#### 3. Read text after selection - script class

**Parameters and execution flow:**

- 0x12345678 is an example of GumpID/serial, replace ID with the desired form. text with key=0 reads the first available text control; this is a different list than button.
- SelectGump reports the absence of the specified window, but does not block subsequent reading: check the returned gumpid separately if necessary.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.GetGump("inclient")))
        {
            var count = UO.GetGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.GetGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getgumpbuttonsdescription"></a>
## UO.GetGumpButtonsDescription

[Українська](UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Русский](RU-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [English](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Français](FR-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Italiano](IT-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Español](ES-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [日本語](JA-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [한국어](KO-UO-Topic-gumps#uo-getgumpbuttonsdescription)

<a name="uo-getgumpbuttonsdescription-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetGumpButtonsDescription(object? arg0);
```

Returns descriptions of regular server gump buttons.

<a name="uo-getgumpbuttonsdescription-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpbuttonsdescription-return-value"></a>
### Return value

Array<string> - descriptions of regular buttons. [] - invalid index or no matching elements. The row index starts with 0; it is not a ID control.

<a name="uo-getgumpbuttonsdescription-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Each line contains ButtonID, action, toPage and graphics. Radio buttons are not regular answer buttons.
- When SilentMode=0 the non-empty result is also added to the text window and opens it. SetSilentMode(1) leaves only returning the array.

<a name="uo-getgumpbuttonsdescription-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumpbuttonsdescription-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetGumpButtonsDescription(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpbuttonsdescription-1-read-first-line---direct-script"></a>
#### 1. Read first line - direct script

**Parameters and execution flow:**

- 0 — window index. ArrayLength checks for the presence of a line before calling lines[0].

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-2-traverse-all-lines-without-auto-window---script-function"></a>
#### 2. Traverse all lines without auto window - script function

**Parameters and execution flow:**

- SetSilentMode(1) disables the additional text window. The explicit Print in the example still prints strings.
- i is the array index; Take ID of the desired button/switch from the corresponding description.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-3-read-last-open-server-window-data---script-class"></a>
#### 3. Read Last Open Server Window Data - Script Class

**Parameters and execution flow:**

- The count is converted to the index of the last window. The data is read from the loaded server gump; local windows are not included here.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpcount"></a>
## UO.GetGumpCount

[Українська](UO-Topic-gumps#uo-getgumpcount) · [Русский](RU-UO-Topic-gumps#uo-getgumpcount) · [English](EN-UO-Topic-gumps#uo-getgumpcount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpcount) · [Français](FR-UO-Topic-gumps#uo-getgumpcount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpcount) · [Español](ES-UO-Topic-gumps#uo-getgumpcount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpcount) · [日本語](JA-UO-Topic-gumps#uo-getgumpcount) · [한국어](KO-UO-Topic-gumps#uo-getgumpcount)

<a name="uo-getgumpcount-c-signatures"></a>
### C# signatures

```csharp
int UO.GetGumpCount();
```

Short version GetGumpsCount: number of active server gumps.

<a name="uo-getgumpcount-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getgumpcount-return-value"></a>
### Return value

int >= 0 — number of windows, not the index of the last window. 0 — the list is empty.

<a name="uo-getgumpcount-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

<a name="uo-getgumpcount-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumpcount-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetGumpCount();
UO.Print("GetGumpCount: " + Convert.ToString(result));
```

<a name="uo-getgumpcount-1-check-for-server-windows---direct-script"></a>
#### 1. Check for server windows - direct script

**Parameters and execution flow:**

- This is the number of server gumps, not the window index; local backpack and map are not included here.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

<a name="uo-getgumpcount-2-read-open-window-ids---script-function"></a>
#### 2. Read Open Window IDs - Script Function

**Parameters and execution flow:**

- Indexes start from zero. The list may change between calls, so the current quantity is checked before reading.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

<a name="uo-getgumpcount-3-wait-for-timed-window---script-class"></a>
#### 3. Wait for timed window - script class

**Parameters and execution flow:**

- The wait is limited by a timeout. The mere presence of a window does not prove that this is a necessary gump; to select, check it ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```

---

<a name="uo-getgumpfulllines"></a>
## UO.GetGumpFullLines

[Українська](UO-Topic-gumps#uo-getgumpfulllines) · [Русский](RU-UO-Topic-gumps#uo-getgumpfulllines) · [English](EN-UO-Topic-gumps#uo-getgumpfulllines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpfulllines) · [Français](FR-UO-Topic-gumps#uo-getgumpfulllines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpfulllines) · [Español](ES-UO-Topic-gumps#uo-getgumpfulllines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpfulllines) · [日本語](JA-UO-Topic-gumps#uo-getgumpfulllines) · [한국어](KO-UO-Topic-gumps#uo-getgumpfulllines)

<a name="uo-getgumpfulllines-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetGumpFullLines(object? arg0);
```

Returns descriptions of all living elements, including nested server gumps.

<a name="uo-getgumpfulllines-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpfulllines-return-value"></a>
### Return value

Array<string> - descriptions of all living elements, including nested ones. [] - invalid index or no matching elements. The row index starts with 0; it is not a ID control.

<a name="uo-getgumpfulllines-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Descriptions of the current control tree: type, page, ID, X/Y, sizes and supported fields. This is not a raw server markup package.
- When SilentMode=0 the non-empty result is also added to the text window and opens it. SetSilentMode(1) leaves only returning the array.

<a name="uo-getgumpfulllines-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumpfulllines-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetGumpFullLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpfulllines-1-read-first-line---direct-script"></a>
#### 1. Read first line - direct script

**Parameters and execution flow:**

- 0 — window index. ArrayLength checks for the presence of a line before calling lines[0].

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-2-traverse-all-lines-without-auto-window---script-function"></a>
#### 2. Traverse all lines without auto window - script function

**Parameters and execution flow:**

- SetSilentMode(1) disables the additional text window. The explicit Print in the example still prints strings.
- i is the array index; Take ID of the desired button/switch from the corresponding description.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-3-read-last-open-server-window-data---script-class"></a>
#### 3. Read Last Open Server Window Data - Script Class

**Parameters and execution flow:**

- The count is converted to the index of the last window. The data is read from the loaded server gump; local windows are not included here.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpid"></a>
## UO.GetGumpID

[Українська](UO-Topic-gumps#uo-getgumpid) · [Русский](RU-UO-Topic-gumps#uo-getgumpid) · [English](EN-UO-Topic-gumps#uo-getgumpid) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpid) · [Français](FR-UO-Topic-gumps#uo-getgumpid) · [Italiano](IT-UO-Topic-gumps#uo-getgumpid) · [Español](ES-UO-Topic-gumps#uo-getgumpid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpid) · [日本語](JA-UO-Topic-gumps#uo-getgumpid) · [한국어](KO-UO-Topic-gumps#uo-getgumpid)

<a name="uo-getgumpid-c-signatures"></a>
### C# signatures

```csharp
int UO.GetGumpID(object? arg0);
```

Reads the GumpID window type ID from the server gump index.

<a name="uo-getgumpid-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpid-return-value"></a>
### Return value

int — 32-bit window type identifier GumpID. 0 is an invalid index (serial=0 may also be present in the window itself). When the most significant bit is set, int is negative: use Hex(value) to display. This is not a subject's type or an index.

<a name="uo-getgumpid-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- For a matched serial/GumpID pair, use a single GetGumpInfo: the info[0] and info[1] fields.

<a name="uo-getgumpid-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumpid-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetGumpID(0);
UO.Print("GetGumpID: " + Convert.ToString(result));
```

<a name="uo-getgumpid-1-show-id-in-hex---direct-script"></a>
#### 1. Show ID in hex - direct script

**Parameters and execution flow:**

- 0 is the first index of the server list. Hex stores the bit representation of a negative int.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-2-check-list-boundary---script-function"></a>
#### 2. Check List Boundary - Script Function

**Parameters and execution flow:**

- With an immutable list, count is after the last index, so missing=0. The last valid index is count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-3-find-open-window-by-known-id---script-class"></a>
#### 3. Find open window by known ID - script class

**Parameters and execution flow:**

- 0x999 is an example of ID; replace it with the real ID of the desired window. Index, ID and owner serial are different values.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

---

<a name="uo-getgumpinfo"></a>
## UO.GetGumpInfo

[Українська](UO-Topic-gumps#uo-getgumpinfo) · [Русский](RU-UO-Topic-gumps#uo-getgumpinfo) · [English](EN-UO-Topic-gumps#uo-getgumpinfo) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpinfo) · [Français](FR-UO-Topic-gumps#uo-getgumpinfo) · [Italiano](IT-UO-Topic-gumps#uo-getgumpinfo) · [Español](ES-UO-Topic-gumps#uo-getgumpinfo) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpinfo) · [日本語](JA-UO-Topic-gumps#uo-getgumpinfo) · [한국어](KO-UO-Topic-gumps#uo-getgumpinfo)

<a name="uo-getgumpinfo-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

Returns a consistent snapshot of the identifiers and elements of a single server gump.

<a name="uo-getgumpinfo-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpinfo-return-value"></a>
### Return value

Array - exactly five elements: [0] int serial; [1] int GumpID; [2] Array<string> of non-empty texts; [3] Array<string> descriptions of regular buttons; [4] Array<string> of descriptions of all living elements, including nested ones. An invalid/closed or ignored gump by this script produces an empty array []. ID with the most significant bit is represented by a negative int. An empty text array in itself does not mean there is no window.

<a name="uo-getgumpinfo-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The entire snapshot is copied in one game thread request. Changing/closing the window after returning does not change the saved array.
- The control description indicates the type, page, ID, X/Y, dimensions. Buttons additionally contain ButtonID, action, toPage and graphic; switches - ID, checked, inactive/active. Texts may contain spaces and =; The string cannot be unconditionally parsed by spaces.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial hide the result of only this reading in the current script; ClearGumpsIgnore removes these filters. GetGumpsCount does not decrease.

<a name="uo-getgumpinfo-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumpinfo-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetGumpInfo(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpinfo-1-read-both-id---direct-script"></a>
#### 1. Read both ID - direct script

**Parameters and execution flow:**

- GumpIndex=0 — the first server gump. Length checking protects access to missing window fields.
- info[0] — serial, info[1] — GumpID; both belong to the same recording.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-2-list-real-buttonids---script-function"></a>
#### 2. List real ButtonIDs - script function

**Parameters and execution flow:**

- info[3] — array of button descriptions; the ButtonID field in the line specifies ID for the response. i is just the row index, not the ButtonID.
- Radio buttons are radio buttons and appear in info[4], not in the list of regular buttons.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-3-save-text-until-close---script-class"></a>
#### 3. Save text until close - script class

**Parameters and execution flow:**

- info[2] - copy of texts. Closing is only allowed for the non-inhibited window NoClose.
- Closing does not clear saved texts; An empty array of texts is also acceptable for an existing window.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getgumpserial"></a>
## UO.GetGumpSerial

[Українська](UO-Topic-gumps#uo-getgumpserial) · [Русский](RU-UO-Topic-gumps#uo-getgumpserial) · [English](EN-UO-Topic-gumps#uo-getgumpserial) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpserial) · [Français](FR-UO-Topic-gumps#uo-getgumpserial) · [Italiano](IT-UO-Topic-gumps#uo-getgumpserial) · [Español](ES-UO-Topic-gumps#uo-getgumpserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpserial) · [日本語](JA-UO-Topic-gumps#uo-getgumpserial) · [한국어](KO-UO-Topic-gumps#uo-getgumpserial)

<a name="uo-getgumpserial-c-signatures"></a>
### C# signatures

```csharp
int UO.GetGumpSerial(object? arg0);
```

Reads the serial of the window instance/owner by the server gump index.

<a name="uo-getgumpserial-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpserial-return-value"></a>
### Return value

int — 32-bit serial of the window instance/owner. 0 is an invalid index (serial=0 may also be present in the window itself). When the most significant bit is set, int is negative: use Hex(value) to display. This is not an item type or an index.

<a name="uo-getgumpserial-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- For a matched serial/GumpID pair, use a single GetGumpInfo: the info[0] and info[1] fields.

<a name="uo-getgumpserial-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumpserial-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetGumpSerial(0);
UO.Print("GetGumpSerial: " + Convert.ToString(result));
```

<a name="uo-getgumpserial-1-show-id-in-hex---direct-script"></a>
#### 1. Show ID in hex - direct script

**Parameters and execution flow:**

- 0 is the first index of the server list. Hex stores the bit representation of a negative int.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-2-check-list-boundary---script-function"></a>
#### 2. Check List Boundary - Script Function

**Parameters and execution flow:**

- With an immutable list, count is after the last index, so missing=0. The last valid index is count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-3-show-owners-of-all-loaded-server-windows---script-class"></a>
#### 3. Show owners of all loaded server windows - script class

**Parameters and execution flow:**

- Serial is owned by the server window or its owner under the command contract. It cannot be used instead of the gump index.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```

---

<a name="uo-getgumpshortlines"></a>
## UO.GetGumpShortLines

[Українська](UO-Topic-gumps#uo-getgumpshortlines) · [Русский](RU-UO-Topic-gumps#uo-getgumpshortlines) · [English](EN-UO-Topic-gumps#uo-getgumpshortlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpshortlines) · [Français](FR-UO-Topic-gumps#uo-getgumpshortlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpshortlines) · [Español](ES-UO-Topic-gumps#uo-getgumpshortlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpshortlines) · [日本語](JA-UO-Topic-gumps#uo-getgumpshortlines) · [한국어](KO-UO-Topic-gumps#uo-getgumpshortlines)

<a name="uo-getgumpshortlines-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetGumpShortLines(object? arg0);
```

Returns descriptions of text elements and buttons of the server gump.

<a name="uo-getgumpshortlines-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumpshortlines-return-value"></a>
### Return value

Array<string> - descriptions of text elements and buttons. [] - invalid index or no matching elements. The row index starts with 0; it is not a ID control.

<a name="uo-getgumpshortlines-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The short list excludes decorations without text and without the Button type; includes radio buttons.
- When SilentMode=0 the non-empty result is also added to the text window and opens it. SetSilentMode(1) leaves only returning the array.

<a name="uo-getgumpshortlines-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumpshortlines-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetGumpShortLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpshortlines-1-read-first-line---direct-script"></a>
#### 1. Read first line - direct script

**Parameters and execution flow:**

- 0 — window index. ArrayLength checks for the presence of a line before calling lines[0].

```csharp
var lines = UO.GetGumpShortLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-2-traverse-all-lines-without-auto-window---script-function"></a>
#### 2. Traverse all lines without auto window - script function

**Parameters and execution flow:**

- SetSilentMode(1) disables the additional text window. The explicit Print in the example still prints strings.
- i is the array index; Take ID of the desired button/switch from the corresponding description.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpShortLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-3-read-last-open-server-window-data---script-class"></a>
#### 3. Read Last Open Server Window Data - Script Class

**Parameters and execution flow:**

- The count is converted to the index of the last window. The data is read from the loaded server gump; local windows are not included here.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpShortLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumptextlines"></a>
## UO.GetGumpTextLines

[Українська](UO-Topic-gumps#uo-getgumptextlines) · [Русский](RU-UO-Topic-gumps#uo-getgumptextlines) · [English](EN-UO-Topic-gumps#uo-getgumptextlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumptextlines) · [Français](FR-UO-Topic-gumps#uo-getgumptextlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumptextlines) · [Español](ES-UO-Topic-gumps#uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumptextlines) · [日本語](JA-UO-Topic-gumps#uo-getgumptextlines) · [한국어](KO-UO-Topic-gumps#uo-getgumptextlines)

<a name="uo-getgumptextlines-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GetGumpTextLines(object? arg0);
```

Returns non-empty texts of labels, HTML, input fields and labels of server gump switches.

<a name="uo-getgumptextlines-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-getgumptextlines-return-value"></a>
### Return value

Array<string> — non-empty texts of labels, HTML, input fields and switch labels. [] - invalid index or no matching elements. The row index starts with 0; it is not ID control.

<a name="uo-getgumptextlines-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Text only; ButtonID, dimensions and structure are not included. Doesn't print anything extra.
- GetGumpTextLines does not open a text window.

<a name="uo-getgumptextlines-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumptextlines-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumptextlines-1-read-first-line---direct-script"></a>
#### 1. Read first line - direct script

**Parameters and execution flow:**

- 0 — window index. ArrayLength checks for the presence of a line before calling lines[0].

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-2-traverse-all-lines-without-auto-window---script-function"></a>
#### 2. Traverse all lines without auto window - script function

**Parameters and execution flow:**

- SetSilentMode(1) disables the additional text window. The explicit Print in the example still prints strings.
- i is the array index; Take ID of the desired button/switch from the corresponding description.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-3-read-last-open-server-window-data---script-class"></a>
#### 3. Read Last Open Server Window Data - Script Class

**Parameters and execution flow:**

- The count is converted to the index of the last window. The data is read from the loaded server gump; local windows are not included here.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpscount"></a>
## UO.GetGumpsCount

[Українська](UO-Topic-gumps#uo-getgumpscount) · [Русский](RU-UO-Topic-gumps#uo-getgumpscount) · [English](EN-UO-Topic-gumps#uo-getgumpscount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpscount) · [Français](FR-UO-Topic-gumps#uo-getgumpscount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpscount) · [Español](ES-UO-Topic-gumps#uo-getgumpscount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpscount) · [日本語](JA-UO-Topic-gumps#uo-getgumpscount) · [한국어](KO-UO-Topic-gumps#uo-getgumpscount)

<a name="uo-getgumpscount-c-signatures"></a>
### C# signatures

```csharp
int UO.GetGumpsCount();
```

Returns the number of active server gumps.

<a name="uo-getgumpscount-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-getgumpscount-return-value"></a>
### Return value

int >= 0 — number of windows, not the index of the last window. 0 — the list is empty.

<a name="uo-getgumpscount-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

<a name="uo-getgumpscount-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-getgumpscount-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="uo-getgumpscount-1-check-for-windows---direct-script"></a>
#### 1. Check for windows - direct script

**Parameters and execution flow:**

- There are no arguments. count=0 means there are no server windows in the current list.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-2-list-id---script-function"></a>
#### 2. List ID - script function

**Parameters and execution flow:**

- i is the index with 0. The resulting ID identifies window types rather than positions in the list.
- If windows change during the walk, the list needs to be re-read; count does not block the interface.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-3-read-last-element-of-list---script-class"></a>
#### 3. Read last element of list - script class

**Parameters and execution flow:**

- count-1 is the last index of the current list, not a guarantee of the newest window. info is empty if the window disappeared before reading.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[Українська](UO-Topic-gumps#uo-gumpautocheckbox) · [Русский](RU-UO-Topic-gumps#uo-gumpautocheckbox) · [English](EN-UO-Topic-gumps#uo-gumpautocheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautocheckbox) · [Français](FR-UO-Topic-gumps#uo-gumpautocheckbox) · [Italiano](IT-UO-Topic-gumps#uo-gumpautocheckbox) · [Español](ES-UO-Topic-gumps#uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautocheckbox) · [日本語](JA-UO-Topic-gumps#uo-gumpautocheckbox) · [한국어](KO-UO-Topic-gumps#uo-gumpautocheckbox)

<a name="uo-gumpautocheckbox-c-signatures"></a>
### C# signatures

```csharp
void UO.GumpAutoCheckBox(object? arg0, object? arg1);
```

Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.

<a name="uo-gumpautocheckbox-parameters"></a>
### Parameters

- `CheckBoxID` - int - exact ID of the element of the corresponding type. This is not an index, not a GumpID, and not a serial window; 0 is the usual ID, without substitution of the first element.
- `Value` - int - 1 enable, 0 disable. Non-zero numeric values ​​also include; 0/1 are recommended. Selecting a radio button deselects the neighboring radio buttons of its group.

<a name="uo-gumpautocheckbox-return-value"></a>
### Return value

void - returns nothing: neither success, nor a new value, nor server confirmation.

<a name="uo-gumpautocheckbox-behavior"></a>
### Behavior

- First checks existing windows in the current interface order, then new or updated server layouts. Fires once on the first match of type and ID. For a specific window, use NumGump* with an index.
- All pending fields are applied before automatic button responses. Repeat of the same type and ID in one script replaces a value that has not yet been executed. Limit — 1024 pending client fields; exceeding causes a script error.
- Normal completion of the procedure saves the wait. Canceling an owner or Terminate with its name removes its pendings; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

<a name="uo-gumpautocheckbox-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-gumpautocheckbox-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-1-immediate-filling---direct-script"></a>
#### 1. Immediate filling - direct script

**Parameters and execution flow:**

- The first parameter 33 is an example ID of the desired element; replace it with the real ID from InfoGump. The second is the value to be set. If there is no element, the action remains pending.

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-2-fill-before-open---script-function"></a>
#### 2. Fill Before Open - Script Function

**Parameters and execution flow:**

- 33 — ID of the element, 100 — example of ButtonID confirmation, 0x40001234 — serial of the object that opens the form. Replace all three values ​​with your own. The field will be filled before the answer, even if the window arrived later.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautocheckbox-3-replacing-a-pending-value---script-class"></a>
#### 3. Replacing a Pending Value - Script Class

**Parameters and execution flow:**

- Both calls use ID 33. If the element has not yet appeared, the last value applies. If the window is already open, both changes are performed immediately in order.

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

---

<a name="uo-gumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[Українська](UO-Topic-gumps#uo-gumpautoradiobutton) · [Русский](RU-UO-Topic-gumps#uo-gumpautoradiobutton) · [English](EN-UO-Topic-gumps#uo-gumpautoradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautoradiobutton) · [Français](FR-UO-Topic-gumps#uo-gumpautoradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-gumpautoradiobutton) · [Español](ES-UO-Topic-gumps#uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautoradiobutton) · [日本語](JA-UO-Topic-gumps#uo-gumpautoradiobutton) · [한국어](KO-UO-Topic-gumps#uo-gumpautoradiobutton)

<a name="uo-gumpautoradiobutton-c-signatures"></a>
### C# signatures

```csharp
void UO.GumpAutoRadiobutton(object? arg0, object? arg1);
```

Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.

<a name="uo-gumpautoradiobutton-parameters"></a>
### Parameters

- `RadiobuttonID` - int - exact ID of the element of the corresponding type. This is not an index, not a GumpID, and not a serial window; 0 is the usual ID, without substitution of the first element.
- `Value` - int - 1 enable, 0 disable. Non-zero numeric values ​​also include; 0/1 are recommended. Selecting a radio button deselects the neighboring radio buttons of its group.

<a name="uo-gumpautoradiobutton-return-value"></a>
### Return value

void - returns nothing: neither success, nor a new value, nor server confirmation.

<a name="uo-gumpautoradiobutton-behavior"></a>
### Behavior

- First checks existing windows in the current interface order, then new or updated server layouts. Fires once on the first match of type and ID. For a specific window, use NumGump* with an index.
- All pending fields are applied before automatic button responses. Repeat of the same type and ID in one script replaces a value that has not yet been executed. Limit — 1024 pending client fields; exceeding causes a script error.
- Normal completion of the procedure saves the wait. Canceling an owner or Terminate with its name removes its pendings; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

<a name="uo-gumpautoradiobutton-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-gumpautoradiobutton-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-1-immediate-filling---direct-script"></a>
#### 1. Immediate filling - direct script

**Parameters and execution flow:**

- The first parameter 33 is an example ID of the desired element; replace it with the real ID from InfoGump. The second is the value to be set. If there is no element, the action remains pending.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-2-fill-before-open---script-function"></a>
#### 2. Fill Before Open - Script Function

**Parameters and execution flow:**

- 33 — ID of the element, 100 — example of ButtonID confirmation, 0x40001234 — serial of the object that opens the form. Replace all three values ​​with your own. The field will be filled before the answer, even if the window arrived later.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautoradiobutton-3-replacing-a-pending-value---script-class"></a>
#### 3. Replacing a Pending Value - Script Class

**Parameters and execution flow:**

- Both calls use ID 33. If the element has not yet appeared, the last value applies. If the window is already open, both changes are performed immediately in order.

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

---

<a name="uo-gumpautotextentry"></a>
## UO.GumpAutoTextEntry

[Українська](UO-Topic-gumps#uo-gumpautotextentry) · [Русский](RU-UO-Topic-gumps#uo-gumpautotextentry) · [English](EN-UO-Topic-gumps#uo-gumpautotextentry) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautotextentry) · [Français](FR-UO-Topic-gumps#uo-gumpautotextentry) · [Italiano](IT-UO-Topic-gumps#uo-gumpautotextentry) · [Español](ES-UO-Topic-gumps#uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautotextentry) · [日本語](JA-UO-Topic-gumps#uo-gumpautotextentry) · [한국어](KO-UO-Topic-gumps#uo-gumpautotextentry)

<a name="uo-gumpautotextentry-c-signatures"></a>
### C# signatures

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

Sets the value of the element once in the first suitable server gump; if the element does not exist yet, saves the wait.

<a name="uo-gumpautotextentry-parameters"></a>
### Parameters

- `TextEntryID` - int - exact ID of the element of the corresponding type. This is not an index, not a GumpID, and not a serial window; 0 is the usual ID, without substitution of the first element.
- `Value` — string — field text, including an empty line for clearing. Restrictions on the length and allowed characters of the field itself are preserved.

<a name="uo-gumpautotextentry-return-value"></a>
### Return value

void - returns nothing: neither success, nor a new value, nor server confirmation.

<a name="uo-gumpautotextentry-behavior"></a>
### Behavior

- First checks existing windows in the current interface order, then new or updated server layouts. Fires once on the first match of type and ID. For a specific window, use NumGump* with an index.
- All pending fields are applied before automatic button responses. Repeat of the same type and ID in one script replaces a value that has not yet been executed. Limit — 1024 pending client fields; exceeding causes a script error.
- Normal completion of the procedure saves the wait. Canceling an owner or Terminate with its name removes its pendings; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.
- Text delimited by a field can be shortened or rejected; the found element still consumes a one-time action. The command does not send a button response and does not wait for the server. To check, use GetGumpInfo/NumGumpTextEntry.

<a name="uo-gumpautotextentry-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-gumpautotextentry-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-1-immediate-filling---direct-script"></a>
#### 1. Immediate filling - direct script

**Parameters and execution flow:**

- The first parameter 33 is an example ID of the desired element; replace it with the real ID from InfoGump. The second is the value to be set. If there is no element, the action remains pending.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-2-fill-before-open---script-function"></a>
#### 2. Fill Before Open - Script Function

**Parameters and execution flow:**

- 33 — ID of the element, 100 — example of ButtonID confirmation, 0x40001234 — serial of the object that opens the form. Replace all three values ​​with your own. The field will be filled before the answer, even if the window arrived later.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautotextentry-3-replacing-a-pending-value---script-class"></a>
#### 3. Replacing a Pending Value - Script Class

**Parameters and execution flow:**

- Both calls use ID 33. If the element has not yet appeared, the last value applies. If the window is already open, both changes are performed immediately in order.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

---

<a name="uo-gumpexists"></a>
## UO.GumpExists

[Українська](UO-Topic-gumps#uo-gumpexists) · [Русский](RU-UO-Topic-gumps#uo-gumpexists) · [English](EN-UO-Topic-gumps#uo-gumpexists) · [Deutsch](DE-UO-Topic-gumps#uo-gumpexists) · [Français](FR-UO-Topic-gumps#uo-gumpexists) · [Italiano](IT-UO-Topic-gumps#uo-gumpexists) · [Español](ES-UO-Topic-gumps#uo-gumpexists) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpexists) · [日本語](JA-UO-Topic-gumps#uo-gumpexists) · [한국어](KO-UO-Topic-gumps#uo-gumpexists)

<a name="uo-gumpexists-c-signatures"></a>
### C# signatures

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

Checks for the presence of a server gump using one selector or an exact serial/GumpID pair.

<a name="uo-gumpexists-parameters"></a>
### Parameters

- `id` — One-argument form: numeric serial, GumpID or index with 0. -1 does not select the last gump here.
- `firstId` — Two-argument form: numeric 32-bit serial, including negative int with most significant bit.
- `secondId` — Two-argument form: exact 32-bit GumpID. 0 is an exact number, not a wildcard. Only -1 switches back to the one-argument check of firstId as serial/GumpID/index.

<a name="uo-gumpexists-return-value"></a>
### Return value

int — 1, if the corresponding window exists now; 0 otherwise. Does not return index, serial, or number of matches.

<a name="uo-gumpexists-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The check does not select a window and does not reserve it. The pair ID is checked as a whole; ID with the most significant bit does not disable the filter.

<a name="uo-gumpexists-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-gumpexists-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="uo-gumpexists-1-check-known-id---direct-script"></a>
#### 1. Check known ID - direct script

**Parameters and execution flow:**

- 0x87654321 — the desired GumpID or serial. One argument does not distinguish between these spaces ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="uo-gumpexists-2-check-exact-pair---script-function"></a>
#### 2. Check exact pair - script function

**Parameters and execution flow:**

- The first number is serial, the second is GumpID. Both are negative in a signed int, but the comparison preserves all 32 bits.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpexists-3-check-saved-identifiers---script-class"></a>
#### 3. Check Saved Identifiers - Script Class

**Parameters and execution flow:**

- info[0]/info[1] belong to the same image. exists=1 means the pair exists now; a re-opened window with the same pair is no different from the previous one.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gumpobject"></a>
## UO.GumpObject

[Українська](UO-Topic-gumps#uo-gumpobject) · [Русский](RU-UO-Topic-gumps#uo-gumpobject) · [English](EN-UO-Topic-gumps#uo-gumpobject) · [Deutsch](DE-UO-Topic-gumps#uo-gumpobject) · [Français](FR-UO-Topic-gumps#uo-gumpobject) · [Italiano](IT-UO-Topic-gumps#uo-gumpobject) · [Español](ES-UO-Topic-gumps#uo-gumpobject) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpobject) · [日本語](JA-UO-Topic-gumps#uo-gumpobject) · [한국어](KO-UO-Topic-gumps#uo-gumpobject)

<a name="uo-gumpobject-c-signatures"></a>
### C# signatures

```csharp
void UO.GumpObject(object? arg0);
```

Selects an existing server gump for subsequent calls.

<a name="uo-gumpobject-parameters"></a>
### Parameters

- `id` - int: Matches LocalSerial or ServerSerial first, then index zero in the current gumps list. These are not ID buttons.
- `gumpId` - int: Matches LocalSerial or ServerSerial first, then index zero in the current gumps list. These are not ID buttons.

<a name="uo-gumpobject-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-gumpobject-behavior"></a>
### Behavior

- Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.
- Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; to select stable, use the current serial/id.

<a name="uo-gumpobject-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-gumpobject-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="uo-gumpobject-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Selects an existing server gump for subsequent calls.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; to select stable, use the current serial/id.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isgump"></a>
## UO.IsGump

[Українська](UO-Topic-gumps#uo-isgump) · [Русский](RU-UO-Topic-gumps#uo-isgump) · [English](EN-UO-Topic-gumps#uo-isgump) · [Deutsch](DE-UO-Topic-gumps#uo-isgump) · [Français](FR-UO-Topic-gumps#uo-isgump) · [Italiano](IT-UO-Topic-gumps#uo-isgump) · [Español](ES-UO-Topic-gumps#uo-isgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgump) · [日本語](JA-UO-Topic-gumps#uo-isgump) · [한국어](KO-UO-Topic-gumps#uo-isgump)

<a name="uo-isgump-c-signatures"></a>
### C# signatures

```csharp
int UO.IsGump();
```

Checks if there is at least one active server gump.

<a name="uo-isgump-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-isgump-return-value"></a>
### Return value

int — 1, if the list is not empty; 0 if empty. This is a sign of availability, not the number of windows.

<a name="uo-isgump-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

<a name="uo-isgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-isgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="uo-isgump-1-conditional-read---direct-script"></a>
#### 1. Conditional Read - Direct Script

**Parameters and execution flow:**

- There are no arguments. GetGumpInfo(0) reads the first element and may return an empty array if the window has already been closed.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgump-2-distinguish-between-quantity-and-presence---script-function"></a>
#### 2. Distinguish between quantity and presence - script function

**Parameters and execution flow:**

- With three stable windows present=1, count=3.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="uo-isgump-3-bounded-wait---script-class"></a>
#### 3. Bounded Wait - Script Class

**Parameters and execution flow:**

- Wait no longer than approximately 3000 ms, check every 50 ms. The final present shows the state after waiting.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

---

<a name="uo-isgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[Українська](UO-Topic-gumps#uo-isgumpcanbeclosed) · [Русский](RU-UO-Topic-gumps#uo-isgumpcanbeclosed) · [English](EN-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Français](FR-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Italiano](IT-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Español](ES-UO-Topic-gumps#uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgumpcanbeclosed) · [日本語](JA-UO-Topic-gumps#uo-isgumpcanbeclosed) · [한국어](KO-UO-Topic-gumps#uo-isgumpcanbeclosed)

<a name="uo-isgumpcanbeclosed-c-signatures"></a>
### C# signatures

```csharp
int UO.IsGumpCanBeClosed(object? arg0);
```

Checks whether local right-click closing of server gump is allowed.

<a name="uo-isgumpcanbeclosed-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.

<a name="uo-isgumpcanbeclosed-return-value"></a>
### Return value

int — 1, if the window exists and CanCloseWithRightClick is enabled; otherwise 0. This is not a result of closing or the presence of a Cancel button.

<a name="uo-isgumpcanbeclosed-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- NoClose prohibits CloseSimpleGump; the ability to send ButtonID to the server is a separate action.

<a name="uo-isgumpcanbeclosed-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-isgumpcanbeclosed-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="uo-isgumpcanbeclosed-1-conditional-close---direct-script"></a>
#### 1. Conditional close - direct script

**Parameters and execution flow:**

- 0 — window index. Verification and closure are different challenges; the index may change between them.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-2-show-close-disable---script-function"></a>
#### 2. Show Close Disable - Script Function

**Parameters and execution flow:**

- closable=0 on an existing window means the window cannot be closed, not the absence of the window.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-3-invalid-index---script-class"></a>
#### 3. Invalid index - script class

**Parameters and execution flow:**

- -1 is not valid for this index command and gives 0; this is not the last window selection.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

---

<a name="uo-lastgump"></a>
## UO.LastGump

[Українська](UO-Topic-gumps#uo-lastgump) · [Русский](RU-UO-Topic-gumps#uo-lastgump) · [English](EN-UO-Topic-gumps#uo-lastgump) · [Deutsch](DE-UO-Topic-gumps#uo-lastgump) · [Français](FR-UO-Topic-gumps#uo-lastgump) · [Italiano](IT-UO-Topic-gumps#uo-lastgump) · [Español](ES-UO-Topic-gumps#uo-lastgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-lastgump) · [日本語](JA-UO-Topic-gumps#uo-lastgump) · [한국어](KO-UO-Topic-gumps#uo-lastgump)

<a name="uo-lastgump-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.LastGump(object? arg0);
dynamic UO.LastGump(object? arg0, object? arg1);
```

Reads one field of the selected server gump. Uses the window selected by this script or the last element of the current list.

<a name="uo-lastgump-parameters"></a>
### Parameters

- `identifier` - string case insensitive. All supported values ​​and result types are listed in the Returns section. Unknown name returns an empty string.
- `key` — Optional int, default - 1. Index with 0 for button/text/object/command; this is not ID control. A negative index and out-of-bounds result in 0 for button or an empty string for text fields. Other identifiers do not use key.

<a name="uo-lastgump-return-value"></a>
### Return value

The type of the result depends on the identifier. int: buttonlen — number of regular buttons; button — ButtonID by index key; textlen — number of available text elements; injid — current window index; replyed — 0 (response history is not stored); inclient — 1 for a found live window, 0 if absent; objectcount — number of live controls, including nested ones. string: serial and gumpid - hex strings 0xXXXXXXXX; text — element text at index key; object — control type name; command — description of the control (type, page, ID, coordinates, dimensions and supported fields). If there is no window, numeric identifiers give 0, string identifiers give an empty string. injid=0 is also a valid first index: 0 by itself does not prove the absence of a window. This is not Array or Pascal TGumpInfo.

<a name="uo-lastgump-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- SelectGump/InfoGump specifies the selected window only in the current runtime. If the selected window is closed, the last item in the current list is used, which is not necessarily the most recent item in time.
- textlen/text refer to the available text controls, not the server package's original string pool. object/command refer to the entire tree of live controls. Indexes from different lists cannot be mixed.
- Each call reads the current state separately. For matched serial, GumpID and lists, use GetGumpInfo.

<a name="uo-lastgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-lastgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastgump-1-read-id-of-the-selected-window---direct-script"></a>
#### 1. Read ID of the selected window - direct script

**Parameters and execution flow:**

- gumpid and serial return strings already formatted in hex; no additional Hex needed. Empty lines mean there is no window when reading.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-lastgump-2-enumerate-buttonid---script-function"></a>
#### 2. Enumerate ButtonID - Script Function

**Parameters and execution flow:**

- buttonlen — number of buttons; i is the index of the row from 0 to count-1. button - ID for answer, not graphics or index. When changing windows, re-read the list.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastgump-3-read-text-after-selection---script-class"></a>
#### 3. Read text after selection - script class

**Parameters and execution flow:**

- 0x12345678 is an example of GumpID/serial, replace ID with the desired form. text with key=0 reads the first available text control; this is a different list than button.
- SelectGump reports the absence of the specified window, but does not block subsequent reading: check the returned gumpid separately if necessary.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpbutton"></a>
## UO.NumGumpButton

[Українська](UO-Topic-gumps#uo-numgumpbutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpbutton) · [English](EN-UO-Topic-gumps#uo-numgumpbutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpbutton) · [Français](FR-UO-Topic-gumps#uo-numgumpbutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpbutton) · [Español](ES-UO-Topic-gumps#uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpbutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpbutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpbutton)

<a name="uo-numgumpbutton-c-signatures"></a>
### C# signatures

```csharp
int UO.NumGumpButton(object? arg0, object? arg1);
```

Activates an existing server gump button based on the strict window index and exact ButtonID.

<a name="uo-numgumpbutton-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.
- `Value` - int - ButtonID from the description of a regular button. Not a line number, not a graphic button, not a GumpID.

<a name="uo-numgumpbutton-return-value"></a>
### Return value

int (bool) - 1, if the window and button are found and the local action is performed; 0 if there is no window/button. Changing the page also returns 1. This is not confirmation of server processing.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-numgumpbutton-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- The SwitchPage button switches the page locally. The Activate button causes a gump response; the window usually closes. Unlike SendGumpSelect, this command requires an existing ButtonID in the control tree.

<a name="uo-numgumpbutton-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-numgumpbutton-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="uo-numgumpbutton-1-press-a-well-known-button---direct-script"></a>
#### 1. Press a well-known button - direct script

**Parameters and execution flow:**

- 0 is the window index, 77 is an example ButtonID from the inspector. Your form needs its real ID.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-2-check-window-type-first---script-function"></a>
#### 2. Check Window Type First - Script Function

**Parameters and execution flow:**

- 0x12345678 is the expected GumpID, 100 is the ButtonID. These two numbers belong to different spaces ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-3-change-checkbox-before-button---script-class"></a>
#### 3. Change checkbox before button - Script Class

**Parameters and execution flow:**

- 33 - ID checkbox, 1 - enable, 100 - ID button. The checkbox state will be included in the response only for the Activate button.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpcheckbox"></a>
## UO.NumGumpCheckBox

[Українська](UO-Topic-gumps#uo-numgumpcheckbox) · [Русский](RU-UO-Topic-gumps#uo-numgumpcheckbox) · [English](EN-UO-Topic-gumps#uo-numgumpcheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpcheckbox) · [Français](FR-UO-Topic-gumps#uo-numgumpcheckbox) · [Italiano](IT-UO-Topic-gumps#uo-numgumpcheckbox) · [Español](ES-UO-Topic-gumps#uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpcheckbox) · [日本語](JA-UO-Topic-gumps#uo-numgumpcheckbox) · [한국어](KO-UO-Topic-gumps#uo-numgumpcheckbox)

<a name="uo-numgumpcheckbox-c-signatures"></a>
### C# signatures

```csharp
int UO.NumGumpCheckBox(object? arg0, object? arg1, object? arg2);
```

Sets the state of the flag in the server gump by index.

<a name="uo-numgumpcheckbox-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.
- `CBID` - int - the exact ID element from the gump description. This is not the element's serial number; the missing ID is not replaced with an index.
- `Value` — int — 1 enable/select, 0 disable. Numeric non-zero values, true and checked are also recognized. 0 and 1 are recommended.

<a name="uo-numgumpcheckbox-return-value"></a>
### Return value

int (bool) — 1, if the required element is found and its final value matches the specified one; 0 if the index is invalid, the ID/element type is missing, or if the field has not taken an exact value. Re-setting an already set value is also successful.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-numgumpcheckbox-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Changes the local state. The fields and checked radio buttons are sent followed by the button response.
- Selecting a radio button deselects the adjacent radio button of the same group; regular checkboxes are independent.

<a name="uo-numgumpcheckbox-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-numgumpcheckbox-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="uo-numgumpcheckbox-1-set-the-value-and-check-the-result---direct-script"></a>
#### 1. Set the value and check the result - direct script

**Parameters and execution flow:**

- 0 — window index; 33 — exact CBID; 1 - new value. Replace 33 with ID from your gump.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpcheckbox-2-clear-value---script-function"></a>
#### 2. Clear Value - Script Function

**Parameters and execution flow:**

- 0 clears the field or unchecks it. The success of the change is returned, not the new value of the field.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpcheckbox-3-fill-before-reply---script-class"></a>
#### 3. Fill Before Reply - Script Class

**Parameters and execution flow:**

- 100 - example of server ButtonID confirmation; it needs to be replaced ID of your window. 0 to SendGumpSelect(0,100) is the window index.
- The answer can close the gump and change the indexes. sent means local sending, the result of an operation not confirmed by the server.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[Українська](UO-Topic-gumps#uo-numgumpradiobutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpradiobutton) · [English](EN-UO-Topic-gumps#uo-numgumpradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpradiobutton) · [Français](FR-UO-Topic-gumps#uo-numgumpradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpradiobutton) · [Español](ES-UO-Topic-gumps#uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpradiobutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpradiobutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpradiobutton)

<a name="uo-numgumpradiobutton-c-signatures"></a>
### C# signatures

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

Sets the state of a radio button in a server gump by index.

<a name="uo-numgumpradiobutton-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.
- `RadiobuttonID` - int - the exact ID element from the gump description. This is not the element's serial number; the missing ID is not replaced with an index.
- `Value` — int — 1 enable/select, 0 disable. Numeric non-zero values, true and checked are also recognized. 0 and 1 are recommended.

<a name="uo-numgumpradiobutton-return-value"></a>
### Return value

int (bool) — 1, if the required element is found and its final value matches the specified one; 0 if the index is invalid, the ID/element type is missing, or if the field has not taken an exact value. Re-setting an already set value is also successful.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-numgumpradiobutton-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Changes the local state. The fields and checked radio buttons are sent followed by the button response.
- Selecting a radio button deselects the adjacent radio button of the same group; regular checkboxes are independent.

<a name="uo-numgumpradiobutton-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-numgumpradiobutton-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="uo-numgumpradiobutton-1-set-the-value-and-check-the-result---direct-script"></a>
#### 1. Set the value and check the result - direct script

**Parameters and execution flow:**

- 0 — window index; 33 — exact RadiobuttonID; 1 - new value. Replace 33 with ID from your gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpradiobutton-2-clear-value---script-function"></a>
#### 2. Clear Value - Script Function

**Parameters and execution flow:**

- 0 clears the field or unchecks it. The success of the change is returned, not the new value of the field.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpradiobutton-3-fill-before-reply---script-class"></a>
#### 3. Fill Before Reply - Script Class

**Parameters and execution flow:**

- 100 - example of server ButtonID confirmation; it needs to be replaced ID of your window. 0 to SendGumpSelect(0,100) is the window index.
- The answer can close the gump and change the indexes. sent means local sending, the result of an operation not confirmed by the server.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumptextentry"></a>
## UO.NumGumpTextEntry

[Українська](UO-Topic-gumps#uo-numgumptextentry) · [Русский](RU-UO-Topic-gumps#uo-numgumptextentry) · [English](EN-UO-Topic-gumps#uo-numgumptextentry) · [Deutsch](DE-UO-Topic-gumps#uo-numgumptextentry) · [Français](FR-UO-Topic-gumps#uo-numgumptextentry) · [Italiano](IT-UO-Topic-gumps#uo-numgumptextentry) · [Español](ES-UO-Topic-gumps#uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumptextentry) · [日本語](JA-UO-Topic-gumps#uo-numgumptextentry) · [한국어](KO-UO-Topic-gumps#uo-numgumptextentry)

<a name="uo-numgumptextentry-c-signatures"></a>
### C# signatures

```csharp
int UO.NumGumpTextEntry(object? arg0, object? arg1, object? arg2);
```

Sets the text of the input field in the server gump by index.

<a name="uo-numgumptextentry-parameters"></a>
### Parameters

- `GumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting.
- `TextEntryID` - int - the exact ID element from the gump description. This is not the element's serial number; the missing ID is not replaced with an index.
- `Value` - string - new text. An empty string clears the field; length/character restrictions on the field itself are preserved.

<a name="uo-numgumptextentry-return-value"></a>
### Return value

int (bool) — 1, if the required element is found and its final value matches the specified one; 0 if the index is invalid, the ID/element type is missing, or if the field has not taken an exact value. Re-setting an already set value is also successful.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

<a name="uo-numgumptextentry-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Changes the local state. The fields and checked radio buttons are sent followed by the button response.
- Selecting a radio button deselects the adjacent radio button of the same group; regular checkboxes are independent.

<a name="uo-numgumptextentry-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-numgumptextentry-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="uo-numgumptextentry-1-set-the-value-and-check-the-result---direct-script"></a>
#### 1. Set the value and check the result - direct script

**Parameters and execution flow:**

- 0 — window index; 33 — exact TextEntryID; '500' is the new value. Replace 33 with ID from your gump.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumptextentry-2-clear-value---script-function"></a>
#### 2. Clear Value - Script Function

**Parameters and execution flow:**

- '' clears the field or unchecks it. The success of the change is returned, not the new value of the field.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumptextentry-3-fill-before-reply---script-class"></a>
#### 3. Fill Before Reply - Script Class

**Parameters and execution flow:**

- 100 - example of server ButtonID confirmation; it needs to be replaced ID of your window. 0 to SendGumpSelect(0,100) is the window index.
- The answer can close the gump and change the indexes. sent means local sending, the result of an operation not confirmed by the server.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-selectgump"></a>
## UO.SelectGump

[Українська](UO-Topic-gumps#uo-selectgump) · [Русский](RU-UO-Topic-gumps#uo-selectgump) · [English](EN-UO-Topic-gumps#uo-selectgump) · [Deutsch](DE-UO-Topic-gumps#uo-selectgump) · [Français](FR-UO-Topic-gumps#uo-selectgump) · [Italiano](IT-UO-Topic-gumps#uo-selectgump) · [Español](ES-UO-Topic-gumps#uo-selectgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-selectgump) · [日本語](JA-UO-Topic-gumps#uo-selectgump) · [한국어](KO-UO-Topic-gumps#uo-selectgump)

<a name="uo-selectgump-c-signatures"></a>
### C# signatures

```csharp
void UO.SelectGump(object? arg0);
```

Selects an existing server gump for subsequent calls.

<a name="uo-selectgump-parameters"></a>
### Parameters

- `id` - int: Matches LocalSerial or ServerSerial first, then index zero in the current gumps list. These are not ID buttons.
- `gumpId` - int: Matches LocalSerial or ServerSerial first, then index zero in the current gumps list. These are not ID buttons.

<a name="uo-selectgump-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-selectgump-behavior"></a>
### Behavior

- Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.
- Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; to select stable, use the current serial/id.

<a name="uo-selectgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-selectgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SelectGump");
UO.SelectGump(0);
```

<a name="uo-selectgump-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Selects an existing server gump for subsequent calls.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge.SelectGump saves _selectedServerGump. If serial does not match, takes the index 0..count-1. Not found - the selected gump becomes null and a message is displayed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Gump does not open and no response is sent to the server. Indexes change when windows are opened/closed; to select stable, use the current serial/id.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-sendgumpselect"></a>
## UO.SendGumpSelect

[Українська](UO-Topic-gumps#uo-sendgumpselect) · [Русский](RU-UO-Topic-gumps#uo-sendgumpselect) · [English](EN-UO-Topic-gumps#uo-sendgumpselect) · [Deutsch](DE-UO-Topic-gumps#uo-sendgumpselect) · [Français](FR-UO-Topic-gumps#uo-sendgumpselect) · [Italiano](IT-UO-Topic-gumps#uo-sendgumpselect) · [Español](ES-UO-Topic-gumps#uo-sendgumpselect) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-sendgumpselect) · [日本語](JA-UO-Topic-gumps#uo-sendgumpselect) · [한국어](KO-UO-Topic-gumps#uo-sendgumpselect)

<a name="uo-sendgumpselect-c-signatures"></a>
### C# signatures

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

Sends the ButtonID for the selected server gump.

<a name="uo-sendgumpselect-parameters"></a>
### Parameters

- `triggerId` - int or numeric string - server ButtonID. 0 usually means close/fail, but the exact action is determined by the server. A visible ButtonID in the tree is not required.
- `gumpIndex` — Mandatory int — index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; check GetGumpID/GetGumpSerial before acting. Used only in two-argument form (gumpIndex, triggerId).
- `serial` — In the 3/4 argument forms, a numeric 32-bit serial. 0 or -1 disables the serial filter; the remaining numbers, including negative ones with the most significant bit, are compared exactly.
- `gumpId` — In the 3/4 argument forms, the numeric 32-bit GumpID. 0 or -1 disables the GumpID filter. Hex strings are allowed; names AddObject are not allowed here.
- `timeout` — Optional fourth argument, int milliseconds to wait for a matching ID pair. By default, 0 is one immediate attempt; the negative is limited to 0. Recheck interval 20 ms.

<a name="uo-sendgumpselect-return-value"></a>
### Return value

int — 1, if a live server gump is found and the response is called; 0 if the window is not found before the timeout expires. Does not return the selected ID and does not wait for the server to confirm the result.

<a name="uo-sendgumpselect-behavior"></a>
### Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- One argument selects the gump previously selected by this script; if it is closed/not selected - the last element of the current list. Two arguments specify a strict index. Three/four - a pair of ID with filters.
- Selecting and calling a response occurs in one game thread request. The wait is canceled by stopping the procedure. Don't confuse direct server response with page change: the SwitchPage button requires NumGumpButton.

<a name="uo-sendgumpselect-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-sendgumpselect-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
var result = UO.SendGumpSelect(100);
UO.Print("SendGumpSelect: " + Convert.ToString(result));
```

<a name="uo-sendgumpselect-1-reply-to-selected-window---direct-script"></a>
#### 1. Reply to selected window - direct script

**Parameters and execution flow:**

- SelectGump selects type/serial 0x12345678 or reports absence; 100 - ButtonID.
- If there is no longer a selected window, the one-argument form uses the last available window. For strict identity, use a form with two ID.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

<a name="uo-sendgumpselect-2-reply-to-first-list-item---script-function"></a>
#### 2. Reply to first list item - script function

**Parameters and execution flow:**

- 0 — index, 100 — ButtonID. This is not serial=0 and not GumpID=100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sendgumpselect-3-reply-specifically-to-the-window-from-the-snapshot---script-class"></a>
#### 3. Reply specifically to the window from the snapshot - script class

**Parameters and execution flow:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. Changing the index will not redirect the response to a different type/owner.
- Serial/GumpID values ​​0/-1 are unconstrained filters; identical pairs do not distinguish reopened instances.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-sendgumpselect-4-expect-a-specific-type---direct-script"></a>
#### 4. Expect a specific type - direct script

**Parameters and execution flow:**

- 0 disables the serial filter; 0x87654321 — exact ID with the most significant bit; 100 — button; 2000 — maximum wait in ms. Not used as an unconditional wildcard.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```

---

<a name="uo-setgump"></a>
## UO.SetGump

[Українська](UO-Topic-gumps#uo-setgump) · [Русский](RU-UO-Topic-gumps#uo-setgump) · [English](EN-UO-Topic-gumps#uo-setgump) · [Deutsch](DE-UO-Topic-gumps#uo-setgump) · [Français](FR-UO-Topic-gumps#uo-setgump) · [Italiano](IT-UO-Topic-gumps#uo-setgump) · [Español](ES-UO-Topic-gumps#uo-setgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-setgump) · [日本語](JA-UO-Topic-gumps#uo-setgump) · [한국어](KO-UO-Topic-gumps#uo-setgump)

<a name="uo-setgump-c-signatures"></a>
### C# signatures

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

Changes the field of an existing server gump.

<a name="uo-setgump-parameters"></a>
### Parameters

- `gumpId` - Only form with four arguments: serial/id or zero gump index. The form with three uses -1—the selected/last gump.
- `identifier` — String "checkbox", "radio" or "textentry", case is not important. An unsupported name does not change the field.
- `key` - int: first LocalSerial/ID element, then zero index among elements of the specified kind. No element - error message.
- `stateValue` — For checkbox/radio: "checked", "true" case insensitive or non-zero recognized int includes; the other turns off. For textentry - all text through ToString.

<a name="uo-setgump-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-setgump-behavior"></a>
### Behavior

- SetGumpValue calls TrySetGumpValue; with 0 displays a message. Changes the local field of an already existing gump and does not register a hook waiting for a new window.
- Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.

<a name="uo-setgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-setgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="uo-setgump-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes the field of an existing server gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- SetGumpValue calls TrySetGumpValue; with 0 displays a message. Changes the local field of an already existing gump and does not register a hook waiting for a new window.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Changing checkbox/textentry does not send a response to the server by itself. To answer, select the button via SendGumpSelect/WaitGump; Radio buttons are processed in a separate view.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitgump"></a>
## UO.WaitGump

[Українська](UO-Topic-gumps#uo-waitgump) · [Русский](RU-UO-Topic-gumps#uo-waitgump) · [English](EN-UO-Topic-gumps#uo-waitgump) · [Deutsch](DE-UO-Topic-gumps#uo-waitgump) · [Français](FR-UO-Topic-gumps#uo-waitgump) · [Italiano](IT-UO-Topic-gumps#uo-waitgump) · [Español](ES-UO-Topic-gumps#uo-waitgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgump) · [日本語](JA-UO-Topic-gumps#uo-waitgump) · [한국어](KO-UO-Topic-gumps#uo-waitgump)

<a name="uo-waitgump-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Registers a sequence of one-time responses to buttons. The script continues running immediately; the absence of a window does not cause a 30-second delay.

<a name="uo-waitgump-parameters"></a>
### Parameters

- `triggerId` — int ButtonID or numeric string. One line can contain a sequence through | or a comma. Forms with 2..16 arguments take a sequence; they also allow arrays and nested sequences. All ID are sorted out before registration. An empty sequence, more than 256 of pending client buttons, or nesting of more than 32 levels will cause an error without partial registration.
- `Value` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger1` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger2` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger3` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger4` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger5` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger6` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger7` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger8` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger9` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger10` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger11` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger12` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger13` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger14` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger15` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.
- `trigger16` — Sequence element: int ButtonID, numeric string, string with |/comma, or Array of such elements. The order is from left to right. General boundaries and rules triggerId apply. Value is the name of the only parameter of the form object?, which also accepts an array.

<a name="uo-waitgump-return-value"></a>
### Return value

void - returns nothing: neither success, nor a new value, nor server confirmation.

<a name="uo-waitgump-behavior"></a>
### Behavior

- Looks for a real Activate button with the desired ButtonID; Buttons for switching pages and windows without the required button are skipped. Subsequent ID do not bypass the first one waiting. For one markup delivery - no more than one response in one window. The updated markup can use the same window object.
- The next WaitGump of the same script completes its pending sequence. The search is not limited to GumpID: use NumGumpButton or SendGumpSelect for precise selection. ButtonID=0 will only work if there is an existing Activate button with ID 0; This is not a universal closure.
- Normal completion of the procedure saves the wait. Canceling an owner or Terminate with its name removes its pendings; TerminateAll deletes everything, including those remaining after completion of procedures. Changing the world clears the queue. Expectations are not saved to the profile.

<a name="uo-waitgump-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-waitgump-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitGump");
UO.WaitGump(100);
```

<a name="uo-waitgump-1-one-answer---direct-script"></a>
#### 1. One answer - direct script

**Parameters and execution flow:**

- 100 — ButtonID of the response. WaitGump registers it before UseObject; further execution does not mean that the server has already accepted the response.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

<a name="uo-waitgump-2-multiple-steps---script-function"></a>
#### 2. Multiple Steps - Script Function

**Parameters and execution flow:**

- 7, 22 and 1 are the ButtonIDs of the sequential forms. These ID are checked in order. The number of arguments does not specify the delay; the call logs the entire sequence.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-waitgump-3-cancel-expectations---script-class"></a>
#### 3. Cancel Expectations - Script Class

**Parameters and execution flow:**

- The line 7|22|1 specifies the same sequence. TerminateAll then clears all pending gumps and stops all procedures; this is a global action.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

---

<a name="uo-waitgumpcheck"></a>
## UO.WaitGumpCheck

[Українська](UO-Topic-gumps#uo-waitgumpcheck) · [Русский](RU-UO-Topic-gumps#uo-waitgumpcheck) · [English](EN-UO-Topic-gumps#uo-waitgumpcheck) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpcheck) · [Français](FR-UO-Topic-gumps#uo-waitgumpcheck) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpcheck) · [Español](ES-UO-Topic-gumps#uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpcheck) · [日本語](JA-UO-Topic-gumps#uo-waitgumpcheck) · [한국어](KO-UO-Topic-gumps#uo-waitgumpcheck)

<a name="uo-waitgumpcheck-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitGumpCheck(object? arg0, object? arg1);
void UO.WaitGumpCheck(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpCheck(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Changes up to three checkbox fields of the current gump.

<a name="uo-waitgumpcheck-parameters"></a>
### Parameters

- `index` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `index2` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `index3` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `state` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `text` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `state2` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `text2` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `state3` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `text3` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.

<a name="uo-waitgumpcheck-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-waitgumpcheck-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "checkbox", selector, value) for each one. All registered forms are 2, 4 or 6 arguments.
- The name UO.Wait does not mean waiting: there is no blocking and no queue for future gump. If the field is missing, an error is displayed. The button response is not sent.

<a name="uo-waitgumpcheck-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-waitgumpcheck-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="uo-waitgumpcheck-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes up to three checkbox fields of the current gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "checkbox", selector, value) for each one. All registered forms are 2, 4 or 6 arguments.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The name UO.Wait does not mean waiting: there is no blocking and no queue for future gump. If the field is missing, an error is displayed. The button response is not sent.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitgumpentry"></a>
## UO.WaitGumpEntry

[Українська](UO-Topic-gumps#uo-waitgumpentry) · [Русский](RU-UO-Topic-gumps#uo-waitgumpentry) · [English](EN-UO-Topic-gumps#uo-waitgumpentry) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpentry) · [Français](FR-UO-Topic-gumps#uo-waitgumpentry) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpentry) · [Español](ES-UO-Topic-gumps#uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpentry) · [日本語](JA-UO-Topic-gumps#uo-waitgumpentry) · [한국어](KO-UO-Topic-gumps#uo-waitgumpentry)

<a name="uo-waitgumpentry-c-signatures"></a>
### C# signatures

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Changes up to three textentry fields of the current gump.

<a name="uo-waitgumpentry-parameters"></a>
### Parameters

- `index` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `index2` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `index3` — int ID element or zero index, like SetGump. The arguments come in pairs: selector, value.
- `state` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `text` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `state2` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `text2` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `state3` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.
- `text3` — Field value through ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts text.

<a name="uo-waitgumpentry-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-waitgumpentry-behavior"></a>
### Behavior

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.
- The name UO.Wait does not mean waiting: there is no blocking and no queue for future gump. If the field is missing, an error is displayed. The button response is not sent.

<a name="uo-waitgumpentry-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-waitgumpentry-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="uo-waitgumpentry-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Changes up to three textentry fields of the current gump.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- The name UO.Wait does not mean waiting: there is no blocking and no queue for future gump. If the field is missing, an error is displayed. The button response is not sent.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
