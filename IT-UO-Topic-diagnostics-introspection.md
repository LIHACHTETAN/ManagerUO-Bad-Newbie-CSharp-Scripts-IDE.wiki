[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnostica e introspezione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Ispezione di oggetti, piastrelle e gump, controllo di nomi, parametri e firme API. La presenza di una firma non conferma la possibilità di un'azione di gioco nello stato attuale.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Help | [UO.Help](IT-API-UO-Help) |
| Dump | [UO.Dump](IT-API-UO-Dump) |
| Info | [UO.Info](IT-API-UO-Info) |
| InfoTile | [UO.InfoTile](IT-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](IT-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](IT-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](IT-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](IT-API-UO-ApiParameterExists) |
| Version | [UO.Version](IT-API-UO-Version) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Ispezione

[UO.Help](IT-API-UO-Help) · [UO.Dump](IT-API-UO-Dump) · [UO.Info](IT-API-UO-Info) · [UO.InfoColor](IT-API-UO-InfoColor) · [UO.GetInfo](IT-API-UO-GetInfo) · [UO.ExtendedInfo](IT-API-UO-ExtendedInfo) · [UO.InfoTile](IT-API-UO-InfoTile) · [UO.InfoGump](IT-API-UO-InfoGump) · [UO.InfoGumps](IT-API-UO-InfoGumps) · [UO.ApiNameExists](IT-API-UO-ApiNameExists) · [UO.ApiParameterExists](IT-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](IT-API-UO-ApiSignatureExists) · [UO.Version](IT-API-UO-Version) · [UO.ClientInfo](IT-API-UO-ClientInfo)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.InfoGump

[Parametri, risultato e tutti gli scenari](IT-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Parametri, risultato e tutti gli scenari](IT-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
