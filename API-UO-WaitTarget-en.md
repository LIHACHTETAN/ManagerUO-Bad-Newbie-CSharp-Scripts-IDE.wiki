# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Places serial in the queue of the next target request, or selects a target using filters.

## Exact syntax

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## Parameters

- `target` — A positive resolved serial/alias is set directly, other parameters are ignored. 0 or -1 enables search; another numeric sentinel cancels the next target.
- `type` — Optional graphic/type or type mask; -1 without limitation. Named types are allowed by ResolveType/ParseTypeMask.
- `color` — Optional hue: -1 or 0xFFFF without limitation.
- `distance` — Optional maximum distance in cells; default GetFindDistance. Parsing ResolveCompactDistance allows special values ​​according to the search setting.
- `notoriety` — Optional number/mask notoriety. A non-empty mask limits candidates to Mobile; without it, mobiles and world items are considered.
- `nearest` — Optional Boolean, default TRUE: sorts by distance, then serial.
- `maxZ` — Optional maximum abs(Z-selfZ), default GetFindVertical.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- When searching, it excludes self, serial=0, regular ignore list and selected named type filters; duplicates are removed. Direct positive serial does not pass these filters.
- The search only reads loaded objects. No matches/invalid sentinel - message and CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. WaitTarget itself does not use the item, does not open target and does not wait for the server to process it.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. CompactWaitTarget

Places serial in the queue of the next target request, or selects a target using filters.

When searching, it excludes self, serial=0, regular ignore list and selected named type filters; duplicates are removed. Direct positive serial does not pass these filters.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

When searching, it excludes self, serial=0, regular ignore list and selected named type filters; duplicates are removed. Direct positive serial does not pass these filters.

The search only reads loaded objects. No matches/invalid sentinel - message and CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. WaitTarget itself does not use the item, does not open target and does not wait for the server to process it.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

The search only reads loaded objects. No matches/invalid sentinel - message and CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. WaitTarget itself does not use the item, does not open target and does not wait for the server to process it.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `WaitTargetObject`.

The search only reads loaded objects. No matches/invalid sentinel - message and CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. WaitTarget itself does not use the item, does not open target and does not wait for the server to process it.


## Examples

### Direct call

```vb
# Direct call
#
# Places serial in the queue of the next target request, or selects a target using filters.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Places serial in the queue of the next target request, or selects a target using filters.

    # Places serial in the queue of the next target request, or selects a target using filters.
    UO.WaitTarget("self")
End Sub
```

**Parameter and execution notes:**

- Places serial in the queue of the next target request, or selects a target using filters.

### Explicit option

```vb
# Explicit option
#
# Places serial in the queue of the next target request, or selects a target using filters.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # When searching, it excludes self, serial=0, regular ignore list and selected named type filters;
    # duplicates are removed. Direct positive serial does not pass these filters.

    # When searching, it excludes self, serial=0, regular ignore list and selected named type filters; duplicates are removed. Direct positive serial does not pass these filters.
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**Parameter and execution notes:**

- When searching, it excludes self, serial=0, regular ignore list and selected named type filters; duplicates are removed. Direct positive serial does not pass these filters.

### Complete helper function

```vb
# Complete helper function
#
# Places serial in the queue of the next target request, or selects a target using filters.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The search only reads loaded objects. No matches/invalid sentinel - message and
    # CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. Himself
    # WaitTarget does not use the item, does not open target and does not wait for the server to process it.

    # The search only reads loaded objects. No matches/invalid sentinel - message and CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. WaitTarget itself does not use the item, does not open target and does not wait for the server to process it.
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Parameter and execution notes:**

- The search only reads loaded objects. No matches/invalid sentinel - message and CancelNextTarget. A successful selection calls WaitTargetObject and updates TicksTarget. WaitTarget itself does not use the item, does not open target and does not wait for the server to process it.

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
