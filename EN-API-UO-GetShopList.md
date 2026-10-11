[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

## C# signatures

```csharp
dynamic UO.GetShopList();
```

Reads the products of the last active offer of the NPC-seller. Allows you to check the type, quantity and price before buying or selling.

## Parameters

There are no parameters.

## Return value

Array of string — array of strings, indices from 0. Each line: serial|graphic|hue|amount|price|name. Serial - ID specific position, graphic - type, hue - color; the first three fields are written in 0x format. Amount — available units minus the draft in the window, price — price of one unit, name — name. This is not a list of serial or bool. If there is no offer, the array is empty. The name can contain |: the first five delimiters define the fields, the rest is the name.

## Behavior

- First, as a normal game action, open a buy or sell from the desired NPC and wait for the server to offer. These teams themselves do not look for a seller, do not open trade, do not set a price for a personal vendor, and do not transfer items between chests. ID of the seller is not passed as a parameter: in case of several offers, the last one is used.
- In the manager, the offer is stored in the game session. Closing the graphical client saves the proposal and draft, opening it restores the window. Closing the store itself, responding, closing the server, or disconnecting the connection removes the offer. Autobuy/autosell Bad Newbie can process it before the script.
- Reading does not send requests to the server. This is a snapshot of the supply already received, not a guarantee of the current stock of NPC. The quantity field reflects the units, not the number of rows/stacks. ArrayLength(rows) counts positions. Prices here read GetShopList; SendShopReply does not accept the price.
- The explicit list replaces the draft and is not added to it. Repeating one serial totals the quantity; the total is limited by the total quantity of the item in the offer. Unknown serial, invalid or non-positive quantity will reject the entire response before submitting, saving the offer. If there is no sentence, SendShopReply reports an error. The line "0" is not an undo command; use "".

## Standalone C# scripts

Each example can be saved as a separate file `.csx` and run in IDE. The `UO` object and wait functions provide the host of the current game session. Replace demo serial names, coordinates and addresses with your own.

### 1. Parse first position - direct script

**Parameters and execution flow:**

- GetWord uses the index from 0: 0 - serial, 1 - graphic, 2 - hue, 3 - quantity, 4 - price. Before rows[0] the length of the array is checked.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. Buy up to ten bandages at a limited price - script function

**Parameters and execution flow:**

- For pre-open BUY offer only. 0x0E21 — bandages, 5 — maximum unit price, 10 — required quantity. The first suitable position is taken; the exact serial is read from the sentence. The code does not start the purchase itself.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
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

### 3. Calculate available stock of selected type - scenario class

**Parameters and execution flow:**

- The auxiliary function is given in full: it sums the amount field of all positions of the specified type. If the clause is empty, returns 0; this is the number of units available, not the number of animals or items on the character.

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```
