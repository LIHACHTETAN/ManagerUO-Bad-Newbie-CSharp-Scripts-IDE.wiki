[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Runtime API — Торгівля та продавці

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Кожна команда відкриває картку з C#-сигнатурами, параметрами та кількома самостійними прикладами.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](UO-Topic-trade#uo-canceltrade)

[Торгівля](UO-Topic-trade)

Скасує обраний обмін і закриває вікно.


<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](UO-Topic-shops-vendors#uo-clearshoplist)

[Магазини та продавці](UO-Topic-shops-vendors)

Видаляє правила автоматичної купівлі та продажу активного профілю.


<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](UO-Topic-trade#uo-confirmtrade)

[Торгівля](UO-Topic-trade)

Встановлює власний прапорець згоди у вибраному обміні.


<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](UO-Topic-shops-vendors#uo-getshoplist)

[Магазини та продавці](UO-Topic-shops-vendors)

Читає товари останньої активної пропозиції NPC-продавця. Дозволяє перевірити тип, кількість та ціну перед купівлею або продажем.


<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](UO-Topic-trade#uo-gettradecontainer)

[Торгівля](UO-Topic-trade)

Повертає числовий serial одного з двох контейнерів обміну.


<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](UO-Topic-trade#uo-gettradeopponent)

[Торгівля](UO-Topic-trade)

Повертає числовий serial персонажа-партнера.


<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](UO-Topic-trade#uo-gettradeopponentname)

[Торгівля](UO-Topic-trade)

Повертає ім'я партнера, отримане разом із вікном обміну.


<a id="api-uo-istrade"></a>
### [UO.IsTrade](UO-Topic-trade#uo-istrade)

[Торгівля](UO-Topic-trade)

Перевіряє наявність відкритого вікна безпечного обміну.


<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](UO-Topic-shops-vendors#uo-sendshopreply)

[Магазини та продавці](UO-Topic-shops-vendors)

Відправляє вибір товарів останній активній пропозиції NPC-продавця. Напрямок угоди визначається пропозицією: купівля у NPC або продаж йому.


<a id="api-uo-shop"></a>
### [UO.Shop](UO-Topic-shops-vendors#uo-shop)

[Магазини та продавці](UO-Topic-shops-vendors)

Друкує локальний перелік торгових рядків.


<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](UO-Topic-trade#uo-tradecheck)

[Торгівля](UO-Topic-trade)

Читає прапорці згоди; Трипараметрова форма також змінює власний прапорець.


<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](UO-Topic-trade#uo-tradecontainer)

[Торгівля](UO-Topic-trade)

Повертає serial свого контейнера обміну як hex-рядок.


<a id="api-uo-tradecount"></a>
### [UO.TradeCount](UO-Topic-trade#uo-tradecount)

[Торгівля](UO-Topic-trade)

Повертає кількість відкритих вікон обміну.


<a id="api-uo-tradename"></a>
### [UO.TradeName](UO-Topic-trade#uo-tradename)

[Торгівля](UO-Topic-trade)

Повертає ім'я партнера із вікна обміну за індексом від нуля.


<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](UO-Topic-trade#uo-tradeopponent)

[Торгівля](UO-Topic-trade)

Повертає serial контейнер партнера як hex-рядок; це не ID персонажа.


<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](UO-Topic-shops-vendors#uo-vendormenu)

[Магазини та продавці](UO-Topic-shops-vendors)

Використовує продавця або реєструє постійне menu hook.
