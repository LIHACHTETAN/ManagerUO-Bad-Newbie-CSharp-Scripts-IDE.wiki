[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# マルチ＆ハウス

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

世界の複合オブジェクト: 家やその他のマルチ、それらの部分と地図上の位置。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| GetMultis | [UO.GetMultis](JA-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](JA-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](JA-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](JA-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### マルチ/ハウス

[UO.GetMultis](JA-API-UO-GetMultis) · [UO.GetMultiAllParts](JA-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](JA-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](JA-API-UO-IsHouse)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetMultis

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetMultiAllParts)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
