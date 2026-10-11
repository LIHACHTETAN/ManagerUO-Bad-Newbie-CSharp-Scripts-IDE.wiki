[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# 魔法

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

法術、能力和魔法移動。對於有針對性的行動，請提前設定目標並檢查應用條件。

## 拼字：所有名稱和數字

[開啟完整目錄和範例](ZH-TW-Spell-Catalog)

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Cast | [UO.Cast](ZH-TW-API-UO-Cast) |
| CastToObject | [UO.CastToObject](ZH-TW-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](ZH-TW-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](ZH-TW-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](ZH-TW-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 鑄件

[UO.Cast](ZH-TW-API-UO-Cast) · [UO.CastToObject](ZH-TW-API-UO-CastToObject) · [UO.CastAbility](ZH-TW-API-UO-CastAbility) · [UO.IsActiveSpellAbility](ZH-TW-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](ZH-TW-API-UO-TicksSpell)

### 旅行

[UO.AddRecall](ZH-TW-API-UO-AddRecall) · [UO.AddGate](ZH-TW-API-UO-AddGate)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.Cast

[參數、結果及所有場景](ZH-TW-API-UO-Cast)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[參數、結果及所有場景](ZH-TW-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
