# Combat

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Атака, режим боя, оружейные способности и лечение бинтом. Запрос клиента и принятое сервером действие различаются.

## Разделы


| Тема | Команды и пояснения |
| --- | --- |
| Attack | [UO.Attack](API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](API-UO-LastAttack) |
| WarMode | [UO.WarMode](API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](API-UO-WarTargetID) |
| Weapon Abilities | [UO.GetWeaponAbilities](API-UO-GetWeaponAbilities) · [UO.GetAbilityID](API-UO-GetAbilityID) · [UO.GetAbilityName](API-UO-GetAbilityName) · [UO.GetActiveAbility](API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](API-UO-BandageSelf) |


<a id="все-команды-темы"></a>
## Все команды темы


### Attack


[UO.Attack](API-UO-Attack) · [UO.AttackNearest](API-UO-AttackNearest) · [UO.LastAttack](API-UO-LastAttack) · [UO.WarMode](API-UO-WarMode) · [UO.IsWarMode](API-UO-IsWarMode) · [UO.SetWarMode](API-UO-SetWarMode) · [UO.WarTargetID](API-UO-WarTargetID)


### Weapon Abilities


[UO.GetWeaponAbilities](API-UO-GetWeaponAbilities) · [UO.GetAbilityID](API-UO-GetAbilityID) · [UO.GetAbilityName](API-UO-GetAbilityName) · [UO.GetActiveAbility](API-UO-GetActiveAbility) · [UO.UseAbility](API-UO-UseAbility) · [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility) · [UO.Specmove](API-UO-Specmove)


### BandageSelf


[UO.BandageSelf](API-UO-BandageSelf)


<a id="examples"></a>
## Примеры по теме

Параметры, требования к состоянию клиента и результат каждого вызова описаны в связанной карточке. Перед игровыми действиями замените демонстрационные serial, координаты и имена на свои.

### UO.Attack

[Полная карточка: параметры, возврат и разбор](API-UO-Attack)

```vb
SUB Main()
    UO.Attack(self)
END SUB
```

### UO.GetWeaponAbilities

[Полная карточка: параметры, возврат и разбор](API-UO-GetWeaponAbilities)

```vb
SUB Main()
    VAR abilities = UO.GetWeaponAbilities()
    IF GetArrayLength(abilities) > 0 THEN
        UO.Print(CStr(abilities[0]))
    END IF
END SUB
```

## Пользовательские классы экипировки

[UO.SetClassMask](API-UO-SetClassMask) · [UO.ClearClassMask](API-UO-ClearClassMask) · [UO.AttackNearest](API-UO-AttackNearest)

Названия групп и типы надетых вещей задаются скриптом; порядок имён через `|` задаёт приоритет.
