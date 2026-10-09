# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sends the action of the character bow through GameActions.EmoteAction.

## Exact syntax

```text
UO.Bow() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- This is the character's animation/action. The command does not return a server confirmation and does not wait for the animation to finish.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Sends the action of the character bow through GameActions.EmoteAction. At this stage `Bow` are called. This is the character's animation/action. The command does not return a server confirmation and does not wait for the animation to finish.

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. Bow

The `Bow` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Bow`.

Result of the external command: Unit - no return value.


## Examples

### Bow

```vb
# Bow
#
# Sends the action of the character bow through GameActions.EmoteAction.
#
# Unit - There is no return value.

SUB Main()
    # Send one bow.

    # Send one bow.
    UO.Bow()
END SUB
```

**Parameter and execution notes:**

- Send one bow.

### Bow at connection

```vb
# Bow at connection
#
# Sends the action of the character bow through GameActions.EmoteAction.
#
# Unit - There is no return value.

SUB Main()
    # Checking the connection precedes sending the action.

    # Checking the connection precedes sending the action.
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**Parameter and execution notes:**

- Checking the connection precedes sending the action.

### Welcome procedure

```vb
# Welcome procedure
#
# Sends the action of the character bow through GameActions.EmoteAction.
#
# Unit - There is no return value.

SUB Greet()
    # Sends one bow without waiting for animation.
    UO.Bow()
END SUB

SUB Main()
    # The fully declared procedure dispatches the same action.

    Greet()
END SUB
```

**Parameter and execution notes:**

- The fully declared procedure dispatches the same action.

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
