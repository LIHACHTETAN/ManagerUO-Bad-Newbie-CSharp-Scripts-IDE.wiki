[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Магия

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Заклинания, способности и перемещение магией. Для направленного действия заранее настройте цель и проверьте условия применения.

## Заклинания: все названия и номера

[Открыть полный каталог и примеры](RU-Spell-Catalog)

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Cast | [UO.Cast](RU-API-UO-Cast) |
| CastToObject | [UO.CastToObject](RU-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](RU-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](RU-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](RU-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## Все команды темы

### Кастинг

[UO.Cast](RU-API-UO-Cast) · [UO.CastToObject](RU-API-UO-CastToObject) · [UO.CastAbility](RU-API-UO-CastAbility) · [UO.IsActiveSpellAbility](RU-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](RU-API-UO-TicksSpell)

### Путешествовать

[UO.AddRecall](RU-API-UO-AddRecall) · [UO.AddGate](RU-API-UO-AddGate)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Cast

[Параметры, результат и все сценарии](RU-API-UO-Cast)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[Параметры, результат и все сценарии](RU-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
