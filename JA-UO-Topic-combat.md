[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# 戦闘

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

攻撃、戦闘モード、武器の能力、包帯の回復。クライアントのリクエストとサーバーが実行するアクションは異なります。

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| Attack | [UO.Attack](JA-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](JA-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](JA-API-UO-LastAttack) |
| WarMode | [UO.WarMode](JA-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](JA-API-UO-WarTargetID) |
|武器の能力 | [UO.GetWeaponAbilities](JA-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](JA-API-UO-GetAbilityID) ​​· [UO.GetAbilityName](JA-API-UO-GetAbilityName) · [UO.GetActiveAbility](JA-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](JA-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](JA-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](JA-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](JA-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### Attack

[UO.Attack](JA-API-UO-Attack) · [UO.AttackNearest](JA-API-UO-AttackNearest) · [UO.LastAttack](JA-API-UO-LastAttack) · [UO.WarMode](JA-API-UO-WarMode) · [UO.IsWarMode](JA-API-UO-IsWarMode) · [UO.SetWarMode](JA-API-UO-SetWarMode) · [UO.WarTargetID](JA-API-UO-WarTargetID)

### 武器の能力

[UO.GetWeaponAbilities](JA-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](JA-API-UO-GetAbilityID) · [UO.GetAbilityName](JA-API-UO-GetAbilityName) · [UO.GetActiveAbility](JA-API-UO-GetActiveAbility) · [UO.UseAbility](JA-API-UO-UseAbility) · [UO.UsePrimaryAbility](JA-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](JA-API-UO-UseSecondaryAbility) · [UO.Specmove](JA-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](JA-API-UO-BandageSelf)

## カスタム機器クラス

[UO.SetClassMask](JA-API-UO-SetClassMask) · [UO.ClearClassMask](JA-API-UO-ClearClassMask) · [UO.AttackNearest](JA-API-UO-AttackNearest)

グループの名前と着用アイテムの種類はスクリプトによって指定されます。 `|` までの名前の順序で優先順位を指定します。

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.Attack

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-Attack)

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetWeaponAbilities

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
