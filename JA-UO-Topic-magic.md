[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# 魔法

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

魔法による呪文、能力、移動。対象を絞ったアクションについては、事前に対象を設定し、適用条件を確認してください。

## 呪文: すべての名前と数字

[完全なカタログとサンプルを開く](JA-Spell-Catalog)

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Cast | [UO.Cast](JA-API-UO-Cast) |
| CastToObject | [UO.CastToObject](JA-API-UO-CastToObject) |
| CastAbility | [UO.CastAbility](JA-API-UO-CastAbility) |
| Active Spell Ability | [UO.IsActiveSpellAbility](JA-API-UO-IsActiveSpellAbility) |
| Spell Timers | [UO.TicksSpell](JA-API-UO-TicksSpell) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### 鋳造

[UO.Cast](JA-API-UO-Cast) · [UO.CastToObject](JA-API-UO-CastToObject) · [UO.CastAbility](JA-API-UO-CastAbility) · [UO.IsActiveSpellAbility](JA-API-UO-IsActiveSpellAbility) · [UO.TicksSpell](JA-API-UO-TicksSpell)

### 旅行

[UO.AddRecall](JA-API-UO-AddRecall) · [UO.AddGate](JA-API-UO-AddGate)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.Cast

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-Cast)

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

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-CastToObject)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```
