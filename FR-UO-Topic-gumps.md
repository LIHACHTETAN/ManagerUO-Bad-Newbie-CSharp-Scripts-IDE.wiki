[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Fenêtres Gump

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Lecture des fenêtres du serveur et envoi des réponses : boutons, cases à cocher, boutons radio et champs. La fenêtre ID, le propriétaire serial et l'index de la fenêtre ouverte ne sont pas interchangeables.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| GetGump | [UO.GetGump](FR-API-UO-GetGump) |
| GetGumpInfo | [UO.GetGumpInfo](FR-API-UO-GetGumpInfo) |
| Gump ID / Serial | [UO.GetGumpID](FR-API-UO-GetGumpID) · [UO.GetGumpSerial](FR-API-UO-GetGumpSerial) |
| Text Lines | [UO.GetGumpTextLines](FR-API-UO-GetGumpTextLines) · [UO.GetGumpFullLines](FR-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](FR-API-UO-GetGumpShortLines) |
| Buttons | [UO.GetGumpButtonsDescription](FR-API-UO-GetGumpButtonsDescription) · [UO.NumGumpButton](FR-API-UO-NumGumpButton) |
| CheckBox | [UO.NumGumpCheckBox](FR-API-UO-NumGumpCheckBox) · [UO.GumpAutoCheckBox](FR-API-UO-GumpAutoCheckBox) |
| RadioButton | [UO.NumGumpRadiobutton](FR-API-UO-NumGumpRadiobutton) · [UO.GumpAutoRadiobutton](FR-API-UO-GumpAutoRadiobutton) |
| TextEntry | [UO.NumGumpTextEntry](FR-API-UO-NumGumpTextEntry) · [UO.GumpAutoTextEntry](FR-API-UO-GumpAutoTextEntry) |
| WaitGump | [UO.WaitGump](FR-API-UO-WaitGump) |
| SelectGump | [UO.SelectGump](FR-API-UO-SelectGump) |
| SendGumpSelect | [UO.SendGumpSelect](FR-API-UO-SendGumpSelect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](FR-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](FR-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](FR-API-UO-ClearGumpsIgnore) |
| Close Gump | [UO.IsGumpCanBeClosed](FR-API-UO-IsGumpCanBeClosed) · [UO.CloseClientGump](FR-API-UO-CloseClientGump) · [UO.CancelGump](FR-API-UO-CancelGump) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Informations sur Gump

[UO.GetGump](FR-API-UO-GetGump) · [UO.GetGumpID](FR-API-UO-GetGumpID) · [UO.GetGumpSerial](FR-API-UO-GetGumpSerial) · [UO.GetGumpCount](FR-API-UO-GetGumpCount) · [UO.GetGumpsCount](FR-API-UO-GetGumpsCount) · [UO.GetGumpInfo](FR-API-UO-GetGumpInfo) · [UO.GetGumpButtonsDescription](FR-API-UO-GetGumpButtonsDescription) · [UO.GetGumpFullLines](FR-API-UO-GetGumpFullLines) · [UO.GetGumpShortLines](FR-API-UO-GetGumpShortLines) · [UO.GetGumpTextLines](FR-API-UO-GetGumpTextLines) · [UO.GumpObject](FR-API-UO-GumpObject) · [UO.LastGump](FR-API-UO-LastGump) · [UO.IsGump](FR-API-UO-IsGump) · [UO.GumpExists](FR-API-UO-GumpExists) · [UO.IsGumpCanBeClosed](FR-API-UO-IsGumpCanBeClosed)

### Réponses

[UO.NumGumpButton](FR-API-UO-NumGumpButton) · [UO.NumGumpCheckBox](FR-API-UO-NumGumpCheckBox) · [UO.NumGumpRadiobutton](FR-API-UO-NumGumpRadiobutton) · [UO.NumGumpTextEntry](FR-API-UO-NumGumpTextEntry) · [UO.GumpAutoCheckBox](FR-API-UO-GumpAutoCheckBox) · [UO.GumpAutoRadiobutton](FR-API-UO-GumpAutoRadiobutton) · [UO.GumpAutoTextEntry](FR-API-UO-GumpAutoTextEntry) · [UO.WaitGump](FR-API-UO-WaitGump) · [UO.WaitGumpCheck](FR-API-UO-WaitGumpCheck) · [UO.WaitGumpEntry](FR-API-UO-WaitGumpEntry) · [UO.SelectGump](FR-API-UO-SelectGump) · [UO.SendGumpSelect](FR-API-UO-SendGumpSelect) · [UO.SetGump](FR-API-UO-SetGump)

### Ignore / Fermer

[UO.AddGumpIgnoreByID](FR-API-UO-AddGumpIgnoreByID) · [UO.AddGumpIgnoreBySerial](FR-API-UO-AddGumpIgnoreBySerial) · [UO.ClearGumpsIgnore](FR-API-UO-ClearGumpsIgnore) · [UO.CancelGump](FR-API-UO-CancelGump) · [UO.CloseClientGump](FR-API-UO-CloseClientGump)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.GetGumpInfo

[Paramètres, résultat et tous les scénarios](FR-API-UO-GetGumpInfo)

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitGump

[Paramètres, résultat et tous les scénarios](FR-API-UO-WaitGump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```
