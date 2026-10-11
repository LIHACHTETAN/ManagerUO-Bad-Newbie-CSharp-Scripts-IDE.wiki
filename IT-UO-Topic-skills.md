[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Competenze

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Applicazione delle competenze, lettura dei valori e gestione dei blocchi delle competenze. Il nome della competenza e la disponibilità dell'azione dipendono dai dati supportati dal client/server.

## Abilità: nomi e numeri esatti

[Apri catalogo completo ed esempi](IT-Skill-Catalog)

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| UseSkill | [UO.UseSkill](IT-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](IT-API-UO-GetSkillValue) · [UO.SkillVal](IT-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](IT-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](IT-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](IT-API-UO-GetSkillLockState) · [UO.SetSkillLockState](IT-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](IT-API-UO-Track) |
| Snooping | [UO.Snoop](IT-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](IT-API-UO-StealthCnt) · [UO.UseSkill](IT-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Competenze

[UO.UseSkill](IT-API-UO-UseSkill) · [UO.GetSkillCap](IT-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](IT-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](IT-API-UO-GetSkillValue) · [UO.GetSkillLockState](IT-API-UO-GetSkillLockState) · [UO.SetSkillLockState](IT-API-UO-SetSkillLockState) · [UO.SkillLockState](IT-API-UO-SkillLockState) · [UO.SkillVal](IT-API-UO-SkillVal) · [UO.Track](IT-API-UO-Track) · [UO.Snoop](IT-API-UO-Snoop) · [UO.StealthCnt](IT-API-UO-StealthCnt) · [UO.TicksSkill](IT-API-UO-TicksSkill)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.UseSkill

[Parametri, risultato e tutti gli scenari](IT-API-UO-UseSkill)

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

[Parametri, risultato e tutti gli scenari](IT-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
