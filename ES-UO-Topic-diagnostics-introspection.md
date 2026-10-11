[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# Diagnóstico e introspección

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Inspección de objetos, tejas y gumps, comprobando nombres, parámetros y firmas API. La presencia de una firma no confirma la posibilidad de una acción del juego en el estado actual.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Help | [UO.Help](ES-API-UO-Help) |
| Dump | [UO.Dump](ES-API-UO-Dump) |
| Info | [UO.Info](ES-API-UO-Info) |
| InfoTile | [UO.InfoTile](ES-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](ES-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](ES-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](ES-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](ES-API-UO-ApiParameterExists) |
| Version | [UO.Version](ES-API-UO-Version) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Inspección

[UO.Help](ES-API-UO-Help) · [UO.Dump](ES-API-UO-Dump) · [UO.Info](ES-API-UO-Info) · [UO.InfoColor](ES-API-UO-InfoColor) · [UO.GetInfo](ES-API-UO-GetInfo) · [UO.ExtendedInfo](ES-API-UO-ExtendedInfo) · [UO.InfoTile](ES-API-UO-InfoTile) · [UO.InfoGump](ES-API-UO-InfoGump) · [UO.InfoGumps](ES-API-UO-InfoGumps) · [UO.ApiNameExists](ES-API-UO-ApiNameExists) · [UO.ApiParameterExists](ES-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](ES-API-UO-ApiSignatureExists) · [UO.Version](ES-API-UO-Version) · [UO.ClientInfo](ES-API-UO-ClientInfo)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.InfoGump

[Parámetros, resultado y todos los escenarios](ES-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[Parámetros, resultado y todos los escenarios](ES-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
