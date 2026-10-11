[Українська](UO-Topic-conversion-compatibility) · [Русский](RU-UO-Topic-conversion-compatibility) · [English](EN-UO-Topic-conversion-compatibility) · [Deutsch](DE-UO-Topic-conversion-compatibility) · [Français](FR-UO-Topic-conversion-compatibility) · [Italiano](IT-UO-Topic-conversion-compatibility) · [Español](ES-UO-Topic-conversion-compatibility) · [繁體中文](ZH-TW-UO-Topic-conversion-compatibility) · [日本語](JA-UO-Topic-conversion-compatibility) · [한국어](KO-UO-Topic-conversion-compatibility)

# 変換と互換性

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

数値、serial、および従来のスクリプト形式を変換します。互換性のある名前には制限または明示的に禁止された操作がある場合があります。これはカードに示されています。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Hex / int | [UO.Hex2Int](JA-API-UO-Hex2Int) · [UO.Int2Hex](JA-API-UO-Int2Hex) |
| EUO ↔ Injection | [UO.EUO2ID](JA-API-UO-EUO2ID) · [UO.EUO2Type](JA-API-UO-EUO2Type) · [UO.EUO2Inj](JA-API-UO-EUO2Inj) · [UO.Inj2EUO](JA-API-UO-Inj2EUO) |
| EasyUO | [UO.GetEasyUO](JA-API-UO-GetEasyUO) · [UO.SetEasyUO](JA-API-UO-SetEasyUO) |
|型変換 | [C#と標準ライブラリ](JA-CSharp-Language-Manual) [C#と標準ライブラリ](JA-CSharp-Language-Manual) [C#と標準ライブラリ](JA-CSharp-Language-Manual) [C#と標準ライブラリ](JA-CSharp-Language-Manual) [C#と標準ライブラリ](JA-CSharp-Language-Manual) · [C# and standard library](JA-CSharp-Language-Manual) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 変換

[UO.Hex2Int](JA-API-UO-Hex2Int) · [UO.Int2Hex](JA-API-UO-Int2Hex) · [UO.ScanInt](JA-API-UO-ScanInt) · [UO.EUO2ID](JA-API-UO-EUO2ID) · [UO.EUO2Inj](JA-API-UO-EUO2Inj) · [UO.EUO2Type](JA-API-UO-EUO2Type) · [UO.Inj2EUO](JA-API-UO-Inj2EUO)

### 互換性の制限

[UO.BoxHack](JA-API-UO-BoxHack) · [UO.ShutdownWindows](JA-API-UO-ShutdownWindows)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.Int2Hex

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-Int2Hex)

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### UO.EUO2ID

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-EUO2ID)

```csharp
var value = UO.EUO2ID("B");
UO.Print(Convert.ToString(value));
```
