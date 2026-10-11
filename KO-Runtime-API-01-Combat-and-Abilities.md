[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# 런타임 API - 전투 및 능력

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-attack"></a>
### [UO.Attack](KO-UO-Topic-combat#uo-attack)

[전투](KO-UO-Topic-combat)

지정된 ObjID를 가진 휴대폰을 공격합니다.

<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](KO-UO-Topic-combat#uo-attacknearest)

[전투](KO-UO-Topic-combat)

악명과 추가 필터 거리, body, maxZ, 가장 가까운, 색상, classMask, aliveOnly, visibleOnly로 캐릭터를 선택한 후 공격 요청을 보냅니다. classMask는 장착된 장비와 우선순위에 대한 사용자 정의 규칙을 선택합니다. 규칙은 UO.SetClassMask를 통해 생성됩니다. 0이 아닌 반환 값 - 선택됨 serial; 0 - 적합한 대상이 없습니다. 1~9 인수를 지원합니다.

<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](KO-UO-Topic-combat#uo-iswarmode)

[전투](KO-UO-Topic-combat)

true, 선택한 캐릭터나 생물이 전투 모드에 있는 경우; 그렇지 않으면 false.

<a id="api-uo-lastattack"></a>
### [UO.LastAttack](KO-UO-Topic-combat#uo-lastattack)

[전투](KO-UO-Topic-combat)

캐릭터가 마지막으로 공격한 모바일의 일련번호(ID)를 반환합니다.

<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](KO-UO-Topic-combat#uo-setwarmode)

[전투](KO-UO-Topic-combat)

캐릭터의 전쟁 모드(전투 자세)를 활성화하거나 비활성화합니다.

<a id="api-uo-warmode"></a>
### [UO.WarMode](KO-UO-Topic-combat#uo-warmode)

[전투](KO-UO-Topic-combat)

1를 켜고, 0을 끄거나, 반전 전투 모드를 전환합니다.

<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](KO-UO-Topic-combat#uo-wartargetid)

[전투](KO-UO-Topic-combat)

현재 전투대상(현재 공격받고 있는 모바일)의 serial(ID)를 반환합니다.
