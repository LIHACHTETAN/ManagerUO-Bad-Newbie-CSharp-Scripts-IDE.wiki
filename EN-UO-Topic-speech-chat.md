[Українська](UO-Topic-speech-chat) · [Русский](RU-UO-Topic-speech-chat) · [English](EN-UO-Topic-speech-chat) · [Deutsch](DE-UO-Topic-speech-chat) · [Français](FR-UO-Topic-speech-chat) · [Italiano](IT-UO-Topic-speech-chat) · [Español](ES-UO-Topic-speech-chat) · [繁體中文](ZH-TW-UO-Topic-speech-chat) · [日本語](JA-UO-Topic-speech-chat) · [한국어](KO-UO-Topic-speech-chat)

# Speech & Chat

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Character speech, emotions, chat channels and filters. Local message printing in the client is located in Client UI.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Say | [UO.Say](EN-UO-Topic-speech-chat#uo-say) |
| SayU | [UO.SayU](EN-UO-Topic-speech-chat#uo-sayu) |
| UOSay | [UO.UOSay](EN-UO-Topic-speech-chat#uo-uosay) |
| Emote | [UO.EmoteAction](EN-UO-Topic-speech-chat#uo-emoteaction) · [UO.Bow](EN-UO-Topic-speech-chat#uo-bow) · [UO.Salute](EN-UO-Topic-speech-chat#uo-salute) |
| Speech Filters | [UO.FilterSpeech](EN-UO-Topic-speech-chat#uo-filterspeech) |
| Global Chat | [UO.GlobalChatSendMsg](EN-UO-Topic-speech-chat#uo-globalchatsendmsg) · [UO.GlobalChatActiveChannel](EN-UO-Topic-speech-chat#uo-globalchatactivechannel) |
| Channels | [UO.GlobalChatChannelsList](EN-UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](EN-UO-Topic-speech-chat#uo-globalchatleavechannel) |
| Ignore Users | [UO.AddChatUserIgnore](EN-UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](EN-UO-Topic-speech-chat#uo-clearchatuserignore) |

<a id="все-команды-темы"></a>
## All theme commands

### Speech

[UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.SayU](EN-UO-Topic-speech-chat#uo-sayu) · [UO.UOSay](EN-UO-Topic-speech-chat#uo-uosay) · [UO.UOSayColor](EN-UO-Topic-speech-chat#uo-uosaycolor) · [UO.Msg](EN-UO-Topic-speech-chat#uo-msg) · [UO.UOAMessage](EN-UO-Topic-speech-chat#uo-uoamessage) · [UO.FixTalk](EN-UO-Topic-speech-chat#uo-fixtalk)

### Emote

[UO.Bow](EN-UO-Topic-speech-chat#uo-bow) · [UO.Salute](EN-UO-Topic-speech-chat#uo-salute) · [UO.EmoteAction](EN-UO-Topic-speech-chat#uo-emoteaction)

### Filters / Channels

[UO.FilterSpeech](EN-UO-Topic-speech-chat#uo-filterspeech) · [UO.AddChatUserIgnore](EN-UO-Topic-speech-chat#uo-addchatuserignore) · [UO.ClearChatUserIgnore](EN-UO-Topic-speech-chat#uo-clearchatuserignore) · [UO.GlobalChatActiveChannel](EN-UO-Topic-speech-chat#uo-globalchatactivechannel) · [UO.GlobalChatChannelsList](EN-UO-Topic-speech-chat#uo-globalchatchannelslist) · [UO.GlobalChatJoinChannel](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [UO.GlobalChatLeaveChannel](EN-UO-Topic-speech-chat#uo-globalchatleavechannel) · [UO.GlobalChatSendMsg](EN-UO-Topic-speech-chat#uo-globalchatsendmsg)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.Say

[Parameters, result and all scenarios](EN-UO-Topic-speech-chat#uo-say)

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GlobalChatSendMsg

[Parameters, result and all scenarios](EN-UO-Topic-speech-chat#uo-globalchatsendmsg)

```csharp
UO.GlobalChatSendMsg("Hello");
```

## Complete command reference

---

<a name="uo-addchatuserignore"></a>
## UO.AddChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-addchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-addchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-addchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-addchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-addchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-addchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-addchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-addchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-addchatuserignore)

<a name="uo-addchatuserignore-c-signatures"></a>
### C# signatures

```csharp
void UO.AddChatUserIgnore(object? userName);
```

Adds the sender's name to the local log message filtering list. The filter operates on this client and does not send a request to the server.

<a name="uo-addchatuserignore-parameters"></a>
### Parameters

- `userName` is the name of the log sender. A value that is empty or contains spaces is ignored; edge spaces are removed.

<a name="uo-addchatuserignore-return-value"></a>
### Return value

`void`. The command does not return a successful addition.

<a name="uo-addchatuserignore-behavior"></a>
### Behavior

- The sender name comparison is not case sensitive. Messages from a matched name are hidden by a local log filter; This is not blocking a player on the server. `UO.ClearChatUserIgnore()` clears the entire local list of names. Clearing the filter does not restore records that have already been excluded from display.

<a name="uo-addchatuserignore-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-addchatuserignore-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-1-hide-new-log-entries-under-this-name-in-the-current-tenant---direct-script"></a>
#### 1. Hide new log entries under this name in the current tenant. - direct script

**Parameters and execution flow:**

- Hide new log entries under this name in the current tenant.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="uo-addchatuserignore-2-pass-the-name-via-a-string-variable---script-function"></a>
#### 2. Pass the name via a string variable. - script function

**Parameters and execution flow:**

- Pass the name via a string variable.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

<a name="uo-addchatuserignore-3-add-two-names-to-the-local-filter-the-call-does-not-block-them-on-the-server---script-class"></a>
#### 3. Add two names to the local filter; the call does not block them on the server. - script class

**Parameters and execution flow:**

- Add two names to the local filter; the call does not block them on the server.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addchatuserignore-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
#### `UO.AddChatUserIgnore(userName)` — `UO.AddChatUserIgnore(Any)`

**Parameters:** `userName` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-0#helper-09563d39850bb9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](EN-Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-bow"></a>
## UO.Bow

[Українська](UO-Topic-speech-chat#uo-bow) · [Русский](RU-UO-Topic-speech-chat#uo-bow) · [English](EN-UO-Topic-speech-chat#uo-bow) · [Deutsch](DE-UO-Topic-speech-chat#uo-bow) · [Français](FR-UO-Topic-speech-chat#uo-bow) · [Italiano](IT-UO-Topic-speech-chat#uo-bow) · [Español](ES-UO-Topic-speech-chat#uo-bow) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-bow) · [日本語](JA-UO-Topic-speech-chat#uo-bow) · [한국어](KO-UO-Topic-speech-chat#uo-bow)

<a name="uo-bow-c-signatures"></a>
### C# signatures

```csharp
void UO.Bow();
```

Sends the bow character's action via GameActions.EmoteAction.

<a name="uo-bow-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-bow-return-value"></a>
### Return value

void - no return value.

<a name="uo-bow-behavior"></a>
### Behavior

- This is the character's animation/action. The command does not return a server confirmation and does not wait for the animation to finish.

<a name="uo-bow-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-bow-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="uo-bow-1-bow---direct-script"></a>
#### 1. Bow - direct script

**Parameters and execution flow:**

- Send one bow.

```csharp
UO.Bow();
```

<a name="uo-bow-2-bow-when-connecting---script-function"></a>
#### 2. Bow when connecting - script function

**Parameters and execution flow:**

- Checking the connection precedes sending the action.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-bow-3-hello-procedure---script-class"></a>
#### 3. Hello Procedure - Script Class

**Parameters and execution flow:**

- The fully declared procedure dispatches the same action.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-bow-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](EN-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearchatuserignore"></a>
## UO.ClearChatUserIgnore

[Українська](UO-Topic-speech-chat#uo-clearchatuserignore) · [Русский](RU-UO-Topic-speech-chat#uo-clearchatuserignore) · [English](EN-UO-Topic-speech-chat#uo-clearchatuserignore) · [Deutsch](DE-UO-Topic-speech-chat#uo-clearchatuserignore) · [Français](FR-UO-Topic-speech-chat#uo-clearchatuserignore) · [Italiano](IT-UO-Topic-speech-chat#uo-clearchatuserignore) · [Español](ES-UO-Topic-speech-chat#uo-clearchatuserignore) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-clearchatuserignore) · [日本語](JA-UO-Topic-speech-chat#uo-clearchatuserignore) · [한국어](KO-UO-Topic-speech-chat#uo-clearchatuserignore)

<a name="uo-clearchatuserignore-c-signatures"></a>
### C# signatures

```csharp
void UO.ClearChatUserIgnore();
```

Removes all case-insensitive sender name filters JournalManager.

<a name="uo-clearchatuserignore-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-clearchatuserignore-return-value"></a>
### Return value

void - no return value.

<a name="uo-clearchatuserignore-behavior"></a>
### Behavior

- Removing filters does not delete history entries or cancel AddJournalIgnore text filters.

<a name="uo-clearchatuserignore-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-clearchatuserignore-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.ClearChatUserIgnore");
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-1-clear-state---direct-script"></a>
#### 1. Clear state - direct script

**Parameters and execution flow:**

- Removes all case-insensitive sender name filters JournalManager.

```csharp
UO.ClearChatUserIgnore();
```

<a name="uo-clearchatuserignore-2-clear-after-setup---script-function"></a>
#### 2. Clear after setup - script function

**Parameters and execution flow:**

- Re-enable display of messages on behalf of Vendor.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddChatUserIgnore("Vendor");
    UO.ClearChatUserIgnore();
    return null;
}
```

<a name="uo-clearchatuserignore-3-re-purge---script-class"></a>
#### 3. Re-Purge - Script Class

**Parameters and execution flow:**

- Clearing an empty set is acceptable and does not create a new setting.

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
        UO.ClearChatUserIgnore();
        UO.ClearChatUserIgnore();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearchatuserignore-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-clearchatuserignore-uoclearchatuserignore--uoclearchatuserignore"></a>
#### `UO.ClearChatUserIgnore()` — `UO.ClearChatUserIgnore()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-55c3395fc29a09fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearChatUserIgnore`](EN-Runtime-Helpers-D#helper-df67821e71bcc138): `bridge.ClearChatUserIgnore()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-emoteaction"></a>
## UO.EmoteAction

[Українська](UO-Topic-speech-chat#uo-emoteaction) · [Русский](RU-UO-Topic-speech-chat#uo-emoteaction) · [English](EN-UO-Topic-speech-chat#uo-emoteaction) · [Deutsch](DE-UO-Topic-speech-chat#uo-emoteaction) · [Français](FR-UO-Topic-speech-chat#uo-emoteaction) · [Italiano](IT-UO-Topic-speech-chat#uo-emoteaction) · [Español](ES-UO-Topic-speech-chat#uo-emoteaction) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-emoteaction) · [日本語](JA-UO-Topic-speech-chat#uo-emoteaction) · [한국어](KO-UO-Topic-speech-chat#uo-emoteaction)

<a name="uo-emoteaction-c-signatures"></a>
### C# signatures

```csharp
void UO.EmoteAction(object? action);
```

Sends the character action/animation string name to GameActions.EmoteAction.

<a name="uo-emoteaction-parameters"></a>
### Parameters

- `action` — Action name, such as bow or salute; is converted to string. Action recognition is performed by GameActions.

<a name="uo-emoteaction-return-value"></a>
### Return value

void - no return value.

<a name="uo-emoteaction-behavior"></a>
### Behavior

- This is a character action, not printing a phrase into a journal. The command does not return a server confirmation and does not wait for animation.

<a name="uo-emoteaction-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-emoteaction-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-1-bow---direct-script"></a>
#### 1. Bow - direct script

**Parameters and execution flow:**

- The action name is bow.

```csharp
UO.EmoteAction("bow");
```

<a name="uo-emoteaction-2-welcome--script-function"></a>
#### 2. Welcome — script function

**Parameters and execution flow:**

- The action name salute is passed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="uo-emoteaction-3-name-from-variable---script-class"></a>
#### 3. Name from variable - script class

**Parameters and execution flow:**

- The action string is passed without assigning an object target.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-emoteaction-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**Parameters:** `action` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](EN-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-filterspeech"></a>
## UO.FilterSpeech

[Українська](UO-Topic-speech-chat#uo-filterspeech) · [Русский](RU-UO-Topic-speech-chat#uo-filterspeech) · [English](EN-UO-Topic-speech-chat#uo-filterspeech) · [Deutsch](DE-UO-Topic-speech-chat#uo-filterspeech) · [Français](FR-UO-Topic-speech-chat#uo-filterspeech) · [Italiano](IT-UO-Topic-speech-chat#uo-filterspeech) · [Español](ES-UO-Topic-speech-chat#uo-filterspeech) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-filterspeech) · [日本語](JA-UO-Topic-speech-chat#uo-filterspeech) · [한국어](KO-UO-Topic-speech-chat#uo-filterspeech)

<a name="uo-filterspeech-c-signatures"></a>
### C# signatures

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

Enables or disables the client speech filter.

<a name="uo-filterspeech-parameters"></a>
### Parameters

- `enabled` — Optional value: without an argument, the filter is turned on; 0 turns off, non-zero int turns on.

<a name="uo-filterspeech-return-value"></a>
### Return value

void - no return value.

<a name="uo-filterspeech-behavior"></a>
### Behavior

- Writes the normalized flag to the runtime state and passes it to the manager. The filter affects the client's processing; server events and other log settings remain separate.

<a name="uo-filterspeech-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-filterspeech-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="uo-filterspeech-1-enable-without-argument---direct-script"></a>
#### 1. Enable without argument - direct script

**Parameters and execution flow:**

- A zero number of arguments means include, not read.

```csharp
UO.FilterSpeech();
```

<a name="uo-filterspeech-2-turn-off---script-function"></a>
#### 2. Turn off - script function

**Parameters and execution flow:**

- An explicit 0 turns off the client filter.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="uo-filterspeech-3-turn-on-and-then-turn-off---script-class"></a>
#### 3. Turn On and Then Turn Off - Script Class

**Parameters and execution flow:**

- The filter turns on and clearly returns to the off state.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-filterspeech-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-filterspeech-uofilterspeech--uofilterspeech"></a>
#### `UO.FilterSpeech()` — `UO.FilterSpeech()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](EN-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a name="uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
#### `UO.FilterSpeech(enabled)` — `UO.FilterSpeech(Any)`

**Parameters:** `enabled` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](EN-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](EN-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fixtalk"></a>
## UO.FixTalk

[Українська](UO-Topic-speech-chat#uo-fixtalk) · [Русский](RU-UO-Topic-speech-chat#uo-fixtalk) · [English](EN-UO-Topic-speech-chat#uo-fixtalk) · [Deutsch](DE-UO-Topic-speech-chat#uo-fixtalk) · [Français](FR-UO-Topic-speech-chat#uo-fixtalk) · [Italiano](IT-UO-Topic-speech-chat#uo-fixtalk) · [Español](ES-UO-Topic-speech-chat#uo-fixtalk) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-fixtalk) · [日本語](JA-UO-Topic-speech-chat#uo-fixtalk) · [한국어](KO-UO-Topic-speech-chat#uo-fixtalk)

<a name="uo-fixtalk-c-signatures"></a>
### C# signatures

```csharp
void UO.FixTalk();
```

Prints a notice that the legacy native client patch FixTalk is not required by ClassicUO.

<a name="uo-fixtalk-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-fixtalk-return-value"></a>
### Return value

void - no return value.

<a name="uo-fixtalk-behavior"></a>
### Behavior

- The ExecuteLegacyManualAlias branch only calls SystemMessage. It does not correct motion, speech, containers, or network protocol.

<a name="uo-fixtalk-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-fixtalk-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.FixTalk");
UO.FixTalk();
```

<a name="uo-fixtalk-1-compatibility-notice---direct-script"></a>
#### 1. Compatibility Notice - Direct Script

**Parameters and execution flow:**

- The message describes the lack of need for the old patch.

```csharp
UO.FixTalk();
```

<a name="uo-fixtalk-2-call-in-procedure---script-function"></a>
#### 2. Call in procedure - script function

**Parameters and execution flow:**

- The compatibility procedure does not change the game world.

```csharp
return  RunScenario();
 object? RunScenario()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixTalk();
}
```

<a name="uo-fixtalk-3-script-continuation---script-class"></a>
#### 3. Script Continuation - Script Class

**Parameters and execution flow:**

- After the diagnostic message, execution continues.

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
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fixtalk-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-fixtalk-uofixtalk--uofixtalk"></a>
#### `UO.FixTalk()` — `UO.FixTalk()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-0#helper-0801ea8753b9905a).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](EN-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.")`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "boxhack":

                case "fixtalk":

                case "fixwalk":

                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatactivechannel"></a>
## UO.GlobalChatActiveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatactivechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatactivechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatactivechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatactivechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatactivechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatactivechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatactivechannel)

<a name="uo-globalchatactivechannel-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Reads ChatManager.CurrentChannelName.

<a name="uo-globalchatactivechannel-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-globalchatactivechannel-return-value"></a>
### Return value

string - CurrentChannelName or an empty line if the channel is not selected.

<a name="uo-globalchatactivechannel-behavior"></a>
### Behavior

- Reads ChatManager.CurrentChannelName. Empty line - no name, no error code; the channel itself is not entered.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-globalchatactivechannel-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-globalchatactivechannel-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GlobalChatActiveChannel();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatactivechannel-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Reads ChatManager.CurrentChannelName.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

<a name="uo-globalchatactivechannel-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Reads ChatManager.CurrentChannelName. Empty line - no name, no error code; the channel itself is not entered.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatactivechannel-3-full-helper-function---script-class"></a>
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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatactivechannel-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-globalchatactivechannel-uoglobalchatactivechannel--uoglobalchatactivechannel"></a>
#### `UO.GlobalChatActiveChannel()` — `UO.GlobalChatActiveChannel()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-f699f03db152709c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatActiveChannel`](EN-Runtime-Helpers-1#helper-1d3bf3541ea9ea75): `bridge.GlobalChatActiveChannel()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "globalchatactivechannel": return new InjectionValue(bridge.GlobalChatActiveChannel());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatchannelslist"></a>
## UO.GlobalChatChannelsList

[Українська](UO-Topic-speech-chat#uo-globalchatchannelslist) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatchannelslist) · [English](EN-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Français](FR-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatchannelslist) · [Español](ES-UO-Topic-speech-chat#uo-globalchatchannelslist) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatchannelslist) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatchannelslist) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatchannelslist)

<a name="uo-globalchatchannelslist-c-signatures"></a>
### C# signatures

```csharp
dynamic UO.GlobalChatChannelsList();
```

Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).

<a name="uo-globalchatchannelslist-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-globalchatchannelslist-return-value"></a>
### Return value

Array of channel name strings, sorted by name. An empty local table produces an empty array.

<a name="uo-globalchatchannelslist-behavior"></a>
### Behavior

- Bridge returns ChatManager.Channels.Keys.OrderBy(name => name). The list is known to the client and may not be complete until the server updates.
- Reads the current local state. There is no package, target or automatic update; individual reads may see different states.

<a name="uo-globalchatchannelslist-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-globalchatchannelslist-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The result of one call is printed in the journal. A number is not converted to `bool`; an array is displayed as its element count.

```csharp
object? result = UO.GlobalChatChannelsList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-globalchatchannelslist-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Bridge returns ChatManager.Channels.Keys.OrderBy(name => name).

```csharp
var channels = UO.GlobalChatChannelsList();
UO.Print(UO.GetArrayLength(channels));
```

<a name="uo-globalchatchannelslist-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Bridge returns ChatManager.Channels.Keys.OrderBy(name => name). The list is known to the client and may not be complete until the server updates.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var channels = UO.GlobalChatChannelsList();
    if (Truth(UO.GetArrayLength(channels) > 0))
    {
        UO.Print(channels[0]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatchannelslist-3-full-helper-function---script-class"></a>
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
        var before = UO.GlobalChatChannelsList();
        UO.Wait(500);
        var after = UO.GlobalChatChannelsList();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatchannelslist-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-globalchatchannelslist-uoglobalchatchannelslist--uoglobalchatchannelslist"></a>
#### `UO.GlobalChatChannelsList()` — `UO.GlobalChatChannelsList()`

**Parameters:** No parameters.

**Result:** `dynamic` / `Any`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-A#helper-ab8887dbb9e34da5).
- [`InjectionScript.Runtime.InjectionApiUO.StringArray`](EN-Runtime-Helpers-D#helper-da043bae27ec249f): `StringArray(bridge.GlobalChatChannels())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatChannels`](EN-Runtime-Helpers-1#helper-118ee599099eb245): `bridge.GlobalChatChannels()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "globalchatchannelslist": return StringArray(bridge.GlobalChatChannels());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatjoinchannel"></a>
## UO.GlobalChatJoinChannel

[Українська](UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatjoinchannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatjoinchannel)

<a name="uo-globalchatjoinchannel-c-signatures"></a>
### C# signatures

```csharp
void UO.GlobalChatJoinChannel(object? chName);
```

Requests entry into the global chat channel.

<a name="uo-globalchatjoinchannel-parameters"></a>
### Parameters

- `chName` — Text through ToString; saved as transmitted.

<a name="uo-globalchatjoinchannel-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-globalchatjoinchannel-behavior"></a>
### Behavior

- Sends a Send_ChatJoinCommand with the given channel name. The presence of a channel and permission to enter is determined by the server. The name of the local active channel is read separately.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-globalchatjoinchannel-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-globalchatjoinchannel-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GlobalChatJoinChannel");
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests entry into the global chat channel.

```csharp
UO.GlobalChatJoinChannel("General");
```

<a name="uo-globalchatjoinchannel-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Sends a Send_ChatJoinCommand with the given channel name. The presence of a channel and permission to enter is determined by the server. The name of the local active channel is read separately.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "General";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatJoinChannel(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatjoinchannel-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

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
        SendText("General");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatJoinChannel(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatjoinchannel-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-globalchatjoinchannel-uoglobalchatjoinchannelchname--uoglobalchatjoinchannelany"></a>
#### `UO.GlobalChatJoinChannel(chName)` — `UO.GlobalChatJoinChannel(Any)`

**Parameters:** `chName` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-2#helper-22e59a9eced3b948).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatJoin`](EN-Runtime-Helpers-8#helper-8dde0acad3ce0eab): `bridge.GlobalChatJoin(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "globalchatjoinchannel": bridge.GlobalChatJoin(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatleavechannel"></a>
## UO.GlobalChatLeaveChannel

[Українська](UO-Topic-speech-chat#uo-globalchatleavechannel) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatleavechannel) · [English](EN-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Français](FR-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatleavechannel) · [Español](ES-UO-Topic-speech-chat#uo-globalchatleavechannel) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatleavechannel) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatleavechannel) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatleavechannel)

<a name="uo-globalchatleavechannel-c-signatures"></a>
### C# signatures

```csharp
void UO.GlobalChatLeaveChannel();
```

Requests to leave the global chat channel.

<a name="uo-globalchatleavechannel-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-globalchatleavechannel-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-globalchatleavechannel-behavior"></a>
### Behavior

- GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="uo-globalchatleavechannel-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-globalchatleavechannel-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GlobalChatLeaveChannel");
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests to leave the global chat channel.

```csharp
UO.GlobalChatLeaveChannel();
```

<a name="uo-globalchatleavechannel-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- GlobalChatLeave sends Send_ChatLeaveChannelCommand. The local channel name will change after the chat data is processed.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GlobalChatActiveChannel());
    UO.GlobalChatLeaveChannel();
    return null;
}
```

<a name="uo-globalchatleavechannel-3-full-helper-function---script-class"></a>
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
        UO.GlobalChatLeaveChannel();
        UO.Wait(500);
        UO.Print(UO.GlobalChatActiveChannel());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatleavechannel-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-globalchatleavechannel-uoglobalchatleavechannel--uoglobalchatleavechannel"></a>
#### `UO.GlobalChatLeaveChannel()` — `UO.GlobalChatLeaveChannel()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-F#helper-f22f86662f5910e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatLeave`](EN-Runtime-Helpers-A#helper-a07dd956e0152d3b): `bridge.GlobalChatLeave()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "globalchatleavechannel": bridge.GlobalChatLeave(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-globalchatsendmsg"></a>
## UO.GlobalChatSendMsg

[Українська](UO-Topic-speech-chat#uo-globalchatsendmsg) · [Русский](RU-UO-Topic-speech-chat#uo-globalchatsendmsg) · [English](EN-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Deutsch](DE-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Français](FR-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Italiano](IT-UO-Topic-speech-chat#uo-globalchatsendmsg) · [Español](ES-UO-Topic-speech-chat#uo-globalchatsendmsg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-globalchatsendmsg) · [日本語](JA-UO-Topic-speech-chat#uo-globalchatsendmsg) · [한국어](KO-UO-Topic-speech-chat#uo-globalchatsendmsg)

<a name="uo-globalchatsendmsg-c-signatures"></a>
### C# signatures

```csharp
void UO.GlobalChatSendMsg(object? msgText);
```

Sends a message to the global chat.

<a name="uo-globalchatsendmsg-parameters"></a>
### Parameters

- `msgText` — Text through ToString; saved as transmitted.

<a name="uo-globalchatsendmsg-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-globalchatsendmsg-behavior"></a>
### Behavior

- Sends a Send_ChatMessageCommand with the transmitted text. The channel uses the client/server chat state; the team does not choose the channel itself.
- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

<a name="uo-globalchatsendmsg-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-globalchatsendmsg-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.GlobalChatSendMsg");
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Sends a message to the global chat.

```csharp
UO.GlobalChatSendMsg("Hello");
```

<a name="uo-globalchatsendmsg-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Sends a Send_ChatMessageCommand with the transmitted text. The channel uses the client/server chat state; the team does not choose the channel itself.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-globalchatsendmsg-3-full-helper-function---script-class"></a>
#### 3. Full Helper Function - Script Class

**Parameters and execution flow:**

- Bridge sends the request on the game thread. Server rules apply; There is no built-in waiting for confirmation.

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
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-globalchatsendmsg-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-globalchatsendmsg-uoglobalchatsendmsgmsgtext--uoglobalchatsendmsgany"></a>
#### `UO.GlobalChatSendMsg(msgText)` — `UO.GlobalChatSendMsg(Any)`

**Parameters:** `msgText` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-6#helper-6a1f49a0b42e2c49).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GlobalChatSend`](EN-Runtime-Helpers-F#helper-f754b355dd89436c): `bridge.GlobalChatSend(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "globalchatsendmsg": bridge.GlobalChatSend(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-msg"></a>
## UO.Msg

[Українська](UO-Topic-speech-chat#uo-msg) · [Русский](RU-UO-Topic-speech-chat#uo-msg) · [English](EN-UO-Topic-speech-chat#uo-msg) · [Deutsch](DE-UO-Topic-speech-chat#uo-msg) · [Français](FR-UO-Topic-speech-chat#uo-msg) · [Italiano](IT-UO-Topic-speech-chat#uo-msg) · [Español](ES-UO-Topic-speech-chat#uo-msg) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-msg) · [日本語](JA-UO-Topic-speech-chat#uo-msg) · [한국어](KO-UO-Topic-speech-chat#uo-msg)

<a name="uo-msg-c-signatures"></a>
### C# signatures

```csharp
void UO.Msg(object? message);
```

Shows a local message about script progress or stopping condition. You see it, not other players.

<a name="uo-msg-parameters"></a>
### Parameters

<a name="uo-msg-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-msg-behavior"></a>
### Behavior

- The message goes to the lower left area of ​​the game window and the local log. A copy is available in output IDE. In the manager's general log, enable the script message filter: the entry is available without the game window. The server system message filter does not select such records. The network voice packet is not sent. For the inscription above the head there is UO.CharPrint.
- `UO.Print` adds a new entry to the game message log: first read or save the desired search string/result, then record the diagnostic message. In a fast loop, record messages when changes occur rather than every iteration.
- Without color, hue 0x03B2 is used. UO.Print(text, color) accepts text first; UO.ColorPrint(color, text) – color first.
- Despite the Server in the name or the similarity to a network message, the command only prints local text. To speak to the world, use UO.Say.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-msg-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-msg-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement and has no return value (`void`). The message text appears directly in the call.

```csharp
UO.Msg("Hello from C#");
```

<a name="uo-msg-1-brief-report---direct-script"></a>
#### 1. Brief report - direct script

**Parameters and execution flow:**

- processed=12 — demo number of items already processed. Convert.ToString turns it into a string. This example only reports a number; it does not transfer the objects themselves.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-msg-2-overload-warning---script-function"></a>
#### 2. Overload Warning - Script Function

**Parameters and execution flow:**

- The character's weight and maximum are read. A zero/unknown maximum is not considered an overload. If weight >= maximum, one line is printed and Main ends; items are not thrown away.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-msg-3-report-weight-changes-only---script-class"></a>
#### 3. Report Weight Changes Only - Script Class

**Parameters and execution flow:**

- Main remembers the weight, waits 1000 milliseconds, and calls the fully declared ReportWeight. The assistant prints only if the weight has changed and returns the new weight for the next check. It does not itself create an infinite loop.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-msg-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**Parameters:** `message` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](EN-Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](EN-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-salute"></a>
## UO.Salute

[Українська](UO-Topic-speech-chat#uo-salute) · [Русский](RU-UO-Topic-speech-chat#uo-salute) · [English](EN-UO-Topic-speech-chat#uo-salute) · [Deutsch](DE-UO-Topic-speech-chat#uo-salute) · [Français](FR-UO-Topic-speech-chat#uo-salute) · [Italiano](IT-UO-Topic-speech-chat#uo-salute) · [Español](ES-UO-Topic-speech-chat#uo-salute) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-salute) · [日本語](JA-UO-Topic-speech-chat#uo-salute) · [한국어](KO-UO-Topic-speech-chat#uo-salute)

<a name="uo-salute-c-signatures"></a>
### C# signatures

```csharp
void UO.Salute();
```

Requests a greeting animation.

<a name="uo-salute-parameters"></a>
### Parameters

There are no parameters.

<a name="uo-salute-return-value"></a>
### Return value

void - no value. Call on a separate line; completion does not confirm the server's action.

<a name="uo-salute-behavior"></a>
### Behavior

- Salute calls GameActions.EmoteAction("salute") via Invoke. This is a character action, not UO.Say text.
- In the examples, UO.Wait specifies only a script pause; the end of the pause does not prove that the server has completed the request.

<a name="uo-salute-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-salute-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Salute");
UO.Salute();
```

<a name="uo-salute-1-direct-call---direct-script"></a>
#### 1. Direct call - direct script

**Parameters and execution flow:**

- Requests a greeting animation.

```csharp
UO.Salute();
```

<a name="uo-salute-2-explicit-option---script-function"></a>
#### 2. Explicit option - script function

**Parameters and execution flow:**

- Salute calls GameActions.EmoteAction("salute") via Invoke. This is a character action, not UO.Say text.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.Salute();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-salute-3-full-helper-function---script-class"></a>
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
        UO.Salute();
        UO.Wait(1000);
        UO.Print("Salute requested");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-salute-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-salute-uosalute--uosalute"></a>
#### `UO.Salute()` — `UO.Salute()`

**Parameters:** No parameters.

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-b3399a6a704b1b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Salute`](EN-Runtime-Helpers-8#helper-8bbd2de8d27cc8d9): `bridge.Salute()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "salute": bridge.Salute(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-say"></a>
## UO.Say

[Українська](UO-Topic-speech-chat#uo-say) · [Русский](RU-UO-Topic-speech-chat#uo-say) · [English](EN-UO-Topic-speech-chat#uo-say) · [Deutsch](DE-UO-Topic-speech-chat#uo-say) · [Français](FR-UO-Topic-speech-chat#uo-say) · [Italiano](IT-UO-Topic-speech-chat#uo-say) · [Español](ES-UO-Topic-speech-chat#uo-say) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-say) · [日本語](JA-UO-Topic-speech-chat#uo-say) · [한국어](KO-UO-Topic-speech-chat#uo-say)

<a name="uo-say-c-signatures"></a>
### C# signatures

```csharp
void UO.Say(object? message);
```

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.

<a name="uo-say-parameters"></a>
### Parameters

<a name="uo-say-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-say-behavior"></a>
### Behavior

- For protocol version 2.0.0 and later, the client sends Unicode speech; for the older one - ASCII speech. The name SayU does not force the old protocol to Unicode. Without an explicit color, SpeechHue of the profile is taken; 0xFFFF in UO.UOSayColor also selects this color. The text is sent to the server, but the script does not execute it as code.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-say-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-say-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.Say");
UO.Say("bank");
```

<a name="uo-say-1-contact-a-banker---direct-script"></a>
#### 1. Contact a banker - direct script

**Parameters and execution flow:**

- Connected is checked before sending. bank is one line of speech, not the name API. To open a bank you usually need a suitable NPC nearby; if the server uses a different phrase, replace it.

```csharp
if (Truth(UO.Connected()))
{
    UO.Say("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-2-command-to-a-pet-selected-by-name---script-function"></a>
#### 2. Command to a pet selected by name - script function

**Parameters and execution flow:**

- petName is the name of your pet, here Shadow. It makes up one line Shadow follow me. This is an order for your pet to follow you, rather than UO.Follow, which moves your character.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.Say(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-say-3-ask-bank-only-when-overloaded---script-class"></a>
#### 3. Ask bank only when overloaded - script class

**Parameters and execution flow:**

- RequestBankIfHeavy checks connection and reliable positive maximum weight. Only when overloaded, it sends bank and returns 1 as a sign of a sent request. 0—request not sent. This result belongs to the assistant, not the speech command.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.Say("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-say-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-say-uosaymessage--uosaystring"></a>
#### `UO.Say(message)` — `UO.Say(String)`

**Parameters:** `message` (String)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.Say`](EN-Runtime-Helpers-7#helper-768e8e197d391cd4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](EN-Runtime-Helpers-8#helper-8bd8b705484ddc52): `bridge.Say(message)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
public void Say(string message) => bridge.Say(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sayu"></a>
## UO.SayU

[Українська](UO-Topic-speech-chat#uo-sayu) · [Русский](RU-UO-Topic-speech-chat#uo-sayu) · [English](EN-UO-Topic-speech-chat#uo-sayu) · [Deutsch](DE-UO-Topic-speech-chat#uo-sayu) · [Français](FR-UO-Topic-speech-chat#uo-sayu) · [Italiano](IT-UO-Topic-speech-chat#uo-sayu) · [Español](ES-UO-Topic-speech-chat#uo-sayu) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-sayu) · [日本語](JA-UO-Topic-speech-chat#uo-sayu) · [한국어](KO-UO-Topic-speech-chat#uo-sayu)

<a name="uo-sayu-c-signatures"></a>
### C# signatures

```csharp
void UO.SayU(object? text);
```

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.

<a name="uo-sayu-parameters"></a>
### Parameters

<a name="uo-sayu-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-sayu-behavior"></a>
### Behavior

- For protocol version 2.0.0 and later, the client sends Unicode speech; for the older one - ASCII speech. The name SayU does not force the old protocol to Unicode. Without an explicit color, SpeechHue of the profile is taken; 0xFFFF in UO.UOSayColor also selects this color. The text is sent to the server, but the script does not execute it as code.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-sayu-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-sayu-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.SayU");
UO.SayU("bank");
```

<a name="uo-sayu-1-contact-a-banker---direct-script"></a>
#### 1. Contact a banker - direct script

**Parameters and execution flow:**

- Connected is checked before sending. bank is one line of speech, not the name API. To open a bank you usually need a suitable NPC nearby; if the server uses a different phrase, replace it.

```csharp
if (Truth(UO.Connected()))
{
    UO.SayU("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-2-command-to-a-pet-selected-by-name---script-function"></a>
#### 2. Command to a pet selected by name - script function

**Parameters and execution flow:**

- petName is the name of your pet, here Shadow. It makes up one line Shadow follow me. This is an order for your pet to follow you, rather than UO.Follow, which moves your character.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.SayU(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sayu-3-ask-bank-only-when-overloaded---script-class"></a>
#### 3. Ask bank only when overloaded - script class

**Parameters and execution flow:**

- RequestBankIfHeavy checks connection and reliable positive maximum weight. Only when overloaded, it sends bank and returns 1 as a sign of a sent request. 0—request not sent. This result belongs to the assistant, not the speech command.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.SayU("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sayu-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-sayu-uosayutext--uosayuany"></a>
#### `UO.SayU(text)` — `UO.SayU(Any)`

**Parameters:** `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-4#helper-42b888ecdbe82df7).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](EN-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](EN-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "sayu": Say(arguments.Length > 0 ? arguments[0].ToString() : string.Empty); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uoamessage"></a>
## UO.UOAMessage

[Українська](UO-Topic-speech-chat#uo-uoamessage) · [Русский](RU-UO-Topic-speech-chat#uo-uoamessage) · [English](EN-UO-Topic-speech-chat#uo-uoamessage) · [Deutsch](DE-UO-Topic-speech-chat#uo-uoamessage) · [Français](FR-UO-Topic-speech-chat#uo-uoamessage) · [Italiano](IT-UO-Topic-speech-chat#uo-uoamessage) · [Español](ES-UO-Topic-speech-chat#uo-uoamessage) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uoamessage) · [日本語](JA-UO-Topic-speech-chat#uo-uoamessage) · [한국어](KO-UO-Topic-speech-chat#uo-uoamessage)

<a name="uo-uoamessage-c-signatures"></a>
### C# signatures

```csharp
void UO.UOAMessage(object? text);
```

Prints a local message in ClassicUO with hue set to UO.FontColor. Suitable for script notifications about inventory, route status or stage completion.

<a name="uo-uoamessage-parameters"></a>
### Parameters

<a name="uo-uoamessage-return-value"></a>
### Return value

void: Does not return text, log index, or true/false. The call performs local output; There is no display confirmation returned.

<a name="uo-uoamessage-behavior"></a>
### Behavior

- Uses state.FontColor of the current runtime, originally 0x03B2. The recording goes through the lower message area and the client log, as well as the IDE output.
- Does not send speech to the server, does not cause a pop-up window, does not send a message to another player. The regular UO.Print has its own color.
- For the color of one message without changing state.FontColor you can use UO.Print(text,color).

<a name="uo-uoamessage-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-uoamessage-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement and has no return value (`void`). The message text appears directly in the call.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="uo-uoamessage-1-highlight-inventory-alert---direct-script"></a>
#### 1. Highlight Inventory Alert - Direct Script

**Parameters and execution flow:**

- 0x0021 — hue index; The final shade depends on the client's hues files. The message is visible locally; it is not spoken by the character.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uoamessage-2-general-color-notification-procedure---script-function"></a>
#### 2. General Color Notification Procedure - Script Function

**Parameters and execution flow:**

- Full Notice accepts text and hue. The last set hue remains for the next UOAMessage of this runtime. There is no built-in FontColor() for reading here.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-uoamessage-3-revert-to-known-base-color---script-class"></a>
#### 3. Revert to Known Base Color - Script Class

**Parameters and execution flow:**

- 0x03B2 — initial value FontColor of the new runtime. Finally returns exactly the selected base on normal completion/error handling; it does not restore the unknown previous value.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uoamessage-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**Parameters:** `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](EN-Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](EN-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](EN-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uosay"></a>
## UO.UOSay

[Українська](UO-Topic-speech-chat#uo-uosay) · [Русский](RU-UO-Topic-speech-chat#uo-uosay) · [English](EN-UO-Topic-speech-chat#uo-uosay) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosay) · [Français](FR-UO-Topic-speech-chat#uo-uosay) · [Italiano](IT-UO-Topic-speech-chat#uo-uosay) · [Español](ES-UO-Topic-speech-chat#uo-uosay) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosay) · [日本語](JA-UO-Topic-speech-chat#uo-uosay) · [한국어](KO-UO-Topic-speech-chat#uo-uosay)

<a name="uo-uosay-c-signatures"></a>
### C# signatures

```csharp
void UO.UOSay(object? text);
```

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.

<a name="uo-uosay-parameters"></a>
### Parameters

<a name="uo-uosay-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-uosay-behavior"></a>
### Behavior

- For protocol version 2.0.0 and later, the client sends Unicode speech; for the older one - ASCII speech. The name SayU does not force the old protocol to Unicode. Without an explicit color, SpeechHue of the profile is taken; 0xFFFF in UO.UOSayColor also selects this color. The text is sent to the server, but the script does not execute it as code.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-uosay-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-uosay-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="uo-uosay-1-contact-a-banker---direct-script"></a>
#### 1. Contact a banker - direct script

**Parameters and execution flow:**

- Connected is checked before sending. bank is one line of speech, not the name API. To open a bank you usually need a suitable NPC nearby; if the server uses a different phrase, replace it.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-2-command-to-a-pet-selected-by-name---script-function"></a>
#### 2. Command to a pet selected by name - script function

**Parameters and execution flow:**

- petName is the name of your pet, here Shadow. It makes up one line Shadow follow me. This is an order for your pet to follow you, rather than UO.Follow, which moves your character.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosay-3-ask-bank-only-when-overloaded---script-class"></a>
#### 3. Ask bank only when overloaded - script class

**Parameters and execution flow:**

- RequestBankIfHeavy checks connection and reliable positive maximum weight. Only when overloaded, it sends bank and returns 1 as a sign of a sent request. 0—request not sent. This result belongs to the assistant, not the speech command.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uosay-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-uosay-uouosaytext--uouosayany"></a>
#### `UO.UOSay(text)` — `UO.UOSay(Any)`

**Parameters:** `text` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-5#helper-582011eed19aca09).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](EN-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-uosaycolor"></a>
## UO.UOSayColor

[Українська](UO-Topic-speech-chat#uo-uosaycolor) · [Русский](RU-UO-Topic-speech-chat#uo-uosaycolor) · [English](EN-UO-Topic-speech-chat#uo-uosaycolor) · [Deutsch](DE-UO-Topic-speech-chat#uo-uosaycolor) · [Français](FR-UO-Topic-speech-chat#uo-uosaycolor) · [Italiano](IT-UO-Topic-speech-chat#uo-uosaycolor) · [Español](ES-UO-Topic-speech-chat#uo-uosaycolor) · [繁體中文](ZH-TW-UO-Topic-speech-chat#uo-uosaycolor) · [日本語](JA-UO-Topic-speech-chat#uo-uosaycolor) · [한국어](KO-UO-Topic-speech-chat#uo-uosaycolor)

<a name="uo-uosaycolor-c-signatures"></a>
### C# signatures

```csharp
void UO.UOSayColor(object? text, object? color);
```

Sends the character's normal speech to the server: for example, an address to a banker or a command to a pet.

<a name="uo-uosaycolor-parameters"></a>
### Parameters

- `color` is UO hue, not RGB. Number or hex string; the bridge uses the low 16 bits. Not to be confused with graphic/type. 0x0044 in the example is the selected hue. For protocol version 2.0.0 and later, the client sends Unicode speech; for the older one - ASCII speech. The name SayU does not force the old protocol to Unicode. Without an obvious color, SpeechHue of the profile is taken; 0xFFFF in UO.UOSayColor also selects this color. The text is sent to the server, but the script does not execute it as code.

<a name="uo-uosaycolor-return-value"></a>
### Return value

A call to a method with a return type `void` is written as a standalone statement C#; the result cannot be assigned or checked. Completing the statement does not constitute confirmation from the game server.

<a name="uo-uosaycolor-behavior"></a>
### Behavior

- For protocol version 2.0.0 and later, the client sends Unicode speech; for the older one - ASCII speech. The name SayU does not force the old protocol to Unicode. Without an explicit color, SpeechHue of the profile is taken; 0xFFFF in UO.UOSayColor also selects this color. The text is sent to the server, but the script does not execute it as code.
- [UO.Print](EN-UO-Topic-client-ui#uo-print) · [UO.CharPrint](EN-UO-Topic-client-ui#uo-charprint) · [UO.Say](EN-UO-Topic-speech-chat#uo-say) · [UO.ConColor](EN-UO-Topic-client-ui#uo-concolor)

<a name="uo-uosaycolor-standalone-c-scripts"></a>
### Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

<a name="uo-uosaycolor-simple-example"></a>
#### Simple example

Run this code as a separate `.csx` file. Arguments appear directly in the call; replace demonstration names, serials and addresses with your own.

The command is a separate statement. The message before it marks the start of the call; it does not confirm a server action.

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="uo-uosaycolor-1-contact-a-banker---direct-script"></a>
#### 1. Contact a banker - direct script

**Parameters and execution flow:**

- Connected is checked before sending. bank is one line of speech, not the name API. To open a bank you usually need a suitable NPC nearby; if the server uses a different phrase, replace it.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-2-command-to-a-pet-selected-by-name---script-function"></a>
#### 2. Command to a pet selected by name - script function

**Parameters and execution flow:**

- petName is the name of your pet, here Shadow. It makes up one line Shadow follow me. This is an order for your pet to follow you, rather than UO.Follow, which moves your character.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-uosaycolor-3-ask-bank-only-when-overloaded---script-class"></a>
#### 3. Ask bank only when overloaded - script class

**Parameters and execution flow:**

- RequestBankIfHeavy checks connection and reliable positive maximum weight. Only when overloaded, it sends bank and returns 1 as a sign of a sent request. 0—request not sent. This result belongs to the assistant, not the speech command.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-uosaycolor-command-implementation"></a>
### Command implementation

C# is case sensitive. Use the exact UO name. Compare numeric flags with 0; use bool only where the signature returns bool.

<a name="uo-uosaycolor-uouosaycolortext-color--uouosaycoloranyany"></a>
#### `UO.UOSayColor(text, color)` — `UO.UOSayColor(Any,Any)`

**Parameters:** `text` (Any), `color` (Any)

**Result:** `void` / `Unit`.

**During a call:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](EN-Runtime-Helpers-B#helper-b6f1a0b6298c4afc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](EN-Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](EN-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](EN-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Internal implementation code; this is not a standalone script.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
