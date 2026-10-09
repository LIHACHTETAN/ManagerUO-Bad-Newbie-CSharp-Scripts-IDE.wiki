# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Stores a named value in a temporary list, such as a loot-rule graphic or processed-item counter.

## Exact syntax

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## Parameters

- `nameValue` — Any is converted to text. Names ignore case: "bandage" and "BANDAGE" identify one key. Prefer a nonempty string; an empty name is also allowed.
- `value` — Any: retains the BASIC value and its type, for example an Integer graphic/count or String mode. Storing a value does not create a game item.

## Returns

Unit: no return value; call as a statement.

## Behavior

- The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.
- A new name appends. Rewriting a case-insensitively matching name replaces its value and casing in place. Reading removes nothing. Do not clear or append during enumeration when stable indices are needed.
- Local operations: no packets, object searches or delay. Set/Get scan names linearly; prefer Dictionary for large collections. This family has no single-key removal command; Clear removes everything.

### Internal functions: from call to result

Stores a named value in a temporary list, such as a loot-rule graphic or processed-item counter.

#### 1. GListSet

GListSet converts the name with ToString, uses FindIndex/OrdinalIgnoreCase, then replaces the pair or calls Add.

Unit: no return value; call as a statement.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `GListSet`.

The list belongs to one runtime instance. Separate script runs have separate lists. These commands neither write a file nor participate in saved profile state; a new runtime starts empty. GList is distinct from VAR/Dim and UO.SetGlobal.


## Examples

### GListSet — 1

```vb
# GListSet — 1
#
# Stores a named value in a temporary list, such as a loot-rule graphic or processed-item
# counter.
#
# Unit: no return value; call as a statement.

SUB Main()
    # bandage/gold name rules; numbers are graphics. BANDAGE replaces the first entry without
    # creating a third. Enumeration shows the order.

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

- bandage/gold name rules; numbers are graphics. BANDAGE replaces the first entry without creating a third. Enumeration shows the order.

### GListSet — 2

```vb
# GListSet — 2
#
# Stores a named value in a temporary list, such as a loot-rule graphic or processed-item
# counter.
#
# Unit: no return value; call as a statement.

SUB Main()
    # processed starts at zero; three iterations increase it to 3. No items are moved.

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**Parameter and execution notes:**

- processed starts at zero; three iterations increase it to 3. No items are moved.

### GListSet — 3

```vb
# GListSet — 3
#
# Stores a named value in a temporary list, such as a loot-rule graphic or processed-item
# counter.
#
# Unit: no return value; call as a statement.

SUB Main()
    # mode is a string; limit is the number 2. The mode selects a branch and the limit bounds it to
    # two iterations.

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**Parameter and execution notes:**

- mode is a string; limit is the number 2. The mode selects a branch and the limit bounds it to two iterations.

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
