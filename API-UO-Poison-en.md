# UO.Poison

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Uses the skill Poisoning, if necessary, on a given target.

## Exact syntax

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```

## Parameters

- `target` — Optional serial/target alias. No arguments - only UseSkill("Poisoning"). With argument - UseSkillAtTarget("Poisoning", target).

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- The registered legacy command is not getter poison resistance or poison status. The branch calls the skill and discards it 1/0.
- In a form with a goal, UseSkillAtTarget checks for a positive serial, prepares the goal before requesting the skill; if the skill is not accepted, cancels target. Poisoning of the target by the server is not guaranteed.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Uses the skill Poisoning, if necessary, on a given target.

The registered legacy command is not getter poison resistance or poison status. The branch calls the skill and discards it 1/0.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. UseSkillAtTarget

The registered legacy command is not getter poison resistance or poison status. The branch calls the skill and discards it 1/0.

In a form with a goal, UseSkillAtTarget checks for a positive serial, prepares the goal before requesting the skill; if the skill is not accepted, cancels target. Poisoning of the target by the server is not guaranteed.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UseSkillAtTarget`.

#### 3. UseSkillCore

In a form with a goal, UseSkillAtTarget checks for a positive serial, prepares the goal before requesting the skill; if the skill is not accepted, cancels target. Poisoning of the target by the server is not guaranteed.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `UseSkillCore`.

In a form with a goal, UseSkillAtTarget checks for a positive serial, prepares the goal before requesting the skill; if the skill is not accepted, cancels target. Poisoning of the target by the server is not guaranteed.


## Examples

### Direct call

```vb
# Direct call
#
# Uses the skill Poisoning, if necessary, on a given target.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Uses the skill Poisoning, if necessary, on a given target.

    # Uses the skill Poisoning, if necessary, on a given target.
    UO.Poison()
End Sub
```

**Parameter and execution notes:**

- Uses the skill Poisoning, if necessary, on a given target.

### Explicit option

```vb
# Explicit option
#
# Uses the skill Poisoning, if necessary, on a given target.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The registered legacy command is not getter poison resistance or status
    # poisoning The branch calls the skill and discards it 1/0.

    # The registered legacy command is not getter poison resistance or poison status. The branch calls the skill and discards it 1/0.
    If UO.Exists("lasttarget") Then
        UO.Poison("lasttarget")
    End If
End Sub
```

**Parameter and execution notes:**

- The registered legacy command is not getter poison resistance or poison status. The branch calls the skill and discards it 1/0.

### Complete helper function

```vb
# Complete helper function
#
# Uses the skill Poisoning, if necessary, on a given target.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # In the form with the goal UseSkillAtTarget checks the positive serial, prepares the goal before the request
    # skill; if the skill is not accepted, cancels target. Poisoning of the target by the server is not guaranteed.

    # In a form with a goal, UseSkillAtTarget checks for a positive serial, prepares the goal before requesting the skill; if the skill is not accepted, cancels target. Poisoning of the target by the server is not guaranteed.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Poison(id)
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Parameter and execution notes:**

- In a form with a goal, UseSkillAtTarget checks for a positive serial, prepares the goal before requesting the skill; if the skill is not accepted, cancels target. Poisoning of the target by the server is not guaranteed.

---

[ru](API-UO-Poison) · [en](API-UO-Poison-en) · [uk](API-UO-Poison-uk) · [de](API-UO-Poison-de) · [fr](API-UO-Poison-fr) · [it](API-UO-Poison-it) · [es](API-UO-Poison-es) · [zh-tw](API-UO-Poison-zh-tw) · [ja](API-UO-Poison-ja) · [ko](API-UO-Poison-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
