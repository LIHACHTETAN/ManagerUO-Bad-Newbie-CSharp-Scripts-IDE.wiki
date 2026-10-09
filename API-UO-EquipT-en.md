# UO.EquipT

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Finds the item of the specified graphic/type in the backpack and tries to put it on the specified character layer. For example, it allows you to equip a dagger without a saved serial. The team does not select the character's body: 0x0190/0x0191 are not suitable examples of weapons here.

## Layer names and numbers

| Number | Valid string names |
| ---: | --- |
| 0 | `Invalid` |
| 1 | `Rhand`, `RightHand`, `OneHanded` |
| 2 | `Lhand`, `LeftHand`, `TwoHanded` |
| 3 | `Shoes` |
| 4 | `Pants` |
| 5 | `Shirt` |
| 6 | `Hat`, `Helmet` |
| 7 | `Gloves` |
| 8 | `Ring` |
| 9 | `Talisman` |
| 10 | `Neck`, `Necklace` |
| 11 | `Hair` |
| 12 | `Waist` |
| 13 | `Torso` |
| 14 | `Brace`, `Bracelet` |
| 15 | `Face` |
| 16 | `Beard` |
| 17 | `Tunic` |
| 18 | `Ear`, `Earrings` |
| 19 | `Arms` |
| 20 | `Cloak` |
| 21 | `Bpack`, `Backpack`, `BackpackLayer` |
| 22 | `Robe` |
| 23 | `Skirt` |
| 24 | `Legs` |
| 25 | `Mount` |
| 26 | `Rstk`, `ShopBuyRestock` |
| 27 | `NRstk`, `ShopBuy` |
| 28 | `Sell`, `ShopSell` |
| 29 | `Bank` |

A recognizable name does not make the layer suitable for wearing any item. Invalid (0) is rejected; The magazine, bank, hair and mount layers are not regular weapon slots. To equip the item, it must have the appropriate data wearable/layer.

## Exact syntax

```text
UO.EquipT(layer:Any, type:Any) -> Unit
UO.EquipT(layer:Integer, type:Integer) -> Integer
```

## Parameters

- `layer` — Layer of equipment. Line "Rhand" - right hand (1), "Lhand" - left hand (2); a numeric number is also acceptable. All recognized names are listed in the layer table. The string "1" does not replace the number 1: an unknown string name causes an error. Select the actual layer of the thing itself: the command does not change its valid slot.
- `type` — One graphic item, for example 0x0F51 - a dagger. This is not serial of a specific thing and not graphic of the body mobile. Number or numeric hex string. Color is not specified: any hue is searched; the search recursively includes the loaded subcontainers of the knapsack. -1/0xFFFF like wildcard searches here are practically useless for choosing weapons: the first thing that may not match the layer will be taken.

## Returns

The result depends on the types of arguments. Two exact Integer (e.g. 1, 0x0F51) select the Equipt form and return Integer 1/TRUE if the client accepted the equip action, otherwise 0/FALSE. The string layer or type uses the general form EquipT with the result Unit: no value, do not assign the call to a variable. The letter case of the command does not change the form. No form waits for server confirmation; You can check the item you are already wearing through ObjAtLayer and GetType.

## Behavior

- Both arguments are required. First, FindType looks for an item in the backpack, then Equip checks its suitability. The search updates the overall results FindItem/FindCount/GetFoundItems. If there are multiple matches, the first item suitable for the search is selected; there is no separate choice by quality, hue or name.
- The client checks the wearable flag, the actual layer of the thing (1..29) and the ability to lift it. The item must be loaded. The server additionally decides whether it is allowed to be worn; an accepted local request does not prove success.
- If there is no item, the form Unit displays the message No item found; the numeric form returns 0. If you need to select a specific item by color/serial, use separate FindType and Equip. [UO.Equip](API-UO-Equip-en) accepts ID of the found item.
- While waiting for a response, do not start another item transfer at the same time. Check the layer changes rather than repeating the action endlessly.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. EquipT

The general form converts type, looks it up to backpack, and converts the name/number to layer.

The call ends with Unit; the result bridge.Equip is not passed to the script.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `EquipT`.

#### 2. ExecuteLegacyManualAlias

The form Integer/Integer performs the same search and returns the result bridge.Equip.

No item - 0; The serial found is not itself the result of this command.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 3. Equip

Checks wearable, item layer, then picks up and sends equipment.

1 means an accepted local action, not a confirmed server response.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Equip`.

Below is the complete custom function with limited wait. This is an example script, not a separate built-in command.


## Examples

### Equip dagger by layer string name

```vb
SUB Main()
    IF UO.Connected() THEN
        # Rhand - layer 1. 0x0F51 - graphic dagger in the backpack.
        # The string form returns Unit: call as a separate line.
        UO.EquipT("Rhand", 0x0F51)
    END IF
END SUB
```

**Parameter and execution notes:**

- The line Rhand selects the right hand layer. The dagger must be accessible in a loaded backpack. Any color; the number of arguments is always two.

### Handle number form failure

```vb
SUB Main()
    # Both arguments Integer: the result 1/0 is available.
    VAR accepted = UO.Equipt(1, 0x0F51)
    IF accepted = FALSE THEN
        UO.Print("Dagger equip request was not accepted")
        RETURN
    END IF
    # The server may send confirmation later.
    WAIT(300)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        UO.AddObject("equipped_dagger", worn)
    END IF
END SUB
```

**Parameter and execution notes:**

- 1 - layer, 0x0F51 - type. FALSE is equivalent to 0 for the numeric form of the result only. 300 ms - short wait for an example; the absence of a thing after it does not prove definitive server failure.

### Full function: put on and wait for the desired type

```vb
FUNCTION EnsureDagger(timeoutMs)
    VAR worn = UO.ObjAtLayer(1)
    IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
        RETURN TRUE
    END IF
    IF NOT UO.Equipt(1, 0x0F51) THEN
        RETURN FALSE
    END IF
    VAR started = Now()
    WHILE Now() - started < timeoutMs
        WAIT(50)
        worn = UO.ObjAtLayer(1)
        IF worn <> 0 AndAlso UO.GetType(worn) = 0x0F51 THEN
            RETURN TRUE
        END IF
    WEND
    RETURN FALSE
END FUNCTION

SUB Main()
    # timeoutMs=2000 sets the maximum wait in milliseconds. Checking every 50 ms does not send re-equipment. TRUE of this custom function means that the client already sees the desired type on the layer; this is a stronger check than Equipt's return of accepting the request.
    IF UO.Connected() AndAlso NOT EnsureDagger(2000) THEN
        UO.Print("Dagger was not confirmed within the timeout")
    END IF
END SUB
```

**Parameter and execution notes:**

- timeoutMs=2000 sets the maximum wait in milliseconds. Checking every 50 ms does not send re-equipment. TRUE of this custom function means that the client already sees the desired type on the layer; this is a stronger check than Equipt's return of accepting the request.

---

[ru](API-UO-EquipT) · [en](API-UO-EquipT-en) · [uk](API-UO-EquipT-uk) · [de](API-UO-EquipT-de) · [fr](API-UO-EquipT-fr) · [it](API-UO-EquipT-it) · [es](API-UO-EquipT-es) · [zh-tw](API-UO-EquipT-zh-tw) · [ja](API-UO-EquipT-ja) · [ko](API-UO-EquipT-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
