# UO.ObjAtLayerEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Reads an item/container in the specified layer for the specified loaded character.

## Exact syntax

```text
UO.ObjAtLayerEx(LayerType:Any, PlayerID:Any) -> Integer
```

## Parameters

- `LayerType` — Numerical layer number 1..29. Accepts an integer or a numeric string, such as 26 or "0x1A". String names Rhand/ShopBuyRestock and bare layer constants are not converted to numbers here. Use a number.
- `PlayerID` — Serial character/mobile, a number, a hex string, or a resolvable object name, such as "self"/"lasttarget". Graphic/type of the item or ID of the container itself are not suitable.

## Returns

Integer: serial of the item/container on the layer or 0 when the layer is empty/unknown, the number is invalid, or there is no Mobile loaded. This is not Boolean or the layer number.

## Behavior

- Reading is local, without target, purchase, container opening and network request.
- The range 1..29 is checked. Converting an inappropriate string parameter may cause an error; An arbitrary layer name should not be passed in place of a number.
- For your own character with a string layer name, a separate UO.ObjAtLayer is available. Do not confuse layer with world Z, the static index or gump coordinate.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Through local Arg resolves PlayerID and numeric LayerType.

This is a general number converter/serial, not ConvertLayer.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ObjAtLayerEx

On the game stream, it checks the layer 1..29 and searches for Mobile by ID. FindItemByLayer reads the slot of this mobile.

Returns serial from slot, otherwise 0.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ObjAtLayerEx`.

The examples show different store layers and safe handling of a missing result.


## Examples

### Receive a store container and list items

```vb
SUB Main()
    # ShopBuyRestock: vendor layer 26 (0x1A). He doesn't buy anything himself.
    # lasttarget must contain ID of the selected NPC seller.
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF

    # A numeric number is transmitted to ObjAtLayerEx, not the string ShopBuyRestock.
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("ShopBuyRestock container is not loaded")
        RETURN
    END IF
    UO.Print("Shop container ID: " + CStr(shop))

    # Only directly loaded content. There is no cost to nesting.
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        UO.Print(UO.GetName(item) + " | ID: " + CStr(item))
        UO.Print("Graphic: " + CStr(UO.GetType(item)))
        i = i + 1
    WEND
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- LayerType=26; PlayerID=vendor; shop - serial container. For GetContent, shop is transmitted, not the layer number.
- The array is indexed from 0 to length minus 1. Each element is serial. An empty array means there are no immediate elements loaded; the purchase is not fulfilled.

### Select the products of the desired graphic and count the units

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    VAR shop = UO.ObjAtLayerEx(26, vendor)
    IF shop = 0 THEN
        UO.Print("Shop layer is not loaded")
        RETURN
    END IF
    # Demo graphic fabric. Substitute the required graphic/type.
    VAR wantedType = 0x1766
    VAR stacks = 0
    VAR units = 0
    VAR items = UO.GetContent(shop)
    VAR i = 0
    WHILE i < GetArrayLength(items)
        VAR item = items[i]
        IF UO.GetType(item) = wantedType THEN
            stacks = stacks + 1
            # GetQuantity reads the number of units in a particular stack.
            units = units + UO.GetQuantity(item)
        END IF
        i = i + 1
    WEND
    UO.Print("Stacks: " + CStr(stacks) + " | Units: " + CStr(units))
END SUB
```

**Parameter and execution notes:**

- wantedType is graphic, and item is ID of a separate item. stacks counts records/stacks; units adds the quantity in them.
- This is a reading of the quantity already received, not the balance guaranteed by a future purchase. There is no price specified here.

### Compare three store layers through the full procedure

```vb
SUB Main()
    VAR vendor = lasttarget
    IF vendor = 0 THEN
        UO.Print("Vendor not selected")
        RETURN
    END IF
    # Each layer is read separately. The names below are signatures, the numbers are parameters API.
    ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk")
    ShowVendorLayer(vendor, 27, "ShopBuy / NRstk")
    ShowVendorLayer(vendor, 28, "ShopSell / Sell")
END SUB

SUB ShowVendorLayer(vendor, layerNumber, caption)
    VAR container = UO.ObjAtLayerEx(layerNumber, vendor)
    IF container = 0 THEN
        UO.Print(caption + ": not loaded")
        RETURN
    END IF
    VAR items = UO.GetContent(container)
    UO.Print(caption + " | Container ID: " + CStr(container))
    UO.Print("Loaded entries: " + CStr(GetArrayLength(items)))
END SUB
```

**Parameter and execution notes:**

- ShowVendorLayer is declared in its entirety. vendor - ID NPC, layerNumber - 26/27/28, caption - signature only.
- The containers may be unknown to the client. 0 is checked before GetContent: an explicit GetContent(0) would mean asking for items on the ground, which is not required here.

---

[ru](API-UO-ObjAtLayerEx) · [en](API-UO-ObjAtLayerEx-en) · [uk](API-UO-ObjAtLayerEx-uk) · [de](API-UO-ObjAtLayerEx-de) · [fr](API-UO-ObjAtLayerEx-fr) · [it](API-UO-ObjAtLayerEx-it) · [es](API-UO-ObjAtLayerEx-es) · [zh-tw](API-UO-ObjAtLayerEx-zh-tw) · [ja](API-UO-ObjAtLayerEx-ja) · [ko](API-UO-ObjAtLayerEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
