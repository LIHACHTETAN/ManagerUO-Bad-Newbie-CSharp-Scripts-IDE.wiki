[Українська](UO-Topic-books) · [Русский](RU-UO-Topic-books) · [English](EN-UO-Topic-books) · [Deutsch](DE-UO-Topic-books) · [Français](FR-UO-Topic-books) · [Italiano](IT-UO-Topic-books) · [Español](ES-UO-Topic-books) · [繁體中文](ZH-TW-UO-Topic-books) · [日本語](JA-UO-Topic-books) · [한국어](KO-UO-Topic-books)

# 本

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

ゲームブックの読み取りと編集: タイトル、ページ、テキスト。有効なページ番号と記録効果については、カードを参照してください。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Read Page | [UO.BookGetPageText](JA-API-UO-BookGetPageText) |
| Set Page | [UO.BookSetPageText](JA-API-UO-BookSetPageText) |
| Set Header | [UO.BookSetHeader](JA-API-UO-BookSetHeader) |
| Set Text | [UO.BookSetText](JA-API-UO-BookSetText) |
| Clear Text | [UO.BookClearText](JA-API-UO-BookClearText) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 本のページ

[UO.BookGetPageText](JA-API-UO-BookGetPageText) · [UO.BookSetPageText](JA-API-UO-BookSetPageText) · [UO.BookSetHeader](JA-API-UO-BookSetHeader) · [UO.BookSetText](JA-API-UO-BookSetText) · [UO.BookClearText](JA-API-UO-BookClearText)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.BookGetPageText

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-BookGetPageText)

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.BookSetPageText

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-BookSetPageText)

```csharp
UO.BookSetPageText(2, "Camp A");
```
