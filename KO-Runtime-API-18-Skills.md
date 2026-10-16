[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# 런타임 API - 기술

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](KO-UO-Topic-skills#uo-getskillcap)

[스킬](KO-UO-Topic-skills)

서버로부터 받은 스킬 리미트를 읽어옵니다.


<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](KO-UO-Topic-skills#uo-getskillcurrentvalue)

[스킬](KO-UO-Topic-skills)

수식어가 포함된 스킬의 유효 값을 읽습니다.


<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](KO-UO-Topic-skills#uo-getskilllockstate)

[스킬](KO-UO-Topic-skills)

로컬 스킬 체인지 모드를 읽습니다.


<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](KO-UO-Topic-skills#uo-getskillvalue)

[스킬](KO-UO-Topic-skills)

수식어 없이 스킬의 기본 값을 읽습니다.


<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](KO-UO-Topic-skills#uo-setskilllockstate)

[스킬](KO-UO-Topic-skills)

스킬 모드로의 변경을 요청합니다.


<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](KO-UO-Topic-skills#uo-skilllockstate)

[스킬](KO-UO-Topic-skills)

스킬 모드로의 변경을 요청합니다.


<a id="api-uo-skillval"></a>
### [UO.SkillVal](KO-UO-Topic-skills#uo-skillval)

[스킬](KO-UO-Topic-skills)

스킬이나 모드/성장의 레거시 가치를 읽습니다.


<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](KO-UO-Topic-skills#uo-ticksskill)

[스킬](KO-UO-Topic-skills)

저장된 마크 TicksSkill를 읽습니다.


<a id="api-uo-useskill"></a>
### [UO.UseSkill](KO-UO-Topic-skills#uo-useskill)

[스킬](KO-UO-Topic-skills)

서버에 이름으로 스킬을 사용하도록 요청합니다. 정확히 하나의 매개변수: skillName. UO.UseSkill("Hiding")는 자신의 캐릭터를 숨기려고 합니다. 스킬에 타겟이 필요한 경우 게임 조준경으로 선택하거나 별도의 명령 WaitTargetObject로 미리 선택하세요.
