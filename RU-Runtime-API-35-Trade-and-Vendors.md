[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Runtime API — Торговля и продавцы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](RU-UO-Topic-trade#uo-canceltrade)

[Торговля](RU-UO-Topic-trade)

Отменяет выбранный обмен и закрывает его окно.


<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](RU-UO-Topic-shops-vendors#uo-clearshoplist)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Удаляет правила автоматической покупки и продажи активного профиля.


<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](RU-UO-Topic-trade#uo-confirmtrade)

[Торговля](RU-UO-Topic-trade)

Устанавливает собственный флажок согласия в выбранном обмене.


<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](RU-UO-Topic-shops-vendors#uo-getshoplist)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Читает товары последнего активного предложения NPC-продавца. Позволяет проверить тип, количество и цену перед покупкой или продажей.


<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](RU-UO-Topic-trade#uo-gettradecontainer)

[Торговля](RU-UO-Topic-trade)

Возвращает числовой serial одного из двух контейнеров обмена.


<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](RU-UO-Topic-trade#uo-gettradeopponent)

[Торговля](RU-UO-Topic-trade)

Возвращает числовой serial персонажа-партнёра.


<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](RU-UO-Topic-trade#uo-gettradeopponentname)

[Торговля](RU-UO-Topic-trade)

Возвращает имя партнёра, полученное вместе с окном обмена.


<a id="api-uo-istrade"></a>
### [UO.IsTrade](RU-UO-Topic-trade#uo-istrade)

[Торговля](RU-UO-Topic-trade)

Проверяет наличие открытого окна безопасного обмена.


<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](RU-UO-Topic-shops-vendors#uo-sendshopreply)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Отправляет выбор товаров последнему активному предложению NPC-продавца. Направление сделки определяется предложением: покупка у NPC или продажа ему.


<a id="api-uo-shop"></a>
### [UO.Shop](RU-UO-Topic-shops-vendors#uo-shop)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Печатает локальный список торговых строк.


<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](RU-UO-Topic-trade#uo-tradecheck)

[Торговля](RU-UO-Topic-trade)

Читает флажки согласия; трёхпараметровая форма также изменяет собственный флажок.


<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](RU-UO-Topic-trade#uo-tradecontainer)

[Торговля](RU-UO-Topic-trade)

Возвращает serial своего контейнера обмена как hex-строку.


<a id="api-uo-tradecount"></a>
### [UO.TradeCount](RU-UO-Topic-trade#uo-tradecount)

[Торговля](RU-UO-Topic-trade)

Возвращает количество открытых окон обмена.


<a id="api-uo-tradename"></a>
### [UO.TradeName](RU-UO-Topic-trade#uo-tradename)

[Торговля](RU-UO-Topic-trade)

Возвращает имя партнёра из окна обмена по индексу от нуля.


<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](RU-UO-Topic-trade#uo-tradeopponent)

[Торговля](RU-UO-Topic-trade)

Возвращает serial контейнера партнёра как hex-строку; это не ID персонажа.


<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](RU-UO-Topic-shops-vendors#uo-vendormenu)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Использует продавца либо регистрирует постоянный menu hook.
