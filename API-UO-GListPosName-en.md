# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads an entry name by position when enumerating rules.

## Exact syntax

```text
UO.GListPosName(index:Integer) -> String
```

## Parameters

- `index` — Integer from 0 through GListSize()-1. This is not a serial, graphic or stack quantity.

## Returns

String: name with the latest stored casing. Invalid index returns ""; an empty key also returns "".

## Behavior

- The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.
- A new name appends. Rewriting a case-insensitively matching name replaces its value and casing in place. Reading removes nothing. Do not clear or append during enumeration when stable indices are needed.
- Local operations: no packets, object searches or delay. Set/Get scan names linearly; prefer Dictionary for large collections. This family has no single-key removal command; Clear removes everything.

### Internal functions: from call to result

Reads an entry name by position when enumerating rules.

#### 1. GListPosName

GListPosName checks 0 <= index < Count, then reads Key; otherwise String.Empty.

String: name with the latest stored casing. Invalid index returns ""; an empty key also returns "".

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GListPosName`.

The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.


## Examples

### GListPosName — 1

```vb
# GListPosName — 1
#
# Reads an entry name by position when enumerating rules.
#
# String: name with the latest stored casing. Invalid index returns ""; an empty key also
# returns "".

SUB Main()
    # Index 0 is the first rule; nonempty size is checked before reading.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**Parameter and execution notes:**

- Index 0 is the first rule; nonempty size is checked before reading.

### GListPosName — 2

```vb
# GListPosName — 2
#
# Reads an entry name by position when enumerating rules.
#
# String: name with the latest stored casing. Invalid index returns ""; an empty key also
# returns "".

SUB Main()
    # HasEntry returns TRUE for the stored zero counter and FALSE for the missing name.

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

- HasEntry returns TRUE for the stored zero counter and FALSE for the missing name.

### GListPosName — 3

```vb
# GListPosName — 3
#
# Reads an entry name by position when enumerating rules.
#
# String: name with the latest stored casing. Invalid index returns ""; an empty key also
# returns "".

SUB Main()
    # Rewriting BANDAGE changes the first name casing in place; gold remains second.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- Rewriting BANDAGE changes the first name casing in place; gold remains second.

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
