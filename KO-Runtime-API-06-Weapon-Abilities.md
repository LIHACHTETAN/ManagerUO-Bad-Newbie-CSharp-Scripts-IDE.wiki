[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# 런타임 API - 무기 능력

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](KO-UO-Topic-combat#uo-getabilityid)

[전투](KO-UO-Topic-combat)

ID 클라이언트 디렉터리에서 무기 능력 이름이나 숫자 문자열을 확인합니다.


<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](KO-UO-Topic-combat#uo-getabilityname)

[전투](KO-UO-Topic-combat)

ID 디렉토리에서 무기 능력의 이름을 반환합니다.


<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](KO-UO-Topic-combat#uo-getactiveability)

[전투](KO-UO-Topic-combat)

캐릭터가 활성화한 전투 능력의 이름을 읽습니다.


<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](KO-UO-Topic-combat#uo-getweaponabilities)

[전투](KO-UO-Topic-combat)

Bridge는 Player.Abilities를 읽고 ((byte)값 & 0x7F)를 적용하고 양수 ID를 원래 순서대로 저장합니다.


<a id="api-uo-useability"></a>
### [UO.UseAbility](KO-UO-Topic-combat#uo-useability)

[전투](KO-UO-Topic-combat)

현재 무기에 사용할 수 있는 능력을 요청합니다.


<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](KO-UO-Topic-combat#uo-useprimaryability)

[전투](KO-UO-Topic-combat)

무기의 주요 능력을 소환합니다.


<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](KO-UO-Topic-combat#uo-usesecondaryability)

[전투](KO-UO-Topic-combat)

추가 무기 능력을 소환합니다.
