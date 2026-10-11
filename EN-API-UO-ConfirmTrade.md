[Українська](API-UO-ConfirmTrade) · [Русский](RU-API-UO-ConfirmTrade) · [English](EN-API-UO-ConfirmTrade) · [Deutsch](DE-API-UO-ConfirmTrade) · [Français](FR-API-UO-ConfirmTrade) · [Italiano](IT-API-UO-ConfirmTrade) · [Español](ES-API-UO-ConfirmTrade) · [繁體中文](ZH-TW-API-UO-ConfirmTrade) · [日本語](JA-API-UO-ConfirmTrade) · [한국어](KO-API-UO-ConfirmTrade)

# UO.ConfirmTrade

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.ConfirmTrade(object? arg0);
```

Sets the custom consent flag on the selected exchange.

## Parameters

- `TradeNum` — Integer: current window number from 1 to TradeCount(). 0 and negative values ​​are not allowed. This is not serial.

## Return value

int: 1 (condition met) - the window is found and its own agreement is turned on (or has already been turned on); 0 (condition not met) - no window. Does not confirm the transfer of items by the server. Calling again does not remove consent.

The result of the command is a numeric flag: 1 means a fulfilled condition, 0 means an unfulfilled one. After var result = command(...) check if (result != 0) or if (result == 0). Save the result of one call: a repeated call can perform the action again or read the state that has already changed.

## Behavior

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade number windows with 1; TradeContainer/TradeOpponent/TradeName and all forms of TradeCheck - from 0. This is an obvious compatibility of this client: external reference books for different engines use different reference points.
- Reading is performed on the game thread using live windows of the current world. Closed windows do not count. Read calls do not send packets and do not wait for a response. The order of UI can change when opening, closing and moving the window to the top; the number is not a permanent identifier.
- ConfirmTrade and its TradeCheck record send the packet only when consent changes. Someone else's consent is determined by the server. CancelTrade sends the cancellation once. 1/true is local state/processing and not a guarantee of completion of the exchange. Names and both agreements do not prove that the composition of the items has not changed.

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Direct reading or action - direct script

**Parameters and execution flow:**

- The call is made once, the result is stored in value/result. 0 is the first index, 1 is the first number (see the syntax of this command). HEX shows numeric serial; Convert.ToString — number or string.

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Other Script and Options - Script Function

**Parameters and execution flow:**

- ConfirmTrade and its TradeCheck record send the packet only when consent changes. Someone else's consent is determined by the server. CancelTrade sends the cancellation once. 1/true is local state/processing and not a guarantee of completion of the exchange. Names and both agreements do not prove that the composition of the items has not changed.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.ConfirmTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Complete Helper with All Features - Script Class

**Parameters and execution flow:**

- The helper is given in full and is actually called from Main. Range/ID checks reduce the risk of error, but multiple calls are not atomic: the window can change between them. For action expectedPartner — saved serial character; this is not a review of the price or content of the exchange.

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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.ConfirmTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
