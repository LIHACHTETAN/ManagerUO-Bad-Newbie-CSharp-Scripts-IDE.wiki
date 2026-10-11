[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# クエストと美徳

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

一般的なクライアントのクエストと美徳のリクエスト。 Age of Power サーバーのミッションについては、Wiki の別のセクションで説明されています。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| QuestRequest | [UO.QuestRequest](JA-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](JA-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](JA-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](JA-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### クエスト / 美徳

[UO.QuestRequest](JA-API-UO-QuestRequest) · [UO.GetQuestArrow](JA-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](JA-API-UO-ReqVirtuesGump) · [UO.UseVirtue](JA-API-UO-UseVirtue)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetQuestArrow

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
