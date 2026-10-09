# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Creates or modifies only a local client item.

## Exact syntax

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## Parameters

- `type` — Mandatory graphic 1..65535; unnamed type via ResolveType: This legacy branch uses Arg/Integer.
- `serial` — Optional item serial. 0 (default) allocates a free ID from the local range around 0x7FFEFFFF; an explicit item serial can match an already loaded item and change its local model.
- `count` — Optional quantity, default 1. The non-positive becomes 1; maximum 65535.
- `color` — Optional hue, default 0; limited to 0..65535.
- `x` — Optional world coordinates, default self; negative ones use self, then limit themselves to 0..65535. Z is always the current Player.Z.
- `y` — Optional world coordinates, default self; negative ones use self, then limit themselves to 0..65535. Z is always the current Player.Z.

## Returns

Unit - no value. Call on a separate line; completion does not confirm the server's action.

## Behavior

- CreateFakeItem requires Player and valid graphic/item serial. GetOrCreateItem returns the local model; if it is in a container, deletes the connection. Assigns ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false and IsMulti=false.
- The Legacy command discards the returned serial. When 0 displays an error message. The server does not create the item: the action does not provide a real item, loot, or transfer rights. For example, leave serial=0.

### Internal functions: from call to result

The steps below indicate the actual project methods and data flow of this team. The script functions are defined in the examples.

#### 1. ExecuteLegacyManualAlias

Creates or modifies only a local client item.

CreateFakeItem requires Player and valid graphic/item serial. GetOrCreateItem returns the local model; if it is in a container, deletes the connection. Assigns ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false and IsMulti=false.

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem requires Player and valid graphic/item serial. GetOrCreateItem returns the local model; if it is in a container, deletes the connection. Assigns ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false and IsMulti=false.

Unit - no value. Call on a separate line; completion does not confirm the server's action.

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `CreateFakeItem`.

The Legacy command discards the returned serial. When 0 displays an error message. The server does not create the item: the action does not provide a real item, loot, or transfer rights. For example, leave serial=0.


## Examples

### Direct call

```vb
# Direct call
#
# Creates or modifies only a local client item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # Creates or modifies only a local client item.

    # Creates or modifies only a local client item.
    UO.MakeFakeItem(0x0E21)
End Sub
```

**Parameter and execution notes:**

- Creates or modifies only a local client item.

### Explicit option

```vb
# Explicit option
#
# Creates or modifies only a local client item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # CreateFakeItem requires Player and valid graphic/item serial. GetOrCreateItem returns
    # local model; if it is in a container, deletes the connection. Assigns ground container 0xFFFFFFFF,
    # graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false and
    # IsMulti=false.

    # CreateFakeItem requires Player and valid graphic/item serial. GetOrCreateItem returns the local model; if it is in a container, deletes the connection. Assigns ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false and IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**Parameter and execution notes:**

- CreateFakeItem requires Player and valid graphic/item serial. GetOrCreateItem returns the local model; if it is in a container, deletes the connection. Assigns ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false and IsMulti=false.

### Complete helper function

```vb
# Complete helper function
#
# Creates or modifies only a local client item.
#
# Unit - no value. Call on a separate line; completion does not confirm the server's action.

Sub Main()
    # The Legacy command discards the returned serial. When 0 displays an error message. Server
    # item does not create: the action does not provide an actual item, loot, or carry rights. For
    # For example, leave serial=0.

    # The Legacy command discards the returned serial. When 0 displays an error message. The server does not create the item: the action does not provide a real item, loot, or transfer rights. For example, leave serial=0.
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**Parameter and execution notes:**

- The Legacy command discards the returned serial. When 0 displays an error message. The server does not create the item: the action does not provide a real item, loot, or transfer rights. For example, leave serial=0.

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
