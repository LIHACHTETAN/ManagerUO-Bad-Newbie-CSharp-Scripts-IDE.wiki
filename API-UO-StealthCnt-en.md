# UO.StealthCnt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the character's local stealth offset counter.

## Exact syntax

```text
UO.StealthCnt() -> Integer
```

## Parameters

No parameters.

## Returns

Integer — accumulated amount of max(abs(deltaX),abs(deltaY)) between calls at IsHidden. This is not a guaranteed number of stealth server steps or a remaining limit.

## Behavior

- Without Player or when Player is not hidden, resets count=0 and saves the current X/Y (or -1). When stealth, compares with previous saved X/Y, adds offset and updates coordinates.
- The counter changes as it is read. Moving back and forth between calls can be skipped; changing Z without X/Y does not increase the counter.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. StealthCnt

Reads the character's local stealth offset counter.

Integer — accumulated amount of max(abs(deltaX),abs(deltaY)) between calls at IsHidden. This is not a guaranteed number of stealth server steps or a remaining limit.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `StealthCnt`.

The counter changes as it is read. Moving back and forth between calls can be skipped; changing Z without X/Y does not increase the counter.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the character's local stealth offset counter.
#
# Integer — accumulated amount of max(abs(deltaX),abs(deltaY)) between calls at IsHidden. This is not
# guaranteed number of server stealth steps and no remaining limit.

Sub Main()
    # Reads the character's local stealth offset counter.

    # Reads the character's local stealth offset counter.
    UO.Print(UO.StealthCnt())
End Sub
```

**Parameter and execution notes:**

- Reads the character's local stealth offset counter.

### Explicit option

```vb
# Explicit option
#
# Reads the character's local stealth offset counter.
#
# Integer — accumulated amount of max(abs(deltaX),abs(deltaY)) between calls at IsHidden. This is not
# guaranteed number of server stealth steps and no remaining limit.

Sub Main()
    # Without Player or when Player is not hidden, resets count=0 and saves the current X/Y (or -1).
    # When stealth, compares with previous saved X/Y, adds offset and updates
    # coordinates.

    # Without Player or when Player is not hidden, resets count=0 and saves the current X/Y (or -1). When stealth, compares with previous saved X/Y, adds offset and updates coordinates.
    Dim before = UO.StealthCnt()
    UO.Wait(500)
    UO.Print(UO.StealthCnt() - before)
End Sub
```

**Parameter and execution notes:**

- Without Player or when Player is not hidden, resets count=0 and saves the current X/Y (or -1). When stealth, compares with previous saved X/Y, adds offset and updates coordinates.

### Complete helper function

```vb
# Complete helper function
#
# Reads the character's local stealth offset counter.
#
# Integer — accumulated amount of max(abs(deltaX),abs(deltaY)) between calls at IsHidden. This is not
# guaranteed number of server stealth steps and no remaining limit.

Sub Main()
    # The counter changes as it is read. Moving back and forth between calls can be skipped;
    # changing Z without X/Y does not increase the counter.

    # The counter changes as it is read. Moving back and forth between calls can be skipped; changing Z without X/Y does not increase the counter.
    If UO.Hidden() Then
        UO.Print(UO.StealthCnt())
    Else
        UO.Print(UO.StealthCnt())
    End If
End Sub
```

**Parameter and execution notes:**

- The counter changes as it is read. Moving back and forth between calls can be skipped; changing Z without X/Y does not increase the counter.

---

[ru](API-UO-StealthCnt) · [en](API-UO-StealthCnt-en) · [uk](API-UO-StealthCnt-uk) · [de](API-UO-StealthCnt-de) · [fr](API-UO-StealthCnt-fr) · [it](API-UO-StealthCnt-it) · [es](API-UO-StealthCnt-es) · [zh-tw](API-UO-StealthCnt-zh-tw) · [ja](API-UO-StealthCnt-ja) · [ko](API-UO-StealthCnt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
