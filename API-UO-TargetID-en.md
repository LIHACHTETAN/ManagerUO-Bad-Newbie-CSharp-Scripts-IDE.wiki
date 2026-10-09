# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the ID of the current target cursor.

## Exact syntax

```text
UO.TargetID() -> Any
```

## Parameters

No parameters.

## Returns

Integer is the 32 bit of the cursor's ID, not the serial of the last object. If there is no cursor, 0 is returned. If the most significant bit is set, Integer is negative; Int2Hex saves its bits. Real cursorID=0 and local scope can also give 0: check TargetPresent for activity. In this client, the special non-zero substitution for the zero ID is not used.

## Behavior

- LastTarget/GetSerial("lasttarget") refers to the selected object, TargetID refers to the target request. These values ​​cannot be replaced with each other.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads the ID of the current target cursor.

Registered forms:
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget") refers to the selected object, TargetID refers to the target request. These values ​​cannot be replaced with each other.

Tested fragment C#:
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

LastTarget/GetSerial("lasttarget") refers to the selected object, TargetID refers to the target request. These values ​​cannot be replaced with each other.

Tested fragment C#:
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetTargetCursorId`.

Integer is the 32 bit of the cursor's ID, not the serial of the last object. If there is no cursor, 0 is returned. If the most significant bit is set, Integer is negative; Int2Hex saves its bits. Real cursorID=0 and local scope can also give 0: check TargetPresent for activity. In this client, the special non-zero substitution for the zero ID is not used.


## Examples

### Print ID of the active cursor

```vb
# Print ID of the active cursor
#
# Reads the ID of the current target cursor.
#
# Integer is the 32 bit of the cursor's ID, not the serial of the last object. When there is no cursor
# 0 returns. If the most significant bit is set, Integer is negative; Int2Hex saves its bits.
# Real cursorID=0 and local sight can also give 0: check TargetPresent for
# activity determination. In this client, the special non-zero substitution for zero ID is not
# used.

SUB Main()
    # There are no arguments.
    # Int2Hex allows you to see all the bits of ID, including the most significant bit.

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**Parameter and execution notes:**

- There are no arguments.
- Int2Hex allows you to see all the bits of ID, including the most significant bit.

### Distinguish between two types of ID

```vb
# Distinguish between two types of ID
#
# Reads the ID of the current target cursor.
#
# Integer is the 32 bit of the cursor's ID, not the serial of the last object. When there is no cursor
# 0 returns. If the most significant bit is set, Integer is negative; Int2Hex saves its bits.
# Real cursorID=0 and local sight can also give 0: check TargetPresent for
# activity determination. In this client, the special non-zero substitution for zero ID is not
# used.

SUB Main()
    # cursor - ID sight, object - serial object.
    # In TargetToObject, object is transmitted, not cursor.

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**Parameter and execution notes:**

- cursor - ID sight, object - serial object.
- In TargetToObject, object is transmitted, not cursor.

### Check after waiting

```vb
# Check after waiting
#
# Reads the ID of the current target cursor.
#
# Integer is the 32 bit of the cursor's ID, not the serial of the last object. When there is no cursor
# 0 returns. If the most significant bit is set, Integer is negative; Int2Hex saves its bits.
# Real cursorID=0 and local sight can also give 0: check TargetPresent for
# activity determination. In this client, the special non-zero substitution for zero ID is not
# used.

SUB Main()
    # 1000 — wait timeout in milliseconds.
    # The sign of occurrence is the result WaitForTarget; the sign of cursor is not checked for this.

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**Parameter and execution notes:**

- 1000 — wait timeout in milliseconds.
- The sign of occurrence is the result WaitForTarget; the sign of cursor is not checked for this.

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
