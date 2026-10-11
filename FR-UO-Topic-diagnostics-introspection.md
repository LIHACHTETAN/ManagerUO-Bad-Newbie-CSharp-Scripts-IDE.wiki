[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnostic et introspection

[Accueil](FR-Home) · [C#](FR-CSharp-Language-Manual) · [IDE](FR-CSharp-IDE) · [UO API](FR-UO-API-by-Topic) · [A–Z](FR-Runtime-API-Alphabetical-Index) · [Exemples](FR-Examples-and-Recipes) · [Langues](FR-Languages)

Inspection des objets, tuiles et gommes, vérification des noms, paramètres et signatures API. La présence d'une signature ne confirme pas la possibilité d'une action de jeu dans l'état actuel.

## Sections

| Sujet | Commandes et explications |
| --- | --- |
| Help | [UO.Help](FR-API-UO-Help) |
| Dump | [UO.Dump](FR-API-UO-Dump) |
| Info | [UO.Info](FR-API-UO-Info) |
| InfoTile | [UO.InfoTile](FR-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](FR-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](FR-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](FR-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](FR-API-UO-ApiParameterExists) |
| Version | [UO.Version](FR-API-UO-Version) |

<a id="все-команды-темы"></a>
## Toutes les commandes du thème

### Inspection

[UO.Help](FR-API-UO-Help) · [UO.Dump](FR-API-UO-Dump) · [UO.Info](FR-API-UO-Info) · [UO.InfoColor](FR-API-UO-InfoColor) · [UO.GetInfo](FR-API-UO-GetInfo) · [UO.ExtendedInfo](FR-API-UO-ExtendedInfo) · [UO.InfoTile](FR-API-UO-InfoTile) · [UO.InfoGump](FR-API-UO-InfoGump) · [UO.InfoGumps](FR-API-UO-InfoGumps) · [UO.ApiNameExists](FR-API-UO-ApiNameExists) · [UO.ApiParameterExists](FR-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](FR-API-UO-ApiSignatureExists) · [UO.Version](FR-API-UO-Version) · [UO.ClientInfo](FR-API-UO-ClientInfo)

## Exemples sur le sujet

Chaque carte de commande possède plusieurs scénarios indépendants : code direct, fonctions et classes. Vous trouverez ci-dessous une sélection de courts scénarios ; des restrictions et une analyse complète sont à prévoir.

### UO.InfoGump

[Paramètres, résultat et tous les scénarios](FR-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Paramètres, résultat et tous les scénarios](FR-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
