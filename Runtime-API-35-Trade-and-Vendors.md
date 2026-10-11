[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Runtime API — Торгівля та продавці

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](UO-Topic-trade#uo-canceltrade)

[Торгівля](UO-Topic-trade)

Скасує вікно обміну з індексом TradeNum зі списку активних обмінів.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist)

[Магазини та продавці](UO-Topic-shops-vendors)

Очищає збережений вміст списку товарів вендора.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](UO-Topic-trade#uo-confirmtrade)

[Торгівля](UO-Topic-trade)

Підтверджує обмін, встановлюючи прапорець підтвердження для обміну з індексом TradeNum у списку активних обмінів.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](UO-Topic-shops-vendors#uo-getshoplist)

[Магазини та продавці](UO-Topic-shops-vendors)

Повертає вміст останнього списку товарів вендора як масиву рядків.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](UO-Topic-trade#uo-gettradecontainer)

[Торгівля](UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](UO-Topic-trade#uo-gettradeopponent)

[Торгівля](UO-Topic-trade)

Повертає серійний номер (ID) опонента у вказаному вікні безпечного обміну.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](UO-Topic-trade#uo-gettradeopponentname)

[Торгівля](UO-Topic-trade)

Повертає ім'я опонента у вікні безпечного обміну.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](UO-Topic-trade#uo-istrade)

[Торгівля](UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](UO-Topic-shops-vendors#uo-sendshopreply)

[Магазини та продавці](UO-Topic-shops-vendors)

Передає рядок відповіді останньому відкритому вікну магазину. Якщо вікна магазину немає, повідомляє про помилку. Рядок повинен відповідати контракту SendYokoShopReply поточного вікна; це не звичайна репліка NPC.

<a id="api-uo-shop"></a>
### [UO.Shop](UO-Topic-shops-vendors#uo-shop)

[Магазини та продавці](UO-Topic-shops-vendors)

Відкриває меню редактора списків купівлі та продажу.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](UO-Topic-trade#uo-tradecheck)

[Торгівля](UO-Topic-trade)

Повертає стан "галочки" (прийняття) учасника вікна безпечної торгівлі.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](UO-Topic-trade#uo-tradecontainer)

[Торгівля](UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](UO-Topic-trade#uo-tradecount)

[Торгівля](UO-Topic-trade)

Повертає кількість активних вікон безпечної торгівлі.

<a id="api-uo-tradename"></a>
### [UO.TradeName](UO-Topic-trade#uo-tradename)

[Торгівля](UO-Topic-trade)

Повертає ім'я іншої сторони з активного вікна обміну за індексом вікна від 0. Це дані клієнтського вікна, а не пошук персонажа світу.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](UO-Topic-trade#uo-tradeopponent)

[Торгівля](UO-Topic-trade)

Повертає serial з іншого боку активного вікна обміну як hex-рядок. Аргумент - індекс активного вікна від 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](UO-Topic-shops-vendors#uo-vendormenu)

[Магазини та продавці](UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
