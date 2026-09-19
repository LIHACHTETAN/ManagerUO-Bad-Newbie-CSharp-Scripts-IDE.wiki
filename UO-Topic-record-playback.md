# Record / Playback

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Запись и повтор поддерживаемых действий. Состав записи и ограничения воспроизведения определяются реализацией команд.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| SetRec | [UO.SetRec](API-UO-SetRec) |
| UseRec | [UO.UseRec](API-UO-UseRec) |


<a id="все-команды-темы"></a>
## Все команды темы


### Recording


[UO.SetRec](API-UO-SetRec) · [UO.UseRec](API-UO-UseRec)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.SetRec

[Полная карточка: параметры, возврат и разбор](API-UO-SetRec)

```vb
SUB Main()
    UO.SetRec()
    UO.SetDefault('healbag', 0x40001234)  # executes and is recorded
    IF remain() = 1 THEN
        UO.UseRec()                       # repeats SetDefault with the same arguments
    END IF
END SUB
```

### UO.UseRec

[Полная карточка: параметры, возврат и разбор](API-UO-UseRec)

```vb
SUB Main()
    UO.SetRec()
    UO.SetDefault('healbag', 0x40001234)

    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```
