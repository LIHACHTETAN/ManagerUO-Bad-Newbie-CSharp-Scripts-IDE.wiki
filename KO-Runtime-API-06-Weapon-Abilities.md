[Українська](Runtime-API-06-Weapon-Abilities) · [Русский](RU-Runtime-API-06-Weapon-Abilities) · [English](EN-Runtime-API-06-Weapon-Abilities) · [Deutsch](DE-Runtime-API-06-Weapon-Abilities) · [Français](FR-Runtime-API-06-Weapon-Abilities) · [Italiano](IT-Runtime-API-06-Weapon-Abilities) · [Español](ES-Runtime-API-06-Weapon-Abilities) · [繁體中文](ZH-TW-Runtime-API-06-Weapon-Abilities) · [日本語](JA-Runtime-API-06-Weapon-Abilities) · [한국어](KO-Runtime-API-06-Weapon-Abilities)

# 런타임 API - 무기 능력

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-getabilityid"></a>
### [UO.GetAbilityID](KO-UO-Topic-combat#uo-getabilityid)

[전투](KO-UO-Topic-combat)

클라이언트 능력 카탈로그를 통해 무기 능력의 이름을 숫자 ID로 확인합니다. 역변환의 경우 GetAbilityName를 사용하세요.

<a id="api-uo-getabilityname"></a>
### [UO.GetAbilityName](KO-UO-Topic-combat#uo-getabilityname)

[전투](KO-UO-Topic-combat)

ID에서 1로 시작하는 무기 능력의 이름을 반환합니다. 알 수 없음 ID은 빈 문자열을 반환합니다.

<a id="api-uo-getactiveability"></a>
### [UO.GetActiveAbility](KO-UO-Topic-combat#uo-getactiveability)

[전투](KO-UO-Topic-combat)

캐릭터의 현재 활성화된 전투 능력의 이름을 문자열로 반환합니다.

<a id="api-uo-getweaponabilities"></a>
### [UO.GetWeaponAbilities](KO-UO-Topic-combat#uo-getweaponabilities)

[전투](KO-UO-Topic-combat)

현재 캐릭터의 긍정적인 ID 무기 능력 배열을 반환합니다. ID에서 활성 능력 플래그가 제거되었습니다. 캐릭터/능력이 없으면 배열은 비어 있습니다.

<a id="api-uo-useability"></a>
### [UO.UseAbility](KO-UO-Topic-combat#uo-useability)

[전투](KO-UO-Topic-combat)

이름이나 숫자 ID로 무기 능력을 활성화합니다. CastAbility은 UseAbility의 별칭입니다. ID가 유효하지 않거나 문자가 없으면 0를 반환합니다. 요청을 수락한다고 해서 서버에서의 적중 성공이 보장되는 것은 아닙니다.

<a id="api-uo-useprimaryability"></a>
### [UO.UsePrimaryAbility](KO-UO-Topic-combat#uo-useprimaryability)

[전투](KO-UO-Topic-combat)

현재 장착하고 있는 무기의 주 무기 능력을 활성화합니다.

<a id="api-uo-usesecondaryability"></a>
### [UO.UseSecondaryAbility](KO-UO-Topic-combat#uo-usesecondaryability)

[전투](KO-UO-Topic-combat)

현재 장착 중인 무기의 보조 무기 능력을 활성화합니다.
