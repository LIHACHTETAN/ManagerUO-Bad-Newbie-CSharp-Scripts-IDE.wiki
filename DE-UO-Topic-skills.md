[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Fähigkeiten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Anwenden von Fertigkeiten, Lesen von Werten und Verwalten von Fertigkeitssperren. Der Name des Skills und die Verfügbarkeit der Aktion hängen von den vom Client/Server unterstützten Daten ab.

## Fähigkeiten: genaue Namen und Nummern

[Vollständigen Katalog und Beispiele öffnen](DE-Skill-Catalog)

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| UseSkill | [UO.UseSkill](DE-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](DE-API-UO-GetSkillValue) · [UO.SkillVal](DE-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](DE-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](DE-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](DE-API-UO-GetSkillLockState) · [UO.SetSkillLockState](DE-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](DE-API-UO-Track) |
| Snooping | [UO.Snoop](DE-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](DE-API-UO-StealthCnt) · [UO.UseSkill](DE-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Fähigkeiten

[UO.UseSkill](DE-API-UO-UseSkill) · [UO.GetSkillCap](DE-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](DE-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](DE-API-UO-GetSkillValue) · [UO.GetSkillLockState](DE-API-UO-GetSkillLockState) · [UO.SetSkillLockState](DE-API-UO-SetSkillLockState) · [UO.SkillLockState](DE-API-UO-SkillLockState) · [UO.SkillVal](DE-API-UO-SkillVal) · [UO.Track](DE-API-UO-Track) · [UO.Snoop](DE-API-UO-Snoop) · [UO.StealthCnt](DE-API-UO-StealthCnt) · [UO.TicksSkill](DE-API-UO-TicksSkill)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.UseSkill

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-UseSkill)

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

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
