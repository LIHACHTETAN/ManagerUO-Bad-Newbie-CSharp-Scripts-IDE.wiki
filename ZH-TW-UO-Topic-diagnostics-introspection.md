[Українська](UO-Topic-diagnostics-introspection) · [Русский](RU-UO-Topic-diagnostics-introspection) · [English](EN-UO-Topic-diagnostics-introspection) · [Deutsch](DE-UO-Topic-diagnostics-introspection) · [Français](FR-UO-Topic-diagnostics-introspection) · [Italiano](IT-UO-Topic-diagnostics-introspection) · [Español](ES-UO-Topic-diagnostics-introspection) · [繁體中文](ZH-TW-UO-Topic-diagnostics-introspection) · [日本語](JA-UO-Topic-diagnostics-introspection) · [한국어](KO-UO-Topic-diagnostics-introspection)

# 診斷與自省

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

檢查物體、磁磚和橡膠，檢查名稱、參數和簽名API。簽名的存在並不確認在目前狀態下遊戲動作的可能性。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Help | [UO.Help](ZH-TW-API-UO-Help) |
| Dump | [UO.Dump](ZH-TW-API-UO-Dump) |
| Info | [UO.Info](ZH-TW-API-UO-Info) |
| InfoTile | [UO.InfoTile](ZH-TW-API-UO-InfoTile) |
| InfoGump | [UO.InfoGump](ZH-TW-API-UO-InfoGump) |
| API Name Exists | [UO.ApiNameExists](ZH-TW-API-UO-ApiNameExists) |
| API Signature Exists | [UO.ApiSignatureExists](ZH-TW-API-UO-ApiSignatureExists) |
| API Parameter Exists | [UO.ApiParameterExists](ZH-TW-API-UO-ApiParameterExists) |
| Version | [UO.Version](ZH-TW-API-UO-Version) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 檢查

[UO.Help](ZH-TW-API-UO-Help) · [UO.Dump](ZH-TW-API-UO-Dump) · [UO.Info](ZH-TW-API-UO-Info) · [UO.InfoColor](ZH-TW-API-UO-InfoColor) · [UO.GetInfo](ZH-TW-API-UO-GetInfo) · [UO.ExtendedInfo](ZH-TW-API-UO-ExtendedInfo) · [UO.InfoTile](ZH-TW-API-UO-InfoTile) · [UO.InfoGump](ZH-TW-API-UO-InfoGump) · [UO.InfoGumps](ZH-TW-API-UO-InfoGumps) · [UO.ApiNameExists](ZH-TW-API-UO-ApiNameExists) · [UO.ApiParameterExists](ZH-TW-API-UO-ApiParameterExists) · [UO.ApiSignatureExists](ZH-TW-API-UO-ApiSignatureExists) · [UO.Version](ZH-TW-API-UO-Version) · [UO.ClientInfo](ZH-TW-API-UO-ClientInfo)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.InfoGump

[參數、結果及所有場景](ZH-TW-API-UO-InfoGump)

```csharp
UO.InfoGump();
```

### UO.ApiNameExists

[參數、結果及所有場景](ZH-TW-API-UO-ApiNameExists)

```csharp
return UO.ApiNameExists("UO.GetType");
```
