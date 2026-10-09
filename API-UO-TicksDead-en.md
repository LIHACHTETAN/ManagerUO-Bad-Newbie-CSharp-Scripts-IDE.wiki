# UO.TicksDead

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads or marks a noticed death for the first time.

## Exact syntax

```text
UO.TicksDead() -> Integer
```

## Parameters

No parameters.

## Returns

Integer - UO.Timer in tenths of a second from the start of runtime, originally 0. Not the number of deaths and not the duration of death.

## Behavior

- On each call, if bridge.Dead()!=0 and ticksDead==0, saves Timer(). Otherwise it returns the previous ticksDead. After revival, the field is not reset by this method.
- This is the time stamp of the first TicksDead call at the time of the observed death, not the exact time of the server event. In the first tenth of a second the value of 0 can be reset.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. TicksDead

Reads or marks a noticed death for the first time.

On each call, if bridge.Dead()!=0 and ticksDead==0, saves Timer(). Otherwise it returns the previous ticksDead. After revival, the field is not reset by this method.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TicksDead`.

#### 2. Timer

On each call, if bridge.Dead()!=0 and ticksDead==0, saves Timer(). Otherwise it returns the previous ticksDead. After revival, the field is not reset by this method.

Integer - UO.Timer in tenths of a second from the start of runtime, originally 0. Not the number of deaths and not the duration of death.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Timer`.

This is the time stamp of the first TicksDead call at the time of the observed death, not the exact time of the server event. In the first tenth of a second the value of 0 can be reset.


## Examples

### Direct call

```vb
# Direct call
#
# Reads or marks a noticed death for the first time.
#
# Integer - UO.Timer in tenths of a second from the start of runtime, originally 0. Not the number of deaths and not
# duration of death.

Sub Main()
    # Reads or marks a noticed death for the first time.

    # Reads or marks a noticed death for the first time.
    UO.Print(UO.TicksDead())
End Sub
```

**Parameter and execution notes:**

- Reads or marks a noticed death for the first time.

### Explicit option

```vb
# Explicit option
#
# Reads or marks a noticed death for the first time.
#
# Integer - UO.Timer in tenths of a second from the start of runtime, originally 0. Not the number of deaths and not
# duration of death.

Sub Main()
    # On each call, if bridge.Dead()!=0 and ticksDead==0, saves Timer(). Otherwise returns
    # former ticksDead. After revival, the field is not reset by this method.

    # On each call, if bridge.Dead()!=0 and ticksDead==0, saves Timer(). Otherwise it returns the previous ticksDead. After revival, the field is not reset by this method.
    If UO.IsDead() Then
        Dim stamp = UO.TicksDead()
        UO.Print(UO.Timer() - stamp)
    End If
End Sub
```

**Parameter and execution notes:**

- On each call, if bridge.Dead()!=0 and ticksDead==0, saves Timer(). Otherwise it returns the previous ticksDead. After revival, the field is not reset by this method.

### Complete helper function

```vb
# Complete helper function
#
# Reads or marks a noticed death for the first time.
#
# Integer - UO.Timer in tenths of a second from the start of runtime, originally 0. Not the number of deaths and not
# duration of death.

Sub Main()
    # This is the mark of the first call of TicksDead at the time of the observed death, not the exact time of the server
    # events. In the first tenth of a second the value of 0 can be reset.

    # This is the time stamp of the first TicksDead call at the time of the observed death, not the exact time of the server event. In the first tenth of a second the value of 0 can be reset.
    Dim before = UO.TicksDead()
    UO.Wait(500)
    UO.Print(before = UO.TicksDead())
End Sub
```

**Parameter and execution notes:**

- This is the time stamp of the first TicksDead call at the time of the observed death, not the exact time of the server event. In the first tenth of a second the value of 0 can be reset.

---

[ru](API-UO-TicksDead) · [en](API-UO-TicksDead-en) · [uk](API-UO-TicksDead-uk) · [de](API-UO-TicksDead-de) · [fr](API-UO-TicksDead-fr) · [it](API-UO-TicksDead-it) · [es](API-UO-TicksDead-es) · [zh-tw](API-UO-TicksDead-zh-tw) · [ja](API-UO-TicksDead-ja) · [ko](API-UO-TicksDead-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
