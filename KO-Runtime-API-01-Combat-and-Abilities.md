[Українська](Runtime-API-01-Combat-and-Abilities) · [Русский](RU-Runtime-API-01-Combat-and-Abilities) · [English](EN-Runtime-API-01-Combat-and-Abilities) · [Deutsch](DE-Runtime-API-01-Combat-and-Abilities) · [Français](FR-Runtime-API-01-Combat-and-Abilities) · [Italiano](IT-Runtime-API-01-Combat-and-Abilities) · [Español](ES-Runtime-API-01-Combat-and-Abilities) · [繁體中文](ZH-TW-Runtime-API-01-Combat-and-Abilities) · [日本語](JA-Runtime-API-01-Combat-and-Abilities) · [한국어](KO-Runtime-API-01-Combat-and-Abilities)

# 런타임 API - 전투 및 능력

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-attack"></a>
### [UO.Attack](KO-UO-Topic-combat#uo-attack)

[전투](KO-UO-Topic-combat)

특정 serial에 공격 요청을 보냅니다. 사용자가 이미 대상을 선택했거나 다른 팀에서 찾은 경우에 적합합니다. 여기서는 의류/거리에 따른 독립적인 검색이 없습니다.


<a id="api-uo-attacknearest"></a>
### [UO.AttackNearest](KO-UO-Topic-combat#uo-attacknearest)

[전투](KO-UO-Topic-combat)

하나의 적합한 전투 대상을 선택하고 이를 공격 처리자에게 전달합니다. 필터는 허용되는 문자를 제한합니다. custom classMask는 장비와 클래스 우선순위를 가장 가까운 클래스 내 선택으로 설정합니다.


<a id="api-uo-iswarmode"></a>
### [UO.IsWarMode](KO-UO-Topic-combat#uo-iswarmode)

[전투](KO-UO-Topic-combat)

전투 자세를 확인합니다 mobile.


<a id="api-uo-lastattack"></a>
### [UO.LastAttack](KO-UO-Topic-combat#uo-lastattack)

[전투](KO-UO-Topic-combat)

마지막 공격 대상의 serial를 읽어옵니다.


<a id="api-uo-setwarmode"></a>
### [UO.SetWarMode](KO-UO-Topic-combat#uo-setwarmode)

[전투](KO-UO-Topic-combat)

캐릭터의 전투 모드 또는 평화 모드를 요청합니다.


<a id="api-uo-warmode"></a>
### [UO.WarMode](KO-UO-Topic-combat#uo-warmode)

[전투](KO-UO-Topic-combat)

캐릭터의 전투 모드를 읽거나 쿼리합니다.


<a id="api-uo-wartargetid"></a>
### [UO.WarTargetID](KO-UO-Topic-combat#uo-wartargetid)

[전투](KO-UO-Topic-combat)

마지막 공격 대상의 serial를 읽어옵니다.
