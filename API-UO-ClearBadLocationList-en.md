# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Deletes all pairs saved by SetBadLocation.

## Exact syntax

```text
UO.ClearBadLocationList() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.

## Behavior

- Does not change the map, characters or obstacles on the server. Only the application list runtime is cleared.
- The already received path array and the snapshot of the prohibitions of the running route are not changed. For a new result, repeat the path request or start the movement again. The list SetBadObject is cleared separately.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Deletes all pairs saved by SetBadLocation. The status of `BadLocations` is read or changed. Does not change the map, characters or obstacles on the server. Only the application list runtime is cleared. The already received path array and the snapshot of the prohibitions of the running route are not changed. For a new result, repeat the path request or start the movement again. The SetBadObject list is cleared separately.

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Result of the external command: Unit - no return value. Call on a separate line; this is not true/false and not the number of steps.


## Examples

### Clear list

```vb
# Clear list
#
# Deletes all pairs saved by SetBadLocation.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not the
# number of steps.

SUB Main()
    # There are no parameters.
    # There is no return value.

    # There are no parameters.
    UO.ClearBadLocationList()
END SUB
```

**Parameter and execution notes:**

- There are no parameters.
- There is no return value.

### Start a new set of prohibitions

```vb
# Start a new set of prohibitions
#
# Deletes all pairs saved by SetBadLocation.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not the
# number of steps.

SUB Main()
    # First, the previous pairs are deleted, then a new one is added.
    # This is not a physical obstacle or a change to the client card.

    # First, the previous pairs are deleted, then a new one is added.
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**Parameter and execution notes:**

- First, the previous pairs are deleted, then a new one is added.
- This is not a physical obstacle or a change to the client card.

### Repeat calculation after cleaning

```vb
# Repeat calculation after cleaning
#
# Deletes all pairs saved by SetBadLocation.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not the
# number of steps.

SUB Main()
    # The goal is four cells to the east, Optimized=TRUE, Accuracy=0.
    # An empty array after clearing may be due to a common obstruction or search limit.

    # The goal is four cells to the east, Optimized=TRUE, Accuracy=0.
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**Parameter and execution notes:**

- The goal is four cells to the east, Optimized=TRUE, Accuracy=0.
- An empty array after clearing may be due to a common obstruction or search limit.

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
