# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Deletes all user static runtime entries and local static manager objects.

## Exact syntax

```text
UO.ClearUserStatics() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value.

## Behavior

- State.UserStatics and manager objects are cleared. Uploaded map files and real server items are not deleted.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Deletes all user static runtime entries and local static manager objects. At this stage `ClearUserStatics` are called. The status of `UserStatics` is read or changed. State.UserStatics and manager objects are cleared. Uploaded map files and real server items are not deleted.

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

The `ClearUserStatics` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ClearUserStatics`.

Result of the external command: Unit - no return value.


## Examples

### Clear state

```vb
# Clear state
#
# Deletes all user static runtime entries and local static manager objects.
#
# Unit - There is no return value.

SUB Main()
    # Deletes all user static runtime entries and local static manager objects.

    # Deletes all user static runtime entries and local static manager objects.
    UO.ClearUserStatics()
END SUB
```

**Parameter and execution notes:**

- Deletes all user static runtime entries and local static manager objects.

### Clear after setup

```vb
# Clear after setup
#
# Deletes all user static runtime entries and local static manager objects.
#
# Unit - There is no return value.

SUB Main()
    # Add a local static on the current cell, then remove all custom statics.

    # Add a local static on the current cell, then remove all custom statics.
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**Parameter and execution notes:**

- Add a local static on the current cell, then remove all custom statics.

### Re-cleaning

```vb
# Re-cleaning
#
# Deletes all user static runtime entries and local static manager objects.
#
# Unit - There is no return value.

SUB Main()
    # Clearing an empty set is acceptable and does not create a new setting.

    # Clearing an empty set is acceptable and does not create a new setting.
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**Parameter and execution notes:**

- Clearing an empty set is acceptable and does not create a new setting.

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
