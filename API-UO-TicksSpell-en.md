# UO.TicksSpell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the saved mark TicksSpell.

## Exact syntax

```text
UO.TicksSpell() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

## Behavior

- Returns the field ticksSpell. It is updated by the successfully accepted Cast/CastAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TicksSpell

Reads the saved mark TicksSpell.

Returns the field ticksSpell. It is updated by the successfully accepted Cast/CastAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TicksSpell`.

#### 2. Timer

Returns the field ticksSpell. It is updated by the successfully accepted Cast/CastAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Timer`.

UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the saved mark TicksSpell.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # Reads the saved mark TicksSpell.

    # Reads the saved mark TicksSpell.
    Dim stamp = UO.TicksSpell()
    UO.Print(stamp)
End Sub
```

**Parameter and execution notes:**

- Reads the saved mark TicksSpell.

### Explicit option

```vb
# Explicit option
#
# Reads the saved mark TicksSpell.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # Returns the field ticksSpell. It is updated by the successfully accepted Cast/CastAtTarget; it's not
    # automatic monitoring of all manual/server actions. The command itself does not change the mark.

    # Returns the field ticksSpell. It is updated by the successfully accepted Cast/CastAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
    Dim stamp = UO.TicksSpell()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Parameter and execution notes:**

- Returns the field ticksSpell. It is updated by the successfully accepted Cast/CastAtTarget; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

### Complete helper function

```vb
# Complete helper function
#
# Reads the saved mark TicksSpell.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # UO.Timer() - the mark calculates the age in tenths of a second. There are no marks between different runtime
    # are compared.

    # UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.
    Dim before = UO.TicksSpell()
    UO.Wait(250)
    Dim after = UO.TicksSpell()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-TicksSpell) · [en](API-UO-TicksSpell-en) · [uk](API-UO-TicksSpell-uk) · [de](API-UO-TicksSpell-de) · [fr](API-UO-TicksSpell-fr) · [it](API-UO-TicksSpell-it) · [es](API-UO-TicksSpell-es) · [zh-tw](API-UO-TicksSpell-zh-tw) · [ja](API-UO-TicksSpell-ja) · [ko](API-UO-TicksSpell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
