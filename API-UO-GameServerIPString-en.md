# UO.GameServerIPString

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the configured server address from the client's global settings.

## Exact syntax

```text
UO.GameServerIPString() -> Any
```

## Parameters

No parameters.

## Returns

String - Settings.GlobalSettings.IP or an empty string if there is no value.

## Behavior

- GameServerAddress in the current bridge reads the global setting IP. This is not a DNS/network request, nor is it checking the address of the actual peer; a manager session can have its own connection parameters.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Reads the configured server address from the client's global settings. GameServerAddress in the current bridge reads the global setting IP. This is not a DNS/network request, nor is it checking the address of the actual peer; a manager session can have its own connection parameters.

```csharp
case "gameserveripstring": return new InjectionValue(bridge.GameServerAddress);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Result of the external command: String - Settings.GlobalSettings.IP or an empty string if there is no value.


## Examples

### Read address

```vb
# Read address
#
# Reads the configured server address from the client's global settings.
#
# String - Settings.GlobalSettings.IP or an empty string if there is no value.

SUB Main()
    # Returns the current global setting IP.

    # Returns the current global setting IP.
    VAR address = UO.GameServerIPString()
    UO.Print(address)
END SUB
```

**Parameter and execution notes:**

- Returns the current global setting IP.

### Check empty address

```vb
# Check empty address
#
# Reads the configured server address from the client's global settings.
#
# String - Settings.GlobalSettings.IP or an empty string if there is no value.

SUB Main()
    # A blank value indicates no configuration and not a measured network failure.

    # A blank value indicates no configuration and not a measured network failure.
    VAR address = UO.GameServerIPString()
    IF Len(address) = 0 THEN
        UO.Print('no configured address')
    END IF
END SUB
```

**Parameter and execution notes:**

- A blank value indicates no configuration and not a measured network failure.

### Save photo

```vb
# Save photo
#
# Reads the configured server address from the client's global settings.
#
# String - Settings.GlobalSettings.IP or an empty string if there is no value.

SUB Main()
    # The variable stores the string obtained by the first call.

    # The variable stores the string obtained by the first call.
    VAR address = UO.GameServerIPString()
    WAIT(100)
    UO.Print(address)
END SUB
```

**Parameter and execution notes:**

- The variable stores the string obtained by the first call.

---

[ru](API-UO-GameServerIPString) · [en](API-UO-GameServerIPString-en) · [uk](API-UO-GameServerIPString-uk) · [de](API-UO-GameServerIPString-de) · [fr](API-UO-GameServerIPString-fr) · [it](API-UO-GameServerIPString-it) · [es](API-UO-GameServerIPString-es) · [zh-tw](API-UO-GameServerIPString-zh-tw) · [ja](API-UO-GameServerIPString-ja) · [ko](API-UO-GameServerIPString-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
