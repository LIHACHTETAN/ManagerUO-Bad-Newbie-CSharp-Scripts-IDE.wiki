# Diagnostics & Introspection

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Осмотр объектов, тайлов и гампов, проверка имён, параметров и сигнатур API. Наличие сигнатуры не подтверждает возможность игрового действия в текущем состоянии.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Help | [UO.Help](API-UO-Help) |
| Dump | [UO.Dump](API-UO-Dump) |
| Info | [UO.Info](API-UO-Info) |
| InfoTile | [UO.InfoTile](API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](API-UO-ApiParameterExists) |
| Version | [UO.Version](API-UO-Version) |


<a id="все-команды-темы"></a>
## Все команды темы


### Inspection


[UO.Help](API-UO-Help) · [UO.Dump](API-UO-Dump) · [UO.Info](API-UO-Info) · [UO.InfoColor](API-UO-InfoColor) · [UO.GetInfo](API-UO-GetInfo) · [UO.ExtendedInfo](API-UO-ExtendedInfo) · [UO.InfoTile](API-UO-InfoTile) · [UO.InfoGump](API-UO-InfoGump) · [UO.InfoGumps](API-UO-InfoGumps) · [UO.ApiNameExists](API-UO-ApiNameExists) · [UO.ApiParameterExists](API-UO-ApiParameterExists) · [UO.ApiSignatureExists](API-UO-ApiSignatureExists) · [UO.Version](API-UO-Version) · [UO.StealthInfo](API-UO-StealthInfo)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.InfoGump

[Полная карточка: параметры, возврат и разбор](API-UO-InfoGump)

```vb
SUB Main()
    # Аргументов нет: InfoGump показывает выбранное/последнее окно, InfoGumps — список окон.

    UO.InfoGump()
END SUB
```

### UO.ApiNameExists

[Полная карточка: параметры, возврат и разбор](API-UO-ApiNameExists)

```vb
SUB Main()
    # Первый пример проверяет игровое имя с явным UO. и возвращает 1. Точное проверяемое имя и
    # количество аргументов, когда оно требуется, видны в вызове.

    RETURN UO.ApiNameExists('UO.GetType')
END SUB
```
