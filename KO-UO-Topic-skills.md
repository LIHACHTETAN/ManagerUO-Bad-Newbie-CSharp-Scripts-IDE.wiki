[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# 기술

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

스킬 적용, 값 읽기 및 스킬 잠금 관리. 스킬의 이름과 작업의 가용성은 클라이언트/서버에서 지원하는 데이터에 따라 다릅니다.

## 기술: 정확한 이름과 숫자

[전체 카탈로그 및 예시 열기](KO-Skill-Catalog)

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| UseSkill | [UO.UseSkill](KO-API-UO-UseSkill) |
| Skill Value | [UO.GetSkillValue](KO-API-UO-GetSkillValue) · [UO.SkillVal](KO-API-UO-SkillVal) |
| Skill Current Value | [UO.GetSkillCurrentValue](KO-API-UO-GetSkillCurrentValue) |
| Skill Cap | [UO.GetSkillCap](KO-API-UO-GetSkillCap) |
| Skill Locks | [UO.GetSkillLockState](KO-API-UO-GetSkillLockState) · [UO.SetSkillLockState](KO-API-UO-SetSkillLockState) |
| Tracking | [UO.Track](KO-API-UO-Track) |
| Snooping | [UO.Snoop](KO-API-UO-Snoop) |
| Stealth | [UO.StealthCnt](KO-API-UO-StealthCnt) · [UO.UseSkill](KO-API-UO-UseSkill) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 기술

[UO.UseSkill](KO-API-UO-UseSkill) · [UO.GetSkillCap](KO-API-UO-GetSkillCap) · [UO.GetSkillCurrentValue](KO-API-UO-GetSkillCurrentValue) · [UO.GetSkillValue](KO-API-UO-GetSkillValue) · [UO.GetSkillLockState](KO-API-UO-GetSkillLockState) · [UO.SetSkillLockState](KO-API-UO-SetSkillLockState) · [UO.SkillLockState](KO-API-UO-SkillLockState) · [UO.SkillVal](KO-API-UO-SkillVal) · [UO.Track](KO-API-UO-Track) · [UO.Snoop](KO-API-UO-Snoop) · [UO.StealthCnt](KO-API-UO-StealthCnt) · [UO.TicksSkill](KO-API-UO-TicksSkill)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.UseSkill

[매개변수, 결과 및 모든 시나리오](KO-API-UO-UseSkill)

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

[매개변수, 결과 및 모든 시나리오](KO-API-UO-GetSkillValue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```
