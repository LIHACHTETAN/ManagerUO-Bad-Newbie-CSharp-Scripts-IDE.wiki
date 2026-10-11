[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Навички

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Застосування навичок, читання значень та управління замками навичок. Назва навички та доступність дії залежить від підтримуваних клієнтом/сервером даних.

## Навички: точні імена та номери

[Відкрити повний каталог та приклади](Skill-Catalog)

## Розділи

| Тема | Команди та пояснення |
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
## Усі команди теми

### Навички

[UO.UseSkill](API-UO-UseSkill) · [UO.GetSkillCap](API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](API-UO-GetSkillValue) · [UO.GetSkillLockState](API-UO-GetSkillLockState) · [UO.SetSkillLockState](API-UO-SetSkillLockState) · [UO.SkillLockState](API-UO-SkillLockState) · [UO.SkillVal](API-UO-SkillVal) · [UO.Track](API-UO-Track) · [UO.Snoop](API-UO-Snoop) · [UO.StealthCnt](API-UO-StealthCnt) · [UO.TicksSkill](API-UO-TicksSkill)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.UseSkill

[Параметри, результат та всі сценарії](API-UO-UseSkill)

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetSkillValue

[Параметри, результат та всі сценарії](API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
