# Proxy

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Совместимые имена API для прокси. Само наличие имени в реестре не доказывает поддержку транспорта: фактические ограничения указаны в каждой карточке.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| UseProxy | [UO.UseProxy](API-UO-UseProxy) |
| ProxyIP | [UO.ProxyIP](API-UO-ProxyIP) |
| ProxyPort | [UO.ProxyPort](API-UO-ProxyPort) |
| Authentication | [UO.UseProxy](API-UO-UseProxy) |


<a id="все-команды-темы"></a>
## Все команды темы


### Proxy Configuration


[UO.UseProxy](API-UO-UseProxy) · [UO.ProxyIP](API-UO-ProxyIP) · [UO.ProxyPort](API-UO-ProxyPort)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.ProxyIP

[Полная карточка: параметры, возврат и разбор](API-UO-ProxyIP)

```vb
SUB Main()
    VAR proxy = UO.ProxyIP()
END SUB
```

### UO.ProxyPort

[Полная карточка: параметры, возврат и разбор](API-UO-ProxyPort)

```vb
SUB Main()
    VAR port = UO.ProxyPort()
END SUB
```
