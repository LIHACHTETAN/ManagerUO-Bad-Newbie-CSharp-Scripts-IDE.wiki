# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Tries to write text to textentry of the current gump.

## Exact syntax

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## Parameters

- `Value` — Text via ToString; saved as transmitted.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteClientApiCompatibility calls SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 is not a normal zero-based index: writing is only possible if an existing field maps to such ID in the gump implementation.
- The future gump does not wait, does not open prompt and does not register hook. If there is no matching field, SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Tries to write text to textentry of the current gump.

ExecuteClientApiCompatibility calls SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 is not a normal zero-based index: writing is only possible if an existing field maps to such ID in the gump implementation.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility calls SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 is not a normal zero-based index: writing is only possible if an existing field maps to such ID in the gump implementation.

The future gump does not wait, does not open prompt and does not register hook. If there is no matching field, SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

The future gump does not wait, does not open prompt and does not register hook. If there is no matching field, SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `TrySetGumpValueUnsafe`.

The future gump does not wait, does not open prompt and does not register hook. If there is no matching field, SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.


## Examples

### Direct call

```vb
# Direct call
#
# Tries to write text to textentry of the current gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Tries to write text to textentry of the current gump.

    # Tries to write text to textentry of the current gump.
    UO.WaitTextEntry("Example")
End Sub
```

**Parameter and execution notes:**

- Tries to write text to textentry of the current gump.

### Explicit option

```vb
# Explicit option
#
# Tries to write text to textentry of the current gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteClientApiCompatibility calls SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 not
    # is a normal zero index: writing is only possible if the existing field
    # maps to such ID in the gump implementation.

    # ExecuteClientApiCompatibility calls SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 is not a normal null index: writing is only possible if an existing field maps to such ID in the gump implementation.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**Parameter and execution notes:**

- ExecuteClientApiCompatibility calls SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 is not a normal null index: writing is only possible if an existing field maps to such ID in the gump implementation.

### Complete helper function

```vb
# Complete helper function
#
# Tries to write text to textentry of the current gump.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The future gump does not wait, does not open prompt and does not register hook. If there is no suitable field,
    # SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.

    # The future gump does not wait, does not open prompt and does not register hook. If there is no matching field, SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**Parameter and execution notes:**

- The future gump does not wait, does not open prompt and does not register hook. If there is no matching field, SetGumpValue displays a message. For a known field, use SetGump with an explicit ID/index.

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
