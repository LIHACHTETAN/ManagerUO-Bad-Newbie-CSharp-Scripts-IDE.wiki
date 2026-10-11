[Українська](API-UO-SendShopReply) · [Русский](RU-API-UO-SendShopReply) · [English](EN-API-UO-SendShopReply) · [Deutsch](DE-API-UO-SendShopReply) · [Français](FR-API-UO-SendShopReply) · [Italiano](IT-API-UO-SendShopReply) · [Español](ES-API-UO-SendShopReply) · [繁體中文](ZH-TW-API-UO-SendShopReply) · [日本語](JA-API-UO-SendShopReply) · [한국어](KO-API-UO-SendShopReply)

# UO.SendShopReply

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
void UO.SendShopReply(object? arg0);
```

Sends the product selection to the last active offer of the NPC-seller. The direction of the transaction is determined by the offer: buying from NPC or selling to him.

## Parameters

- `reply` — String: "serial:quantity"; several positions are separated by |, ; or comma. Instead of : let's say =. Serial - ID positions from GetShopList, decimal or 0x, not graphic and not ID seller. Quantity is a positive integer number of ones, not the number of stacks; without it, 1 is taken. "accept" is case insensitive or "1" confirms the draft window; an empty line cancels the transaction with an empty response.

## Return value

void - there is no return value: neither true/false, nor amount, nor purchase confirmation. The server decides whether the transaction is valid. After submitting, check for updated items, gold, or server message.

## Behavior

- First, as a normal game action, open a buy or sell from the desired NPC and wait for the server to offer. These teams themselves do not look for a seller, do not open trade, do not set a price for a personal vendor, and do not transfer items between chests. ID of the seller is not passed as a parameter: in case of several offers, the last one is used.
- In the manager, the offer is stored in the game session. Closing the graphical client saves the proposal and draft, opening it restores the window. Closing the store itself, responding, closing the server, or disconnecting the connection removes the offer. Autobuy/autosell Bad Newbie can process it before the script.
- Reading does not send requests to the server. This is a snapshot of the supply already received, not a guarantee of the current stock of NPC. The quantity field reflects the units, not the number of rows/stacks. ArrayLength(rows) counts positions. Prices here read GetShopList; SendShopReply does not accept the price.
- The explicit list replaces the draft and is not added to it. Repeating one serial totals the quantity; the total is limited by the total quantity of the item in the offer. Unknown serial, invalid or non-positive quantity will reject the entire response before submitting, saving the offer. If there is no sentence, SendShopReply reports an error. The line "0" is not an undo command; use "".

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Select up to three units of the first position - direct script

**Parameters and execution flow:**

- Up to 3 first position units are selected; serial is not hard-skinned. For a purchase offer it is a purchase, for a sale offer it is a sale. Check which offer you have opened.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. Select one item at a time within the budget - script function

**Parameters and execution flow:**

- Only for BUY offer: budget 30, type 0x0E21. One unit is selected from each eligible item if the price is positive and within the remaining budget. The string is concatenated using |; one SendShopReply sends the entire selection.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3. Confirm Window Draft - Script Class

**Parameters and execution flow:**

- Pre-select quantities in the store window. "accept" sends exactly this draft; After closing the game window it is saved. If nothing is selected, an empty response will be sent. "1" is a synonym for confirmation, not a serial item.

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

### 4. Cancel offer - direct script

**Parameters and execution flow:**

- An empty line sends an empty response and closes the active offer. The GetShopList check avoids being called when there are no goods, but it does not distinguish between an empty sentence and an absent one.

## Shop lists / Buy and sell lists

[Shop lists / Buy and sell lists](EN-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
