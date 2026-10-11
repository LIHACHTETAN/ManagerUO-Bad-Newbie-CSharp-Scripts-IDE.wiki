[Українська](UO-Topic-buffs-effects) · [Русский](RU-UO-Topic-buffs-effects) · [English](EN-UO-Topic-buffs-effects) · [Deutsch](DE-UO-Topic-buffs-effects) · [Français](FR-UO-Topic-buffs-effects) · [Italiano](IT-UO-Topic-buffs-effects) · [Español](ES-UO-Topic-buffs-effects) · [繁體中文](ZH-TW-UO-Topic-buffs-effects) · [日本語](JA-UO-Topic-buffs-effects) · [한국어](KO-UO-Topic-buffs-effects)

# 增益和效果

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

效果和狀態檢查面板。負面的狀態檢查並不意味著所有可能的影響都不存在。

## 部分

|主題 |命令與解釋 |
| --- | --- |
| Buff Bar | [UO.GetBuffBarInfo](ZH-TW-API-UO-GetBuffBarInfo) |
| Poison | [UO.Poisoned](ZH-TW-API-UO-Poisoned) |
| Paralyze | [UO.Paralyzed](ZH-TW-API-UO-Paralyzed) |
| Frozen | [UO.Frozen](ZH-TW-API-UO-Frozen) |
| Flying | [UO.Flying](ZH-TW-API-UO-Flying) |
| 阻力 | [UO.GetResist](ZH-TW-API-UO-GetResist) · [UO.GetPhysicalResist](ZH-TW-API-UO-GetPhysicalResist) · [UO.GetFireResist](ZH-TW-API-UO-GetFireResist) · [UO.GetColdResist](ZH-TW-API-UO-GetColdResist) · [UO.GetPoisonResist](ZH-TW-API-UO-GetPoisonResist) · [UO.GetEnergyResist](ZH-TW-API-UO-GetEnergyResist) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 增益條

[UO.GetBuffBarInfo](ZH-TW-API-UO-GetBuffBarInfo)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.GetBuffBarInfo

[參數、結果及所有場景](ZH-TW-API-UO-GetBuffBarInfo)

```csharp
var buffs = UO.GetBuffBarInfo();
for (int i = (int)(0); i <= ArrayLength(buffs)-1; i += (int)(1))
{
    UO.Print(buffs[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.Paralyzed

[參數、結果及所有場景](ZH-TW-API-UO-Paralyzed)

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
