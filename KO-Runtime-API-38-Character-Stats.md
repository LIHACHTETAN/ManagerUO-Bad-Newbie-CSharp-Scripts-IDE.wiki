[Українська](Runtime-API-38-Character-Stats) · [Русский](RU-Runtime-API-38-Character-Stats) · [English](EN-Runtime-API-38-Character-Stats) · [Deutsch](DE-Runtime-API-38-Character-Stats) · [Français](FR-Runtime-API-38-Character-Stats) · [Italiano](IT-Runtime-API-38-Character-Stats) · [Español](ES-Runtime-API-38-Character-Stats) · [繁體中文](ZH-TW-Runtime-API-38-Character-Stats) · [日本語](JA-Runtime-API-38-Character-Stats) · [한국어](KO-Runtime-API-38-Character-Stats)

# 런타임 API - 캐릭터 통계

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-armor"></a>
### [UO.Armor](KO-API-UO-Armor)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-charprint"></a>
### [UO.CharPrint](KO-API-UO-CharPrint)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-clientmarkchar"></a>
### [UO.ClientMarkChar](KO-API-UO-ClientMarkChar)

[Client UI](KO-UO-Topic-client-ui)

클라이언트 저장 대상 업데이트: actionIndex=1 - LastTarget, 2 - LastAttack, 3 - 둘 다. 다른 값은 오류를 보고합니다. 레이블 업데이트 자체는 서버 대상을 공격하거나 응답하지 않습니다.

<a id="api-uo-dex"></a>
### [UO.Dex](KO-API-UO-Dex)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-dexterity"></a>
### [UO.Dexterity](KO-API-UO-Dexterity)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarmor"></a>
### [UO.GetArmor](KO-API-UO-GetArmor)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getarstatus"></a>
### [UO.GetARStatus](KO-API-UO-GetARStatus)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터의 자동 재연결 상태를 반환합니다: true - 활성화, false - 비활성화.

<a id="api-uo-getcharslistforshard"></a>
### [UO.GetCharsListForShard](KO-API-UO-GetCharsListForShard)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Returns the **actual character names received from the server's character-selection packet** for the current account/shard. ClassicUO caches that list in memory so the API can still return it after entering the world. If no cached list exists, the active `LoginScene.Characters` list is used; while already in game, the current player's name is the final fallback.

<a id="api-uo-getdexterity"></a>
### [UO.GetDexterity](KO-API-UO-GetDexterity)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-gethp"></a>
### [UO.GetHP](KO-API-UO-GetHP)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getintelligence"></a>
### [UO.GetIntelligence](KO-API-UO-GetIntelligence)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getlife"></a>
### [UO.GetLife](KO-API-UO-GetLife)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getluck"></a>
### [UO.GetLuck](KO-API-UO-GetLuck)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getmana"></a>
### [UO.GetMana](KO-API-UO-GetMana)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxhp"></a>
### [UO.GetMaxHP](KO-API-UO-GetMaxHP)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxlife"></a>
### [UO.GetMaxLife](KO-API-UO-GetMaxLife)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getmaxmana"></a>
### [UO.GetMaxMana](KO-API-UO-GetMaxMana)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstam"></a>
### [UO.GetMaxStam](KO-API-UO-GetMaxStam)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxstamina"></a>
### [UO.GetMaxStamina](KO-API-UO-GetMaxStamina)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getmaxweight"></a>
### [UO.GetMaxWeight](KO-API-UO-GetMaxWeight)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getpausescriptondisconnectstatus"></a>
### [UO.GetPauseScriptOnDisconnectStatus](KO-API-UO-GetPauseScriptOnDisconnectStatus)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getstam"></a>
### [UO.GetStam](KO-API-UO-GetStam)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstamina"></a>
### [UO.GetStamina](KO-API-UO-GetStamina)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getstatus"></a>
### [UO.GetStatus](KO-API-UO-GetStatus)

[캐릭터](KO-UO-Topic-character)

p>생물의 상태에 대한 요청을 보냅니다.

<a id="api-uo-getstrength"></a>
### [UO.GetStrength](KO-API-UO-GetStrength)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getweight"></a>
### [UO.GetWeight](KO-API-UO-GetWeight)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-hp"></a>
### [UO.HP](KO-API-UO-HP)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-intelligence"></a>
### [UO.Intelligence](KO-API-UO-Intelligence)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-isnpc"></a>
### [UO.IsNpc](KO-API-UO-IsNpc)

[캐릭터와 생물](KO-UO-Topic-mobiles)

지정된 개체가 모바일(NPC 또는 플레이어 캐릭터)인 경우 true를 반환하고, 그렇지 않으면 false를 반환합니다.

<a id="api-uo-laststatusx"></a>
### [UO.LastStatusX](KO-API-UO-LastStatusX)

[캐릭터](KO-UO-Topic-character)

LastStatus로 저장된 객체의 게임 X 좌표를 반환합니다. 이는 화면에 나타나는 상태창의 좌표가 아닙니다.

<a id="api-uo-laststatusy"></a>
### [UO.LastStatusY](KO-API-UO-LastStatusY)

[캐릭터](KO-UO-Topic-character)

개체의 게임 Y 좌표를 반환합니다. LastStatus; 상태창의 위치가 아닙니다.

<a id="api-uo-life"></a>
### [UO.Life](KO-API-UO-Life)

[캐릭터](KO-UO-Topic-character)

이는 실제로 Self 매개변수를 사용하여 GetHP를 호출하는 것입니다.

<a id="api-uo-luck"></a>
### [UO.Luck](KO-API-UO-Luck)

[캐릭터](KO-UO-Topic-character)

캐릭터의 현재 행운 값(Luck)을 반환합니다(확장 상태 정보에서).

<a id="api-uo-mana"></a>
### [UO.Mana](KO-API-UO-Mana)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxhp"></a>
### [UO.MaxHP](KO-API-UO-MaxHP)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxlife"></a>
### [UO.MaxLife](KO-API-UO-MaxLife)

[캐릭터](KO-UO-Topic-character)

모바일에서는 GetMaxHP 를 사용하세요.

<a id="api-uo-maxmana"></a>
### [UO.MaxMana](KO-API-UO-MaxMana)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstam"></a>
### [UO.MaxStam](KO-API-UO-MaxStam)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxstamina"></a>
### [UO.MaxStamina](KO-API-UO-MaxStamina)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-maxweight"></a>
### [UO.MaxWeight](KO-API-UO-MaxWeight)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-setarstatus"></a>
### [UO.SetARStatus](KO-API-UO-SetARStatus)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터에 대한 자동 재연결을 활성화하거나 비활성화합니다.

<a id="api-uo-setpausescriptondisconnectstatus"></a>
### [UO.SetPauseScriptOnDisconnectStatus](KO-API-UO-SetPauseScriptOnDisconnectStatus)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-stam"></a>
### [UO.Stam](KO-API-UO-Stam)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-stamina"></a>
### [UO.Stamina](KO-API-UO-Stamina)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-strength"></a>
### [UO.Strength](KO-API-UO-Strength)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-weight"></a>
### [UO.Weight](KO-API-UO-Weight)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.
