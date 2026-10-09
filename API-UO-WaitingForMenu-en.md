# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

The required number of appearances of server menu is limited.

## Exact syntax

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## Parameters

- `delay` — Integer timeout in milliseconds, negative becomes 0. Even with 0 one check is performed.
- `delayValue` — Integer timeout in milliseconds, negative becomes 0. Even with 0 one check is performed.
- `menuCount` — Optional number of appearances, minimum 1; default 1. This is not the number of menu items.
- `menuCountValue` — Optional number of appearances, minimum 1; default 1. This is not the number of menu items.
- `blockMenu` — An optional non-zero number closes menu when the condition is met; 0 leaves him.
- `blockMenuValue` — An optional non-zero number closes menu when the condition is met; 0 leaves him.
- `menuName` — Optional exact title, case sensitive; empty allows anyone.
- `menuNameValue` — Optional exact title, case sensitive; empty allows anyone.
- `skillOrSerial` — Optional last argument: TriggerWaitAction can first use the skill named or the object named serial. By default, 0 is no action.

## Returns

Integer Boolean: 1 - at least menuCount different appearances were noticed and the last one has the desired title; 0 - timeout. The existing menu can be counted immediately.

## Behavior

- After TriggerWaitAction reads GetLastMenuIdentity; new identity increases the counter. An empty identity resets the memory of the previous one, so the same menu can be counted again after closing/reopening.
- The boundary count is checked only with a new identity. If and matches, blockMenu closes menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. WaitingForMenu

The required number of appearances of server menu is limited.

After TriggerWaitAction reads GetLastMenuIdentity; new identity increases the counter. An empty identity resets the memory of the previous one, so the same menu can be counted again after closing/reopening.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitingForMenu`.

#### 2. TriggerWaitAction

After TriggerWaitAction reads GetLastMenuIdentity; new identity increases the counter. An empty identity resets the memory of the previous one, so the same menu can be counted again after closing/reopening.

The boundary count is checked only with a new identity. If and matches, blockMenu closes menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

The boundary count is checked only with a new identity. If and matches, blockMenu closes menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.

The boundary count is checked only with a new identity. If and matches, blockMenu closes menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

The boundary count is checked only with a new identity. If and matches, blockMenu closes menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.

Integer Boolean: 1 - at least menuCount different appearances were noticed and the last one has the desired title; 0 - timeout. The existing menu can be counted immediately.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `GetLastMenuCaption`.

The boundary count is checked only with a new identity. If and matches, blockMenu closes menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.


## Examples

### Direct call

```vb
# Direct call
#
# The required number of appearances of server menu is limited.
#
# Integer Boolean: 1 - a minimum of menuCount different appearances were noticed and the last one has the desired
# title; 0 - timeout. The existing menu can be counted immediately.

Sub Main()
    # The required number of appearances of server menu is limited.

    # The required number of appearances of server menu is limited.
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**Parameter and execution notes:**

- The required number of appearances of server menu is limited.

### Explicit option

```vb
# Explicit option
#
# The required number of appearances of server menu is limited.
#
# Integer Boolean: 1 - a minimum of menuCount different appearances were noticed and the last one has the desired
# title; 0 - timeout. The existing menu can be counted immediately.

Sub Main()
    # After TriggerWaitAction reads GetLastMenuIdentity; new identity increases the counter. Empty
    # identity resets the memory of the previous one, so the same menu after closing/reopening can
    # count again.

    # After TriggerWaitAction reads GetLastMenuIdentity; new identity increases the counter. An empty identity resets the memory of the previous one, so the same menu can be counted again after closing/reopening.
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**Parameter and execution notes:**

- After TriggerWaitAction reads GetLastMenuIdentity; new identity increases the counter. An empty identity resets the memory of the previous one, so the same menu can be counted again after closing/reopening.

### Complete helper function

```vb
# Complete helper function
#
# The required number of appearances of server menu is limited.
#
# Integer Boolean: 1 - a minimum of menuCount different appearances were noticed and the last one has the desired
# title; 0 - timeout. The existing menu can be counted immediately.

Sub Main()
    # The boundary count is checked only with a new identity. If it matches, blockMenu closes
    # menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.

    # The boundary count is checked only with a new identity. If and matches, blockMenu closes menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Parameter and execution notes:**

- The boundary count is checked only with a new identity. If and matches, blockMenu closes menu. Between checks Wait to 25 ms; the header is checked by Ordinal, not substring.

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
