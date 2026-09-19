# Buffs & Effects

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Панель эффектов и проверки состояния. Отрицательный результат проверки состояния не означает отсутствие всех возможных эффектов.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](API-UO-Paralyzed) |
| Frozen | [UO.Frozen](API-UO-Frozen) |
| Flying | [UO.Flying](API-UO-Flying) |
| Resistances | [UO.GetResist](API-UO-GetResist) · [UO.GetPhysicalResist](API-UO-GetPhysicalResist) · [UO.GetFireResist](API-UO-GetFireResist) · [UO.GetColdResist](API-UO-GetColdResist) · [UO.GetPoisonResist](API-UO-GetPoisonResist) · [UO.GetEnergyResist](API-UO-GetEnergyResist) |


<a id="все-команды-темы"></a>
## Все команды темы


### Buff Bar


[UO.GetBuffBarInfo](API-UO-GetBuffBarInfo)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.GetBuffBarInfo

[Полная карточка: параметры, возврат и разбор](API-UO-GetBuffBarInfo)

```vb
SUB Main()
    VAR result = UO.GetBuffBarInfo()
END SUB
```

### UO.Paralyzed

[Полная карточка: параметры, возврат и разбор](API-UO-Paralyzed)

```vb
SUB Main()
    # Пустые скобки выбирают self. state сохраняет один снимок флага; TRUE — числовая константа 1.
    # Результат FALSE не исключает стену, отсутствие выносливости или другую причину остановки.

    VAR state = UO.Paralyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```
