# Magic

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Заклинания, способности и перемещение магией. Для направленного действия заранее настройте цель и проверьте условия применения.

## Заклинания: все названия и номера

[Открыть полный каталог и примеры](Spell-Catalog)

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Cast | [UO.Cast](API-UO-Cast) |
| CastToObject | [UO.CastToObject](API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](API-UO-TicksSpell) |


<a id="все-команды-темы"></a>
## Все команды темы


### Casting


[UO.Cast](API-UO-Cast) · [UO.CastToObject](API-UO-CastToObject) · [UO.CastAbility](API-UO-CastAbility) · [UO.IsActiveSpellAbility](API-UO-IsActiveSpellAbility) · [UO.TicksSpell](API-UO-TicksSpell)


### Travel


[UO.Recall](API-UO-Recall) · [UO.AddRecall](API-UO-AddRecall) · [UO.Gate](API-UO-Gate) · [UO.AddGate](API-UO-AddGate)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.Cast

[Полная карточка: параметры, возврат и разбор](API-UO-Cast)

```vb
SUB Main()
    UO.WaitTargetObject('self')
    VAR accepted = UO.Cast('Heal')
    UO.Print(CStr(accepted))
END SUB
```

### UO.CastToObject

[Полная карточка: параметры, возврат и разбор](API-UO-CastToObject)

```vb
SUB Main()
    IF UO.CastToObject('Greater Heal', self) THEN
        UO.Print('Cast request accepted')
    ELSE
        UO.Print('Cast request rejected')
    END IF
END SUB
```
