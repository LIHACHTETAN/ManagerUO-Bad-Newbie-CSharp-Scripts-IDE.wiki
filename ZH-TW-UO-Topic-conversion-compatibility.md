[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# 轉換與相容性

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

轉換數字、serial 和舊腳本格式。相容名稱可能有限製或明確禁止的操作 - 這在卡上註明。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Hex / int | [UO.Hex2Int](ZH-TW-API-UO-Hex2Int) · [UO.Int2Hex](ZH-TW-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](ZH-TW-API-UO-EUO2ID) · [UO.EUO2Type](ZH-TW-API-UO-EUO2Type) · [UO.EUO2Inj](ZH-TW-API-UO-EUO2Inj) · [UO.Inj2EUO](ZH-TW-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](ZH-TW-API-UO-GetEasyUO) · [UO.SetEasyUO](ZH-TW-API-UO-SetEasyUO) |
| Type Conversion | [C# 和標準庫](ZH-TW-CSharp-Language-Manual) · [C# 和標準庫](ZH-TW-CSharp-Language-Manual) · [C# 和標準庫](ZH-TW-CSharp-Language-Manual) · [C# 和標準庫](ZH-TW-CSharp-Language-Manual) · [C# 和標準庫](ZH-TW-CSharp-Language-Manual) · [C# 和標準庫](ZH-TW-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 轉換

[UO.Hex2Int](ZH-TW-API-UO-Hex2Int) · [UO.Int2Hex](ZH-TW-API-UO-Int2Hex) · [UO.ScanInt](ZH-TW-API-UO-ScanInt) · [UO.EUO2ID](ZH-TW-API-UO-EUO2ID) · [UO.EUO2Inj](ZH-TW-API-UO-EUO2Inj) · [UO.EUO2Type](ZH-TW-API-UO-EUO2Type) · [UO.Inj2EUO](ZH-TW-API-UO-Inj2EUO)

### 相容性限制

[UO.BoxHack](ZH-TW-API-UO-BoxHack) · [UO.ShutdownWindows](ZH-TW-API-UO-ShutdownWindows)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.Int2Hex

[參數、結果及所有場景](ZH-TW-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[參數、結果及所有場景](ZH-TW-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
