[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnostics & Introspection

[Home](EN-Home) · [C#](EN-CSharp-Language-Manual) · [IDE](EN-CSharp-IDE) · [UO API](EN-UO-API-by-Topic) · [A–Z](EN-Runtime-API-Alphabetical-Index) · [Examples](EN-Examples-and-Recipes) · [Languages](EN-Languages)

Inspection of objects, tiles and gumps, checking names, parameters and signatures API. The presence of a signature does not confirm the possibility of a game action in the current state.

## Sections

| Topic | Commands and explanations |
| --- | --- |
| Help | [UO.Help](EN-API-UO-Help) |
| Dump | [UO.Dump](EN-API-UO-Dump) |
| Info | [UO.Info](EN-API-UO-Info) |
| InfoTile | [UO.InfoTile](EN-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](EN-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](EN-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](EN-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](EN-API-UO-ApiParameterExists) |
| Version | [UO.Version](EN-API-UO-Version) |

<a id="все-команды-темы"></a>
## All theme commands

### Inspection

[UO.Help](EN-API-UO-Help) · [UO.Dump](EN-API-UO-Dump) · [UO.Info](EN-API-UO-Info) · [UO.InfoColor](EN-API-UO-InfoColor) · [UO.GetInfo](EN-API-UO-GetInfo) · [UO.ExtendedInfo](EN-API-UO-ExtendedInfo) · [UO.InfoTile](EN-API-UO-InfoTile) · [UO.InfoGump](EN-API-UO-InfoGump) · [UO.InfoGumps](EN-API-UO-InfoGumps) · [UO.ApiNameExists](EN-API-UO-ApiNameExists) · [UO.ApiParameterExists](EN-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](EN-API-UO-ApiSignatureExists) · [UO.Version](EN-API-UO-Version) · [UO.ClientInfo](EN-API-UO-ClientInfo)

## Examples on the topic

Each command card has several independent scenarios: direct code, functions and classes. Below are selected short scenarios; restrictions and full analysis are in the cards.

### UO.InfoGump

[Parameters, result and all scenarios](EN-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Parameters, result and all scenarios](EN-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
