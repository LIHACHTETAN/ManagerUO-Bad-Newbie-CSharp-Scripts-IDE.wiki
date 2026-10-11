[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Диагностика и самоанализ

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Осмотр объектов, тайлов и гампов, проверка имён, параметров и сигнатур API. Наличие сигнатуры не подтверждает возможность игрового действия в текущем состоянии.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Help | [UO.Help](RU-API-UO-Help) |
| Dump | [UO.Dump](RU-API-UO-Dump) |
| Info | [UO.Info](RU-API-UO-Info) |
| InfoTile | [UO.InfoTile](RU-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](RU-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](RU-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](RU-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](RU-API-UO-ApiParameterExists) |
| Version | [UO.Version](RU-API-UO-Version) |

<a id="все-команды-темы"></a>
## Все команды темы

### Инспекция

[UO.Help](RU-API-UO-Help) · [UO.Dump](RU-API-UO-Dump) · [UO.Info](RU-API-UO-Info) · [UO.InfoColor](RU-API-UO-InfoColor) · [UO.GetInfo](RU-API-UO-GetInfo) · [UO.ExtendedInfo](RU-API-UO-ExtendedInfo) · [UO.InfoTile](RU-API-UO-InfoTile) · [UO.InfoGump](RU-API-UO-InfoGump) · [UO.InfoGumps](RU-API-UO-InfoGumps) · [UO.ApiNameExists](RU-API-UO-ApiNameExists) · [UO.ApiParameterExists](RU-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](RU-API-UO-ApiSignatureExists) · [UO.Version](RU-API-UO-Version) · [UO.ClientInfo](RU-API-UO-ClientInfo)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.InfoGump

[Параметры, результат и все сценарии](RU-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Параметры, результат и все сценарии](RU-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
