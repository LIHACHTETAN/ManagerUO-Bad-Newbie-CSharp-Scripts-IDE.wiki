[Українська](API-UO-AutoBuy) · [Русский](RU-API-UO-AutoBuy) · [English](EN-API-UO-AutoBuy) · [Deutsch](DE-API-UO-AutoBuy) · [Français](FR-API-UO-AutoBuy) · [Italiano](IT-API-UO-AutoBuy) · [Español](ES-API-UO-AutoBuy) · [繁體中文](ZH-TW-API-UO-AutoBuy) · [日本語](JA-API-UO-AutoBuy) · [한국어](KO-API-UO-AutoBuy)

# UO.AutoBuy

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.AutoBuy(object? arg0, object? arg1, object? arg2);
```

Creates, updates or deletes an automatic purchase rule in the main Default list of the current Bad Newbie profile. The command configures future processing of the NPC-seller's offer; does not say buy/sell, does not open a store and does not confirm the transaction. Full procedure: [store listings](EN-Shop-Lists).

## Parameters

- `ItemType` - Graphic product 0..65535: for example 0x0F7A - Black Pearl, 0x0F51 - dagger. This is not the serial of the seller/item and not the body of the character. A negative number or a number greater than 65535 is rejected. Here 0xFFFF is a specific graphic, not a mask for all products.
- `ItemColor` — Product Hue: negative number or 0xFFFF — any; 0 - only unpainted objects. For precise hue use 0..65534. Do not use colors outside this range: a positive value is converted to ushort. Required.
- `Quantity` — The number of UNITS of goods per one store offer received, not the number of stacks and not the desired balance in the backpack. The positive is limited to 65535. 0/negative removes the matching type+color rule from Default; it is not “the whole quantity.” Required.

## Return value

void - no value. Call on a separate line, without var result = and without if. The end of the call means the end of the setup, not a successful transaction. If there is no profile or invalid graphic the rule is not created; There is no numerical result of the error. Check the actual transaction by the contents of the backpack, gold and server response.

## Behavior

- All 3 arguments are required. This is a rule setting, not a wait function.
- The rule key is graphic and the hue mask is in Default. The repeated call replaces the quantity and other fields of this rule; it does not add another limit on top of the previous one. Without price/name, the previous restrictions on these fields are removed.
- New/updated Enabled=true rule. The general buy/sell switch is set based on the presence of rules, and the profile is saved. The disabled Default list itself is not automatically enabled: both the general mode and the list must be enabled in the settings. Other named lists are not changed.
- Processing begins when a list of goods arrives. The limit is spent in total across rows matched to one rule. For each position, the first matching enabled rule is used. Reopening the store gives a new offer and a new limit while the rule is active.
- Works at Full with Bad Newbie; in Classic this automation is disabled. Do not substitute the name NPC or the name of the saved list in the parameters. [AutoBuyEx](EN-API-UO-AutoBuyEx) adds price/name filters when purchasing; [ClearShopList](EN-API-UO-ClearShopList) resets both automations entirely.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Prepare the purchase of one unit of reagent - direct script

**Parameters and execution flow:**

- 0x0F7A is a graphic of the reagent, not ID NPC. Quantity - 1; color - any. There is no price ceiling specified in this form. The script itself does not say anything and does not open the store. The rule continues to apply for subsequent sentences until you change/disable it.

```csharp
UO.AutoBuy(0x0F7A, -1, 1);
```

### 2. Set up a reagent supply for one store offer - script function

**Parameters and execution flow:**

- 20 - in a maximum of one store response, and not “bring the quantity to 20”. AutoBuy has no price and name arguments. If they are needed, use AutoBuyEx; its full example is available at the link below. Lack of goods, money and server rules determine the outcome.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0F7A, 0, 20);
    return null;
}
```

### 3. Remove selected rules without resetting other lists - script class

**Parameters and execution flow:**

- The assistant accepts graphic. Only Default rules with AnyHue are deleted; the individual hue=0 rules are retained. This does not cancel a deal already sent to the server. To remove an exact color, pass the same hue with which the rule was created.

## Shop lists / Buy and sell lists

[Shop lists / Buy and sell lists](EN-Shop-Lists)

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuy(itemType, -1, 0);
    }
}
```
