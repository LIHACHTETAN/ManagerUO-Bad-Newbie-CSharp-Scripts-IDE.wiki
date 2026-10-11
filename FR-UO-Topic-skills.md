[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Compétences

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Appliquer les compétences, lire les valeurs et gérer les verrous de compétences. Le nom de la compétence et la disponibilité de l'action dépendent des données supportées par le client/serveur.

## Compétences : noms et numéros exacts

[Ouvrir le catalogue complet et les exemples](FR-Skill-Catalog)

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| UseSkill | [UO.UseSkill](FR-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](FR-API-UO-GetSkillValue) · [UO.SkillVal](FR-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](FR-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](FR-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](FR-API-UO-GetSkillLockState) · [UO.SetSkillLockState](FR-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](FR-API-UO-Track) |
| Snooping | [UO.Snoop](FR-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](FR-API-UO-StealthCnt) · [UO.UseSkill](FR-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Compétences

[UO.UseSkill](FR-API-UO-UseSkill) · [UO.GetSkillCap](FR-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](FR-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](FR-API-UO-GetSkillValue) · [UO.GetSkillLockState](FR-API-UO-GetSkillLockState) · [UO.SetSkillLockState](FR-API-UO-SetSkillLockState) · [UO.SkillLockState](FR-API-UO-SkillLockState) · [UO.SkillVal](FR-API-UO-SkillVal) · [UO.Track](FR-API-UO-Track) · [UO.Snoop](FR-API-UO-Snoop) · [UO.StealthCnt](FR-API-UO-StealthCnt) · [UO.TicksSkill](FR-API-UO-TicksSkill)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.UseSkill

[Paramètres, résultat et tous les scénarios](FR-API-UO-UseSkill)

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

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
