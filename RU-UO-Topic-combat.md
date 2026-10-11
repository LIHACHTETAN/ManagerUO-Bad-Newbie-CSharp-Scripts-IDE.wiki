[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# Бой

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Атака, режим боя, оружейные способности и лечение бинтом. Запрос клиента и принятое сервером действие различаются.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Attack | [UO.Attack](RU-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](RU-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](RU-API-UO-LastAttack) |
| WarMode | [UO.WarMode](RU-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](RU-API-UO-WarTargetID) |
| Способности оружия | [UO.GetWeaponAbilities](RU-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](RU-API-UO-GetAbilityID) · [UO.GetAbilityName](RU-API-UO-GetAbilityName) · [UO.GetActiveAbility](RU-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](RU-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](RU-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](RU-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](RU-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## Все команды темы

### Attack

[UO.Attack](RU-API-UO-Attack) · [UO.AttackNearest](RU-API-UO-AttackNearest) · [UO.LastAttack](RU-API-UO-LastAttack) · [UO.WarMode](RU-API-UO-WarMode) · [UO.IsWarMode](RU-API-UO-IsWarMode) · [UO.SetWarMode](RU-API-UO-SetWarMode) · [UO.WarTargetID](RU-API-UO-WarTargetID)

### Способности оружия

[UO.GetWeaponAbilities](RU-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](RU-API-UO-GetAbilityID) · [UO.GetAbilityName](RU-API-UO-GetAbilityName) · [UO.GetActiveAbility](RU-API-UO-GetActiveAbility) · [UO.UseAbility](RU-API-UO-UseAbility) · [UO.UsePrimaryAbility](RU-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](RU-API-UO-UseSecondaryAbility) · [UO.Specmove](RU-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](RU-API-UO-BandageSelf)

## Пользовательские классы экипировки

[UO.SetClassMask](RU-API-UO-SetClassMask) · [UO.ClearClassMask](RU-API-UO-ClearClassMask) · [UO.AttackNearest](RU-API-UO-AttackNearest)

Названия групп и типы надетых вещей задаются скриптом; порядок имён через `|` задаёт приоритет.

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Attack

[Параметры, результат и все сценарии](RU-API-UO-Attack)

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetWeaponAbilities

[Параметры, результат и все сценарии](RU-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
