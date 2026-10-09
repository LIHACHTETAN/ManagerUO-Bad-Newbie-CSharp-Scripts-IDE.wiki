# UO.TicksUse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the saved mark TicksUse.

## Exact syntax

```text
UO.TicksUse() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

## Behavior

- Returns the field ticksUse. It is updated by UseObject; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TicksUse

Reads the saved mark TicksUse.

Returns the field ticksUse. It is updated by UseObject; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TicksUse`.

#### 2. Timer

Returns the field ticksUse. It is updated by UseObject; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Timer`.

UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the saved mark TicksUse.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # Reads the saved mark TicksUse.

    # Reads the saved mark TicksUse.
    Dim stamp = UO.TicksUse()
    UO.Print(stamp)
End Sub
```

**Parameter and execution notes:**

- Reads the saved mark TicksUse.

### Explicit option

```vb
# Explicit option
#
# Reads the saved mark TicksUse.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # Returns the field ticksUse. It is updated by UseObject; it is not automatic surveillance of everyone
    # manual/server actions. The command itself does not change the mark.

    # Returns the field ticksUse. It is updated by UseObject; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
    Dim stamp = UO.TicksUse()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Parameter and execution notes:**

- Returns the field ticksUse. It is updated by UseObject; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

### Complete helper function

```vb
# Complete helper function
#
# Reads the saved mark TicksUse.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # UO.Timer() - the mark calculates the age in tenths of a second. There are no marks between different runtime
    # are compared.

    # UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.
    Dim before = UO.TicksUse()
    UO.Wait(250)
    Dim after = UO.TicksUse()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.

---

[ru](API-UO-TicksUse) · [en](API-UO-TicksUse-en) · [uk](API-UO-TicksUse-uk) · [de](API-UO-TicksUse-de) · [fr](API-UO-TicksUse-fr) · [it](API-UO-TicksUse-it) · [es](API-UO-TicksUse-es) · [zh-tw](API-UO-TicksUse-zh-tw) · [ja](API-UO-TicksUse-ja) · [ko](API-UO-TicksUse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
