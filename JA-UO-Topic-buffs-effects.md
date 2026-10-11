[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# バフと効果

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

効果とステータス確認パネル。ステータスチェックが否定的であっても、考えられるすべての影響が存在しないことを意味するわけではありません。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](JA-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](JA-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](JA-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](JA-API-UO-Frozen) |
| Flying | [UO.Flying](JA-API-UO-Flying) |
|抵抗 | [UO.GetResist](JA-API-UO-GetResist) · [UO.GetPhysicalResist](JA-API-UO-GetPhysicalResist) · [UO.GetFireResist](JA-API-UO-GetFireResist) · [UO.GetColdResist](JA-API-UO-GetColdResist) · [UO.GetPoisonResist](JA-API-UO-GetPoisonResist) · [UO.GetEnergyResist](JA-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### バフバー

[UO.GetBuffBarInfo](JA-API-UO-GetBuffBarInfo)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.GetBuffBarInfo

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-Paralyzed)

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
