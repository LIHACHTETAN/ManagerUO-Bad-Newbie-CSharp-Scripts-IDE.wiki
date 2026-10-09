# UO.Buy

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Creates, updates or deletes an automatic purchase rule in the main list Default of the current profile Bad Newbie. The command configures future processing of the NPC-seller offer; she herself does not pronounce buy/sell, does not open the store and does not confirm the transaction. Full procedure: [store listings](Shop-Lists).

## Exact syntax

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```

## Parameters

- `type` — Graphic product 0..65535: for example 0x0F7A - Black Pearl, 0x0F51 - dagger. This is not a serial vendor/item or a body character. A negative number or a number greater than 65535 is rejected. Here 0xFFFF is a specific graphic, not a mask of all products.
- `color` — Hue of the product: negative number or 0xFFFF - any; 0 - only unpainted items. For exact hue use 0..65534. Do not use colors outside this range: a positive value is converted to ushort. Default -1.
- `quantity` — The number of UNITS of goods per one store offer received, not the number of stacks and not the desired balance in the backpack. The positive is limited to 65535. 0/negative removes the matching rule type+color from Default; it is not “the whole quantity.” Default 1.
- `maxPrice` — Maximum price of ONE unit, not the entire transaction. 0/negative - no price ceiling. Products that are more expensive than the positive limit are allowed through. The price is not traded or changed on the server. Default is 0.
- `name` — Substring of the PRODUCT name, case insensitive; edge spaces are removed, empty line - no filter. This is not the name of the seller or the name of the listing. For example, "Black Pearl" checks the text of the store position if the server sent exactly such a name. Default is empty string.

## Returns

Unit - no value. Call as a separate line, without VAR result = and without IF. The end of the call means the end of the setup, not a successful transaction. If there is no profile or invalid graphic, the rule is not created; There is no numerical result of the error. Check the actual transaction by the contents of the backpack, gold and server response.

## Behavior

- Buy accepts 1 to 5 arguments; missing from the right color=-1, quantity=1, maxPrice=0, name="".
- The rule key is graphic and the mask hue in Default. The repeated call replaces the quantity and other fields of this rule; it does not add another limit on top of the previous one. Without price/name, the previous restrictions on these fields are removed.
- New/updated rule Enabled=true. The general buy/sell switch is set based on the presence of rules, and the profile is saved. The disabled Default list itself is not automatically turned on: both the general mode and the list must be enabled in the settings. Other named lists are not changed.
- Processing begins when a list of goods arrives. The limit is spent in total across rows matched to one rule. For each position, the first matching enabled rule is used. Reopening the store gives a new offer and a new limit while the rule is active.
- Works in Full with Bad Newbie; in Classic this automation is disabled. Do not substitute the name NPC or the name of the saved list into the parameters. [AutoBuyEx](API-UO-AutoBuyEx-en) adds price/name filters when purchasing; [ClearShopList](API-UO-ClearShopList-en) resets both automations entirely.

### Internal Functions: Execution Sequence

The implementation of this engine is described below. Internal method names are not additional BASIC commands.

#### 1. ExecuteLegacyManualAlias

Reads positional arguments and passes them to SetAutoBuyRule or SetAutoSellRule.

The script returns Unit; speech and anticipation are not evoked.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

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

### Prepare the purchase of one unit of reagent

```vb
SUB Main()
    # Standard type Black Pearl; the team maintains the rule.
    UO.Buy(0x0F7A)
    # Now go to NPC and open Buy through his menu/speech.
    # Completing the script does not remove the rule from the profile.
END SUB
```

**Parameter and execution notes:**

- 0x0F7A - graphic reagent, not ID NPC. Quantity - 1; color - any. There is no price ceiling specified in this form. The script itself does not say anything and does not open the store. The rule continues to apply for subsequent sentences until you change/disable it.

### Set up a reagent supply for one store offer

```vb
SUB Main()
    # Exact hue 0, limit 20 units in total for suitable lines.
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl")
    # To trade, open Buy; then check the gold and backpack.
END SUB
```

**Parameter and execution notes:**

- 20 - maximum in one response from the store, and not “bring the quantity to 20”. 5 is the price per unit, "Black Pearl" is a substring of the product name. If the server calls the reagent differently, change the filter or pass "". Lack of goods, money and server rules determine the outcome.

### Delete selected rules without resetting the remaining lists

```vb
SUB DisableReagentRule(itemType)
    # 0 — delete the rule of this type with a mask of any hue.
    UO.Buy(itemType, -1, 0)
END SUB

SUB Main()
    DisableReagentRule(0x0F7A) # Black Pearl.
    DisableReagentRule(0x0F84) # Garlic.
END SUB
```

**Parameter and execution notes:**

- The assistant accepts graphic. Only rules Default with AnyHue are deleted; the individual rules hue=0 are retained. This does not cancel a deal already sent to the server. To remove an exact color, pass the same hue that you created the rule with.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Buy) · [en](API-UO-Buy-en) · [uk](API-UO-Buy-uk) · [de](API-UO-Buy-de) · [fr](API-UO-Buy-fr) · [it](API-UO-Buy-it) · [es](API-UO-Buy-es) · [zh-tw](API-UO-Buy-zh-tw) · [ja](API-UO-Buy-ja) · [ko](API-UO-Buy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
