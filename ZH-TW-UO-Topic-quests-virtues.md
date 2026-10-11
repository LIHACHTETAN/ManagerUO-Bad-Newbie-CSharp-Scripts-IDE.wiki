[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# 任務與美德

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

一般客戶對任務和美德的要求。伺服器任務 Age of Power 在 Wiki 的單獨部分中進行了描述。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| QuestRequest | [UO.QuestRequest](ZH-TW-API-UO-QuestRequest) |
| Quest Arrow | [UO.GetQuestArrow](ZH-TW-API-UO-GetQuestArrow) |
| Virtues Gump | [UO.ReqVirtuesGump](ZH-TW-API-UO-ReqVirtuesGump) |
| UseVirtue | [UO.UseVirtue](ZH-TW-API-UO-UseVirtue) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 任務/美德

[UO.QuestRequest](ZH-TW-API-UO-QuestRequest) · [UO.GetQuestArrow](ZH-TW-API-UO-GetQuestArrow) · [UO.ReqVirtuesGump](ZH-TW-API-UO-ReqVirtuesGump) · [UO.UseVirtue](ZH-TW-API-UO-UseVirtue)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetQuestArrow

[參數、結果及所有場景](ZH-TW-API-UO-GetQuestArrow)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[參數、結果及所有場景](ZH-TW-API-UO-UseVirtue)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```
