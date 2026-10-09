# UO.AllPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: en -->

Enables automatic price entry after placing an item in your vendor's inventory. The team does not carry items itself. First turn on the mode, then drag the item. The price is sent only after a corresponding server request. The second parameter filters the item's TYPE.

## Exact syntax

```text
UO.AllPrice() -> Unit
UO.AllPrice(price:Any) -> Unit
UO.AllPrice(price:Any, type:Any) -> Unit
```

## Parameters

- `price` — The first parameter is the whole price for the entire exposed item/stack, from 0 to 2147483647. 125 means the price is 125. 0 - clearly zero price (free if allowed by the server), no shutdown. A negative value turns off the mode; UO.AllPrice() without arguments is recommended.
- `type` — The second optional parameter is TYPE/Graphic from 0 to 65535, a number or a hex string, for example 0x0EED. 0 or absence - any types. Serial of the item and the object name do not match. Color is not filtered.

## Returns

Unit: no value. Activate AllPrice reports switching on. The line sent price reports the response sent, not the acceptance of the price confirmed by the server.

## Behavior

- Forms: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). In chat with the standard prefix: ,allprice 125 0x0EED. For the key, use Basic Command.
- The mode applies to subsequent transfers until it is turned off. A price request that was already pending before inclusion/transfer is not automatically filled. Doesn't respond to vendor/store rename requests.
- Requires that the container belongs to another character known to the client/NPC. The right to manage the vendor and the acceptability of the price are checked by the server. The character's regular backpack, chest on the ground, and land do not receive an automatic price.
- For a standard vendor, the price request cliloc 1043303 is recognized regardless of the client's language. System text prompts starting with Type in a price, Enter a price, Enter the price, Enter price or Enter price are also supported. An unknown invitation is left for manual response.
- ASCII and Unicode server requests are supported. If the invitation does not arrive within 10 seconds, the deferred reply is cancelled. During a mass transfer, the queue also stops. Replies already sent will not be recalled.
- Another TYPE's item does not receive a price. If MassMove is enabled, the next submission waits for the price request to be processed; an unknown or inappropriate request stops the queue to avoid mixing up items.
- AllPrice() clears pending prices and turns off the mode. TerminateAll(), quitting, dying, or changing cards also resets the automatic price. This command does not change the prices of already listed products.

### Internal functions: parameters, state and actual implementation

Below are the actual C# methods and the executable branch of this command. The BASIC call uses the parameters contract above; C#-names are given to check the implementation and are not additional UO-commands.

#### 1. ExecuteLegacyManualAlias

Enables automatic price entry after placing an item in your vendor's inventory. The team does not carry items itself. First turn on the mode, then drag the item. The price is sent only after a corresponding server request. The second parameter filters the TYPE of the item. At this stage `AllPrice` are called. Forms: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). In chat with the standard prefix: ,allprice 125 0x0EED. For the key, use Basic Command. The mode applies to subsequent transfers until it is turned off. A price request that was already pending before inclusion/transfer is not automatically filled. Doesn't respond to vendor/store rename requests. Requires that the container belongs to another character known to the client/NPC. The right to manage the vendor and the acceptability of the price are checked by the server. The character's regular backpack, chest on the ground, and land do not receive an automatic price. For a standard vendor, the price request cliloc 1043303 is recognized regardless of the client's language. System text prompts starting with Type in a price, Enter a price, Enter the price, Enter price or Enter price are also supported. An unknown invitation is left for manual response. ASCII and Unicode server requests are supported. If the invitation has not arrived within 10 seconds, the delayed reply is cancelled. During a mass transfer, the queue also stops. Replies already sent will not be recalled. Another TYPE item does not receive a price. If MassMove is enabled, the next submission waits for the price request to be processed; an unknown or inappropriate request stops the queue to avoid mixing up items. AllPrice() clears pending prices and turns off the mode. TerminateAll(), quitting, dying, or changing cards also resets the automatic price. This command does not change the prices of already listed products.

```csharp
case "allprice":
                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,
                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);
                    break;
```

Project source: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; function `ExecuteLegacyManualAlias`.

#### 2. AllPrice

The `AllPrice` method performs the following portion of the client implementation; its arguments and result branches are visible in the source code.

```csharp
public void AllPrice(int price, int type)
            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

Project source: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; function `AllPrice`.

External command result: Unit: no value. Activate AllPrice reports switching on. The line sent price reports the response sent, not the acceptance of the price confirmed by the server.


## Examples

### One price for subsequent items of any type

```vb
# One price for subsequent items of any type
#
# Enables automatic price entry after placing an item in your vendor's inventory. The team does
# not carry items itself. First turn on the mode, then drag the item. The price is sent only
# after a corresponding server request. The second parameter filters the item's TYPE.
#
# Unit: no value. Activate AllPrice reports switching on. The line sent price reports the
# response sent, not the acceptance of the price confirmed by the server.

# price=125 - the price of each item in its entirety. type is missing: any type is suitable.
# After launch, manually add the item to your vendor's inventory. The client will respond to a
# price request with 125. Each subsequent item receives the same price until it is switched off.
# Print only resembles the action; This procedure itself does not transfer anything.

SUB PriceNewGoods()
    UO.AllPrice(125)
    UO.Print('Drop goods into your vendor inventory')
END SUB
```

**Parameter and execution notes:**

- price=125 - the price of each item in its entirety. type is missing: any type is suitable.
- After launch, manually add the item to your vendor's inventory. The client will respond to a price request with 125. Each subsequent item receives the same price until it is switched off.
- Print only resembles the action; This procedure itself does not transfer anything.

### Automatic price only for a given type

```vb
# Automatic price only for a given type
#
# Enables automatic price entry after placing an item in your vendor's inventory. The team does
# not carry items itself. First turn on the mode, then drag the item. The price is sent only
# after a corresponding server request. The second parameter filters the item's TYPE.
#
# Unit: no value. Activate AllPrice reports switching on. The line sent price reports the
# response sent, not the acceptance of the price confirmed by the server.

# salePrice is transmitted as price=250. itemType is transmitted as type=0x0F7A, not serial of a
# separate product.
# The price 250 refers to the entire stack on display. The command does not multiply the price
# by the number of units within it.
# Other types remain without automatic response. For them, enter the price manually or include
# AllPrice with a different filter.

SUB PriceOnlyOneType()
    VAR itemType = '0x0F7A'
    VAR salePrice = 250
    UO.AllPrice(salePrice, itemType)
END SUB
```

**Parameter and execution notes:**

- salePrice is transmitted as price=250. itemType is transmitted as type=0x0F7A, not serial of a separate product.
- The price 250 refers to the entire stack on display. The command does not multiply the price by the number of units within it.
- Other types remain without automatic response. For them, enter the price manually or include AllPrice with a different filter.

### Explicitly display items for free

```vb
# Explicitly display items for free
#
# Enables automatic price entry after placing an item in your vendor's inventory. The team does
# not carry items itself. First turn on the mode, then drag the item. The price is sent only
# after a corresponding server request. The second parameter filters the item's TYPE.
#
# Unit: no value. Activate AllPrice reports switching on. The line sent price reports the
# response sent, not the acceptance of the price confirmed by the server.

# price=0 — send the string 0 to the server as a price. This is not canceling the dialogue or
# shutting down.
# type=0x0F7A limits the free price to this type. The behavior of the free sale depends on the
# server rules.

SUB FreeGoods()
    UO.AllPrice(0, '0x0F7A')
END SUB
```

**Parameter and execution notes:**

- price=0 — send the string 0 to the server as a price. This is not canceling the dialogue or shutting down.
- type=0x0F7A limits the free price to this type. The behavior of the free sale depends on the server rules.

### Disable automatic pricing

```vb
# Disable automatic pricing
#
# Enables automatic price entry after placing an item in your vendor's inventory. The team does
# not carry items itself. First turn on the mode, then drag the item. The price is sent only
# after a corresponding server request. The second parameter filters the item's TYPE.
#
# Unit: no value. Activate AllPrice reports switching on. The line sent price reports the
# response sent, not the acceptance of the price confirmed by the server.

# No arguments: the mode is turned off and pending responses are deleted.
# The price already set by the server does not change. The user fills out the next price request
# himself.

SUB StopPricing()
    UO.AllPrice()
END SUB
```

**Parameter and execution notes:**

- No arguments: the mode is turned off and pending responses are deleted.
- The price already set by the server does not change. The user fills out the next price request himself.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AllPrice) · [en](API-UO-AllPrice-en) · [uk](API-UO-AllPrice-uk) · [de](API-UO-AllPrice-de) · [fr](API-UO-AllPrice-fr) · [it](API-UO-AllPrice-it) · [es](API-UO-AllPrice-es) · [zh-tw](API-UO-AllPrice-zh-tw) · [ja](API-UO-AllPrice-ja) · [ko](API-UO-AllPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
