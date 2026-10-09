# UO.TicksSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the saved mark TicksSkill.

## Exact syntax

```text
UO.TicksSkill() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

## Behavior

- Returns the field ticksSkill. It is updated by the successfully accepted UseSkill/UseSkillAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TicksSkill

Reads the saved mark TicksSkill.

Returns the field ticksSkill. It is updated by the successfully accepted UseSkill/UseSkillAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TicksSkill`.

#### 2. Timer

Returns the field ticksSkill. It is updated by the successfully accepted UseSkill/UseSkillAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Timer`.

UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the saved mark TicksSkill.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # Reads the saved mark TicksSkill.

    # Reads the saved mark TicksSkill.
    Dim stamp = UO.TicksSkill()
    UO.Print(stamp)
End Sub
```

**Parameter and execution notes:**

- Reads the saved mark TicksSkill.

### Explicit option

```vb
# Explicit option
#
# Reads the saved mark TicksSkill.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # Returns the field ticksSkill. It is updated by the successfully accepted UseSkill/UseSkillAtTarget; it's not
    # automatic monitoring of all manual/server actions. The command itself does not change the mark.

    # Returns the field ticksSkill. It is updated by the successfully accepted UseSkill/UseSkillAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
    Dim stamp = UO.TicksSkill()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Parameter and execution notes:**

- Returns the field ticksSkill. It is updated by the successfully accepted UseSkill/UseSkillAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

### Complete helper function

```vb
# Complete helper function
#
# Reads the saved mark TicksSkill.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # UO.Timer() - the mark calculates the age in tenths of a second. There are no marks between different runtime
    # are compared.

    # UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.
    Dim before = UO.TicksSkill()
    UO.Wait(250)
    Dim after = UO.TicksSkill()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-TicksSkill) · [en](API-UO-TicksSkill-en) · [uk](API-UO-TicksSkill-uk) · [de](API-UO-TicksSkill-de) · [fr](API-UO-TicksSkill-fr) · [it](API-UO-TicksSkill-it) · [es](API-UO-TicksSkill-es) · [zh-tw](API-UO-TicksSkill-zh-tw) · [ja](API-UO-TicksSkill-ja) · [ko](API-UO-TicksSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
