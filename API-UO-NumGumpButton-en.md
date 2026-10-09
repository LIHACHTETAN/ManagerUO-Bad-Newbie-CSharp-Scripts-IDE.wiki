# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Activates an existing server gump button by strict window index and exact ButtonID.

## Exact syntax

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## Parameters

- `GumpIndex` — Mandatory Integer is the index of the active server gump, from 0 to GetGumpsCount()-1. This is not GumpID/serial. Negative number and index outside the list are invalid. Opening, closing, and reordering windows can change the index; Please check GetGumpID/GetGumpSerial before proceeding.
- `Value` — Integer - ButtonID from the description of a regular button. Not the line number, not the graphic button, not the GumpID.

## Returns

Integer (Boolean) - 1, if the window and button are found and the local action is performed; 0 if there is no window/button. Changing the page also returns 1. This is not confirmation of server processing.

This is a logical result: 1 = TRUE, 0 = FALSE. After VAR result = command(...), use IF result = TRUE THEN or IF result = 1 THEN; for a negative result, IF result = FALSE THEN or IF result = 0 THEN. Do not quote TRUE/FALSE. Call once and save the result: another call can repeat the action or read changed state.

## Behavior

- Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.
- Button SwitchPage switches the page locally. The Activate button causes a gump response; the window usually closes. Unlike SendGumpSelect, this command requires an existing ButtonID in the control tree.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Activates an existing server gump button by strict window index and exact ButtonID.

Registered forms:
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

Works with active server gumps. Backpack, map, settings and other local windows are not included in this list. One call reads data in the game thread; different calls may see different states of the list.

Tested fragment C#:
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

The input values and calls are taken from the previous stage. The specific method reads/modifies only the data shown below.

Button SwitchPage switches the page locally. The Activate button causes a gump response; the window usually closes. Unlike SendGumpSelect, this command requires an existing ButtonID in the control tree.

Tested fragment C#:
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `ActivateGumpButton`.

Integer (Boolean) - 1, if the window and button are found and the local action is performed; 0 if there is no window/button. Changing the page also returns 1. This is not confirmation of server processing.


## Examples

### Press a well-known button

```vb
# Press a well-known button
#
# Activates an existing server gump button by strict window index and exact ButtonID.
#
# Integer (Boolean) - 1, if the window and button are found and the local action is performed; 0 if not
# windows/buttons. Changing the page also returns 1. This is not confirmation of server processing.

SUB Main()
    # 0 is the window index, 77 is an example of ButtonID from the inspector. For your form you need its real ID.

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**Parameter and execution notes:**

- 0 is the window index, 77 is an example of ButtonID from the inspector. For your form you need its real ID.

### Check the window type first

```vb
# Check the window type first
#
# Activates an existing server gump button by strict window index and exact ButtonID.
#
# Integer (Boolean) - 1, if the window and button are found and the local action is performed; 0 if not
# windows/buttons. Changing the page also returns 1. This is not confirmation of server processing.

SUB Main()
    # 0x12345678 - expected GumpID, 100 - ButtonID. These two numbers belong to different spaces
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Parameter and execution notes:**

- 0x12345678 - expected GumpID, 100 - ButtonID. These two numbers belong to different spaces ID.

### Change the checkbox before a button

```vb
# Change the checkbox before a button
#
# Activates an existing server gump button by strict window index and exact ButtonID.
#
# Integer (Boolean) - 1, if the window and button are found and the local action is performed; 0 if not
# windows/buttons. Changing the page also returns 1. This is not confirmation of server processing.

SUB Main()
    # 33 - ID checkbox, 1 - enable, 100 - ID button. The flag state will be included in the response only for
    # buttons Activate.

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Parameter and execution notes:**

- 33 - ID checkbox, 1 - enable, 100 - ID button. The checkbox state will be included in the response only for the Activate button.

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
