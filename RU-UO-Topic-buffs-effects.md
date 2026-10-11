[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# Баффы и эффекты

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Панель эффектов и проверки состояния. Отрицательный результат проверки состояния не означает отсутствие всех возможных эффектов.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](RU-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](RU-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](RU-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](RU-API-UO-Frozen) |
| Flying | [UO.Flying](RU-API-UO-Flying) |
| Сопротивление | [UO.GetResist](RU-API-UO-GetResist) · [UO.GetPhysicalResist](RU-API-UO-GetPhysicalResist) · [UO.GetFireResist](RU-API-UO-GetFireResist) · [UO.GetColdResist](RU-API-UO-GetColdResist) · [UO.GetPoisonResist](RU-API-UO-GetPoisonResist) · [UO.GetEnergyResist](RU-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## Все команды темы

### Бафф Бар

[UO.GetBuffBarInfo](RU-API-UO-GetBuffBarInfo)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetBuffBarInfo

[Параметры, результат и все сценарии](RU-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[Параметры, результат и все сценарии](RU-API-UO-Paralyzed)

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
