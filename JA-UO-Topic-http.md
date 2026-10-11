[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

HTTP - クエリと応答の読み取り。ステータスコード、ヘッダー、レスポンスボディは別のデータです。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](JA-API-UO-HTTP_Get) |
| HTTP_Post | [UO.HTTP_Post](JA-API-UO-HTTP_Post) |
| HTTP_Header | [UO.HTTP_Header](JA-API-UO-HTTP_Header) |
| HTTP_Body | [UO.HTTP_Body](JA-API-UO-HTTP_Body) |
|外部メッセージ | [UO.Messenger](JA-API-UO-Messenger) - Telegram、Discord、Viber |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### HTTP リクエスト

[UO.HTTP_Get](JA-API-UO-HTTP_Get) · [UO.HTTP_Post](JA-API-UO-HTTP_Post) · [UO.HTTP_Header](JA-API-UO-HTTP_Header) · [UO.HTTP_Body](JA-API-UO-HTTP_Body)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.HTTP_Get

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-HTTP_Get)

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### UO.HTTP_Body

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-HTTP_Body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```
