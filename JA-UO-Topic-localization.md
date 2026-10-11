[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# ローカリゼーション

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

ローカライズされた cliloc テキストとエンコード情報を取得します。コマンド名 API は、言語を変更するときに翻訳されません。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Cliloc | [UO.GetCliloc](JA-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](JA-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](JA-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### ローカリゼーション

[UO.GetCliloc](JA-API-UO-GetCliloc) · [UO.GetClilocByID](JA-API-UO-GetClilocByID) · [UO.GetUserCodepage](JA-API-UO-GetUserCodepage)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetCliloc

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
