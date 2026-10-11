[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# Comercio

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Ventana de intercambio seguro entre jugadores: participante, contenedor, estado, confirmación y cancelación.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| IsTrade | [UO.IsTrade](ES-API-UO-IsTrade) |
| Oponente comercial | [UO.GetTradeOpponent](ES-API-UO-GetTradeOpponent) · [UO.GetTradeOpponentName](ES-API-UO-GetTradeOpponentName) |
| Contenedor comercial | [UO.GetTradeContainer](ES-API-UO-GetTradeContainer) |
| ConfirmTrade | [UO.ConfirmTrade](ES-API-UO-ConfirmTrade) |
| CancelTrade | [UO.CancelTrade](ES-API-UO-CancelTrade) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Comercio seguro

[UO.IsTrade](ES-API-UO-IsTrade) · [UO.TradeCount](ES-API-UO-TradeCount) · [UO.TradeCheck](ES-API-UO-TradeCheck) · [UO.TradeContainer](ES-API-UO-TradeContainer) · [UO.GetTradeContainer](ES-API-UO-GetTradeContainer) · [UO.TradeOpponent](ES-API-UO-TradeOpponent) · [UO.GetTradeOpponent](ES-API-UO-GetTradeOpponent) · [UO.TradeName](ES-API-UO-TradeName) · [UO.GetTradeOpponentName](ES-API-UO-GetTradeOpponentName) · [UO.ConfirmTrade](ES-API-UO-ConfirmTrade) · [UO.CancelTrade](ES-API-UO-CancelTrade)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetTradeContainer

[Parámetros, resultado y todos los escenarios](ES-API-UO-GetTradeContainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[Parámetros, resultado y todos los escenarios](ES-API-UO-ConfirmTrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
