# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the script pause setting when the manager is disabled.

## Exact syntax

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## Parameters

No parameters.

## Returns

Integer 1 — PauseScriptsOnDisconnect enabled; 0 - disabled.

## Behavior

- Reads the manager flag, not the current pause of an individual script. The call itself does not pause or unpause.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the script pause setting when the manager is disabled. At this stage `GetPauseScriptOnDisconnectStatus` are called. Reads the manager flag, not the current pause of an individual script. The call itself does not pause or unpause.

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

The `GetPauseScriptOnDisconnectStatus` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetPauseScriptOnDisconnectStatus`.

Result of the external command: Integer 1 - PauseScriptsOnDisconnect enabled; 0 - disabled.


## Examples

### Read setting

```vb
# Read setting
#
# Reads the script pause setting when the manager is disabled.
#
# Integer 1 — PauseScriptsOnDisconnect enabled; 0 - disabled.

SUB Main()
    # The value describes the manager setting.

    # The value describes the manager setting.
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**Parameter and execution notes:**

- The value describes the manager setting.

### Check the connection separately

```vb
# Check the connection separately
#
# Reads the script pause setting when the manager is disabled.
#
# Integer 1 — PauseScriptsOnDisconnect enabled; 0 - disabled.

SUB Main()
    # The configuration flag and connection are read independently.

    # The configuration flag and connection are read independently.
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**Parameter and execution notes:**

- The configuration flag and connection are read independently.

### Save value

```vb
# Save value
#
# Reads the script pause setting when the manager is disabled.
#
# Integer 1 — PauseScriptsOnDisconnect enabled; 0 - disabled.

SUB Main()
    # The variable contains a snapshot of the setting at the time of reading.

    # The variable contains a snapshot of the setting at the time of reading.
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**Parameter and execution notes:**

- The variable contains a snapshot of the setting at the time of reading.

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
