[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Client UI

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Affichez les messages, les fenêtres de service, affichez les objets et ouvrez IDE. Ces étapes ne remplacent pas l'envoi de la parole au serveur.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Print | [UO.Print](FR-API-UO-Print) |
| ClientPrint | [UO.ClientPrint](FR-API-UO-ClientPrint) |
| Info Window | [UO.FillInfoWindow](FR-API-UO-FillInfoWindow) · [UO.ClearInfoWindow](FR-API-UO-ClearInfoWindow) · [UO.FillNewWindow](FR-API-UO-FillNewWindow) |
| Text Window | [UO.TextOpen](FR-API-UO-TextOpen) · [UO.TextPrint](FR-API-UO-TextPrint) · [UO.TextClear](FR-API-UO-TextClear) · [UO.TextClose](FR-API-UO-TextClose) |
| Des gommes simples | [UO.CloseSimpleGump](FR-API-UO-CloseSimpleGump) |
| Close UI Window | [UO.CloseClientUIWindow](FR-API-UO-CloseClientUIWindow) |
| Circle Transparency | [UO.CircleTrans](FR-API-UO-CircleTrans) |
| Show Z | [UO.SetShowZ](FR-API-UO-SetShowZ) |
| Open IDE | [UO.OpenIDE](FR-API-UO-OpenIDE) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Messages

[UO.Print](FR-API-UO-Print) · [UO.ClientPrint](FR-API-UO-ClientPrint) · [UO.ClientPrintEx](FR-API-UO-ClientPrintEx) · [UO.CharPrint](FR-API-UO-CharPrint) · [UO.ColorPrint](FR-API-UO-ColorPrint) · [UO.ConsolePrint](FR-API-UO-ConsolePrint) · [UO.ServerPrint](FR-API-UO-ServerPrint) · [UO.SetSilentMode](FR-API-UO-SetSilentMode) · [UO.ConColor](FR-API-UO-ConColor) · [UO.FontColor](FR-API-UO-FontColor)

### Fenêtres

[UO.ClearInfoWindow](FR-API-UO-ClearInfoWindow) · [UO.FillInfoWindow](FR-API-UO-FillInfoWindow) · [UO.FillNewWindow](FR-API-UO-FillNewWindow) · [UO.TextOpen](FR-API-UO-TextOpen) · [UO.TextClear](FR-API-UO-TextClear) · [UO.TextClose](FR-API-UO-TextClose) · [UO.TextPrint](FR-API-UO-TextPrint) · [UO.CloseSimpleGump](FR-API-UO-CloseSimpleGump) · [UO.CloseClientUIWindow](FR-API-UO-CloseClientUIWindow) · [UO.ShowJournal](FR-API-UO-ShowJournal) · [UO.OpenIDE](FR-API-UO-OpenIDE) · [UO.HelpRequest](FR-API-UO-HelpRequest) · [UO.ActivateHandle](FR-API-UO-ActivateHandle) · [UO.CloseHandle](FR-API-UO-CloseHandle) · [UO.Snap](FR-API-UO-Snap)

### Affichage des objets

[UO.Hide](FR-API-UO-Hide) · [UO.ClientHide](FR-API-UO-ClientHide) · [UO.ClientMarkChar](FR-API-UO-ClientMarkChar) · [UO.CircleTrans](FR-API-UO-CircleTrans) · [UO.SetShowZ](FR-API-UO-SetShowZ) · [UO.Morph](FR-API-UO-Morph)

### Chiffres

[UO.AddFigure](FR-API-UO-AddFigure) · [UO.UpdateFigure](FR-API-UO-UpdateFigure) · [UO.RemoveFigure](FR-API-UO-RemoveFigure) · [UO.ClearFigures](FR-API-UO-ClearFigures)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.Print

[Paramètres, résultat et tous les scénarios](FR-API-UO-Print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Paramètres, résultat et tous les scénarios](FR-API-UO-FillInfoWindow)

```csharp
UO.FillInfoWindow("Status ready");
```
