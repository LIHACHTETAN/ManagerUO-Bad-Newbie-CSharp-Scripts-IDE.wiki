# Mouse & Keyboard

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Ввод мышью и клавиатурой. Координаты экрана, клетки мира и координаты внутри гампа имеют разный смысл.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Click | [UO.Click](API-UO-Click) |
| LClick | [UO.LClick](API-UO-LClick) |
| RClick | [UO.RClick](API-UO-RClick) |
| DoubleClick | [UO.LDblClick](API-UO-LDblClick) · [UO.RDblClick](API-UO-RDblClick) |
| KeyPress | [UO.KeyPress](API-UO-KeyPress) |
| Press | [UO.Press](API-UO-Press) |


<a id="все-команды-темы"></a>
## Все команды темы


### Input


[UO.Click](API-UO-Click) · [UO.LClick](API-UO-LClick) · [UO.RClick](API-UO-RClick) · [UO.LDblClick](API-UO-LDblClick) · [UO.RDblClick](API-UO-RDblClick) · [UO.KeyPress](API-UO-KeyPress) · [UO.Press](API-UO-Press)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.LClick

[Полная карточка: параметры, возврат и разбор](API-UO-LClick)

```vb
SUB Main()
    UO.LClick(UO.GetX(), UO.GetY())
END SUB
```

### UO.KeyPress

[Полная карточка: параметры, возврат и разбор](API-UO-KeyPress)

```vb
SUB Main()
    UO.KeyPress(1)
END SUB
```
