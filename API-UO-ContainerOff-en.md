# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Resets the designated receiving container runtime.

## Exact syntax

```text
UO.ContainerOff() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- Calls UnsetReceivingContainer and writes State.ReceivingContainer=0. The following Grab operations without an explicit assignment use the backpack if one is available. Items do not move and the container window does not close.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. UnsetReceivingContainer

Resets the designated receiving container runtime. At this stage `UnsetReceivingContainer` are called. Calls UnsetReceivingContainer and writes State.ReceivingContainer=0. The following Grab operations without an explicit assignment use the backpack if one is available. Items do not move and the container window does not close.

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

The `UnsetReceivingContainer` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code. The status of `ReceivingContainer` is read or changed.

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `UnsetReceivingContainer`.

Result of the external command: Unit - no return value.


## Examples

### Reset assignment

```vb
# Reset assignment
#
# Resets the designated receiving container runtime.
#
# Unit - There is no return value.

SUB Main()
    # The state ReceivingContainer becomes 0.

    # The state ReceivingContainer becomes 0.
    UO.ContainerOff()
END SUB
```

**Parameter and execution notes:**

- The state ReceivingContainer becomes 0.

### Reset after assignment

```vb
# Reset after assignment
#
# Resets the designated receiving container runtime.
#
# Unit - There is no return value.

SUB Main()
    # The assignment is cleared; the action does not move the content.

    # The assignment is cleared; the action does not move the content.
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**Parameter and execution notes:**

- The assignment is cleared; the action does not move the content.

### Reset

```vb
# Reset
#
# Resets the designated receiving container runtime.
#
# Unit - There is no return value.

SUB Main()
    # The null state allows for repeated reset.

    # The null state allows for repeated reset.
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**Parameter and execution notes:**

- The null state allows for repeated reset.

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
