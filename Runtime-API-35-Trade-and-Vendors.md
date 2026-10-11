[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Runtime API — Торгівля та продавці

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](API-UO-CancelTrade)

[Торгівля](UO-Topic-trade)

Скасує вікно обміну з індексом TradeNum зі списку активних обмінів.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](API-UO-ClearShopList)

[Магазини та продавці](UO-Topic-shops-vendors)

Очищає збережений вміст списку товарів вендора.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](API-UO-ConfirmTrade)

[Торгівля](UO-Topic-trade)

Підтверджує обмін, встановлюючи прапорець підтвердження для обміну з індексом TradeNum у списку активних обмінів.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](API-UO-GetShopList)

[Магазини та продавці](UO-Topic-shops-vendors)

Повертає вміст останнього списку товарів вендора як масиву рядків.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](API-UO-GetTradeContainer)

[Торгівля](UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](API-UO-GetTradeOpponent)

[Торгівля](UO-Topic-trade)

Повертає серійний номер (ID) опонента у вказаному вікні безпечного обміну.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](API-UO-GetTradeOpponentName)

[Торгівля](UO-Topic-trade)

Повертає ім'я опонента у вікні безпечного обміну.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](API-UO-IsTrade)

[Торгівля](UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](API-UO-SendShopReply)

[Магазини та продавці](UO-Topic-shops-vendors)

Передає рядок відповіді останньому відкритому вікну магазину. Якщо вікна магазину немає, повідомляє про помилку. Рядок повинен відповідати контракту SendYokoShopReply поточного вікна; це не звичайна репліка NPC.

<a id="api-uo-shop"></a>
### [UO.Shop](API-UO-Shop)

[Магазини та продавці](UO-Topic-shops-vendors)

Відкриває меню редактора списків купівлі та продажу.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](API-UO-TradeCheck)

[Торгівля](UO-Topic-trade)

Повертає стан "галочки" (прийняття) учасника вікна безпечної торгівлі.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](API-UO-TradeContainer)

[Торгівля](UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](API-UO-TradeCount)

[Торгівля](UO-Topic-trade)

Повертає кількість активних вікон безпечної торгівлі.

<a id="api-uo-tradename"></a>
### [UO.TradeName](API-UO-TradeName)

[Торгівля](UO-Topic-trade)

Повертає ім'я іншої сторони з активного вікна обміну за індексом вікна від 0. Це дані клієнтського вікна, а не пошук персонажа світу.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](API-UO-TradeOpponent)

[Торгівля](UO-Topic-trade)

Повертає serial з іншого боку активного вікна обміну як hex-рядок. Аргумент - індекс активного вікна від 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](API-UO-VendorMenu)

[Магазини та продавці](UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
