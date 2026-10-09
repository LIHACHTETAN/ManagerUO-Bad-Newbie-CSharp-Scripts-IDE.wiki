# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Clears the entire temporary list before another batch.

## Exact syntax

```text
UO.GListClear() -> Unit
```

## Parameters

No parameters.

## Returns

Unit: no return value. GListSize() is 0 afterwards.

## Behavior

- The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.
- A new name appends. Rewriting a case-insensitively matching name replaces its value and casing in place. Reading removes nothing. Do not clear or append during enumeration when stable indices are needed.
- Local operations: no packets, object searches or delay. Set/Get scan names linearly; prefer Dictionary for large collections. This family has no single-key removal command; Clear removes everything.

### Internal functions: from call to result

Clears the entire temporary list before another batch.

#### 1. GListClear

GListClear calls Clear on private globalList.

Unit: no return value. GListSize() is 0 afterwards.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GListClear`.

The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.


## Examples

### GListClear — 1

```vb
# GListClear — 1
#
# Clears the entire temporary list before another batch.
#
# Unit: no return value. GListSize() is 0 afterwards.

SUB Main()
    # Clear removes both rules; Size confirms emptiness. Character items are untouched.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**Parameter and execution notes:**

- Clear removes both rules; Size confirms emptiness. Character items are untouched.

### GListClear — 2

```vb
# GListClear — 2
#
# Clears the entire temporary list before another batch.
#
# Unit: no return value. GListSize() is 0 afterwards.

SUB Main()
    # Previous rules are cleared before ore is added; enumeration shows only graphic 0x19B9.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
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

- Previous rules are cleared before ore is added; enumeration shows only graphic 0x19B9.

### GListClear — 3

```vb
# GListClear — 3
#
# Clears the entire temporary list before another batch.
#
# Unit: no return value. GListSize() is 0 afterwards.

SUB Main()
    # The integer copied into retained survives clearing; the list itself now has zero entries.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**Parameter and execution notes:**

- The integer copied into retained survives clearing; the list itself now has zero entries.

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
