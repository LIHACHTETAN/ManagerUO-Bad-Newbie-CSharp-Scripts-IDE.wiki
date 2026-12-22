[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# Execution state and gameplay settings — 3

[Home](EN-Home) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Execution state and gameplay settings](EN-Script-Gameplay-Settings)

[1](EN-UO-Topic-gameplay-settings) · [2](EN-UO-Topic-gameplay-settings-Part-2) · [3](EN-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — startup-file selection.
- [UO.KeepGumpOpen](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — keeping a game window open.
- [UO.CommandPrefix](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — chat-command prefix.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### C# signatures

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### Purpose

Read without arguments; change with one argument — startup-file selection.

<a name="uo-autoloadfile-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `path` | `string` | The name of an existing supported file in this session’s Autoload directory; validation and persistence use the existing manager selector. Selection does not execute or restart anything. |

No parameters. → getter.

<a name="uo-autoloadfile-returns"></a>
### Return value

`string` — The current value; reading does not start an action. The setter returns void.

Default: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### Ownership

This is a shared host setting for the current character/session. It is an explicit exception to execution-local settings; the script setter and chat command update the same validated host configuration.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-autoloadfile-behavior"></a>
### Actual behavior

Existing `.csx`, `.cs`, `.csproj`, `.cse`, `.dll` and `.exe` files in the manager’s Autoload namespace are supported. Selection persists startup configuration and never restarts current runs. A missing file raises an error.

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings) · [UO.AutoloadFile](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### C# signatures

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### Purpose

keeping a game window open.

<a name="uo-keepgumpopen-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `selector` | `object` | `"last"` selects the last server gump, or the last logical container if no server gump exists; `"all"` covers matching windows; a nonzero number selects a gump ID or container serial. An unknown window raises an error. |
| `enabled` | `bool` | `true` suppresses only client distance auto-close; `false` restores it. Omitting this argument uses `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### Return value

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### Ownership

The policy belongs to the game session and concrete server windows, not the graphical Profile. It survives script completion and UI detachment; the matching command, window closure or world reset removes it.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-keepgumpopen-behavior"></a>
### Actual behavior

The logical session-window policy controls the real client distance-close checks. `all` also covers later matching windows; false for one window can act as an exception to all.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Server closes, object deletion and explicit user closure remain authoritative. A retained window does not grant server actions or fresh contents beyond the server’s rules.

<a name="uo-keepgumpopen-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)

---

<a name="uo-commandprefix"></a>
## UO.CommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="uo-commandprefix-signatures"></a>
### C# signatures

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="uo-commandprefix-purpose"></a>
### Purpose

Read without arguments; change with one argument — chat-command prefix.

<a name="uo-commandprefix-parameters"></a>
### Parameters

| Parameter | Type | Meaning |
| --- | --- | --- |
| `value` | `string` | 1–8 characters, not blank, without CR/LF/TAB. The new prefix applies to the next chat input. |

No parameters. → getter.

<a name="uo-commandprefix-returns"></a>
### Return value

`string` — The current value; reading does not start an action. The setter returns void.

Default: `","`.

<a name="uo-commandprefix-ownership"></a>
### Ownership

This is a shared host setting for the current character/session. It is an explicit exception to execution-local settings; the script setter and chat command update the same validated host configuration.

See [execution state and gameplay settings](EN-Script-Gameplay-Settings).

<a name="uo-commandprefix-behavior"></a>
### Actual behavior

The prefix selects the existing chat-command parser. Changing it sends no speech to the game server and does not turn ordinary text into C# code.

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-commandprefix-examples"></a>
### Standalone examples

Replace demonstration serials or names with your own before running. Each block is a complete, separate `.csx` without a hidden wrapper.

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="uo-commandprefix-chat"></a>
### Through chat

Use the current chat prefix (initially `,`). Separate arguments with spaces. A getter prints the current value; a setter returns no output. Bool values accept `true`/`false` or `1`/`0`. Quote strings containing spaces and quote the complete JSON argument. C# and chat use the same native registry.

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="uo-commandprefix-related"></a>
### Related commands

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)
