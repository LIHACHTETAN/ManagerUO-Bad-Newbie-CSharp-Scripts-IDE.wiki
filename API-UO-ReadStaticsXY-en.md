# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads flat static records of the current card in the cell.

## Exact syntax

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parameters

- `X` — Integer world coordinates of the cell.
- `Y` — Integer world coordinates of the cell.
- `WorldNum` — Integer current card number. Another map does not load and gives an empty array.

## Returns

Array Integer, triplets [graphic, Z, hue, graphic, Z, hue, ...]. No card/mismatch WorldNum is an empty array.

## Behavior

- Bridge.GetStaticTiles includes Static, Multi and Item from the TNext chain of the cell; Land is excluded. This is not a Pascal record or an array of nested three-element records.
- Number of records = GetArrayLength(result)/3. Only downloaded data is read; there are no requests for unknown geometry to the server.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Reads flat static records of the current card in the cell.

Bridge.GetStaticTiles includes Static, Multi and Item from the TNext chain of the cell; Land is excluded. This is not a Pascal record or an array of nested three-element records.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles includes Static, Multi and Item from the TNext chain of the cell; Land is excluded. This is not a Pascal record or an array of nested three-element records.

Array Integer, triplets [graphic, Z, hue, graphic, Z, hue, ...]. No card/mismatch WorldNum is an empty array.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetStaticTiles`.

Number of records = GetArrayLength(result)/3. Only downloaded data is read; there are no requests for unknown geometry to the server.


## Examples

### Direct call

```vb
# Direct call
#
# Reads flat static records of the current card in the cell.
#
# Array Integer, triplets [graphic, Z, hue, graphic, Z, hue, ...]. Missing card/mismatch
# WorldNum is an empty array.

Sub Main()
    # Reads flat static records of the current card in the cell.

    # Reads flat static records of the current card in the cell.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**Parameter and execution notes:**

- Reads flat static records of the current card in the cell.

### Explicit option

```vb
# Explicit option
#
# Reads flat static records of the current card in the cell.
#
# Array Integer, triplets [graphic, Z, hue, graphic, Z, hue, ...]. Missing card/mismatch
# WorldNum is an empty array.

Sub Main()
    # Bridge.GetStaticTiles includes Static, Multi and Item from the TNext chain of the cell; Land is excluded.
    # This is not a Pascal record or an array of nested three-element records.

    # Bridge.GetStaticTiles includes Static, Multi and Item from the TNext chain of the cell; Land is excluded. This is not a Pascal record or an array of nested three-element records.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**Parameter and execution notes:**

- Bridge.GetStaticTiles includes Static, Multi and Item from the TNext chain of the cell; Land is excluded. This is not a Pascal record or an array of nested three-element records.

### Complete helper function

```vb
# Complete helper function
#
# Reads flat static records of the current card in the cell.
#
# Array Integer, triplets [graphic, Z, hue, graphic, Z, hue, ...]. Missing card/mismatch
# WorldNum is an empty array.

Sub Main()
    # Number of records = GetArrayLength(result)/3. Only downloaded data is read; no
    # requests of unknown geometry to the server.

    # Number of records = GetArrayLength(result)/3. Only downloaded data is read; there are no requests for unknown geometry to the server.
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**Parameter and execution notes:**

- Number of records = GetArrayLength(result)/3. Only downloaded data is read; there are no requests for unknown geometry to the server.

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
