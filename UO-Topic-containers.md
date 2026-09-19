# Containers

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Чтение содержимого, открытие и выбор контейнера назначения. Закрытый или ещё не загруженный контейнер не даёт клиенту полного списка предметов.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Backpack | [UO.Backpack](API-UO-Backpack) |
| Bank | [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx) · [UO.OpenContainer](API-UO-OpenContainer) |
| OpenContainer | [UO.OpenContainer](API-UO-OpenContainer) |
| LastContainer | [UO.LastContainer](API-UO-LastContainer) |
| ContainerOf | [UO.ContainerOf](API-UO-ContainerOf) · [UO.GetParent](API-UO-GetParent) |
| IsContainer | [UO.IsContainer](API-UO-IsContainer) |
| Nested Containers | [UO.GetContent](API-UO-GetContent) · [UO.FindTypeEx](API-UO-FindTypeEx) · [UO.FindTypesArrayEx](API-UO-FindTypesArrayEx) |
| Receiving Container | [UO.SetReceivingContainer](API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](API-UO-UnsetReceivingContainer) |
| Catch Bag | [UO.SetCatchBag](API-UO-SetCatchBag) · [UO.UnsetCatchBag](API-UO-UnsetCatchBag) |
| Container Transfers | [UO.MoveItem](API-UO-MoveItem) · [UO.MoveItems](API-UO-MoveItems) · [UO.MassMove](API-UO-MassMove) · [UO.EmptyContainer](API-UO-EmptyContainer) |


<a id="все-команды-темы"></a>
## Все команды темы


### Backpack / Ground


[UO.Backpack](API-UO-Backpack) · [UO.Ground](API-UO-Ground)


### OpenContainer


[UO.OpenContainer](API-UO-OpenContainer)


### LastContainer


[UO.LastContainer](API-UO-LastContainer)


### ContainerOf


[UO.ContainerOf](API-UO-ContainerOf) · [UO.GetParent](API-UO-GetParent) · [UO.ContainerOff](API-UO-ContainerOff)


### IsContainer


[UO.IsContainer](API-UO-IsContainer)


### Nested Containers


[UO.GetContent](API-UO-GetContent)


### Receiving Container


[UO.SetReceivingContainer](API-UO-SetReceivingContainer) · [UO.UnsetReceivingContainer](API-UO-UnsetReceivingContainer)


### Catch Bag


[UO.SetCatchBag](API-UO-SetCatchBag) · [UO.UnsetCatchBag](API-UO-UnsetCatchBag)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.OpenContainer

[Полная карточка: параметры, возврат и разбор](API-UO-OpenContainer)

```vb
SUB Main()
    UO.OpenContainer(0)
END SUB
```

### UO.EmptyContainer

[Полная карточка: параметры, возврат и разбор](API-UO-EmptyContainer)

```vb
# Выбрать сундук или труп прицелом и перенести в рюкзак
#
# Переносит всё прямое содержимое сундука, сумки или трупа в заданный контейнер. Первый параметр
# всегда задержка в миллисекундах. Если источник не указан, появляется локальный прицел:
# выберите исходный контейнер. Назначение по умолчанию — рюкзак текущего персонажа.
#
# Integer: 1, если источник был непустым и для каждого выбранного прямого предмета удалось
# отправить запрос переноса; 0 при пустом источнике, отмене прицела, неверном назначении,
# тайм-ауте загрузки или частичной/полной неудаче отправки. Это результат запросов клиента, не
# гарантия подтверждённого сервером опустошения.

# Единственный параметр delay=350 задаёт интервал 350 мс. source отсутствует, поэтому появляется
# прицел.
# destination также отсутствует: содержимое идёт в рюкзак персонажа. Выбирайте сам
# контейнер/труп, а не один предмет внутри него.
# sent получает 1 или 0. Значение 0 объединяет отмену, пустоту и неудачу; подробности также
# смотрите в журнале.

SUB LootSelected()
    UO.Print('Select a chest or corpse')
    VAR sent = UO.EmptyContainer(350)
    IF sent == 0 THEN
        UO.Print('Cancelled, empty, unavailable, or a transfer failed')
    END IF
END SUB
```

Это фрагмент для тела процедуры; полный контекст использования приведён в карточке.
