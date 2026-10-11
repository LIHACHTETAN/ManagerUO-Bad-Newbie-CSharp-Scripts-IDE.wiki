[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Навыки

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Применение навыков, чтение значений и управление замками навыков. Название навыка и доступность действия зависят от поддерживаемых клиентом/сервером данных.

## Навыки: точные имена и номера

[Открыть полный каталог и примеры](RU-Skill-Catalog)

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| UseSkill | [UO.UseSkill](RU-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](RU-API-UO-GetSkillValue) · [UO.SkillVal](RU-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](RU-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](RU-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](RU-API-UO-GetSkillLockState) · [UO.SetSkillLockState](RU-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](RU-API-UO-Track) |
| Snooping | [UO.Snoop](RU-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](RU-API-UO-StealthCnt) · [UO.UseSkill](RU-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## Все команды темы

### Навыки

[UO.UseSkill](RU-API-UO-UseSkill) · [UO.GetSkillCap](RU-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](RU-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](RU-API-UO-GetSkillValue) · [UO.GetSkillLockState](RU-API-UO-GetSkillLockState) · [UO.SetSkillLockState](RU-API-UO-SetSkillLockState) · [UO.SkillLockState](RU-API-UO-SkillLockState) · [UO.SkillVal](RU-API-UO-SkillVal) · [UO.Track](RU-API-UO-Track) · [UO.Snoop](RU-API-UO-Snoop) · [UO.StealthCnt](RU-API-UO-StealthCnt) · [UO.TicksSkill](RU-API-UO-TicksSkill)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.UseSkill

[Параметры, результат и все сценарии](RU-API-UO-UseSkill)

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

[Параметры, результат и все сценарии](RU-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
