# Skills

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Применение навыков, чтение значений и управление замками навыков. Название навыка и доступность действия зависят от поддерживаемых клиентом/сервером данных.

## Навыки: точные имена и номера

[Открыть полный каталог и примеры](Skill-Catalog)

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| UseSkill | [UO.UseSkill](API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](API-UO-GetSkillValue) · [UO.SkillVal](API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](API-UO-GetSkillLockState) · [UO.SetSkillLockState](API-UO-SetSkillLockState) |
| Tracking | [UO.Track](API-UO-Track) |
| Snooping | [UO.Snoop](API-UO-Snoop) |
| Stealth | [UO.StealthCnt](API-UO-StealthCnt) · [UO.UseSkill](API-UO-UseSkill) |


<a id="все-команды-темы"></a>
## Все команды темы


### Skills


[UO.UseSkill](API-UO-UseSkill) · [UO.GetSkillCap](API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](API-UO-GetSkillValue) · [UO.GetSkillLockState](API-UO-GetSkillLockState) · [UO.SetSkillLockState](API-UO-SetSkillLockState) · [UO.SkillLockState](API-UO-SkillLockState) · [UO.SkillVal](API-UO-SkillVal) · [UO.Track](API-UO-Track) · [UO.Snoop](API-UO-Snoop) · [UO.StealthCnt](API-UO-StealthCnt) · [UO.TicksSkill](API-UO-TicksSkill)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.UseSkill

[Полная карточка: параметры, возврат и разбор](API-UO-UseSkill)

```vb
SUB Main()
    VAR accepted = UO.UseSkill('Hiding')
    UO.Print(CStr(accepted))
END SUB
```

### UO.GetSkillValue

[Полная карточка: параметры, возврат и разбор](API-UO-GetSkillValue)

```vb
SUB Main()
    # В примере явно заданы selector и, при записи, mode. Первая строка выбирает навык по имени или
    # характеристику по номеру. Print только выводит результат.

    VAR selector = 'Mining'
    VAR value = UO.GetSkillValue(selector)
    UO.Print(CStr(value))
END SUB
```
