# UO.TicksAnim

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the saved mark TicksAnim.

## Exact syntax

```text
UO.TicksAnim() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

## Behavior

- Returns the field ticksAnim. It is updated by Morph or the non-zero result of Move; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TicksAnim

Reads the saved mark TicksAnim.

Returns the field ticksAnim. It is updated by Morph or the non-zero result of Move; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TicksAnim`.

#### 2. Timer

Returns the field ticksAnim. It is updated by Morph or the non-zero result of Move; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - the mark has not yet been set or the event occurred in the first tenth of a second; it is not milliseconds or calendar time.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Timer`.

UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the saved mark TicksAnim.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # Reads the saved mark TicksAnim.

    # Reads the saved mark TicksAnim.
    Dim stamp = UO.TicksAnim()
    UO.Print(stamp)
End Sub
```

**Parameter and execution notes:**

- Reads the saved mark TicksAnim.

### Explicit option

```vb
# Explicit option
#
# Reads the saved mark TicksAnim.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # Returns the field ticksAnim. It is updated by Morph or the non-zero result of Move; it's not
    # automatic monitoring of all manual/server actions. The command itself does not change the mark.

    # Returns the field ticksAnim. It is updated by Morph or the non-zero result of Move; it is not automatic observation of all manual/server activities. The command itself does not change the mark.
    Dim stamp = UO.TicksAnim()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Parameter and execution notes:**

- Returns the field ticksAnim. It is updated by Morph or the non-zero result of Move; it is not automatic observation of all manual/server activities. The command itself does not change the mark.

### Complete helper function

```vb
# Complete helper function
#
# Reads the saved mark TicksAnim.
#
# Integer — mark UO.Timer in tenths of a second from the start of runtime. 0 - not marked yet
# set or the event occurred in the first tenth of a second; this is not milliseconds and not calendar
# time.

Sub Main()
    # UO.Timer() - the mark calculates the age in tenths of a second. There are no marks between different runtime
    # are compared.

    # UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.
    Dim before = UO.TicksAnim()
    UO.Wait(250)
    Dim after = UO.TicksAnim()
    UO.Print(before = after)
End Sub
```

**Parameter and execution notes:**

- UO.Timer() - the mark calculates the age in tenths of a second. Marks are not compared between different runtime.

---

[ru](API-UO-TicksAnim) · [en](API-UO-TicksAnim-en) · [uk](API-UO-TicksAnim-uk) · [de](API-UO-TicksAnim-de) · [fr](API-UO-TicksAnim-fr) · [it](API-UO-TicksAnim-it) · [es](API-UO-TicksAnim-es) · [zh-tw](API-UO-TicksAnim-zh-tw) · [ja](API-UO-TicksAnim-ja) · [ko](API-UO-TicksAnim-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
