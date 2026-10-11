[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# Commercio

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Finestra per lo scambio sicuro tra giocatori: partecipante, contenitore, stato, conferma e annullamento.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| IsTrade | [UO.IsTrade](IT-API-UO-IsTrade) |
| Avversario commerciale | [UO.GetTradeOpponent](IT-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](IT-API-UO-GetTradeOpponentName) |
| Contenitore commerciale | [UO.GetTradeContainer](IT-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](IT-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](IT-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Commercio sicuro

[UO.IsTrade](IT-API-UO-IsTrade) · [UO.TradeCount](IT-API-UO-TradeCount) · [UO.TradeCheck](IT-API-UO-TradeCheck) · [UO.TradeContainer](IT-API-UO-TradeContainer) · [UO.GetTradeContainer](IT-API-UO-GetTradeContainer) · [UO.TradeOpponent](IT-API-UO-TradeOpponent) · [UO.GetTradeOpponent](IT-API-UO-GetTradeOpponent) · [UO.TradeName](IT-API-UO-TradeName) · [UO.GetTradeOpponentName](IT-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](IT-API-UO-ConfirmTrade) · [UO.CancelTrade](IT-API-UO-CancelTrade)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetTradeContainer

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[Parametri, risultato e tutti gli scenari](IT-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
