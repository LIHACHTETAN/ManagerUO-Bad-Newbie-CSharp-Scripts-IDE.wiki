[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# Бойовий

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Атака, режим бою, збройові здібності та лікування бинтом. Запит клієнта та прийнята сервером дія різняться.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Attack | [UO.Attack](API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](API-UO-LastAttack) |
| WarMode | [UO.WarMode](API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](API-UO-WarTargetID) |
| Можливості зброї | [UO.GetWeaponAbilities](API-UO-GetWeaponAbilities) · [UO.GetAbilityID](API-UO-GetAbilityID) · [UO.GetAbilityName](API-UO-GetAbilityName) · [UO.GetActiveAbility](API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Attack

[UO.Attack](API-UO-Attack) · [UO.AttackNearest](API-UO-AttackNearest) · [UO.LastAttack](API-UO-LastAttack) · [UO.WarMode](API-UO-WarMode) · [UO.IsWarMode](API-UO-IsWarMode) · [UO.SetWarMode](API-UO-SetWarMode) · [UO.WarTargetID](API-UO-WarTargetID)

### Можливості зброї

[UO.GetWeaponAbilities](API-UO-GetWeaponAbilities) · [UO.GetAbilityID](API-UO-GetAbilityID) · [UO.GetAbilityName](API-UO-GetAbilityName) · [UO.GetActiveAbility](API-UO-GetActiveAbility) · [UO.UseAbility](API-UO-UseAbility) · [UO.UsePrimaryAbility](API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](API-UO-UseSecondaryAbility) · [UO.Specmove](API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](API-UO-BandageSelf)

## Користувальницькі класи екіпірування

[UO.SetClassMask](API-UO-SetClassMask) · [UO.ClearClassMask](API-UO-ClearClassMask) · [UO.AttackNearest](API-UO-AttackNearest)

Назви груп та типи одягнених речей задаються скриптом; порядок імен через `|` задає пріоритет.

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.Attack

[Параметри, результат та всі сценарії](API-UO-Attack)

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

[Параметри, результат та всі сценарії](API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
