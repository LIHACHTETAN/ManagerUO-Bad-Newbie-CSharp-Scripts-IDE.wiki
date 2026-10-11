[Українська](UO-Topic-combat) · [Русский](RU-UO-Topic-combat) · [English](EN-UO-Topic-combat) · [Deutsch](DE-UO-Topic-combat) · [Français](FR-UO-Topic-combat) · [Italiano](IT-UO-Topic-combat) · [Español](ES-UO-Topic-combat) · [繁體中文](ZH-TW-UO-Topic-combat) · [日本語](JA-UO-Topic-combat) · [한국어](KO-UO-Topic-combat)

# 戰鬥

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

攻擊、戰鬥模式、武器能力和繃帶治療。客戶端的請求和伺服器採取的操作是不同的。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Attack | [UO.Attack](ZH-TW-API-UO-Attack) |
| AttackNearest | [UO.AttackNearest](ZH-TW-API-UO-AttackNearest) |
| LastAttack | [UO.LastAttack](ZH-TW-API-UO-LastAttack) |
| WarMode | [UO.WarMode](ZH-TW-API-UO-WarMode) |
| WarTarget | [UO.WarTargetID](ZH-TW-API-UO-WarTargetID) |
| 武器能力 | [UO.GetWeaponAbilities](ZH-TW-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](ZH-TW-API-UO-GetAbilityID) · [UO.GetAbilityName](ZH-TW-API-UO-GetAbilityName) · [UO.GetActiveAbility](ZH-TW-API-UO-GetActiveAbility) |
| Primary Ability | [UO.UsePrimaryAbility](ZH-TW-API-UO-UsePrimaryAbility) |
| Secondary Ability | [UO.UseSecondaryAbility](ZH-TW-API-UO-UseSecondaryAbility) |
| Special Moves | [UO.Specmove](ZH-TW-API-UO-Specmove) |
| BandageSelf | [UO.BandageSelf](ZH-TW-API-UO-BandageSelf) |

<a id="все-команды-темы"></a>
## 所有主題命令

### Attack

[UO.Attack](ZH-TW-API-UO-Attack) · [UO.AttackNearest](ZH-TW-API-UO-AttackNearest) · [UO.LastAttack](ZH-TW-API-UO-LastAttack) · [UO.WarMode](ZH-TW-API-UO-WarMode) · [UO.IsWarMode](ZH-TW-API-UO-IsWarMode) · [UO.SetWarMode](ZH-TW-API-UO-SetWarMode) · [UO.WarTargetID](ZH-TW-API-UO-WarTargetID)

### 武器能力

[UO.GetWeaponAbilities](ZH-TW-API-UO-GetWeaponAbilities) · [UO.GetAbilityID](ZH-TW-API-UO-GetAbilityID) · [UO.GetAbilityName](ZH-TW-API-UO-GetAbilityName) · [UO.GetActiveAbility](ZH-TW-API-UO-GetActiveAbility) · [UO.UseAbility](ZH-TW-API-UO-UseAbility) · [UO.UsePrimaryAbility](ZH-TW-API-UO-UsePrimaryAbility) · [UO.UseSecondaryAbility](ZH-TW-API-UO-UseSecondaryAbility) · [UO.Specmove](ZH-TW-API-UO-Specmove)

### BandageSelf

[UO.BandageSelf](ZH-TW-API-UO-BandageSelf)

## 自訂設備類別

[UO.SetClassMask](ZH-TW-API-UO-SetClassMask) · [UO.ClearClassMask](ZH-TW-API-UO-ClearClassMask) · [UO.AttackNearest](ZH-TW-API-UO-AttackNearest)

團體名稱和穿戴物品類型由腳本指定；名稱順序透過`|`指定優先順序。

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.Attack

[參數、結果及所有場景](ZH-TW-API-UO-Attack)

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

[參數、結果及所有場景](ZH-TW-API-UO-GetWeaponAbilities)

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```
