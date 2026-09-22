# Shops & Vendors

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Покупка, продажа, списки магазина, задержки и цены личного торговца. AllPrice и MassPriceMove используют type предмета там, где это указано в их параметрах.

## Покупка и продажа: порядок действий

[Открыть полный каталог и примеры](Shop-Lists)

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Buy | [UO.Buy](API-UO-Buy) |
| Sell | [UO.Sell](API-UO-Sell) |
| AutoBuy | [UO.AutoBuy](API-UO-AutoBuy) |
| AutoSell | [UO.AutoSell](API-UO-AutoSell) |
| Shop List | [UO.GetShopList](API-UO-GetShopList) · [UO.ClearShopList](API-UO-ClearShopList) · [UO.Shop](API-UO-Shop) |
| Prices | [UO.GetPrice](API-UO-GetPrice) · [UO.AllPrice](API-UO-AllPrice) · [UO.MassPriceMove](API-UO-MassPriceMove) |
| VendorMenu | [UO.VendorMenu](API-UO-VendorMenu) |
| SendShopReply | [UO.SendShopReply](API-UO-SendShopReply) |


<a id="все-команды-темы"></a>
## Все команды темы


### Buying / Selling


[UO.Buy](API-UO-Buy) · [UO.Sell](API-UO-Sell) · [UO.AutoBuy](API-UO-AutoBuy) · [UO.AutoBuyEx](API-UO-AutoBuyEx) · [UO.AutoSell](API-UO-AutoSell) · [UO.Shop](API-UO-Shop) · [UO.GetShopList](API-UO-GetShopList) · [UO.ClearShopList](API-UO-ClearShopList) · [UO.VendorMenu](API-UO-VendorMenu) · [UO.SendShopReply](API-UO-SendShopReply)


### Prices


[UO.GetPrice](API-UO-GetPrice) · [UO.AllPrice](API-UO-AllPrice) · [UO.MassPriceMove](API-UO-MassPriceMove)


### Delays


[UO.GetAutoBuyDelay](API-UO-GetAutoBuyDelay) · [UO.GetAutoSellDelay](API-UO-GetAutoSellDelay) · [UO.SetAutoBuyDelay](API-UO-SetAutoBuyDelay) · [UO.SetAutoSellDelay](API-UO-SetAutoSellDelay)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.AllPrice

[Полная карточка: параметры, возврат и разбор](API-UO-AllPrice)

```vb
# Одна цена для последующих предметов любого типа
#
# Включает автоматический ввод цены после помещения предмета в инвентарь своего вендора. Команда
# сама не переносит предметы. Сначала включите режим, затем перетащите предмет. Цена
# отправляется только после соответствующего запроса сервера. Второй параметр фильтрует TYPE
# предмета.
#
# Unit: значения нет. Activate AllPrice сообщает о включении. Строка sent price сообщает об
# отправленном ответе, не о подтверждённом сервером принятии цены.

# price=125 — цена каждого item целиком. type отсутствует: подходят любые типы.
# После запуска вручную положите товар в инвентарь своего вендора. На запрос цены клиент ответит
# 125. Каждый следующий предмет получает такую же цену до выключения.
# Print только напоминает действие; эта процедура сама ничего не переносит.

SUB PriceNewGoods()
    UO.AllPrice(125)
    UO.Print('Drop goods into your vendor inventory')
END SUB
```

Это фрагмент для тела процедуры; полный контекст использования приведён в карточке.

### UO.MassPriceMove

[Полная карточка: параметры, возврат и разбор](API-UO-MassPriceMove)

```vb
# Перенести 50 стопок с ценой, определяя тип мышью
#
# Включает массовый перенос предметов одного TYPE с автоматическим назначением цены в инвентаре
# своего вендора. Источник определяется первым ручным переносом. Каждый стек переносится целиком
# и считается одним item; после его запроса цены клиент отвечает и только затем продолжает
# очередь.
#
# Unit: значения нет. Activate MassPriceMove включает ожидание ручного образца. Сообщения о
# переносе и цене означают отправленные запросы, а не гарантию принятия сервером.

# delay=350 мс; quantity=50 отдельных items, включая первый ручной; type=0 запоминает TYPE
# образца; price=125 за каждый item целиком.
# destination и координаты отсутствуют: перетащите образец именно в инвентарь своего вендора.
# Если исходных стопок 100, переносятся максимум 50 полных стопок. Каждая получает цену 125
# после запроса сервера.

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

Это фрагмент для тела процедуры; полный контекст использования приведён в карточке.
