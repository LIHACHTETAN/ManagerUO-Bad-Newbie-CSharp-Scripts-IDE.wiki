# UO.NumGumpRadiobutton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sets the state of a radio button in a server gump by index.

## Exact syntax

```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

## Parameters

- `GumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding.
- `RadiobuttonID` — Integer is the exact ID of the element from the gump description. This is not the element's serial number; the missing ID is not replaced with an index.
- `Value` — Integer - 1 enable/select, 0 disable. Numeric non-zero values, true and checked, are also recognized. 0 and 1 are recommended.

## Returns

Integer (Boolean) — 1, if the required element is found and its final value matches the specified one; 0 if the index is invalid, there is no ID/element type, or if the field did not accept an exact value. Re-setting an already set value is also successful.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Changes the local state. The fields and checked radio buttons are sent followed by the button response.
- Selecting a radio button deselects the adjacent radio button of the same group; regular checkboxes are independent.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Sets the state of a radio button in a server gump by index.

Registered forms:
```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetIndexedGumpValue

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Changes the local state. The fields and checked radio buttons are sent followed by the button response.

Tested fragment C#:
```csharp
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)
            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)
                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetIndexedGumpValue`.

#### 3. TrySetGumpValue

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Selecting a radio button deselects the adjacent radio button of the same group; regular checkboxes are independent.

Tested fragment C#:
```csharp
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)
            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TrySetGumpValue`.

Integer (Boolean) — 1, if the required element is found and its final value matches the specified one; 0 if the index is invalid, there is no ID/element type, or if the field did not accept an exact value. Re-setting an already set value is also successful.


## Examples

### Set the value and check the result

```vb
# Set the value and check the result
#
# Sets the state of a radio button in a server gump by index.
#
# Integer (Boolean) — 1, if the required element is found and its final value matches
# given; 0 if the index is invalid, there is no ID/element type, or if the field is not
# took on the exact value. Re-setting an already set value is also successful.

SUB Main()
    # 0 — window index; 33 - exact RadiobuttonID; 1 - new value. Replace 33 ID from your
    # Gampa.

    VAR ok = UO.NumGumpRadiobutton(0, 33, 1)
    IF ok = 0 THEN
        UO.Print('Control missing or value rejected')
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 — window index; 33 - exact RadiobuttonID; 1 - new value. Replace 33 with ID from your gump.

### Clear value

```vb
# Clear value
#
# Sets the state of a radio button in a server gump by index.
#
# Integer (Boolean) — 1, if the required element is found and its final value matches
# given; 0 if the index is invalid, there is no ID/element type, or if the field is not
# took on the exact value. Re-setting an already set value is also successful.

SUB Main()
    # 0 clears the field or unchecks it. The success of the change is returned, not the new value of the field.

    VAR ok = UO.NumGumpRadiobutton(0, 33, 0)
    UO.Print(STR(ok))
END SUB
```

**Parameter and execution notes:**

- 0 clears the field or unchecks it. The success of the change is returned, not the new value of the field.

### Fill in before answering

```vb
# Fill in before answering
#
# Sets the state of a radio button in a server gump by index.
#
# Integer (Boolean) — 1, if the required element is found and its final value matches
# given; 0 if the index is invalid, there is no ID/element type, or if the field is not
# took on the exact value. Re-setting an already set value is also successful.

SUB Main()
    # 100 - example of server confirmation ButtonID; it needs to be replaced ID of your window. 0 in
    # SendGumpSelect(0,100) — window index.
    # The answer can close the gump and change the indexes. sent means local send, not
    # the result of the operation confirmed by the server.

    IF UO.NumGumpRadiobutton(0, 33, 1) THEN
        VAR sent = UO.SendGumpSelect(0, 100)
        UO.Print(STR(sent))
    END IF
END SUB
```

**Parameter and execution notes:**

- 100 - example of server confirmation ButtonID; it needs to be replaced ID of your window. 0 to SendGumpSelect(0,100) - window index.
- The answer can close the gump and change the indexes. sent means local sending, the result of the operation not confirmed by the server.

---

[ru](API-UO-NumGumpRadiobutton) · [en](API-UO-NumGumpRadiobutton-en) · [uk](API-UO-NumGumpRadiobutton-uk) · [de](API-UO-NumGumpRadiobutton-de) · [fr](API-UO-NumGumpRadiobutton-fr) · [it](API-UO-NumGumpRadiobutton-it) · [es](API-UO-NumGumpRadiobutton-es) · [zh-tw](API-UO-NumGumpRadiobutton-zh-tw) · [ja](API-UO-NumGumpRadiobutton-ja) · [ko](API-UO-NumGumpRadiobutton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
