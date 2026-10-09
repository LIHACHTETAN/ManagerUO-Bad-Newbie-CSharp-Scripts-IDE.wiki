# UO.ClearBadObjectList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Removes all type/hue/radius rules added by SetBadObject in the current runtime.

## Exact syntax

```text
UO.ClearBadObjectList() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - There is no return value. Call on a separate line; this is not true/false and not the number of steps.

## Behavior

- There are no parameters. Calling again when the list is empty is safe.
- Does not clean SetBadLocation or remove natural obstructions. A new movement or path request uses the cleared list; the previously started route saves its own snapshot.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteClientApiCompatibility

Removes all type/hue/radius rules added by SetBadObject in the current runtime. The status of `BadObjects` is read or changed. There are no parameters. Calling again when the list is empty is safe. Does not clean SetBadLocation or remove natural obstructions. A new movement or path request uses the cleared list; the previously started route saves its own snapshot.

```csharp
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Result of the external command: Unit - no return value. Call on a separate line; this is not true/false and not the number of steps.


## Examples

### Reset Item Rules

```vb
# Reset Item Rules
#
# Removes all type/hue/radius rules added by SetBadObject in the current runtime.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not the
# number of steps.

SUB Main()
    # There are no arguments; the call is recorded on a separate line.
    # There is no result true/false and there is no number of deleted rules.

    # There are no arguments; the call is recorded on a separate line.
    UO.ClearBadObjectList()
END SUB
```

**Parameter and execution notes:**

- There are no arguments; the call is recorded on a separate line.
- There is no result true/false and there is no number of deleted rules.

### Replace Rule Set

```vb
# Replace Rule Set
#
# Removes all type/hue/radius rules added by SetBadObject in the current runtime.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not the
# number of steps.

SUB Main()
    # After clearing, only type=0x398C of any color is added.
    # Radius=2 eliminates the square 5×5 around suitable items in the next route.

    # After clearing, only type=0x398C of any color is added.
    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, -1, 2)
END SUB
```

**Parameter and execution notes:**

- After clearing, only type=0x398C of any color is added.
- Radius=2 eliminates the square 5×5 around suitable items in the next route.

### Recalculate the path after completely resetting application restrictions

```vb
# Recalculate the path after completely resetting application restrictions
#
# Removes all type/hue/radius rules added by SetBadObject in the current runtime.
#
# Unit - There is no return value. Call on a separate line; this is not true/false and not the
# number of steps.

SUB Main()
    # The two lists are independent: both commands are called to reset both.
    # The three squares to the east are an example of a target. Map passability, altitude and search
    # limit are preserved; an empty array is still a valid result.

    # The two lists are independent: both commands are called to reset both.
    UO.ClearBadObjectList()
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Parameter and execution notes:**

- The two lists are independent: both commands are called to reset both.
- The three squares to the east are an example of a target. Map passability, altitude and search limit are preserved; an empty array is still a valid result.

---

[ru](API-UO-ClearBadObjectList) · [en](API-UO-ClearBadObjectList-en) · [uk](API-UO-ClearBadObjectList-uk) · [de](API-UO-ClearBadObjectList-de) · [fr](API-UO-ClearBadObjectList-fr) · [it](API-UO-ClearBadObjectList-it) · [es](API-UO-ClearBadObjectList-es) · [zh-tw](API-UO-ClearBadObjectList-zh-tw) · [ja](API-UO-ClearBadObjectList-ja) · [ko](API-UO-ClearBadObjectList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
