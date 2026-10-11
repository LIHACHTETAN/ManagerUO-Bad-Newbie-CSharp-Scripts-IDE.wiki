[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# 診断とイントロスペクション

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

オブジェクト、タイル、ガンプの検査、名前、パラメータ、署名のチェック API。署名の存在は、現在の状態でゲームアクションの可能性を確認するものではありません。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Help | [UO.Help](JA-API-UO-Help) |
| Dump | [UO.Dump](JA-API-UO-Dump) |
| Info | [UO.Info](JA-API-UO-Info) |
| InfoTile | [UO.InfoTile](JA-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](JA-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](JA-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](JA-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](JA-API-UO-ApiParameterExists) |
| Version | [UO.Version](JA-API-UO-Version) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 検査

[UO.Help](JA-API-UO-Help) · [UO.Dump](JA-API-UO-Dump) · [UO.Info](JA-API-UO-Info) · [UO.InfoColor](JA-API-UO-InfoColor) · [UO.GetInfo](JA-API-UO-GetInfo) · [UO.ExtendedInfo](JA-API-UO-ExtendedInfo) · [UO.InfoTile](JA-API-UO-InfoTile) · [UO.InfoGump](JA-API-UO-InfoGump) · [UO.InfoGumps](JA-API-UO-InfoGumps) · [UO.ApiNameExists](JA-API-UO-ApiNameExists) · [UO.ApiParameterExists](JA-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](JA-API-UO-ApiSignatureExists) · [UO.Version](JA-API-UO-Version) · [UO.ClientInfo](JA-API-UO-ClientInfo)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.InfoGump

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
