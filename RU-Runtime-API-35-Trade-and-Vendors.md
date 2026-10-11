[Українська](Runtime-API-35-Trade-and-Vendors) · [Русский](RU-Runtime-API-35-Trade-and-Vendors) · [English](EN-Runtime-API-35-Trade-and-Vendors) · [Deutsch](DE-Runtime-API-35-Trade-and-Vendors) · [Français](FR-Runtime-API-35-Trade-and-Vendors) · [Italiano](IT-Runtime-API-35-Trade-and-Vendors) · [Español](ES-Runtime-API-35-Trade-and-Vendors) · [繁體中文](ZH-TW-Runtime-API-35-Trade-and-Vendors) · [日本語](JA-Runtime-API-35-Trade-and-Vendors) · [한국어](KO-Runtime-API-35-Trade-and-Vendors)

# Runtime API — Торговля и продавцы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Каждая команда открывает карточку с C#-сигнатурами, параметрами и несколькими самостоятельными примерами.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](RU-UO-Topic-trade#uo-canceltrade)

[Торговля](RU-UO-Topic-trade)

Отменяет окно обмена с индексом TradeNum из списка активных обменов.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](RU-UO-Topic-shops-vendors#uo-clearshoplist)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Очищает сохранённое содержимое списка товаров вендора.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](RU-UO-Topic-trade#uo-confirmtrade)

[Торговля](RU-UO-Topic-trade)

Подтверждает обмен, устанавливая флажок подтверждения для обмена с индексом TradeNum в списке активных обменов.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](RU-UO-Topic-shops-vendors#uo-getshoplist)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Возвращает содержимое последнего списка товаров вендора в виде массива строк.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](RU-UO-Topic-trade#uo-gettradecontainer)

[Торговля](RU-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](RU-UO-Topic-trade#uo-gettradeopponent)

[Торговля](RU-UO-Topic-trade)

Возвращает серийный номер (ID) оппонента в указанном окне безопасного обмена.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](RU-UO-Topic-trade#uo-gettradeopponentname)

[Торговля](RU-UO-Topic-trade)

Возвращает имя оппонента в указанном окне безопасного обмена.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](RU-UO-Topic-trade#uo-istrade)

[Торговля](RU-UO-Topic-trade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](RU-UO-Topic-shops-vendors#uo-sendshopreply)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Передаёт строку ответа последнему открытому окну магазина. Если окна магазина нет, сообщает об ошибке. Строка должна соответствовать контракту SendYokoShopReply текущего окна; это не обычная реплика NPC.

<a id="api-uo-shop"></a>
### [UO.Shop](RU-UO-Topic-shops-vendors#uo-shop)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Открывает меню редактора списков покупки и продажи.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](RU-UO-Topic-trade#uo-tradecheck)

[Торговля](RU-UO-Topic-trade)

Возвращает состояние «галочки» (принятия) участника окна безопасной торговли.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](RU-UO-Topic-trade#uo-tradecontainer)

[Торговля](RU-UO-Topic-trade)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](RU-UO-Topic-trade#uo-tradecount)

[Торговля](RU-UO-Topic-trade)

Возвращает количество активных окон безопасной торговли.

<a id="api-uo-tradename"></a>
### [UO.TradeName](RU-UO-Topic-trade#uo-tradename)

[Торговля](RU-UO-Topic-trade)

Возвращает имя другой стороны из активного окна обмена по индексу окна от 0. Это данные клиентского окна, а не поиск персонажа по миру.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](RU-UO-Topic-trade#uo-tradeopponent)

[Торговля](RU-UO-Topic-trade)

Возвращает serial другой стороны активного окна обмена как hex-строку. Аргумент — индекс активного окна от 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](RU-UO-Topic-shops-vendors#uo-vendormenu)

[Магазины и продавцы](RU-UO-Topic-shops-vendors)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.
