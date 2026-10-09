# UO.RemoveNeckless

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Requests removal of an item from layer Neck.

## Exact syntax

```text
UO.RemoveNeckless() -> Unit
```

## Parameters

No parameters.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- ExecuteLegacyManualAlias calls Unequip("Neck"). ConvertLayer selects the numeric layer, bridge.Unequip requests transfer to the backpack.
- The result of the internal Unequip (1/0) of the legacy command is discarded; call on a separate line. If there is no item/backpack, the request may not be executed. The ObjAtLayer check after the call reads only the local state.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Requests removal of an item from layer Neck.

ExecuteLegacyManualAlias calls Unequip("Neck"). ConvertLayer selects the numeric layer, bridge.Unequip requests transfer to the backpack.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias calls Unequip("Neck"). ConvertLayer selects the numeric layer, bridge.Unequip requests transfer to the backpack.

The result of the internal Unequip (1/0) of the legacy command is discarded; call on a separate line. If there is no item/backpack, the request may not be executed. The ObjAtLayer check after the call reads only the local state.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `Unequip`.

#### 3. Unequip

The result of the internal Unequip (1/0) of the legacy command is discarded; call on a separate line. If there is no item/backpack, the request may not be executed. The ObjAtLayer check after the call reads only the local state.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `Unequip`.

The result of the internal Unequip (1/0) of the legacy command is discarded; call on a separate line. If there is no item/backpack, the request may not be executed. The ObjAtLayer check after the call reads only the local state.


## Examples

### Direct call

```vb
# Direct call
#
# Requests removal of an item from layer Neck.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Requests removal of an item from layer Neck.

    # Requests removal of an item from layer Neck.
    UO.RemoveNeckless()
End Sub
```

**Parameter and execution notes:**

- Requests removal of an item from layer Neck.

### Explicit option

```vb
# Explicit option
#
# Requests removal of an item from layer Neck.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # ExecuteLegacyManualAlias calls Unequip("Neck"). ConvertLayer selects the number layer,
    # bridge.Unequip requests transfer to a backpack.

    # ExecuteLegacyManualAlias calls Unequip("Neck"). ConvertLayer selects the numeric layer, bridge.Unequip requests transfer to the backpack.
    UO.Print(UO.ObjAtLayer("Neck"))
    UO.RemoveNeckless()
End Sub
```

**Parameter and execution notes:**

- ExecuteLegacyManualAlias calls Unequip("Neck"). ConvertLayer selects the numeric layer, bridge.Unequip requests transfer to the backpack.

### Complete helper function

```vb
# Complete helper function
#
# Requests removal of an item from layer Neck.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The result of the internal Unequip (1/0) of the legacy command is discarded; call separately
    # line. If there is no item/backpack, the request may not be executed. Checking ObjAtLayer after
    # The call only reads the local state.

    # The result of the internal Unequip (1/0) of the legacy command is discarded; call on a separate line. If there is no item/backpack, the request may not be executed. The ObjAtLayer check after the call reads only the local state.
    UO.RemoveNeckless()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Neck"))
End Sub
```

**Parameter and execution notes:**

- The result of the internal Unequip (1/0) of the legacy command is discarded; call on a separate line. If there is no item/backpack, the request may not be executed. The ObjAtLayer check after the call reads only the local state.

---

[ru](API-UO-RemoveNeckless) · [en](API-UO-RemoveNeckless-en) · [uk](API-UO-RemoveNeckless-uk) · [de](API-UO-RemoveNeckless-de) · [fr](API-UO-RemoveNeckless-fr) · [it](API-UO-RemoveNeckless-it) · [es](API-UO-RemoveNeckless-es) · [zh-tw](API-UO-RemoveNeckless-zh-tw) · [ja](API-UO-RemoveNeckless-ja) · [ko](API-UO-RemoveNeckless-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
