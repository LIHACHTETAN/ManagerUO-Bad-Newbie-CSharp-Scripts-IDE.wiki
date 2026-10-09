# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Changes whether party members are allowed to remove items from a corpse.

## Exact syntax

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## Parameters

- `Value` — 0 turns off; any non-zero integer includes.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- PartyCanLoot locally sets Party.CanLoot and calls RequestPartyLootState(enabled). Non-zero Value turns on, 0 turns off. The server still checks the rules.
- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteClientApiCompatibility

Changes whether party members are allowed to remove items from a corpse.

PartyCanLoot locally sets Party.CanLoot and calls RequestPartyLootState(enabled). Non-zero Value turns on, 0 turns off. The server still checks the rules.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot locally sets Party.CanLoot and calls RequestPartyLootState(enabled). Non-zero Value turns on, 0 turns off. The server still checks the rules.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `PartyCanLoot`.

Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.


## Examples

### Direct call

```vb
# Direct call
#
# Changes whether party members are allowed to remove items from a corpse.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Changes whether party members are allowed to remove items from a corpse.

    # Changes whether party members are allowed to remove items from a corpse.
    UO.PartyCanLootMe(1)
End Sub
```

**Parameter and execution notes:**

- Changes whether party members are allowed to remove items from a corpse.

### Explicit option

```vb
# Explicit option
#
# Changes whether party members are allowed to remove items from a corpse.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # PartyCanLoot locally sets Party.CanLoot and calls RequestPartyLootState(enabled).
    # Non-zero Value turns on, 0 turns off. The server still checks the rules.

    # PartyCanLoot locally sets Party.CanLoot and calls RequestPartyLootState(enabled). Non-zero Value turns on, 0 turns off. The server still checks the rules.
    UO.PartyCanLootMe(0)
End Sub
```

**Parameter and execution notes:**

- PartyCanLoot locally sets Party.CanLoot and calls RequestPartyLootState(enabled). Non-zero Value turns on, 0 turns off. The server still checks the rules.

### Complete helper function

```vb
# Complete helper function
#
# Changes whether party members are allowed to remove items from a corpse.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Bridge sends a request on the game stream. Server rules apply; built-in wait
    # no confirmation.

    # Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode is passed as a separate argument
    UO.PartyCanLootMe(mode)
End Sub
```

**Parameter and execution notes:**

- Bridge sends a request on the game stream. Server rules apply; There is no built-in waiting for confirmation.

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
