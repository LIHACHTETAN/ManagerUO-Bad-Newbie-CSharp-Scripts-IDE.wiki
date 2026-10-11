[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# スキル

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

スキルの適用、値の読み取り、スキルロックの管理。スキルの名前とアクションの可用性は、クライアント/サーバーがサポートするデータによって異なります。

## スキル: 正確な名前と番号

[完全なカタログとサンプルを開く](JA-Skill-Catalog)

## セクション

|トピック |コマンドと説明 |
| --- | --- |
| UseSkill | [UO.UseSkill](JA-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](JA-API-UO-GetSkillValue) · [UO.SkillVal](JA-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](JA-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](JA-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](JA-API-UO-GetSkillLockState) · [UO.SetSkillLockState](JA-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](JA-API-UO-Track) |
| Snooping | [UO.Snoop](JA-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](JA-API-UO-StealthCnt) · [UO.UseSkill](JA-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## すべてのテーマコマンド

### スキル

[UO.UseSkill](JA-API-UO-UseSkill) · [UO.GetSkillCap](JA-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](JA-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](JA-API-UO-GetSkillValue) · [UO.GetSkillLockState](JA-API-UO-GetSkillLockState) · [UO.SetSkillLockState](JA-API-UO-SetSkillLockState) · [UO.SkillLockState](JA-API-UO-SkillLockState) · [UO.SkillVal](JA-API-UO-SkillVal) · [UO.Track](JA-API-UO-Track) · [UO.Snoop](JA-API-UO-Snoop) · [UO.StealthCnt](JA-API-UO-StealthCnt) · [UO.TicksSkill](JA-API-UO-TicksSkill)

## このトピックに関する例

各コマンド カードには、直接コード、関数、クラスなどのいくつかの独立したシナリオがあります。以下は厳選された短いシナリオです。制限と完全な分析がカードに含まれています。

### UO.UseSkill

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-UseSkill)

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

[パラメータ、結果、およびすべてのシナリオ](JA-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
