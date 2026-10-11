[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Магія

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Заклинання, здібності та переміщення магією. Для спрямованої дії заздалегідь налаштуйте ціль та перевірте умови застосування.

## Заклинання: всі назви та номери

[Відкрити повний каталог та приклади](Spell-Catalog)

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Cast | [UO.Cast](API-UO-Cast) |
| CastToObject | [UO.CastToObject](API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Кастинг

[UO.Cast](API-UO-Cast) · [UO.CastToObject](API-UO-CastToObject) · [UO.CastAbility](API-UO-CastAbility) · [UO.IsActiveSpellAbility](API-UO-IsActiveSpellAbility) · [UO.TicksSpell](API-UO-TicksSpell)

### Подорожі

[UO.AddRecall](API-UO-AddRecall) · [UO.AddGate](API-UO-AddGate)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.Cast

[Параметри, результат та всі сценарії](API-UO-Cast)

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

[Параметри, результат та всі сценарії](API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
