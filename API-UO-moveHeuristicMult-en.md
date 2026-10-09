# UO.moveHeuristicMult

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Heuristic multiplier Pathfinder as a percentage.

## Exact syntax

```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

## Parameters

- `value` — Optional new value. The integer >=0 is preserved; before searching at least 1. The 100 value corresponds to the usual estimate; >100 may prefer a faster search without a minimum cost guarantee. When Optimized=FALSE, 1 is used.

## Returns

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.

## Behavior

- The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.
- Returning the original value is shown for normal completion. After a crash, the following recovery lines are not executed.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Heuristic multiplier Pathfinder as a percentage.

Registered forms:
```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

The setting is stored in state runtime and is used by the corresponding commands at startup; the change does not automatically overwrite the already built path.

Tested fragment C#:
```csharp
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

Integer is the current saved value. Without argument only reads; with an argument returns the value after applying the rules above. This is a setting, not a result of movement.


## Examples

### Read setting

```vb
# Read setting
#
# Heuristic multiplier Pathfinder as a percentage.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # There are no arguments, the state does not change.
    # value is the numeric value of this setting.

    VAR value = UO.moveHeuristicMult()
    UO.Print(STR(value))
END SUB
```

**Parameter and execution notes:**

- There are no arguments, the state does not change.
- value is the numeric value of this setting.

### Set explicit value

```vb
# Set explicit value
#
# Heuristic multiplier Pathfinder as a percentage.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # value=100. The integer >=0 is preserved; before searching at least 1. The value 100 corresponds to the usual
    # assessment; >100 may prefer a faster search without a minimum cost guarantee. When
    # Optimized=FALSE is used by 1.
    # applied shows the saved value, not the successful achievement of the goal.

    VAR applied = UO.moveHeuristicMult(100)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Parameter and execution notes:**

- value=100. The integer >=0 is preserved; before searching at least 1. The 100 value corresponds to the usual estimate; >100 may prefer a faster search without a minimum cost guarantee. When Optimized=FALSE, 1 is used.
- applied shows the saved value, not the successful achievement of the goal.

### Apply to one section of the script

```vb
# Apply to one section of the script
#
# Heuristic multiplier Pathfinder as a percentage.
#
# Integer is the current saved value. Without argument only reads; with argument returns
# the value after applying the rules is higher. This is a setting, not a result of movement.

SUB Main()
    # previous stores the original setting; NewMoveXY is limited to 3000 ms.
    # The last command restores the setting after the normal movement return.

    VAR previous = UO.moveHeuristicMult()
    UO.moveHeuristicMult(100)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveHeuristicMult(previous)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- previous stores the original setting; NewMoveXY is limited to 3000 ms.
- The last command restores the setting after the normal movement return.

---

[ru](API-UO-moveHeuristicMult) · [en](API-UO-moveHeuristicMult-en) · [uk](API-UO-moveHeuristicMult-uk) · [de](API-UO-moveHeuristicMult-de) · [fr](API-UO-moveHeuristicMult-fr) · [it](API-UO-moveHeuristicMult-it) · [es](API-UO-moveHeuristicMult-es) · [zh-tw](API-UO-moveHeuristicMult-zh-tw) · [ja](API-UO-moveHeuristicMult-ja) · [ko](API-UO-moveHeuristicMult-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
