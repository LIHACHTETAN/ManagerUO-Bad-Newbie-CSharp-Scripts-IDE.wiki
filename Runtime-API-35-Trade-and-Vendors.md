# Runtime API — Торговля и продавцы

**Версия 51.0.1 · Символов: 20**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-getshoplist"></a>
### [GetShopList](API-GetShopList)

Возвращает содержимое последнего списка товаров вендора в виде массива строк.

<a id="api-gettradecontainer"></a>
### [GetTradeContainer](API-GetTradeContainer)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-gettradeopponent"></a>
### [GetTradeOpponent](API-GetTradeOpponent)

Возвращает серийный номер (ID) оппонента в указанном окне безопасного обмена.

<a id="api-gettradeopponentname"></a>
### [GetTradeOpponentName](API-GetTradeOpponentName)

Возвращает имя оппонента в указанном окне безопасного обмена.

<a id="api-uo-canceltrade"></a>
### [UO.CancelTrade](API-UO-CancelTrade)

Отменяет окно обмена с индексом TradeNum из списка активных обменов.

<a id="api-uo-clearshoplist"></a>
### [UO.ClearShopList](API-UO-ClearShopList)

Очищает сохранённое содержимое списка товаров вендора.

<a id="api-uo-confirmtrade"></a>
### [UO.ConfirmTrade](API-UO-ConfirmTrade)

Подтверждает обмен, устанавливая флажок подтверждения для обмена с индексом TradeNum в списке активных обменов.

<a id="api-uo-getshoplist"></a>
### [UO.GetShopList](API-UO-GetShopList)

Возвращает содержимое последнего списка товаров вендора в виде массива строк.

<a id="api-uo-gettradecontainer"></a>
### [UO.GetTradeContainer](API-UO-GetTradeContainer)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-gettradeopponent"></a>
### [UO.GetTradeOpponent](API-UO-GetTradeOpponent)

Возвращает серийный номер (ID) оппонента в указанном окне безопасного обмена.

<a id="api-uo-gettradeopponentname"></a>
### [UO.GetTradeOpponentName](API-UO-GetTradeOpponentName)

Возвращает имя оппонента в указанном окне безопасного обмена.

<a id="api-uo-istrade"></a>
### [UO.IsTrade](API-UO-IsTrade)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-sendshopreply"></a>
### [UO.SendShopReply](API-UO-SendShopReply)

Передаёт строку ответа последнему открытому окну магазина. Если окна магазина нет, сообщает об ошибке. Строка должна соответствовать контракту SendYokoShopReply текущего окна; это не обычная реплика NPC.

<a id="api-uo-shop"></a>
### [UO.Shop](API-UO-Shop)

Открывает меню редактора списков покупки и продажи.

<a id="api-uo-tradecheck"></a>
### [UO.TradeCheck](API-UO-TradeCheck)

Возвращает состояние «галочки» (принятия) участника окна безопасной торговли.

<a id="api-uo-tradecontainer"></a>
### [UO.TradeContainer](API-UO-TradeContainer)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-tradecount"></a>
### [UO.TradeCount](API-UO-TradeCount)

Возвращает количество активных окон безопасной торговли.

<a id="api-uo-tradename"></a>
### [UO.TradeName](API-UO-TradeName)

Возвращает имя другой стороны из активного окна обмена по индексу окна от 0. Это данные клиентского окна, а не поиск персонажа по миру.

<a id="api-uo-tradeopponent"></a>
### [UO.TradeOpponent](API-UO-TradeOpponent)

Возвращает serial другой стороны активного окна обмена как hex-строку. Аргумент — индекс активного окна от 0.

<a id="api-uo-vendormenu"></a>
### [UO.VendorMenu](API-UO-VendorMenu)

Reads or updates the current client UI/Gump state through the registered Yoko/ClassicUO UI route.
