# Profiles & Configuration

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Профили, сохранение настроек, глобальные значения и горячие клавиши. Глобальное значение runtime и локальная переменная процедуры имеют разное время жизни.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| GetProfile | [UO.GetProfile](API-UO-GetProfile) |
| ProfileName | [UO.ProfileName](API-UO-ProfileName) |
| ProfileShardName | [UO.ProfileShardName](API-UO-ProfileShardName) |
| ChangeProfile | [UO.ChangeProfile](API-UO-ChangeProfile) |
| ExtChangeProfile | [UO.ExtChangeProfile](API-UO-ExtChangeProfile) |
| ResetProfile | [UO.ResetProfile](API-UO-ResetProfile) |
| SaveConfig | [UO.SaveConfig](API-UO-SaveConfig) |
| Global Variables | [UO.GetGlobal](API-UO-GetGlobal) · [UO.SetGlobal](API-UO-SetGlobal) · [UO.GListGet](API-UO-GListGet) · [UO.GListSet](API-UO-GListSet) · [UO.GListSize](API-UO-GListSize) |
| EasyUO Variables | [UO.GetEasyUO](API-UO-GetEasyUO) · [UO.SetEasyUO](API-UO-SetEasyUO) |
| MUL Path | [UO.SetMulPath](API-UO-SetMulPath) |


<a id="все-команды-темы"></a>
## Все команды темы


### Profiles


[UO.GetProfile](API-UO-GetProfile) · [UO.ProfileName](API-UO-ProfileName) · [UO.ProfileShardName](API-UO-ProfileShardName) · [UO.ChangeProfile](API-UO-ChangeProfile) · [UO.ExtChangeProfile](API-UO-ExtChangeProfile) · [UO.ResetProfile](API-UO-ResetProfile) · [UO.SaveConfig](API-UO-SaveConfig) · [UO.ReqProfile](API-UO-ReqProfile) · [UO.StealthProfilePath](API-UO-StealthProfilePath) · [UO.StealthPath](API-UO-StealthPath) · [UO.SetMulPath](API-UO-SetMulPath)


### Global Variables


[UO.GetGlobal](API-UO-GetGlobal) · [UO.SetGlobal](API-UO-SetGlobal) · [UO.GetEasyUO](API-UO-GetEasyUO) · [UO.SetEasyUO](API-UO-SetEasyUO) · [UO.GListClear](API-UO-GListClear) · [UO.GListGet](API-UO-GListGet) · [UO.GListPosName](API-UO-GListPosName) · [UO.GListPosValue](API-UO-GListPosValue) · [UO.GListSet](API-UO-GListSet) · [UO.GListSize](API-UO-GListSize)


### Hotkeys / Settings


[UO.LoadHotkeys](API-UO-LoadHotkeys) · [UO.SaveHotkeys](API-UO-SaveHotkeys) · [UO.Set](API-UO-Set) · [UO.SetDefault](API-UO-SetDefault)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.GetGlobal

[Полная карточка: параметры, возврат и разбор](API-UO-GetGlobal)

```vb
SUB Main()
    VAR result = UO.GetGlobal(0, 'example')
END SUB
```

### UO.SetGlobal

[Полная карточка: параметры, возврат и разбор](API-UO-SetGlobal)

```vb
SUB Main()
    UO.SetGlobal(0, 'example', 'example')
END SUB
```
