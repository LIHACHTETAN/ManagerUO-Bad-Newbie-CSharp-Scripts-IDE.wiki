# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads a value by position, such as a graphic from a prepared rule list.

## Exact syntax

```text
UO.GListPosValue(index:Integer) -> Any
```

## Parameters

- `index` — Integer from 0 through GListSize()-1. This is not a serial, graphic or stack quantity.

## Returns

Any: stored typed value. Invalid index returns Integer 0; check bounds because a real zero is valid.

## Behavior

- The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.
- A new name appends. Rewriting a case-insensitively matching name replaces its value and casing in place. Reading removes nothing. Do not clear or append during enumeration when stable indices are needed.
- Local operations: no packets, object searches or delay. Set/Get scan names linearly; prefer Dictionary for large collections. This family has no single-key removal command; Clear removes everything.

### Internal functions: from call to result

Reads a value by position, such as a graphic from a prepared rule list.

#### 1. GListPosValue

GListPosValue checks the same bounds, then reads Value; otherwise InjectionValue.Zero.

Any: stored typed value. Invalid index returns Integer 0; check bounds because a real zero is valid.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GListPosValue`.

The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.


## Examples

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# Reads a value by position, such as a graphic from a prepared rule list.
#
# Any: stored typed value. Invalid index returns Integer 0; check bounds because a real zero is
# valid.

SUB Main()
    # Index 1 selects the second rule, gold. Bounds are checked first.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**Parameter and execution notes:**

- Index 1 selects the second rule, gold. Bounds are checked first.

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# Reads a value by position, such as a graphic from a prepared rule list.
#
# Any: stored typed value. Invalid index returns Integer 0; check bounds because a real zero is
# valid.

SUB Main()
    # The loop finds the bandage graphic in rules, not a live world item; it sends no game requests.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**Parameter and execution notes:**

- The loop finds the bandage graphic in rules, not a live world item; it sends no game requests.

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# Reads a value by position, such as a graphic from a prepared rule list.
#
# Any: stored typed value. Invalid index returns Integer 0; check bounds because a real zero is
# valid.

SUB Main()
    # Index 0 exists, so zero is a valid count; testing only for nonzero would be incorrect.

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**Parameter and execution notes:**

- Index 0 exists, so zero is a valid count; testing only for nonzero would be incorrect.

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
