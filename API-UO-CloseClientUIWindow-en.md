# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Closes the local client window of the specified type for a specific object. For example, you can remove the character's paper doll, his status, or the backpack window. The command does not close the game client and does not respond to the buttons of the server gump.

## Exact syntax

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## Parameters

- `UIWindowType` — Mandatory numeric window code: 0 - paperdoll (equipment), 1 - character status, 2 - profile, 3 - container. This is a separate list of four codes, not graphic/type of the body and not ID of the server gump. Other numbers do not find the window.
- `ID` — Serial of the object to which the window belongs: self/serial of the character for types 0..2, backpack/serial of the container for type 3. Accepts a number, a hex string, or a resolvable object alias. This is not the window number in the list InfoGumps. The unknown object alias is converted to 0.

## Returns

Unit - no value. The call is written on a separate line, without VAR result = and without IF UO.CloseClientUIWindow(...). If there is no suitable open window, nothing happens; the command does not return TRUE/FALSE.

## Behavior

- Both parameters are required. Both the window class and LocalSerial are compared. Calling with (3, self) does not mean a backpack: the backpack requires backpack.
- The bypass affects open windows of this type that have not yet been destroyed/serial; all matching windows are closed on the game thread. The remaining windows remain open.
- The interface closes, items are not removed from the container, and the character does not disappear from the world. It's safe to repeat: if the window is already closed, there is no match.
- For server dialogs, study [UO.CloseSimpleGump](API-UO-CloseSimpleGump-en) and [UO.NumGumpButton](API-UO-NumGumpButton-en); The codes 0..3 of this command do not apply there.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Converts window code and serial, calls bridge.CloseClientWindow.

Returns Unit regardless of whether there is a window.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

In the game stream, selects PaperDollGump, StatusGumpBase, ProfileGump or ContainerGump with the same LocalSerial.

For each match, call Dispose; unsupported code does not match any window.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

No internal return or number of closed windows results from the BASIC call.


## Examples

### Put away your paper doll

```vb
SUB Main()
    # 0 - paperdoll, self - serial of your character.
    UO.CloseClientUIWindow(0, self)
END SUB
```

**Parameter and execution notes:**

- Only the window for your character’s equipment closes; his status, profile and backpack remain separate windows.

### Close the backpack window after working with things

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 - container. We transfer ID of the backpack, not ID of the character.
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**Parameter and execution notes:**

- If the backpack was not opened, the action will not change anything. This command does not move items and does not return a result.

### Remove the status and profile of the selected character

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # Same serial, but different types of windows.
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # First, select a character with the usual target in the game.
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**Parameter and execution notes:**

- 1 - status, 2 - profile. id - serial of the selected mobile. ASC(text,0) here parses the string serial into a number with a spare 0. The user procedure does not promise anything about the presence of a window; both calls have Unit.

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
