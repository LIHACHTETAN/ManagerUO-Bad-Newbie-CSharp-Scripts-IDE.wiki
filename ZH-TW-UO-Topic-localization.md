[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# 本土化

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

檢索在地化的 cliloc 文字和編碼資訊。更改語言時，指令名稱API不會翻譯。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Cliloc | [UO.GetCliloc](ZH-TW-API-UO-GetCliloc) |
| Cliloc by ID | [UO.GetClilocByID](ZH-TW-API-UO-GetClilocByID) |
| Codepage | [UO.GetUserCodepage](ZH-TW-API-UO-GetUserCodepage) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 本土化

[UO.GetCliloc](ZH-TW-API-UO-GetCliloc) · [UO.GetClilocByID](ZH-TW-API-UO-GetClilocByID) · [UO.GetUserCodepage](ZH-TW-API-UO-GetUserCodepage)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetCliloc

[參數、結果及所有場景](ZH-TW-API-UO-GetCliloc)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[參數、結果及所有場景](ZH-TW-API-UO-GetClilocByID)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```
