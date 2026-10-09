# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Counts named entries to detect an empty list or bound enumeration.

## Exact syntax

```text
UO.GListSize() -> Integer
```

## Parameters

No parameters.

## Returns

Integer >= 0: number of unique names, not items or stack units.

## Behavior

- The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.
- A new name appends. Rewriting a case-insensitively matching name replaces its value and casing in place. Reading removes nothing. Do not clear or append during enumeration when stable indices are needed.
- Local operations: no packets, object searches or delay. Set/Get scan names linearly; prefer Dictionary for large collections. This family has no single-key removal command; Clear removes everything.

### Internal functions: from call to result

Counts named entries to detect an empty list or bound enumeration.

#### 1. GListSize

GListSize reads private globalList.Count.

Integer >= 0: number of unique names, not items or stack units.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GListSize`.

The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.


## Examples

### GListSize — 1

```vb
# GListSize — 1
#
# Counts named entries to detect an empty list or bound enumeration.
#
# Integer >= 0: number of unique names, not items or stack units.

SUB Main()
    # An empty list returns from the procedure before processing rules.

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**Parameter and execution notes:**

- An empty list returns from the procedure before processing rules.

### GListSize — 2

```vb
# GListSize — 2
#
# Counts named entries to detect an empty list or bound enumeration.
#
# Integer >= 0: number of unique names, not items or stack units.

SUB Main()
    # Two rules occupy indices 0 and 1; i < Size prevents reading index 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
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

- Two rules occupy indices 0 and 1; i < Size prevents reading index 2.

### GListSize — 3

```vb
# GListSize — 3
#
# Counts named entries to detect an empty list or bound enumeration.
#
# Integer >= 0: number of unique names, not items or stack units.

SUB Main()
    # Replacing BANDAGE does not add a name: Size stays 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**Parameter and execution notes:**

- Replacing BANDAGE does not add a name: Size stays 2.

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
