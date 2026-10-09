# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads a temporary rule or counter by name.

## Exact syntax

```text
UO.GListGet(nameValue:Any) -> Any
```

## Parameters

- `nameValue` — Any is converted to text. Names ignore case: "bandage" and "BANDAGE" identify one key. Prefer a nonempty string; an empty name is also allowed.

## Returns

Any: stored value with its type. Missing key returns Integer 0; Get alone cannot distinguish stored zero from absence.

## Behavior

- The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.
- A new name appends. Rewriting a case-insensitively matching name replaces its value and casing in place. Reading removes nothing. Do not clear or append during enumeration when stable indices are needed.
- Local operations: no packets, object searches or delay. Set/Get scan names linearly; prefer Dictionary for large collections. This family has no single-key removal command; Clear removes everything.

### Internal functions: from call to result

Reads a temporary rule or counter by name.

#### 1. GListGet

GListGet performs the same name search and returns its Value or InjectionValue.Zero.

Any: stored value with its type. Missing key returns Integer 0; Get alone cannot distinguish stored zero from absence.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GListGet`.

The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.


## Examples

### GListGet — 1

```vb
# GListGet — 1
#
# Reads a temporary rule or counter by name.
#
# Any: stored value with its type. Missing key returns Integer 0; Get alone cannot distinguish
# stored zero from absence.

SUB Main()
    # BANDAGE finds bandage. 0x0E21 is a bandage graphic, not a unique serial.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**Parameter and execution notes:**

- BANDAGE finds bandage. 0x0E21 is a bandage graphic, not a unique serial.

### GListGet — 2

```vb
# GListGet — 2
#
# Reads a temporary rule or counter by name.
#
# Any: stored value with its type. Missing key returns Integer 0; Get alone cannot distinguish
# stored zero from absence.

SUB Main()
    # The complete HasEntry helper enumerates names to distinguish recorded zero from missing. Its
    # custom keys are ASCII names.

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Parameter and execution notes:**

- The complete HasEntry helper enumerates names to distinguish recorded zero from missing. Its custom keys are ASCII names.

### GListGet — 3

```vb
# GListGet — 3
#
# Reads a temporary rule or counter by name.
#
# Any: stored value with its type. Missing key returns Integer 0; Get alone cannot distinguish
# stored zero from absence.

SUB Main()
    # delay is milliseconds. WAIT accepts this value only within 50–5000; the example waits 350 ms.

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**Parameter and execution notes:**

- delay is milliseconds. WAIT accepts this value only within 50–5000; the example waits 350 ms.

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
