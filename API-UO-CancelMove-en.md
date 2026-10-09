# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Disables allowing further movement by the script through MoveOff.

## Exact syntax

```text
UO.CancelMove() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Calls MoveOff, which puts runtime/manager into state MoveEnabled=false. To enable movement again, MoveOn is needed. The command does not roll back steps that have already been sent.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Disables allowing further movement by the script through MoveOff. Calls MoveOff, which puts runtime/manager into state MoveEnabled=false. To enable movement again, MoveOn is needed. The command does not roll back steps that have already been sent.

```csharp
case "cancelmove": MoveOff(); break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. MoveOff

The `MoveOff` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. At this stage `EnableMove` are called.

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `MoveOff`.

#### 3. EnableMove

The `EnableMove` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `MoveEnabled` is read or changed.

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `EnableMove`.

Result of the external command: Unit - no return value.


## Examples

### Deny movement

```vb
# Deny movement
#
# Disables allowing further movement by the script through MoveOff.
#
# Unit - There is no return value.

SUB Main()
    # The following motion commands respect the resolution being turned off.

    # The following motion commands respect the resolution being turned off.
    UO.CancelMove()
END SUB
```

**Parameter and execution notes:**

- The following motion commands respect the resolution being turned off.

### Allow movement again

```vb
# Allow movement again
#
# Disables allowing further movement by the script through MoveOff.
#
# Unit - There is no return value.

SUB Main()
    # MoveOn clearly restores resolution.

    # MoveOn clearly restores resolution.
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**Parameter and execution notes:**

- MoveOn clearly restores resolution.

### Protective stop when there is no connection

```vb
# Protective stop when there is no connection
#
# Disables allowing further movement by the script through MoveOff.
#
# Unit - There is no return value.

SUB Main()
    # A disconnected connection is used as a condition to prohibit subsequent steps.

    # A disconnected connection is used as a condition to prohibit subsequent steps.
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**Parameter and execution notes:**

- A disconnected connection is used as a condition to prohibit subsequent steps.

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
