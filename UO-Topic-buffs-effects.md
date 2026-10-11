[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Баффи та ефекти

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Панель перевірки ефектів і стану. Перевірка негативного статусу не означає, що всі можливі ефекти відсутні.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](API-UO-Paralyzed) |
| Frozen | [UO.Frozen](API-UO-Frozen) |
| Flying | [UO.Flying](API-UO-Flying) |
| Опір | [UO.GetResist](API-UO-GetResist) · [UO.GetPhysicalResist](API-UO-GetPhysicalResist) · [UO.GetFireResist](API-UO-GetFireResist) · [UO.GetColdResist](API-UO-GetColdResist) · [UO.GetPoisonResist](API-UO-GetPoisonResist) · [UO.GetEnergyResist](API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Buff Bar

[UO.GetBuffBarInfo](API-UO-GetBuffBarInfo)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.GetBuffBarInfo

[Параметри, результат та всі сценарії](API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Параметри, результат та всі сценарії](API-UO-Paralyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
