[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Діагностика та самоаналіз

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

Огляд об'єктів, тайлів та гампів, перевірка імен, параметрів та сигнатур API. Наявність сигнатури не підтверджує можливість ігрової дії у поточному стані.

## Розділи

| Тема | Команди та пояснення |
| --- | --- |
| Help | [UO.Help](API-UO-Help) |
| Dump | [UO.Dump](API-UO-Dump) |
| Info | [UO.Info](API-UO-Info) |
| InfoTile | [UO.InfoTile](API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](API-UO-ApiParameterExists) |
| Version | [UO.Version](API-UO-Version) |

<a id="все-команды-темы"></a>
## Усі команди теми

### Огляд

[UO.Help](API-UO-Help) · [UO.Dump](API-UO-Dump) · [UO.Info](API-UO-Info) · [UO.InfoColor](API-UO-InfoColor) · [UO.GetInfo](API-UO-GetInfo) · [UO.ExtendedInfo](API-UO-ExtendedInfo) · [UO.InfoTile](API-UO-InfoTile) · [UO.InfoGump](API-UO-InfoGump) · [UO.InfoGumps](API-UO-InfoGumps) · [UO.ApiNameExists](API-UO-ApiNameExists) · [UO.ApiParameterExists](API-UO-ApiParameterExists) · [UO.ApiSignatureExists](API-UO-ApiSignatureExists) · [UO.Version](API-UO-Version) · [UO.ClientInfo](API-UO-ClientInfo)

## Приклади на тему

У кожній картці команди є кілька самостійних сценаріїв: прямий код, функції та класи. Нижче наведено окремі короткі сценарії; обмеження та повний розбір перебувають у картках.

### UO.InfoGump

[Параметри, результат та всі сценарії](API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Параметри, результат та всі сценарії](API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
