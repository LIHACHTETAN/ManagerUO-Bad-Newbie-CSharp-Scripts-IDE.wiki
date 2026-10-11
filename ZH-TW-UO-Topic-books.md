[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# 圖書

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

閱讀和編輯遊戲書籍：標題、頁面和文字。查看卡片的有效頁碼和記錄效果。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Read Page | [UO.BookGetPageText](ZH-TW-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](ZH-TW-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](ZH-TW-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](ZH-TW-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](ZH-TW-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 書頁

[UO.BookGetPageText](ZH-TW-API-UO-BookGetPageText) · [UO.BookSetPageText](ZH-TW-API-UO-BookSetPageText) · [UO.BookSetHeader](ZH-TW-API-UO-BookSetHeader) · [UO.BookSetText](ZH-TW-API-UO-BookSetText) · [UO.BookClearText](ZH-TW-API-UO-BookClearText)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.BookGetPageText

[參數、結果及所有場景](ZH-TW-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[參數、結果及所有場景](ZH-TW-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
