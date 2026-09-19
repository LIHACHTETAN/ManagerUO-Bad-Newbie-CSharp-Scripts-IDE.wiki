# Quests & Virtues

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Общие клиентские запросы квестов и добродетелей. Серверные задания Age of Power описаны в отдельном разделе Wiki.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| QuestRequest | [UO.QuestRequest](API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](API-UO-UseVirtue) |


<a id="все-команды-темы"></a>
## Все команды темы


### Quests / Virtues


[UO.QuestRequest](API-UO-QuestRequest) · [UO.GetQuestArrow](API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](API-UO-ReqVirtuesGump) · [UO.UseVirtue](API-UO-UseVirtue)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.GetQuestArrow

[Полная карточка: параметры, возврат и разбор](API-UO-GetQuestArrow)

```vb
SUB Main()
    VAR result = UO.GetQuestArrow(0)
END SUB
```

### UO.UseVirtue

[Полная карточка: параметры, возврат и разбор](API-UO-UseVirtue)

```vb
SUB Main()
    UO.UseVirtue('example')
END SUB
```
