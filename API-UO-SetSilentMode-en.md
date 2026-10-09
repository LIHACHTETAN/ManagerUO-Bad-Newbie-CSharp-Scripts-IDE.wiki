# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes the local flag SilentMode runtime.

## Exact syntax

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## Parameters

- `Value` — 0 turns off; any non-zero integer includes.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the text window and the window opens; when 1, that extra display is suppressed. The returned array is unchanged. Other Print calls, sounds and server messages are unaffected.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Changes the local flag SilentMode runtime.

Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the text window and the window opens; when 1, that extra display is suppressed. The returned array is unchanged. Other Print calls, sounds and server messages are unaffected.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the text window and the window opens; when 1, that extra display is suppressed. The returned array is unchanged. Other Print calls, sounds and server messages are unaffected.

Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the text window and the window opens; when 1, that extra display is suppressed. The returned array is unchanged. Other Print calls, sounds and server messages are unaffected.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GumpLinesResult`.

Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the text window and the window opens; when 1, that extra display is suppressed. The returned array is unchanged. Other Print calls, sounds and server messages are unaffected.


## Examples

### Direct call

```vb

Sub Main()
    # Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the
    # text window and the window opens; when 1, that extra display is suppressed. The returned array
    # is unchanged. Other Print calls, sounds and server messages are unaffected.

    UO.SetSilentMode(1)
End Sub
```

**Parameter and execution notes:**

- Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the text window and the window opens; when 1, that extra display is suppressed. The returned array is unchanged. Other Print calls, sounds and server messages are unaffected.

### Explicit option

```vb

Sub Main()
    # Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the
    # text window and the window opens; when 1, that extra display is suppressed. The returned array
    # is unchanged. Other Print calls, sounds and server messages are unaffected.

    UO.SetSilentMode(0)
End Sub
```

**Parameter and execution notes:**

- Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the text window and the window opens; when 1, that extra display is suppressed. The returned array is unchanged. Other Print calls, sounds and server messages are unaffected.

### Complete helper function

```vb

Sub Main()
    # Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the
    # text window and the window opens; when 1, that extra display is suppressed. The returned array
    # is unchanged. Other Print calls, sounds and server messages are unaffected.

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**Parameter and execution notes:**

- Stores SilentMode as 0/1. GumpLinesResult reads it: when 0, nonempty GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription results are also printed to the text window and the window opens; when 1, that extra display is suppressed. The returned array is unchanged. Other Print calls, sounds and server messages are unaffected.

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
