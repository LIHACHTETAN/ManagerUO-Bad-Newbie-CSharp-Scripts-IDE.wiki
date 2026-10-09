# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the flag for automatic reconnection of the current manager session or global client.

## Exact syntax

```text
UO.GetARStatus() -> Any
```

## Parameters

No parameters.

## Returns

Integer 1 — automatic reconnect is enabled; 0 - disabled.

## Behavior

- SessionControl.AutoReconnect has priority. If SessionControl is missing, Settings.GlobalSettings.Reconnect is used. This is a setting, not the state of the current connection or the number of attempts.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the flag for automatic reconnection of the current manager session or global client. At this stage `GetAutoReconnect` are called. SessionControl.AutoReconnect has priority. If SessionControl is not available, Settings.GlobalSettings.Reconnect is used. This is a setting, not the state of the current connection or the number of attempts.

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

The `GetAutoReconnect` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetAutoReconnect`.

Result of the external command: Integer 1 - automatic reconnect is enabled; 0 - disabled.


## Examples

### Read setting

```vb
# Read setting
#
# Reads the flag for automatic reconnection of the current manager session or global client.
#
# Integer 1 — automatic reconnect is enabled; 0 - disabled.

SUB Main()
    # Read does not connect.

    # Read does not connect.
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**Parameter and execution notes:**

- Read does not connect.

### Match with connection

```vb
# Match with connection
#
# Reads the flag for automatic reconnection of the current manager session or global client.
#
# Integer 1 — automatic reconnect is enabled; 0 - disabled.

SUB Main()
    # The AR setting and the actual connection are two separate values.

    # The AR setting and the actual connection are two separate values.
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**Parameter and execution notes:**

- The AR setting and the actual connection are two separate values.

### Manual connection when AR is turned off

```vb
# Manual connection when AR is turned off
#
# Reads the flag for automatic reconnection of the current manager session or global client.
#
# Integer 1 — automatic reconnect is enabled; 0 - disabled.

SUB Main()
    # Connect manually is allowed when automatic reconnect is disabled.

    # Connect manually is allowed when automatic reconnect is disabled.
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**Parameter and execution notes:**

- Connect manually is allowed when automatic reconnect is disabled.

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
