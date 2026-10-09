# UO.WaitGumpEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes up to three textentry fields of the current gump.

## Exact syntax

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```

## Parameters

- `index` — Integer ID element or zero index, as in SetGump. The arguments come in pairs: selector, value.
- `index2` — Integer ID element or zero index, as in SetGump. The arguments come in pairs: selector, value.
- `index3` — Integer ID element or zero index, as in SetGump. The arguments come in pairs: selector, value.
- `state` — Field value via ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts the text.
- `text` — Field value via ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts the text.
- `state2` — Field value via ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts the text.
- `text2` — Field value via ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts the text.
- `state3` — Field value via ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts the text.
- `text3` — Field value via ToString. Checkbox includes "checked"/"true"/non-zero number; textentry accepts the text.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.
- The name Wait does not mean waiting: there is no blocking and no queue for the future gump. If a field is missing, an error is displayed. The button response is not sent.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Changes up to three textentry fields of the current gump.

ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.

The name Wait does not mean waiting: there is no blocking and no queue for the future gump. If a field is missing, an error is displayed. The button response is not sent.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

The name Wait does not mean waiting: there is no blocking and no queue for the future gump. If a field is missing, an error is displayed. The button response is not sent.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TrySetGumpValueUnsafe`.

The name Wait does not mean waiting: there is no blocking and no queue for the future gump. If a field is missing, an error is displayed. The button response is not sent.


## Examples

### Direct call

```vb
# Direct call
#
# Changes up to three textentry fields of the current gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changes up to three textentry fields of the current gump.

    # Changes up to three textentry fields of the current gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "Example")
    End If
End Sub
```

**Parameter and execution notes:**

- Changes up to three textentry fields of the current gump.

### Explicit option

```vb
# Explicit option
#
# Changes up to three textentry fields of the current gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1,
    # "textentry", selector, value). All registered forms are 2, 4 or 6 arguments.

    # ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second")
    End If
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias goes through the arguments in pairs and calls SetGumpValue(-1, "textentry", selector, value) for each. All registered forms are 2, 4 or 6 arguments.

### Complete helper function

```vb
# Complete helper function
#
# Changes up to three textentry fields of the current gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The name Wait does not mean waiting: there is no blocking and no queue for the future gump. When
    # In the absence of a field, an error is displayed. The button response is not sent.

    # The name Wait does not mean waiting: there is no blocking and no queue for the future gump. If a field is missing, an error is displayed. The button response is not sent.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third")
    End If
End Sub
```

**Parameter and execution notes:**

- The name Wait does not mean waiting: there is no blocking and no queue for the future gump. If a field is missing, an error is displayed. The button response is not sent.

---

[ru](API-UO-WaitGumpEntry) · [en](API-UO-WaitGumpEntry-en) · [uk](API-UO-WaitGumpEntry-uk) · [de](API-UO-WaitGumpEntry-de) · [fr](API-UO-WaitGumpEntry-fr) · [it](API-UO-WaitGumpEntry-it) · [es](API-UO-WaitGumpEntry-es) · [zh-tw](API-UO-WaitGumpEntry-zh-tw) · [ja](API-UO-WaitGumpEntry-ja) · [ko](API-UO-WaitGumpEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
