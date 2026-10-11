[Українська](API-UO-Sell) · [Русский](RU-API-UO-Sell) · [English](EN-API-UO-Sell) · [Deutsch](DE-API-UO-Sell) · [Français](FR-API-UO-Sell) · [Italiano](IT-API-UO-Sell) · [Español](ES-API-UO-Sell) · [繁體中文](ZH-TW-API-UO-Sell) · [日本語](JA-API-UO-Sell) · [한국어](KO-API-UO-Sell)

# UO.Sell

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.Sell(object? arg0);
void UO.Sell(object? arg0, object? arg1);
void UO.Sell(object? arg0, object? arg1, object? arg2);
```

Creates, updates or deletes an automatic sale rule in the main Default list of the current Bad Newbie profile. The command configures future processing of the NPC-seller's offer; does not say buy/sell, does not open a store and does not confirm the transaction. Full procedure: [store listings](EN-Shop-Lists).

## Parameters

- `type` - Graphic product 0..65535: for example 0x0F7A - Black Pearl, 0x0F51 - dagger. This is not the serial of the seller/item and not the body of the character. A negative number or a number greater than 65535 is rejected. Here 0xFFFF is a specific graphic, not a mask for all products.
- `color` — Product Hue: negative number or 0xFFFF — any; 0 - only unpainted objects. For precise hue use 0..65534. Do not use colors outside this range: a positive value is converted to ushort. Default - 1.
- `quantity` — The number of UNITS of goods per one store offer received, not the number of stacks and not the desired balance in the backpack. The positive is limited to 65535. 0/negative removes the matching type+color rule from Default; it is not “the whole quantity.” Default is 1.

## Return value

void - no value. Call on a separate line, without var result = and without if. The end of the call means the end of the setup, not a successful transaction. If there is no profile or invalid graphic the rule is not created; There is no numerical result of the error. Check the actual transaction by the contents of the backpack, gold and server response.

## Behavior

- Sell ​​takes from 1 to 3 arguments; missing on the right color=-1, quantity=1.
- The rule key is graphic and the hue mask is in Default. The repeated call replaces the quantity and other fields of this rule; it does not add another limit on top of the previous one. Without price/name, the previous restrictions on these fields are removed.
- New/updated Enabled=true rule. The general buy/sell switch is set based on the presence of rules, and the profile is saved. The disabled Default list itself is not automatically enabled: both the general mode and the list must be enabled in the settings. Other named lists are not changed.
- Processing begins when a list of goods arrives. The limit is spent in total across rows matched to one rule. For each position, the first matching enabled rule is used. Reopening the store gives a new offer and a new limit while the rule is active.
- Works at Full with Bad Newbie; in Classic this automation is disabled. Do not substitute the name NPC or the name of the saved list in the parameters. [AutoBuyEx](EN-API-UO-AutoBuyEx) adds price/name filters when purchasing; [ClearShopList](EN-API-UO-ClearShopList) resets both automations entirely.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Allow the sale of one dagger - direct script

**Parameters and execution flow:**

- 0x0F51 - graphic of a dagger, any hue, 1 - one per sentence. The team does not select a specific serial and does not check the usefulness/value of the item. Select the exact type/color of your product.

```csharp
UO.Sell(0x0F51);
```

### 2. Selling only a robe of a certain color is a function of the script

**Parameters and execution flow:**

- 0x1F03 is an example of a standard graphic robe, 0x0044 is an example of hue. Replace both with your product. 5 — units, not price; the minimum price and Sell/AutoSell name parameters are not accepted. The server must include the item in the offer of sale.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Sell(0x1F03, 0x0044, 5);
    return null;
}
```

### 3. Disable two types of sales before going to NPC - script class

**Parameters and execution flow:**

- The procedure name is arbitrary; itemType and hue are its parameters. Other rules, purchasing, and custom named lists are retained. If another enabled list also sells these items, disable the corresponding rule in it through the settings.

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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.Sell(itemType, hue, 0);
    }
}
```
