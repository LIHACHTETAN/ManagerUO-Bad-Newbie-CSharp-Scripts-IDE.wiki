[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Skills

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Applying skills, reading values ​​and managing skill locks. The name of the skill and the availability of the action depend on the data supported by the client/server.

## Skills: exact names and numbers

[Open full catalog and examples](EN-Skill-Catalog)

## Sections

| Topic | Commands and explanations |
| --- | --- |
| UseSkill | [UO.UseSkill](EN-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](EN-API-UO-GetSkillValue) · [UO.SkillVal](EN-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](EN-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](EN-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](EN-API-UO-GetSkillLockState) · [UO.SetSkillLockState](EN-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](EN-API-UO-Track) |
| Snooping | [UO.Snoop](EN-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](EN-API-UO-StealthCnt) · [UO.UseSkill](EN-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## All theme commands

### Skills

[UO.UseSkill](EN-API-UO-UseSkill) · [UO.GetSkillCap](EN-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](EN-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](EN-API-UO-GetSkillValue) · [UO.GetSkillLockState](EN-API-UO-GetSkillLockState) · [UO.SetSkillLockState](EN-API-UO-SetSkillLockState) · [UO.SkillLockState](EN-API-UO-SkillLockState) · [UO.SkillVal](EN-API-UO-SkillVal) · [UO.Track](EN-API-UO-Track) · [UO.Snoop](EN-API-UO-Snoop) · [UO.StealthCnt](EN-API-UO-StealthCnt) · [UO.TicksSkill](EN-API-UO-TicksSkill)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.UseSkill

[Parameters, result and all scenarios](EN-API-UO-UseSkill)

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

[Parameters, result and all scenarios](EN-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
