# UO.AutoSell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Creates, updates or deletes an automatic sale rule in the main list Default of the current profile Bad Newbie. The command configures future processing of the NPC-seller offer; she herself does not pronounce buy/sell, does not open the store and does not confirm the transaction. Full procedure: [store listings](Shop-Lists).

## Exact syntax

```text
UO.AutoSell(ItemType:Any, ItemColor:Any, Quantity:Any) -> Unit
```

## Parameters

- `ItemType` — Graphic product 0..65535: for example 0x0F7A - Black Pearl, 0x0F51 - dagger. This is not a serial vendor/item or a body character. A negative number or a number greater than 65535 is rejected. Here 0xFFFF is a specific graphic, not a mask of all products.
- `ItemColor` — Hue of the product: negative number or 0xFFFF - any; 0 - only unpainted items. For exact hue use 0..65534. Do not use colors outside this range: a positive value is converted to ushort. Required.
- `Quantity` — The number of UNITS of goods per one store offer received, not the number of stacks and not the desired balance in the backpack. The positive is limited to 65535. 0/negative removes the matching rule type+color from Default; it is not “the whole quantity.” Required.

## Returns

Unit - no value. Call as a separate line, without VAR result = and without IF. The end of the call means the end of the setup, not a successful transaction. If there is no profile or invalid graphic, the rule is not created; There is no numerical result of the error. Check the actual transaction by the contents of the backpack, gold and server response.

## Behavior

- All 3 arguments are required. This is a rule setting, not a wait function.
- The rule key is graphic and the mask hue in Default. The repeated call replaces the quantity and other fields of this rule; it does not add another limit on top of the previous one. Without price/name, the previous restrictions on these fields are removed.
- New/updated rule Enabled=true. The general buy/sell switch is set based on the presence of rules, and the profile is saved. The disabled Default list itself is not automatically turned on: both the general mode and the list must be enabled in the settings. Other named lists are not changed.
- Processing begins when a list of goods arrives. The limit is spent in total across rows matched to one rule. For each position, the first matching enabled rule is used. Reopening the store gives a new offer and a new limit while the rule is active.
- Works in Full with Bad Newbie; in Classic this automation is disabled. Do not substitute the name NPC or the name of the saved list into the parameters. [AutoBuyEx](API-UO-AutoBuyEx-en) adds price/name filters when purchasing; [ClearShopList](API-UO-ClearShopList-en) resets both automations entirely.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteClientApiCompatibility

Reads positional arguments and passes them to SetAutoBuyRule or SetAutoSellRule.

The script returns Unit; speech and anticipation are not evoked.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetAutoShopRule

Finds the matching rule Default, updates/deletes it, saves the profile.

The quantity <=0 deletes, >0 includes the rule.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetAutoShopRule`.

#### 3. SelectVendorItems

Later matches the strings received from NPC to the enabled rules against the total limit per rule.

Selects serial and quantity to request; the result of the transaction is determined by the server.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BackNewbieAutomationManager.cs`; функция `SelectVendorItems`.

Setup and subsequent transaction are different stages. The script below does not wait for the dummy result Buy/Sell.


## Examples

### Allow the sale of one dagger

```vb
SUB Main()
    # Check the product before switching on: the rule is saved in the profile.
    UO.AutoSell(0x0F51, -1, 1)
    # Now open Sell from NPC, who is buying this item.
END SUB
```

**Parameter and execution notes:**

- 0x0F51 - graphic dagger, any hue, 1 - one per offer. The team does not select a specific serial and does not test the usefulness/value of the item. Select the exact type/color of your item.

### Sell only robes of a certain color

```vb
SUB Main()
    # Graphic robes, exact hue 0x0044, up to 5 units per offer.
    UO.AutoSell(0x1F03, 0x0044, 5)
    # Open Sell; the robe of another hue does not fit this rule.
END SUB
```

**Parameter and execution notes:**

- 0x1F03 is an example of a standard graphic robe, 0x0044 is an example of hue. Replace both with your product. 5 - units, not price; the minimum price and name parameters Sell/AutoSell are not accepted. The server must include the item in the offer of sale.

### Disable two types of sales before going to NPC

```vb
SUB RemoveSaleRule(itemType, hue)
    # A count of zero removes exactly the matching rule.
    UO.AutoSell(itemType, hue, 0)
END SUB

SUB Main()
    RemoveSaleRule(0x0F51, -1)     # Daggers of any hue.
    RemoveSaleRule(0x1F03, 0x0044) # Only the specified color of the robe.
END SUB
```

**Parameter and execution notes:**

- The procedure name is arbitrary; itemType and hue are its parameters. Other rules, purchasing, and custom named lists are retained. If another enabled list also sells these items, disable the corresponding rule in it through the settings.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AutoSell) · [en](API-UO-AutoSell-en) · [uk](API-UO-AutoSell-uk) · [de](API-UO-AutoSell-de) · [fr](API-UO-AutoSell-fr) · [it](API-UO-AutoSell-it) · [es](API-UO-AutoSell-es) · [zh-tw](API-UO-AutoSell-zh-tw) · [ja](API-UO-AutoSell-ja) · [ko](API-UO-AutoSell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
