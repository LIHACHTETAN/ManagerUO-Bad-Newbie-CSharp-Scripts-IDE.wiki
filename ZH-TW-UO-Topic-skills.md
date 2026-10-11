[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# 技能

[家](ZH-TW-Home) · [C#](ZH-TW-CSharp-Language-Manual) · [IDE](ZH-TW-CSharp-IDE) · [UO API](ZH-TW-UO-API-by-Topic) · [A–Z](ZH-TW-Runtime-API-Alphabetical-Index) · [範例](ZH-TW-Examples-and-Recipes) · [Languages](ZH-TW-Languages)

應用技能、讀取數值和管理技能鎖。技能的名稱和操作的可用性取決於客戶端/伺服器支援的資料。

## 技能：準確的名稱和數字

[開啟完整目錄和範例](ZH-TW-Skill-Catalog)

## 部分

|主題 |命令與解釋 |
| --- | --- |
| UseSkill | [UO.UseSkill](ZH-TW-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](ZH-TW-API-UO-GetSkillValue) · [UO.SkillVal](ZH-TW-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](ZH-TW-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](ZH-TW-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](ZH-TW-API-UO-GetSkillLockState) · [UO.SetSkillLockState](ZH-TW-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](ZH-TW-API-UO-Track) |
| Snooping | [UO.Snoop](ZH-TW-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](ZH-TW-API-UO-StealthCnt) · [UO.UseSkill](ZH-TW-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## 所有主題命令

### 技能

[UO.UseSkill](ZH-TW-API-UO-UseSkill) · [UO.GetSkillCap](ZH-TW-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](ZH-TW-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](ZH-TW-API-UO-GetSkillValue) · [UO.GetSkillLockState](ZH-TW-API-UO-GetSkillLockState) · [UO.SetSkillLockState](ZH-TW-API-UO-SetSkillLockState) · [UO.SkillLockState](ZH-TW-API-UO-SkillLockState) · [UO.SkillVal](ZH-TW-API-UO-SkillVal) · [UO.Track](ZH-TW-API-UO-Track) · [UO.Snoop](ZH-TW-API-UO-Snoop) · [UO.StealthCnt](ZH-TW-API-UO-StealthCnt) · [UO.TicksSkill](ZH-TW-API-UO-TicksSkill)

## 關於該主題的範例

每個命令卡都有幾個獨立的場景：直接程式碼、函數和類別。以下是精選的簡短場景；限制和全面分析是有可能的。

### UO.UseSkill

[參數、結果及所有場景](ZH-TW-API-UO-UseSkill)

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetSkillValue

[參數、結果及所有場景](ZH-TW-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
