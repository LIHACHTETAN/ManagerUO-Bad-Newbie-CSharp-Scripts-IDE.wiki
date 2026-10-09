# UO.SetDressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Sets a pause between requests to change clothes.

## Exact syntax

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```

## Parameters

- `delayms` — Integer, milliseconds. The value is limited to 10..10000 inclusive.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- SetDressSpeed saves state.DressSpeed = max(10, min(10000, delayms)). The operations of saved sets take advantage of this; the speed of actions allowed by the server does not change.
- A value less than 10 becomes 10, a value greater than 10000 becomes 10000. The team does not put on or take off items.
- In the normal client host, this state-backed data comes from the manager’s GetPersistentState and is shared by scripts/chat/macros in the same world/profile, rather than privately owned by one script. A separate process or explicitly independent InjectionRuntimeState has a different state. Profile loading/cleanup can replace it; stored serials still require loaded-world validation.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. SetDressSpeed

Sets a pause between requests to change clothes.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `SetDressSpeed`.

A value less than 10 becomes 10, a value greater than 10000 becomes 10000. The team does not put on or take off items.


## Examples

### Direct call

```vb
# Direct call
#
# Sets a pause between requests to change clothes.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Sets a pause between requests to change clothes.

    # Sets a pause between requests to change clothes.
    UO.SetDressSpeed(250)
End Sub
```

**Parameter and execution notes:**

- Sets a pause between requests to change clothes.

### Explicit option

```vb
# Explicit option
#
# Sets a pause between requests to change clothes.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # SetDressSpeed saves state.DressSpeed = max(10, min(10000, delayms)). They take advantage of this
    # operations of saved sets; the speed of actions allowed by the server does not change.

    # SetDressSpeed saves state.DressSpeed = max(10, min(10000, delayms)). The operations of saved sets take advantage of this; the speed of actions allowed by the server does not change.
    UO.SetDressSpeed(0)
    UO.Print(UO.DressSpeed())
End Sub
```

**Parameter and execution notes:**

- SetDressSpeed saves state.DressSpeed = max(10, min(10000, delayms)). The operations of saved sets take advantage of this; the speed of actions allowed by the server does not change.

### Complete helper function

```vb
# Complete helper function
#
# Sets a pause between requests to change clothes.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # A value less than 10 becomes 10, a value greater than 10000 becomes 10000. The team does not put on or take off
    # items.

    # A value less than 10 becomes 10, a value greater than 10000 becomes 10000. The team does not put on or take off items.
    UO.SetDressSpeed(20000)
    UO.Print(UO.DressSpeed())
End Sub
```

**Parameter and execution notes:**

- A value less than 10 becomes 10, a value greater than 10000 becomes 10000. The team does not put on or take off items.

---

[ru](API-UO-SetDressSpeed) · [en](API-UO-SetDressSpeed-en) · [uk](API-UO-SetDressSpeed-uk) · [de](API-UO-SetDressSpeed-de) · [fr](API-UO-SetDressSpeed-fr) · [it](API-UO-SetDressSpeed-it) · [es](API-UO-SetDressSpeed-es) · [zh-tw](API-UO-SetDressSpeed-zh-tw) · [ja](API-UO-SetDressSpeed-ja) · [ko](API-UO-SetDressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
