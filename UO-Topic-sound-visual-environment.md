# Sound & Visual Environment

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Звуки, освещение, сезон и погодные эффекты клиента.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Sound | [UO.Sound](API-UO-Sound) |
| PlayWav | [UO.PlayWav](API-UO-PlayWav) |
| Light | [UO.Light](API-UO-Light) |
| Season | [UO.SetSeason](API-UO-SetSeason) |
| Weather Filter | [UO.FilterWeather](API-UO-FilterWeather) |


<a id="все-команды-темы"></a>
## Все команды темы


### Environment


[UO.Sound](API-UO-Sound) · [UO.PlayWav](API-UO-PlayWav) · [UO.Alarm](API-UO-Alarm) · [UO.Light](API-UO-Light) · [UO.SetSeason](API-UO-SetSeason) · [UO.FilterWeather](API-UO-FilterWeather) · [UO.TicksAnim](API-UO-TicksAnim)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.PlayWav

[Полная карточка: параметры, возврат и разбор](API-UO-PlayWav)

```vb
SUB Main()
    VAR result = UO.PlayWav('example.txt')
END SUB
```

### UO.Light

[Полная карточка: параметры, возврат и разбор](API-UO-Light)

```vb
SUB Main()
    VAR result = UO.Light()
END SUB
```
