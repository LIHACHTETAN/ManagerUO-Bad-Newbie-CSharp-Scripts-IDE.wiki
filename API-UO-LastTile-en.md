# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads the last saved tile target.

## Exact syntax

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## Parameters

- `index` — Optional Integer 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Out of range - 0. Without an index, the row of the entire record is returned.

## Returns

Without arguments String "graphic X Y Z" with decimal fields; with index - Integer of one field. The missing/short entry is padded with zeros.

## Behavior

- NormalizeLastTile completes the missing fields to four. The line does not contain map/hue/serial. The value 0 can mean a real graphic/coordinate or no field.
- The command only reads the saved tile target; does not create target and does not select a new cell. WaitTargetTile("lasttile") uses a separate record availability check.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. LastTile

Reads the last saved tile target.

NormalizeLastTile completes the missing fields to four. The line does not contain map/hue/serial. The value 0 can mean a real graphic/coordinate or no field.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile completes the missing fields to four. The line does not contain map/hue/serial. The value 0 can mean a real graphic/coordinate or no field.

The command only reads the saved tile target; does not create target and does not select a new cell. WaitTargetTile("lasttile") uses a separate record availability check.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `NormalizeLastTile`.

#### 3. LastTile

The command only reads the saved tile target; does not create target and does not select a new cell. WaitTargetTile("lasttile") uses a separate record availability check.

Without arguments String "graphic X Y Z" with decimal fields; with index - Integer of one field. The missing/short entry is padded with zeros.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `LastTile`.

The command only reads the saved tile target; does not create target and does not select a new cell. WaitTargetTile("lasttile") uses a separate record availability check.


## Examples

### Direct call

```vb
# Direct call
#
# Reads the last saved tile target.
#
# Without arguments String "graphic X Y Z" with decimal fields; with index - Integer of one field.
# The missing/short entry is padded with zeros.

Sub Main()
    # Reads the last saved tile target.

    # Reads the last saved tile target.
    UO.Print(UO.LastTile())
End Sub
```

**Parameter and execution notes:**

- Reads the last saved tile target.

### Explicit option

```vb
# Explicit option
#
# Reads the last saved tile target.
#
# Without arguments String "graphic X Y Z" with decimal fields; with index - Integer of one field.
# The missing/short entry is padded with zeros.

Sub Main()
    # NormalizeLastTile completes the missing fields to four. The line does not contain map/hue/serial.
    # The value 0 can mean a real graphic/coordinate or no field.

    # NormalizeLastTile completes the missing fields to four. The line does not contain map/hue/serial. The value 0 can mean a real graphic/coordinate or no field.
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**Parameter and execution notes:**

- NormalizeLastTile completes the missing fields to four. The line does not contain map/hue/serial. The value 0 can mean a real graphic/coordinate or no field.

### Complete helper function

```vb
# Complete helper function
#
# Reads the last saved tile target.
#
# Without arguments String "graphic X Y Z" with decimal fields; with index - Integer of one field.
# The missing/short entry is padded with zeros.

Sub Main()
    # The command only reads the saved tile target; does not create target and does not select a new cell.
    # WaitTargetTile("lasttile") uses a separate record availability check.

    # The command only reads the saved tile target; does not create target and does not select a new cell. WaitTargetTile("lasttile") uses a separate record availability check.
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**Parameter and execution notes:**

- The command only reads the saved tile target; does not create target and does not select a new cell. WaitTargetTile("lasttile") uses a separate record availability check.

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
