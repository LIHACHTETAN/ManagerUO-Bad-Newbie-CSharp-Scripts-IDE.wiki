[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnostik und Selbstbeobachtung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Inspektion von Objekten, Fliesen und Gumpen, Überprüfung von Namen, Parametern und Signaturen API. Das Vorhandensein einer Signatur bestätigt nicht die Möglichkeit einer Spielaktion im aktuellen Zustand.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Help | [UO.Help](DE-API-UO-Help) |
| Dump | [UO.Dump](DE-API-UO-Dump) |
| Info | [UO.Info](DE-API-UO-Info) |
| InfoTile | [UO.InfoTile](DE-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](DE-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](DE-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](DE-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](DE-API-UO-ApiParameterExists) |
| Version | [UO.Version](DE-API-UO-Version) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Inspektion

[UO.Help](DE-API-UO-Help) · [UO.Dump](DE-API-UO-Dump) · [UO.Info](DE-API-UO-Info) · [UO.InfoColor](DE-API-UO-InfoColor) · [UO.GetInfo](DE-API-UO-GetInfo) · [UO.ExtendedInfo](DE-API-UO-ExtendedInfo) · [UO.InfoTile](DE-API-UO-InfoTile) · [UO.InfoGump](DE-API-UO-InfoGump) · [UO.InfoGumps](DE-API-UO-InfoGumps) · [UO.ApiNameExists](DE-API-UO-ApiNameExists) · [UO.ApiParameterExists](DE-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](DE-API-UO-ApiSignatureExists) · [UO.Version](DE-API-UO-Version) · [UO.ClientInfo](DE-API-UO-ClientInfo)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.InfoGump

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Parameter, Ergebnis und alle Szenarien](DE-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
