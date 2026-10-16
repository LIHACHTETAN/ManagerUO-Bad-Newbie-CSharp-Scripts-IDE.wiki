[Українська](Runtime-API-11-Casting-Commands) · [Русский](RU-Runtime-API-11-Casting-Commands) · [English](EN-Runtime-API-11-Casting-Commands) · [Deutsch](DE-Runtime-API-11-Casting-Commands) · [Français](FR-Runtime-API-11-Casting-Commands) · [Italiano](IT-Runtime-API-11-Casting-Commands) · [Español](ES-Runtime-API-11-Casting-Commands) · [繁體中文](ZH-TW-Runtime-API-11-Casting-Commands) · [日本語](JA-Runtime-API-11-Casting-Commands) · [한국어](KO-Runtime-API-11-Casting-Commands)

# 런타임 API — 명령어 전송

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-cast"></a>
### [UO.Cast](KO-UO-Topic-magic#uo-cast)

[마법](KO-UO-Topic-magic)

이름으로 주문의 사용을 요청합니다. 정확히 하나의 매개변수: spellName(예: UO.Cast("Heal")). 대상은 별도로 선택됩니다. 마우스로 표시된 십자선을 사용하거나 Cast 전 WaitTargetObject를 통해 선택합니다. 요청을 수락한다고 해서 성공적인 효과가 확인되는 것은 아닙니다.


<a id="api-uo-castability"></a>
### [UO.CastAbility](KO-UO-Topic-magic#uo-castability)

[마법](KO-UO-Topic-magic)

UseAbility를 통해 현재 무기의 현재 선택된 능력을 전환합니다. 이미 선택한 능력을 다시 호출하면 선택이 취소됩니다.


<a id="api-uo-casttoobject"></a>
### [UO.CastToObject](KO-UO-Topic-magic#uo-casttoobject)

[마법](KO-UO-Topic-magic)

대기 중인 대상을 배치하고 이름이나 숫자 ID로 주문을 보냅니다.


<a id="api-uo-isactivespellability"></a>
### [UO.IsActiveSpellAbility](KO-UO-Topic-magic#uo-isactivespellability)

[마법](KO-UO-Topic-magic)

서버가 선택한 능력/주문의 활성 상태를 보고했는지 확인합니다. 채널링 능력을 다시 활성화하기 전에 유용합니다. 아무 것도 켜지지 않으며, 대상을 시전하거나 선택하지도 않습니다.


<a id="api-uo-ticksspell"></a>
### [UO.TicksSpell](KO-UO-Topic-magic#uo-ticksspell)

[마법](KO-UO-Topic-magic)

저장된 마크 TicksSpell를 읽습니다.
