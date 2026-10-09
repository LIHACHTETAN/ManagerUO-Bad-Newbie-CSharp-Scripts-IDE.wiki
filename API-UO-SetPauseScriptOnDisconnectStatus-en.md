# UO.SetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes the rule for scripts to pause when the connection is lost.

## Exact syntax

```text
UO.SetPauseScriptOnDisconnectStatus(Value:Any) -> Unit
```

## Parameters

- `Value` — 0 turns off; any non-zero integer includes.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SetPauseScriptOnDisconnectStatus sets _manager.PauseScriptsOnDisconnect = enabled != 0. Already running scripts do not receive the PauseResumeScript command here.
- Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Changes the rule for scripts to pause when the connection is lost.

SetPauseScriptOnDisconnectStatus sets _manager.PauseScriptsOnDisconnect = enabled != 0. Already running scripts do not receive the PauseResumeScript command here.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetPauseScriptOnDisconnectStatus

SetPauseScriptOnDisconnectStatus sets _manager.PauseScriptsOnDisconnect = enabled != 0. Already running scripts do not receive the PauseResumeScript command here.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetPauseScriptOnDisconnectStatus`.

Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.


## Examples

### Direct call

```vb
# Direct call
#
# Changes the rule for scripts to pause when the connection is lost.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changes the rule for scripts to pause when the connection is lost.

    # Changes the rule for scripts to pause when the connection is lost.
    UO.SetPauseScriptOnDisconnectStatus(1)
End Sub
```

**Parameter and execution notes:**

- Changes the rule for scripts to pause when the connection is lost.

### Explicit option

```vb
# Explicit option
#
# Changes the rule for scripts to pause when the connection is lost.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # SetPauseScriptOnDisconnectStatus sets _manager.PauseScriptsOnDisconnect = enabled != 0. Already
    # running scripts do not receive the PauseResumeScript command here.

    # SetPauseScriptOnDisconnectStatus sets _manager.PauseScriptsOnDisconnect = enabled != 0. Already running scripts do not receive the PauseResumeScript command here.
    UO.SetPauseScriptOnDisconnectStatus(0)
End Sub
```

**Parameter and execution notes:**

- SetPauseScriptOnDisconnectStatus sets _manager.PauseScriptsOnDisconnect = enabled != 0. Already running scripts do not receive the PauseResumeScript command here.

### Complete helper function

```vb
# Complete helper function
#
# Changes the rule for scripts to pause when the connection is lost.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changes the client setting. The value is not the result of a connection test and is not
    # confirms processing by the server.

    # Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode is passed as a separate argument
    UO.SetPauseScriptOnDisconnectStatus(mode)
End Sub
```

**Parameter and execution notes:**

- Changes the client setting. The value is not the result of a connection test and does not confirm processing by the server.

---

[ru](API-UO-SetPauseScriptOnDisconnectStatus) · [en](API-UO-SetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-SetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-SetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-SetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-SetPauseScriptOnDisconnectStatus-it) · [es](API-UO-SetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-SetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-SetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-SetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
