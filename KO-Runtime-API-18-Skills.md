[Українська](Runtime-API-18-Skills) · [Русский](RU-Runtime-API-18-Skills) · [English](EN-Runtime-API-18-Skills) · [Deutsch](DE-Runtime-API-18-Skills) · [Français](FR-Runtime-API-18-Skills) · [Italiano](IT-Runtime-API-18-Skills) · [Español](ES-Runtime-API-18-Skills) · [繁體中文](ZH-TW-Runtime-API-18-Skills) · [日本語](JA-Runtime-API-18-Skills) · [한국어](KO-Runtime-API-18-Skills)

# 런타임 API - 기술

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-getskillcap"></a>
### [UO.GetSkillCap](KO-UO-Topic-skills#uo-getskillcap)

[스킬](KO-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillcurrentvalue"></a>
### [UO.GetSkillCurrentValue](KO-UO-Topic-skills#uo-getskillcurrentvalue)

[스킬](KO-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskilllockstate"></a>
### [UO.GetSkillLockState](KO-UO-Topic-skills#uo-getskilllockstate)

[스킬](KO-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getskillvalue"></a>
### [UO.GetSkillValue](KO-UO-Topic-skills#uo-getskillvalue)

[스킬](KO-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setskilllockstate"></a>
### [UO.SetSkillLockState](KO-UO-Topic-skills#uo-setskilllockstate)

[스킬](KO-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skilllockstate"></a>
### [UO.SkillLockState](KO-UO-Topic-skills#uo-skilllockstate)

[스킬](KO-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-skillval"></a>
### [UO.SkillVal](KO-UO-Topic-skills#uo-skillval)

[스킬](KO-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksskill"></a>
### [UO.TicksSkill](KO-UO-Topic-skills#uo-ticksskill)

[스킬](KO-UO-Topic-skills)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-useskill"></a>
### [UO.UseSkill](KO-UO-Topic-skills#uo-useskill)

[스킬](KO-UO-Topic-skills)

주문/스킬 사용 요청을 보냅니다. 인수가 하나인 문자열 형식은 클라이언트가 요청을 수락하면 1를 반환하고, 이름을 알 수 없거나 거부하면 0를 반환합니다. 이는 서버에 대한 성공적인 효과를 확인하는 것이 아닙니다. 대상이 있는 양식은 먼저 대상을 대기열에 넣은 다음 작업을 전달합니다. target=0/-1 필터를 사용하여 문자를 검색하는 압축 형식; 명시적 serial가 직접 사용됩니다. 마지막 플래그 UO.Wait/waitTarget는 대상 대기열이 최대 1000 ms까지 소비될 때까지 기다리는 것을 활성화합니다. 시간 초과가 발생하면 0가 반환되고 대기열이 지워집니다. 플래그는 밀리초 단위의 기간이 아닙니다.
