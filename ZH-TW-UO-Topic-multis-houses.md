[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# 多用途和獨立屋

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

世界的複合物體：房屋和其他多物體，它們的部分和在地圖上的位置。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| GetMultis | [UO.GetMultis](ZH-TW-API-UO-GetMultis) |
| Multi Parts | [UO.GetMultiAllParts](ZH-TW-API-UO-GetMultiAllParts) |
| Parts at Position | [UO.GetMultiPartsAtPosition](ZH-TW-API-UO-GetMultiPartsAtPosition) |
| IsHouse | [UO.IsHouse](ZH-TW-API-UO-IsHouse) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 多用途/房屋

[UO.GetMultis](ZH-TW-API-UO-GetMultis) · [UO.GetMultiAllParts](ZH-TW-API-UO-GetMultiAllParts) · [UO.GetMultiPartsAtPosition](ZH-TW-API-UO-GetMultiPartsAtPosition) · [UO.IsHouse](ZH-TW-API-UO-IsHouse)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetMultis

[參數、結果及所有場景](ZH-TW-API-UO-GetMultis)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[參數、結果及所有場景](ZH-TW-API-UO-GetMultiAllParts)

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
