# Files / JSON / Data

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Файлы, JSON, массивы и коллекции BASIC, а также совместимые помощники UO. Встроенные функции BASIC записываются без UO.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| File | [File](API-File) |
| JSON Parse | [JsonParse](API-JsonParse) |
| JSON Load | [JsonLoad](API-JsonLoad) |
| JSON Save | [JsonSave](API-JsonSave) |
| JSON Stringify | [JsonStringify](API-JsonStringify) |
| List | [List](API-List) |
| Dictionary | [Dictionary](API-Dictionary) |
| Arrays | [GetArrayLength](API-GetArrayLength) · [ArrayContains](API-ArrayContains) |
| MemoryStream | [MemoryStream](API-MemoryStream) |


<a id="все-команды-темы"></a>
## Все команды темы


### Compatibility Collections


[UO.GetArrayLength](API-UO-GetArrayLength) · [UO.GetWord](API-UO-GetWord) · [UO.GetWordCount](API-UO-GetWordCount)


### Random Values


[UO.Random](API-UO-Random)


[Работа с JSON и Config](API-Basic-Config) · [Массивы](API-Basic-Arrays) · [Освобождение ресурсов](API-Basic-Using)

<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### JsonParse

[Полная карточка: параметры, возврат и разбор](API-JsonParse)

```vb
Sub Main()
    # Запустите Main. text={"delay":350} → Dictionary; d["delay"] → Integer350.

    Dim d=JsonParse('{"delay":350}')
    Return d['delay']
End Sub
```

### List

[Полная карточка: параметры, возврат и разбор](API-List)

```vb
Sub Main()
    # Add создаёт [3,7]; Insert(1,5) — [3,5,7]; Set(0,2) — [2,5,7]. For Each суммирует три значения.
    # Main возвращает Integer 14.

    Var items = List()
    items.Add(3)
    items.Add(7)
    items.Insert(1, 5)
    items.Set(0, 2)
    Var total = 0
    For Each item In items
        total += item
    Next
    Return total
End Sub
```
