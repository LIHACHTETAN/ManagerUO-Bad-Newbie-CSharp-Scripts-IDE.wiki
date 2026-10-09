# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests the current client application to exit via Client.Game.Exit.

## Exact syntax

```text
UO.CloseHandle() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- CloseUO is sent to the same bridge.CloseHandle. Exit runs on the game thread; if Client.Game is missing, there is no action. The command is not closing a separate gump.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. CloseHandle

Requests the current client application to exit via Client.Game.Exit. At this stage `CloseHandle` are called. CloseUO is sent to the same bridge.CloseHandle. Exit runs on the game thread; if Client.Game is missing, there is no action. The command is not closing a separate gump.

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CloseHandle`.

#### 2. CloseHandle

The `CloseHandle` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CloseHandle`.

Result of the external command: Unit - no return value.


## Examples

### Terminate client

```vb
# Terminate client
#
# Requests the current client application to exit via Client.Game.Exit.
#
# Unit - There is no return value.

SUB Main()
    # The call requests termination of the client application.

    # The call requests termination of the client application.
    UO.CloseHandle()
END SUB
```

**Parameter and execution notes:**

- The call requests termination of the client application.

### Explicit termination condition

```vb
# Explicit termination condition
#
# Requests the current client application to exit via Client.Game.Exit.
#
# Unit - There is no return value.

SUB Main()
    # The example shows a controlled condition; the value 0 keeps the client open.

    # The example shows a controlled condition; the value 0 keeps the client open.
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**Parameter and execution notes:**

- The example shows a controlled condition; the value 0 keeps the client open.

### Completion Procedure

```vb
# Completion Procedure
#
# Requests the current client application to exit via Client.Game.Exit.
#
# Unit - There is no return value.

SUB FinishClient(enabled)
    # Output is sent only when enabled is non-zero.
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # A fully declared helper allows the output to be explicitly enabled.

    FinishClient(0)
END SUB
```

**Parameter and execution notes:**

- A fully declared helper allows the output to be explicitly enabled.

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
