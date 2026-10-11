[Українська](API-UO-AllPrice) · [Русский](RU-API-UO-AllPrice) · [English](EN-API-UO-AllPrice) · [Deutsch](DE-API-UO-AllPrice) · [Français](FR-API-UO-AllPrice) · [Italiano](IT-API-UO-AllPrice) · [Español](ES-API-UO-AllPrice) · [繁體中文](ZH-TW-API-UO-AllPrice) · [日本語](JA-API-UO-AllPrice) · [한국어](KO-API-UO-AllPrice)

# UO.AllPrice

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.AllPrice();
void UO.AllPrice(object? arg0);
void UO.AllPrice(object? arg0, object? arg1);
```

Enables automatic price entry after placing an item in your vendor's inventory. The team does not carry items itself. First turn on the mode, then drag the item. The price is sent only after a corresponding server request. The second parameter filters the TYPE of the item.

## Parameters

- `price` — The first parameter is the whole price for the entire exposed item/stack, from 0 to 2147483647. 125 means price 125. 0 - clearly zero price (free if allowed by the server), no shutdown. A negative value turns off the mode; UO.AllPrice() without arguments is recommended.
- `type` — The second optional parameter is TYPE/Graphic from 0 to 65535, a number or a hex string, for example 0x0EED. 0 or absence - any types. Item Serial and Object Name are not appropriate. Color is not filtered.

## Return value

void: no value. Activate AllPrice reports activation. The sent price line indicates the response was sent, not the acceptance of the price confirmed by the server.

## Behavior

- The mode applies to subsequent transfers until it is turned off. A price request that was already pending before inclusion/transfer is not automatically filled. Doesn't respond to vendor/store rename requests.
- Requires that the container belongs to another character/NPC known to the client. The right to manage the vendor and the acceptability of the price are checked by the server. The character's regular backpack, chest on the ground, and land do not receive an automatic price.
- For a standard vendor, the cliloc 1043303 price request is recognized regardless of the client's language. System text prompts starting with Type in a price, Enter a price, Enter the price, Enter a price or Enter a price are also supported. An unknown invitation is left for manual response.
- ASCII and Unicode server queries are supported. If the invitation does not arrive within 10 seconds, the delayed reply is cancelled. During a mass transfer, the queue also stops. Replies already sent will not be recalled.
- The other TYPE item does not receive a price. If MassMove is enabled, the next submission waits for the price request to be processed; an unknown or inappropriate request stops the queue to avoid mixing up items.
- AllPrice() clears pending prices and turns off the mode. TerminateAll(), quitting, dying, or changing cards also resets the automatic price. This command does not change the prices of already listed products.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. One price for subsequent items of any type - direct script

**Parameters and execution flow:**

- price=125 — the entire price of each item. type absent: all types are suitable.
- After launch, manually add the item to your vendor's inventory. The customer will respond to a price request with 125. Each subsequent item receives the same price until it is switched off.
- Print only resembles the action; This procedure itself does not transfer anything.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### 2. Automatic price for a given type only - script function

**Parameters and execution flow:**

- salePrice is transmitted as price=250. itemType is transmitted as type=0x0F7A, not serial of an individual product.
- The price 250 refers to the entire stack being displayed. The command does not multiply the price by the number of units within it.
- Other types remain without automatic response. For these, enter the price manually or include AllPrice with a different filter.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

### 3. Explicitly expose items for free - script class

**Parameters and execution flow:**

- price=0 — send the string 0 to the server as a price. This is not canceling the dialogue or shutting down.
- type=0x0F7A limits the free price to this type. The behavior of the free sale depends on the server rules.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

### 4. Disable automatic pricing - direct script

**Parameters and execution flow:**

- No arguments: the mode is turned off and pending responses are deleted.
- The price already set by the server does not change. The user fills out the next price request himself.

## Shop lists / Buy and sell lists

[Shop lists / Buy and sell lists](EN-Shop-Lists)

```csharp
UO.AllPrice();
```
