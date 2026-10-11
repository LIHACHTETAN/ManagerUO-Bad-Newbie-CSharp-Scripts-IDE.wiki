[Українська](Runtime-API-28-State-Flags) · [Русский](RU-Runtime-API-28-State-Flags) · [English](EN-Runtime-API-28-State-Flags) · [Deutsch](DE-Runtime-API-28-State-Flags) · [Français](FR-Runtime-API-28-State-Flags) · [Italiano](IT-Runtime-API-28-State-Flags) · [Español](ES-Runtime-API-28-State-Flags) · [繁體中文](ZH-TW-Runtime-API-28-State-Flags) · [日本語](JA-Runtime-API-28-State-Flags) · [한국어](KO-Runtime-API-28-State-Flags)

# 런타임 API — 상태 플래그

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-alive"></a>
### [UO.Alive](KO-UO-Topic-character#uo-alive)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-dead"></a>
### [UO.Dead](KO-UO-Topic-character#uo-dead)

[캐릭터](KO-UO-Topic-character)

캐릭터가 죽었으면 true를 반환하고, 그렇지 않으면 false를 반환합니다.

<a id="api-uo-getalive"></a>
### [UO.GetAlive](KO-UO-Topic-character#uo-getalive)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getdead"></a>
### [UO.GetDead](KO-UO-Topic-character#uo-getdead)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-gethidden"></a>
### [UO.GetHidden](KO-UO-Topic-character-Part-2#uo-gethidden)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getpoisoned"></a>
### [UO.GetPoisoned](KO-UO-Topic-character-Part-2#uo-getpoisoned)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-hidden"></a>
### [UO.Hidden](KO-UO-Topic-character-Part-2#uo-hidden)

[캐릭터](KO-UO-Topic-character)

모바일이 숨겨져 있으면 IsHidden를 사용하세요.

<a id="api-uo-isalive"></a>
### [UO.IsAlive](KO-UO-Topic-character-Part-3#uo-isalive)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-isdead"></a>
### [UO.IsDead](KO-UO-Topic-character-Part-3#uo-isdead)

[캐릭터](KO-UO-Topic-character)

모바일이 종료되었습니다. 그렇지 않으면 false.

<a id="api-uo-ishidden"></a>
### [UO.IsHidden](KO-UO-Topic-character-Part-3#uo-ishidden)

[캐릭터](KO-UO-Topic-character)

모바일은 숨겨져 있습니다(보이지 않음). 그렇지 않으면 false.

<a id="api-uo-ispoisoned"></a>
### [UO.IsPoisoned](KO-UO-Topic-character-Part-3#uo-ispoisoned)

[캐릭터](KO-UO-Topic-character)

모바일이 중독되었습니다. 그렇지 않으면 false.

<a id="api-uo-poison"></a>
### [UO.Poison](KO-UO-Topic-character-Part-3#uo-poison)

[캐릭터](KO-UO-Topic-character)

독병과 물체에 스킬 중독을 적용합니다.

<a id="api-uo-poisoned"></a>
### [UO.Poisoned](KO-UO-Topic-character-Part-3#uo-poisoned)

[캐릭터](KO-UO-Topic-character)

자신의 캐릭터가 현재 중독되어 있으면 true 를 반환하고, 그렇지 않으면 false 을 반환합니다.

<a id="api-uo-ticksdead"></a>
### [UO.TicksDead](KO-UO-Topic-character-Part-4#uo-ticksdead)

[캐릭터](KO-UO-Topic-character)

사망 상태에서 처음 읽을 때 UO.Timer를 저장하고 해당 레이블을 반환합니다. 이것은 죽음의 순간부터의 지속 시간이 아니라 10분의 1초입니다. 기록된 사망이 없으면 0이 됩니다.
