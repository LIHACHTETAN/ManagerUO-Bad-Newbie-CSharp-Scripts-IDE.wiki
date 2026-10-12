[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# 런타임 API — 지속 상태

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-adddir"></a>
### [UO.AddDir](KO-UO-Topic-movement#uo-adddir)

[이동](KO-UO-Topic-movement)

현재 런타임에 대해 동일한 이름의 호환성 목록에 전달된 값을 추가합니다. 요소는 |를 통해 직렬화됩니다. 이는 독립적인 게임 액션이 아닌 로컬 목록에 대한 변경입니다.

<a id="api-uo-addfigure"></a>
### [UO.AddFigure](KO-UO-Topic-client-ui#uo-addfigure)

[Client UI](KO-UO-Topic-client-ui)

Creates a persistent client-side overlay entry used by the actual ClassicUO `WorldMapGump`. The map renders line, ellipse, rectangle, direction-arrow and text figure kinds. World-coordinate figures follow the current map transform/zoom; screen-coordinate figures are relative to the map gump. The returned ID is used by `UpdateFigure` and `RemoveFigure`.

<a id="api-uo-addgate"></a>
### [UO.AddGate](KO-UO-Topic-magic#uo-addgate)

[마법](KO-UO-Topic-magic)

이 명령은 표준 개체 Runbook에 게이트 요금을 추가하는 데 사용됩니다.

<a id="api-uo-alarm"></a>
### [UO.Alarm](KO-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](KO-UO-Topic-movement#uo-alwaysrun)

[이동](KO-UO-Topic-movement)

항상 실행 클라이언트 옵션의 확인란 상태를 변경합니다(클라이언트가 이 옵션을 지원하는 경우).

<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

지정된 명령 이름이 런타임에 등록되면 1를 반환하고, 그렇지 않으면 0를 반환합니다. 인수 수를 확인하려면 ApiSignatureExists를 사용하고, 호출이 없는 값의 경우 ApiParameterExists을 사용하세요.

<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

등록된 런타임 값 또는 명명된 개체를 확인합니다. 1 또는 0를 반환합니다. 이름이 비어 있으면 0; UO 옵션이 선택됩니다. 그리고 접두사 없이.

<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

주어진 개수의 인수에 지정된 이름이 등록된 경우 1를 반환합니다. 이는 값 유형이나 게임 개체 가용성을 확인하는 것이 아니라 이름과 개수를 확인하는 것입니다.

<a id="api-uo-arm"></a>
### [UO.Arm](KO-UO-Topic-character#uo-arm)

[캐릭터](KO-UO-Topic-character)

모든 무기를 제거한 다음 이전에 SetArm 명령으로 기억했던 my_name 세트로 무장합니다.

<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](KO-UO-Topic-shops-vendors#uo-autobuy)

[상점 및 상인](KO-UO-Topic-shops-vendors)

공급업체로부터 구매하기 위한 자동 후크를 설치합니다.

<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](KO-UO-Topic-shops-vendors#uo-autobuyex)

[상점 및 상인](KO-UO-Topic-shops-vendors)

가격 및 품목 이름별로 추가 필터링이 포함된 AutoBuy 확장 버전입니다.

<a id="api-uo-autosell"></a>
### [UO.AutoSell](KO-UO-Topic-shops-vendors#uo-autosell)

[상점 및 상인](KO-UO-Topic-shops-vendors)

공급업체에 판매하기 위한 자동 후크를 설정합니다.

<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](KO-UO-Topic-combat#uo-bandageself)

[전투](KO-UO-Topic-combat)

현재 캐릭터에 붕대를 사용하려고 시도합니다.

<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](KO-UO-Topic-books#uo-booksetheader)

[도서](KO-UO-Topic-books)

Finds the currently open `ModernBookGump`, verifies that it is editable, updates the visible title/author controls and sends `Send_BookHeaderChanged` (or the old-protocol header packet when required by the client version).

<a id="api-uo-bow"></a>
### [UO.Bow](KO-UO-Topic-speech-chat#uo-bow)

[스피치&채팅](KO-UO-Topic-speech-chat)

"활" 동작을 수행합니다. 즉, 캐릭터가 절합니다.

<a id="api-uo-boxhack"></a>
### [UO.BoxHack](KO-UO-Topic-conversion-compatibility#uo-boxhack)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

다른 기본 클라이언트를 수정하는 오래된 명령입니다. ClassicUO는 해당 패치가 필요하지 않다는 메시지만 인쇄합니다. 움직임, 말 또는 용기를 변경하지 않습니다.

<a id="api-uo-buy"></a>
### [UO.Buy](KO-UO-Topic-shops-vendors#uo-buy)

[상점 및 상인](KO-UO-Topic-shops-vendors)

공급업체 이름에 name 은 주입.ini 파일의 구매 키워드(보통 구매)를 추가하고 이 문구를 발음한 후 공급업체가 표시할 구매 메뉴의 목록에 따라 물건을 구매합니다.

<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](KO-UO-Topic-mobiles#uo-canchangename)

[캐릭터와 생물](KO-UO-Topic-mobiles)

지정된 캐릭터의 이름을 변경하는 기능에 대한 포인터를 반환합니다.

<a id="api-uo-checklag"></a>
### [UO.CheckLag](KO-UO-Topic-client-connection#uo-checklag)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Sends a tokenized 0x73 ping packet and waits for the matching server echo up to timeoutMS. It does not substitute IsOnline() for a network round trip.

<a id="api-uo-checklos"></a>
### [UO.CheckLOS](KO-UO-Topic-world-geometry#uo-checklos)

[세계 및 기하학](KO-UO-Topic-world-geometry)

긍정적인 결과를 얻으려면 종말점에 도달해야 합니다. 순회 제한을 초과하거나 잘못된 좌표를 입력하면 성공으로 간주되지 않습니다.

<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](KO-UO-Topic-client-ui#uo-circletrans)

[Client UI](KO-UO-Topic-client-ui)

Transparency Circle 클라이언트 옵션의 확인란 상태를 변경합니다.

<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](KO-UO-Topic-client-ui#uo-clearfigures)

[Client UI](KO-UO-Topic-client-ui)

Clears every client-side map figure created through the C# `AddFigure` API. Normal World Map marker files/user markers are not affected.

<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](KO-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-closeuo"></a>
### [UO.CloseUO](KO-UO-Topic-client-connection#uo-closeuo)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Ultima 클라이언트 창 Online을 닫습니다.

<a id="api-uo-concolor"></a>
### [UO.ConColor](KO-UO-Topic-client-ui#uo-concolor)

[Client UI](KO-UO-Topic-client-ui)

Insert가 콘솔에 쓰는 텍스트의 색상을 변경합니다.

<a id="api-uo-connect"></a>
### [UO.Connect](KO-UO-Topic-client-connection#uo-connect)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](KO-UO-Topic-menus-context-menus#uo-consoleentryreply)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](KO-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](KO-UO-Topic-world-geometry#uo-convertintegertoflags)

[세계 및 기하학](KO-UO-Topic-world-geometry)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-disarm"></a>
### [UO.Disarm](KO-UO-Topic-character#uo-disarm)

[캐릭터](KO-UO-Topic-character)

양손(오른쪽 및 왼쪽)의 아이템을 캐릭터의 배낭으로 꺼냅니다.

<a id="api-uo-disconnect"></a>
### [UO.Disconnect](KO-UO-Topic-client-connection#uo-disconnect)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-dismount"></a>
### [UO.Dismount](KO-UO-Topic-character#uo-dismount)

[캐릭터](KO-UO-Topic-character)

말에서 내려 배낭에 "안장"을 넣으십시오. 말과 관련된 물건입니다.

<a id="api-uo-dist"></a>
### [UO.Dist](KO-UO-Topic-world-geometry#uo-dist)

[세계 및 기하학](KO-UO-Topic-world-geometry)

두 점 (X1, Y1)과 (X2, Y2) 사이의 거리를 타일 단위로 반환합니다.

<a id="api-uo-drag"></a>
### [UO.Drag](KO-UO-Topic-items#uo-drag)

[아이템](KO-UO-Topic-items)

Reads or mutates the current ClassicUO item/equipment state through the registered runtime route and client action queue.

<a id="api-uo-dump"></a>
### [UO.Dump](KO-UO-Topic-diagnostics-introspection#uo-dump)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

세계에 알려진 모든 것을 로그 파일에 기록하여 주요 매개변수를 표시합니다.

<a id="api-uo-dye"></a>
### [UO.Dye](KO-UO-Topic-items#uo-dye)

[아이템](KO-UO-Topic-items)

호환성을 위해 이전 명령이 유지됩니다.

<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](KO-UO-Topic-speech-chat#uo-emoteaction)

[스피치&채팅](KO-UO-Topic-speech-chat)

애니메이션/액션의 문자열 이름을 GameActions.EmoteAction에 전달합니다. 이는 일반 텍스트를 일지에 인쇄하는 것이 아니라 캐릭터 작업입니다.

<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](KO-UO-Topic-conversion-compatibility#uo-euo2id)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

문자 항목 EasyUO를 숫자 식별자로 디코딩합니다. 두 명령 모두 DecodeEasyUoId를 사용합니다. 결과는 16진수 문자열이 아닌 int입니다.

<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](KO-UO-Topic-conversion-compatibility#uo-euo2inj)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

리터럴 표기법 serial EasyUO(기수 26, A=0)를 16진수 문자열 주입으로 변환합니다. 문자는 대소문자를 구분하지 않습니다. 문자가 아닌 문자는 건너뜁니다. 역함수는 Inj2EUO입니다.

<a id="api-uo-exists"></a>
### [UO.Exists](KO-UO-Topic-items#uo-exists)

[아이템](KO-UO-Topic-items)

로드된 클라이언트 세계에 serial가 있는지 확인합니다. 1 - 개체 발견, 0 - 없음. 문자열 오버로드는 먼저 개체 이름을 확인합니다. 클라이언트 세계에 존재하지 않는다고 해서 서버에서의 삭제가 입증되지는 않습니다.

<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

캐릭터에 대한 확장 정보를 TExtendedInfo 항목으로 반환합니다.

<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](KO-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](KO-UO-Topic-client-ui)

Writes to the Info Window through the client text-information route. It does not merely emit a normal in-game/system chat message.

<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](KO-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](KO-UO-Topic-client-ui)

Reads or updates the current client UI/Gump state through the registered C#/ClassicUO UI route.

<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](KO-UO-Topic-speech-chat#uo-filterspeech)

[스피치&채팅](KO-UO-Topic-speech-chat)

Reads, filters or emits speech/journal data through the registered ClassicUO runtime route.

<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](KO-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

날씨 변경 권한을 활성화/비활성화합니다.

<a id="api-uo-fixtalk"></a>
### [UO.FixTalk](KO-UO-Topic-speech-chat#uo-fixtalk)

[스피치&채팅](KO-UO-Topic-speech-chat)

다른 기본 클라이언트를 수정하는 오래된 명령입니다. ClassicUO는 해당 패치가 필요하지 않다는 메시지만 인쇄합니다. 움직임, 말 또는 용기를 변경하지 않습니다.

<a id="api-uo-flying"></a>
### [UO.Flying](KO-UO-Topic-character#uo-flying)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-fontcolor"></a>
### [UO.FontColor](KO-UO-Topic-client-ui#uo-fontcolor)

[Client UI](KO-UO-Topic-client-ui)

캐릭터의 음성 색상을 설정합니다.

<a id="api-uo-forget"></a>
### [UO.Forget](KO-UO-Topic-items#uo-forget)

[아이템](KO-UO-Topic-items)

주입 메모리에서 개체를 제거합니다.

<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](KO-UO-Topic-journal#uo-foundedparamid)

[Journal](KO-UO-Topic-journal)

Compatibility alias for the pattern-selection state used by journal searches. For `'first|second|third'`, matching `second` sets `FoundedParamId()` to `1`. It no longer exposes the internal ClassicUO journal text/message type.

<a id="api-uo-frozen"></a>
### [UO.Frozen](KO-UO-Topic-character#uo-frozen)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-funrunning"></a>
### [UO.FunRunning](KO-UO-Topic-scripts-runtime#uo-funrunning)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

관리자 C#가 프로시저를 발견하고 현재 실행 중인 경우 1를 반환하고, 그렇지 않으면 0를 반환합니다. 인수는 프로시저의 이름입니다.

<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](KO-UO-Topic-client-connection#uo-gameserveripstring)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getaltname"></a>
### [UO.GetAltName](KO-UO-Topic-items#uo-getaltname)

[아이템](KO-UO-Topic-items)

ObjID가 있는 개체의 "대체 이름"을 반환합니다.

<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

[상점 및 상인](KO-UO-Topic-shops-vendors)

AutoBuy 또는 AutoBuyEx 를 통해 각 자동 구매 작업 후에 적용되는 지연(밀리초)을 반환합니다.

<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

[상점 및 상인](KO-UO-Topic-shops-vendors)

AutoSell 를 통해 각 자동 판매 작업 이후 적용되는 지연(밀리초)을 반환합니다.

<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](KO-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[버프 및 효과](KO-UO-Topic-buffs-effects)

캐릭터의 활성 버프 및 디버프 목록을 반환합니다.

<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](KO-UO-Topic-localization#uo-getcliloc)

[현지화](KO-UO-Topic-localization)

ObjID가 있는 개체의 도구 설명 텍스트를 미리 만들어진 문자열로 반환합니다.

<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](KO-UO-Topic-localization#uo-getclilocbyid)

[현지화](KO-UO-Topic-localization)

지정된 ClilocID 에서 현지화된 cliloc 문자열을 반환합니다.

<a id="api-uo-getcolor"></a>
### [UO.GetColor](KO-UO-Topic-items#uo-getcolor)

[아이템](KO-UO-Topic-items)

ObjID가 있는 객체의 색상(hue)을 반환합니다.

<a id="api-uo-getcontent"></a>
### [UO.GetContent](KO-UO-Topic-containers#uo-getcontent)

[컨테이너](KO-UO-Topic-containers)

ID가 포함된 컨테이너의 콘텐츠를 TContentItemData 항목의 배열로 반환합니다.

<a id="api-uo-getdex"></a>
### [UO.GetDex](KO-UO-Topic-character#uo-getdex)

[캐릭터](KO-UO-Topic-character)

Reads Dexterity from `PlayerMobile`. `UO.GetDex()` is equivalent to reading the active player's value. `UO.GetDex(self)` reads the same value.

<a id="api-uo-getdir"></a>
### [UO.GetDir](KO-UO-Topic-movement#uo-getdir)

[이동](KO-UO-Topic-movement)

개체 매개변수(기본적으로 플레이어 캐릭터)를 반환합니다 - 방향(0에서 7까지)

<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](KO-UO-Topic-profiles-configuration#uo-geteasyuo)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

인덱스 num 으로 EasyUO 전역 변수의 값을 반환합니다.

<a id="api-uo-getflags"></a>
### [UO.GetFlags](KO-UO-Topic-items#uo-getflags)

[아이템](KO-UO-Topic-items)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-getflying"></a>
### [UO.GetFlying](KO-UO-Topic-character-Part-2#uo-getflying)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](KO-UO-Topic-character-Part-2#uo-getfrozen)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](KO-UO-Topic-items#uo-getgraphic)

[아이템](KO-UO-Topic-items)

개체 매개변수를 반환합니다(기본적으로 플레이어 캐릭터) - 개체 유형

<a id="api-uo-getinfo"></a>
### [UO.GetInfo](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

현재 구현에서는 정확한 문자열 "문자"를 가져와 해당 문자의 이름을 반환합니다. 다른 값의 경우 "UNKNOWN" 문자열을 반환합니다. 이는 Info 창 명령도 아니고 범용 임의 속성 쿼리도 아닙니다.

<a id="api-uo-getint"></a>
### [UO.GetInt](KO-UO-Topic-character-Part-2#uo-getint)

[캐릭터](KO-UO-Topic-character)

Reads Intelligence from `PlayerMobile`. `UO.GetInt()` is equivalent to reading the active player's value. `UO.GetInt(self)` reads the same value.

<a id="api-uo-getlocked"></a>
### [UO.GetLocked](KO-UO-Topic-items#uo-getlocked)

[아이템](KO-UO-Topic-items)

로드된 캐릭터의 마비 플래그를 읽습니다. 1 - IsParalyzed가 설정되고, 그렇지 않으면 0가 설정됩니다. 가슴이나 문 잠금 장치를 확인하지 않습니다.

<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](KO-UO-Topic-world-geometry#uo-getmapcell)

[세계 및 기하학](KO-UO-Topic-world-geometry)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getmobile"></a>
### [UO.GetMobile](KO-UO-Topic-mobiles#uo-getmobile)

[캐릭터와 생물](KO-UO-Topic-mobiles)

ID의 모바일에 대한 세부 데이터를 TMobileData 레코드로 반환합니다.

<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](KO-UO-Topic-mobiles#uo-getmobiles)

[캐릭터와 생물](KO-UO-Topic-mobiles)

로드된 World.Mobiles만 열거합니다. 일반 Item 개체는 제외됩니다. 선택적 필터와 가장 가까운 순서는 공유 검색 코어에 의해 적용됩니다.

<a id="api-uo-getname"></a>
### [UO.GetName](KO-UO-Topic-items#uo-getname)

[아이템](KO-UO-Topic-items)

ObjID가 있는 개체의 이름을 반환합니다.

<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](KO-UO-Topic-character-Part-2#uo-getparalisa)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](KO-UO-Topic-character-Part-2#uo-getparalysed)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](KO-UO-Topic-character-Part-2#uo-getparalyzed)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-getparent"></a>
### [UO.GetParent](KO-UO-Topic-containers#uo-getparent)

[컨테이너](KO-UO-Topic-containers)

ObjID가 있는 객체의 상위 컨테이너의 ID를 반환합니다.

<a id="api-uo-getprice"></a>
### [UO.GetPrice](KO-UO-Topic-shops-vendors#uo-getprice)

[상점 및 상인](KO-UO-Topic-shops-vendors)

ObjID가 있는 객체의 가격을 반환합니다.

<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](KO-UO-Topic-items#uo-getquantity)

[아이템](KO-UO-Topic-items)

ObjID가 있는 객체의 스택 크기(개수)를 반환합니다.

<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](KO-UO-Topic-quests-virtues#uo-getquestarrow)

[퀘스트와 미덕](KO-UO-Topic-quests-virtues)

Returns the quest-arrow state directly as [exists, x, y]. This is the C# adaptation of the historical Pascal var/out point.

<a id="api-uo-getresist"></a>
### [UO.GetResist](KO-UO-Topic-character-Part-2#uo-getresist)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-getrun"></a>
### [UO.GetRun](KO-UO-Topic-movement#uo-getrun)

[이동](KO-UO-Topic-movement)

개체(기본적으로 플레이어 캐릭터)의 매개변수를 반환합니다(실행 중인지 여부).

<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](KO-UO-Topic-character-Part-3#uo-getstatlockstate)

[캐릭터](KO-UO-Topic-character)

지정된 특성의 잠금 상태를 반환합니다.

<a id="api-uo-getstr"></a>
### [UO.GetStr](KO-UO-Topic-character-Part-3#uo-getstr)

[캐릭터](KO-UO-Topic-character)

Reads Strength from `PlayerMobile`. `UO.GetStr()` is equivalent to reading the active player's value. `UO.GetStr(self)` reads the same value.

<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](KO-UO-Topic-world-geometry#uo-getsurfacez)

[세계 및 기하학](KO-UO-Topic-world-geometry)

지정된 지도 지점에서 조경 타일의 평균 표면 높이(Z)를 반환합니다.

<a id="api-uo-gettitle"></a>
### [UO.GetTitle](KO-UO-Topic-character-Part-3#uo-gettitle)

[캐릭터](KO-UO-Topic-character)

지정된 ObjID를 가진 개체 또는 모바일의 제목(접미사)을 반환합니다.

<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](KO-UO-Topic-items#uo-gettooltip)

[아이템](KO-UO-Topic-items)

Reads the current Object Property List. If the OPL is not cached yet, C# requests it from the shard and waits up to approximately **200 ms**, polling without blocking the ClassicUO UI thread. If data arrives, the object name and property text are combined into one string.

<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](KO-UO-Topic-items#uo-gettooltiprec)

[아이템](KO-UO-Topic-items)

If structured OPL data is not cached, requests it and waits up to approximately **120 ms** without blocking the UI thread.

<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](KO-UO-Topic-localization#uo-getusercodepage)

[현지화](KO-UO-Topic-localization)

현재 .NET 런타임의 CodePage Encoding.Default 인코딩을 반환합니다. 이는 클라이언트 언어 전환이나 Windows ANSI 인코딩 약속이 아닙니다. modern .NET는 일반적으로 UTF-8(65001)를 반환합니다.

<a id="api-uo-getword"></a>
### [UO.GetWord](KO-UO-Topic-files-json-data#uo-getword)

[파일 / JSON / 데이터](KO-UO-Topic-files-json-data)

문자열을 단어로 분할하고 인덱스가 FROM ZERO인 단어를 반환합니다. 구분 기호가 없으면 공백 문자가 사용되며 빈 부분은 제거됩니다. 연결할 수 없는 인덱스는 빈 문자열을 반환합니다.

<a id="api-uo-ground"></a>
### [UO.Ground](KO-UO-Topic-containers#uo-ground)

[컨테이너](KO-UO-Topic-containers)

물품 취급 및 검색 방법에서 대상 또는 목적지로 해당 지역을 나타내는 특별한 값을 반환합니다.

<a id="api-uo-help"></a>
### [UO.Help](KO-UO-Topic-diagnostics-introspection#uo-help)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

UO.* 사용에 대한 힌트와 C# 설정의 수동 경로를 인쇄합니다. 이것은 인터넷에서 다운로드하는 도움말이 아닌 빠른 팁입니다.

<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](KO-UO-Topic-client-ui#uo-helprequest)

[Client UI](KO-UO-Topic-client-ui)

도움말 창을 표시하도록 서버에 요청을 보냅니다(게임 클라이언트에서 “Help” 버튼을 누르는 것과 유사).

<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](KO-UO-Topic-conversion-compatibility#uo-hex2int)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](KO-UO-Topic-http#uo-http_body)

[HTTP](KO-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](KO-UO-Topic-http#uo-http_get)

[HTTP](KO-UO-Topic-http)

Performs an HTTP GET. The one-argument form returns/uses the registered text semantics; the LStream overload writes raw response bytes to a supported C# MemoryStream/File target.

<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](KO-UO-Topic-http#uo-http_header)

[HTTP](KO-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](KO-UO-Topic-http#uo-http_post)

[HTTP](KO-UO-Topic-http)

Operates on the active C#/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-info"></a>
### [UO.Info](KO-UO-Topic-diagnostics-introspection#uo-info)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

인수 없이 로컬 타겟팅을 활성화하여 로드된 항목이나 캐릭터를 선택할 수 있습니다. 선택하면 C# 개체 정보 창이 열리고 해당 정보가 로그에 표시됩니다. Info(serial) 양식은 로그의 지정된 개체에 대한 텍스트를 즉시 표시하고 검사기를 열지 않습니다. 대화형 선택을 사용할 수 없는 경우 인수가 없는 양식에서는 lasttarget를 사용합니다. 토지 및 정적 타일의 경우 InfoTile를 사용하세요.

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](KO-UO-Topic-diagnostics-introspection#uo-infocolor)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

개체의 색상을 16진수 0xHHHH로 기록합니다. 인수가 없으면 lasttarget가 사용됩니다. 반환 값이 없습니다.

<a id="api-uo-inj2euo"></a>
### [UO.Inj2EUO](KO-UO-Topic-conversion-compatibility#uo-inj2euo)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

32비트 serial를 밑이 26(A=0)인 리터럴 표기법으로 변환합니다. Serial=0는 "A"를 제공합니다. 역함수는 EUO2Inj입니다.

<a id="api-uo-inparty"></a>
### [UO.InParty](KO-UO-Topic-party#uo-inparty)

[파티](KO-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-int"></a>
### [UO.Int](KO-UO-Topic-character-Part-3#uo-int)

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](KO-UO-Topic-conversion-compatibility#uo-int2hex)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](KO-UO-Topic-party#uo-invitetoparty)

[파티](KO-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-isfemale"></a>
### [UO.IsFemale](KO-UO-Topic-character-Part-3#uo-isfemale)

[캐릭터](KO-UO-Topic-character)

true 선택한 캐릭터나 생물에 여성 성별 플래그가 설정된 경우; 그렇지 않으면 false.

<a id="api-uo-isflying"></a>
### [UO.IsFlying](KO-UO-Topic-character-Part-3#uo-isflying)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](KO-UO-Topic-character-Part-3#uo-isfrozen)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-ishouse"></a>
### [UO.IsHouse](KO-UO-Topic-multis-houses#uo-ishouse)

[다세대 및 주택](KO-UO-Topic-multis-houses)

지정된 객체가 다중 객체(집, 선박 또는 기타 다중 타일 구조물)인 경우 true를 반환하고, 그렇지 않으면 false를 반환합니다.

<a id="api-uo-ismovable"></a>
### [UO.IsMovable](KO-UO-Topic-items#uo-ismovable)

[아이템](KO-UO-Topic-items)

지정된 객체가 이동 가능하면 true 를 반환하고, 그렇지 않으면 false 을 반환합니다.

<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](KO-UO-Topic-character-Part-3#uo-isparalysed)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터/클라이언트 상태 또는 런타임의 등록된 값을 읽습니다. 유형은 서명에 지정됩니다. 쓰려면 등록된 경우 적절한 Set 메서드를 사용하세요.

<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](KO-UO-Topic-character-Part-3#uo-isparalyzed)

[캐릭터](KO-UO-Topic-character)

true, 선택한 캐릭터나 생물이 마비(동결)된 경우; 그렇지 않으면 false.

<a id="api-uo-isrunning"></a>
### [UO.IsRunning](KO-UO-Topic-movement#uo-isrunning)

[이동](KO-UO-Topic-movement)

true 선택한 캐릭터나 생물이 현재 실행 중인 경우; 그렇지 않으면 false.

<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](KO-UO-Topic-character-Part-3#uo-isyellowhits)

[캐릭터](KO-UO-Topic-character)

지정된 모바일에 노란색 체력 막대(무적 또는 특수 상태를 나타냄)가 있으면 true를 반환하고, 그렇지 않으면 false를 반환합니다.

<a id="api-uo-keypress"></a>
### [UO.KeyPress](KO-UO-Topic-mouse-keyboard#uo-keypress)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

Windows 가상 키 코드를 사용하여 키 입력을 에뮬레이트합니다. 선택적 카운트 및 지연은 각 키를 누른 후 반복 횟수와 지연을 지정합니다. 기본적으로 1 및 105ms입니다. Press은 KeyPress의 별칭입니다. 입력은 활성 OS 창에서 수신됩니다. 명령 자체는 클라이언트를 활성화하지 않습니다.

<a id="api-uo-launch"></a>
### [UO.Launch](KO-UO-Topic-scripts-runtime#uo-launch)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

매개변수 매개변수를 사용하여 외부 프로그램 파일 이름을 실행합니다.

<a id="api-uo-light"></a>
### [UO.Light](KO-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

게임의 조명을 변경합니다.

<a id="api-uo-lineid"></a>
### [UO.LineID](KO-UO-Topic-journal#uo-lineid)

[Journal](KO-UO-Topic-journal)

마지막으로 발견된 로그 항목에서 스피커의 일련번호(ID)를 반환합니다.

<a id="api-uo-lineindex"></a>
### [UO.LineIndex](KO-UO-Topic-journal#uo-lineindex)

[Journal](KO-UO-Topic-journal)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-linename"></a>
### [UO.LineName](KO-UO-Topic-journal#uo-linename)

[Journal](KO-UO-Topic-journal)

발견된 마지막 로그 항목에서 발표자 이름을 반환합니다.

<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](KO-UO-Topic-world-geometry-Part-2#uo-losoptions)

[세계 및 기하학](KO-UO-Topic-world-geometry)

`LOSOptions` is no longer a state-only setting. `UO.CheckLOS(...)` consumes the current value on every check. The C# implementation evaluates the currently loaded ClassicUO map, land, static, multi and world-item tile data. Walls and impassable tiles block LOS; RunUO mode also respects `NoShoot`; POL can opt into `NoShoot` and window-through behavior with the flags above.

<a id="api-uo-mfgi"></a>
### [UO.MFGI](KO-UO-Topic-search-Part-2#uo-mfgi)

[검색](KO-UO-Topic-search)

|를 통해 현재 발견된 serial 목록을 표시합니다. 0xXXXXXXXX 형식입니다. 새로운 검색을 시작하지 않습니다.

<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](KO-UO-Topic-mobiles#uo-mobilecanberenamed)

[캐릭터와 생물](KO-UO-Topic-mobiles)

지정된 모바일의 이름을 바꿀 수 있는 경우(예: 애완동물 또는 추종자) true를 반환하고, 그렇지 않으면 false를 반환합니다.

<a id="api-uo-morph"></a>
### [UO.Morph](KO-UO-Topic-client-ui#uo-morph)

[Client UI](KO-UO-Topic-client-ui)

캐릭터의 신체를 지정된 유형으로 변경합니다.

<a id="api-uo-msg"></a>
### [UO.Msg](KO-UO-Topic-speech-chat#uo-msg)

[스피치&채팅](KO-UO-Topic-speech-chat)

서버에 텍스트를 출력합니다.

<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](KO-UO-Topic-movement-Part-2#uo-opendoor)

[이동](KO-UO-Topic-movement)

캐릭터의 문을 열어달라고 서버에 요청을 보냅니다.

<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](KO-UO-Topic-character-Part-4#uo-paralyzed)

[캐릭터](KO-UO-Topic-character)

자신의 캐릭터가 현재 마비(동결) 상태이면 true를 반환하고, 그렇지 않으면 false를 반환합니다.

<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](KO-UO-Topic-party#uo-partyacceptinvite)

[파티](KO-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](KO-UO-Topic-party#uo-partycanlootme)

[파티](KO-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](KO-UO-Topic-party#uo-partydeclineinvite)

[파티](KO-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](KO-UO-Topic-party#uo-partyleave)

[파티](KO-UO-Topic-party)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-picking"></a>
### [UO.Picking](KO-UO-Topic-items-Part-2#uo-picking)

[아이템](KO-UO-Topic-items)

클라이언트의 커서가 선택한 항목을 잡고 있으면 1를 반환하고, 그렇지 않으면 0을 반환합니다. 이는 대상의 상태가 아닌 전송 작업의 상태입니다.

<a id="api-uo-playwav"></a>
### [UO.PlayWav](KO-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

WAV 파일을 비동기적으로 재생합니다.

<a id="api-uo-predictedx"></a>
### [UO.PredictedX](KO-UO-Topic-movement-Part-2#uo-predictedx)

[이동](KO-UO-Topic-movement)

현재 모션 경로를 기반으로 캐릭터의 예측된 X 좌표를 반환합니다.

<a id="api-uo-predictedy"></a>
### [UO.PredictedY](KO-UO-Topic-movement-Part-2#uo-predictedy)

[이동](KO-UO-Topic-movement)

현재 모션 경로를 기반으로 캐릭터의 예측된 Y 좌표를 반환합니다.

<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](KO-UO-Topic-movement-Part-2#uo-predictedz)

[이동](KO-UO-Topic-movement)

현재 모션 경로를 기준으로 캐릭터의 예상 Z 좌표(높이)를 반환합니다.

<a id="api-uo-press"></a>
### [UO.Press](KO-UO-Topic-mouse-keyboard#uo-press)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

Windows 가상 키 코드를 사용하여 키 입력을 에뮬레이트합니다. 선택적 카운트 및 지연은 각 키를 누른 후 반복 횟수와 지연을 지정합니다. 기본적으로 1 및 105ms입니다. Press은 KeyPress의 별칭입니다. 입력은 활성 OS 창에서 수신됩니다. 명령 자체는 클라이언트를 활성화하지 않습니다.

<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](KO-UO-Topic-proxy#uo-proxyip)

[프록시](KO-UO-Topic-proxy)

Reports proxy state only. It deliberately does **not** return the game-server IP as a fake proxy address.

<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](KO-UO-Topic-proxy#uo-proxyport)

[프록시](KO-UO-Topic-proxy)

Reports proxy state only and does not mirror the game-server port.

<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](KO-UO-Topic-quests-virtues#uo-questrequest)

[퀘스트와 미덕](KO-UO-Topic-quests-virtues)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-random"></a>
### [UO.Random](KO-UO-Topic-files-json-data#uo-random)

[파일 / JSON / 데이터](KO-UO-Topic-files-json-data)

0..maxnumber 범위의 임의의 정수를 반환합니다.

<a id="api-uo-rename"></a>
### [UO.Rename](KO-UO-Topic-mobiles#uo-rename)

[캐릭터와 생물](KO-UO-Topic-mobiles)

캐릭터 mobile의 이름을 newName로 변경하라는 요청을 보냅니다. 서버는 이름 바꾸기가 허용되는지 여부를 결정합니다. 이 명령은 아무것도 반환하지 않습니다.

<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](KO-UO-Topic-mobiles#uo-renamemobile)

[캐릭터와 생물](KO-UO-Topic-mobiles)

지정된 모바일의 이름을 바꾸라는 요청을 서버에 보냅니다.

<a id="api-uo-requeststats"></a>
### [UO.RequestStats](KO-UO-Topic-character-Part-4#uo-requeststats)

[캐릭터](KO-UO-Topic-character)

지정된 모바일에 대한 서버에 상태 요청 패킷을 보냅니다.

<a id="api-uo-resend"></a>
### [UO.Resend](KO-UO-Topic-client-connection#uo-resend)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

최소한 캐릭터의 정확한 좌표를 업데이트하고 많은 샤드에서 주변 개체도 업데이트합니다.

<a id="api-uo-salute"></a>
### [UO.Salute](KO-UO-Topic-speech-chat#uo-salute)

[스피치&채팅](KO-UO-Topic-speech-chat)

캐릭터에 대한 불꽃놀이 애니메이션(감정)을 수행합니다.

<a id="api-uo-scanint"></a>
### [UO.ScanInt](KO-UO-Topic-conversion-compatibility#uo-scanint)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-set"></a>
### [UO.Set](KO-UO-Topic-profiles-configuration#uo-set)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

이 구현에서는 finddistance(검색 거리), Grabdelay(ms 단위 지연 지연),equipfordress(Dress의 장착 모드)라는 세 가지 설정만 변경됩니다. 이름은 대소문자를 구분하지 않고 비교됩니다. 숫자 및 문자열 오버로드는 동일한 경로를 사용합니다. 문자열은 0x/0X를 지원하며 잘못된 숫자는 0가 됩니다. 알 수 없는 이름은 설정을 변경하지 않으며 오류를 일으키지 않습니다. 이는 모든 310 런타임 값에 대한 보편적인 설정자가 아닙니다.

<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](KO-UO-Topic-character-Part-4#uo-setarextparams)

[캐릭터](KO-UO-Topic-character)

The values are no longer stored as inert runtime-only strings. C# passes them into the actual ClassicUO reconnect selection pipeline:

<a id="api-uo-setarm"></a>
### [UO.SetArm](KO-UO-Topic-character-Part-4#uo-setarm)

[캐릭터](KO-UO-Topic-character)

캐릭터가 장착한 무기를 세트 이름 Name로 기억합니다.

<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

[상점 및 상인](KO-UO-Topic-shops-vendors)

AutoBuy / AutoBuyEx 에 의해 실행되는 자동 구매 사이의 지연 시간(밀리초)을 설정합니다.

<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

[상점 및 상인](KO-UO-Topic-shops-vendors)

AutoSell 에 의해 실행되는 자동 판매 간의 지연 시간(밀리초)을 설정합니다.

<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](KO-UO-Topic-search-Part-2#uo-setbadlocation)

[검색](KO-UO-Topic-search)

길찾기 시스템이 통과할 수 없는 맵 타일을 표시합니다.

<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](KO-UO-Topic-containers#uo-setcatchbag)

[컨테이너](KO-UO-Topic-containers)

컨테이너를 "캐치백"으로 지정합니다. 캐릭터가 받은 모든 아이템(전리품, 교환 등)이 자동으로 이 컨테이너로 이동됩니다.

<a id="api-uo-setdefault"></a>
### [UO.SetDefault](KO-UO-Topic-profiles-configuration#uo-setdefault)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

이 명령은 표준 Runbook에서 기본 룬을 설정하는 데 사용됩니다.

<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](KO-UO-Topic-profiles-configuration#uo-seteasyuo)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

EasyUO 일반 레지스트리에 값을 씁니다(Windows에만 해당).

<a id="api-uo-setevent"></a>
### [UO.SetEvent](KO-UO-Topic-scripts-runtime#uo-setevent)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Registers or removes a legacy C# event handler. Registration captures the current state and does **not** execute the handler immediately. Supported live events are `SeeNewPlayer`, `Death`, `ChangeHitPoints`, `ChangeMana`, and `ChangeStamina`; they are evaluated while the script yields through `UO.Wait`. `repeat=false/0` is one-shot and is automatically disabled after the first matching transition; `repeat=true/1` remains armed. For historical compatibility, a non-numeric third argument such as `'exec OnChange'` is treated as the handler name and enables repeating mode.

<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](KO-UO-Topic-scripts-runtime#uo-seteventproc)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

Registers a repeating handler through the same live-state event engine as `UO.SetEvent`. `Procname=''` unregisters the event. Registration does not execute the handler immediately; the handler is evaluated on subsequent `UO.Wait` yields when the documented event transition occurs.

<a id="api-uo-setrec"></a>
### [UO.SetRec](KO-UO-Topic-record-playback#uo-setrec)

[녹화/재생](KO-UO-Topic-record-playback)

`UO.SetRec()` is the one-shot recorder. It clears the previous recording, arms capture, then lets the next compatible legacy `UO.*` command execute normally while storing the command name together with its typed arguments. The recorder disarms immediately after that one capture; `UO.UseRec()` replays the saved action.

<a id="api-uo-setseason"></a>
### [UO.SetSeason](KO-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

Season_num에 따라 계절을 설정합니다. 0 - 기본값(현재) 1 - 봄 2 - 여름 3 - 가을 4 - 겨울 5 - 황폐(가뭄)

<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](KO-UO-Topic-client-ui#uo-setshowz)

[Client UI](KO-UO-Topic-client-ui)

지역 플래그 showZ(0/1)를 저장합니다. 이 플래그는 렌더링과 연결되지 않습니다. 명령 자체에는 높이 표시가 포함되지 않습니다. 활성 스위치 UI로 설명하면 안 됩니다.

<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](KO-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](KO-UO-Topic-client-ui)

Controls automatic diagnostic output to the Info Window. When silent mode is disabled (`false`), Gump description/query helpers may both return their data and mirror the lines into the Info Window. When silent mode is enabled (`true`), those helpers return data without automatic Info Window output.

<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](KO-UO-Topic-character-Part-4#uo-setstatlockstate)

[캐릭터](KO-UO-Topic-character)

캐릭터 특성의 잠금 상태를 변경하기 위해 서버에 요청을 보냅니다.

<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](KO-UO-Topic-character-Part-4#uo-setstatstate)

[캐릭터](KO-UO-Topic-character)

SetStatLockState 의 별칭.

<a id="api-uo-shardname"></a>
### [UO.ShardName](KO-UO-Topic-client-connection#uo-shardname)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

캐릭터가 현재 연결되어 있는(또는 마지막으로 연결되었던) 샤드의 이름을 반환합니다.

<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](KO-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

ClassicUO에서 실행이 명시적으로 금지된 등록된 호환 이름: NativeSubrutineException을 발생시킵니다. Windows가 종료되지 않습니다. 작업 시스템 종료 명령으로 사용하지 마십시오.

<a id="api-uo-snap"></a>
### [UO.Snap](KO-UO-Topic-client-ui#uo-snap)

[Client UI](KO-UO-Topic-client-ui)

TakeScreenshot를 통해 클라이언트의 스냅샷을 저장합니다. 인수가 없으면 표준 이름인 quality=100 및 includeUi=1가 선택됩니다. 품질은 1~100로 제한됩니다. includeUi는 인터페이스 활성화 여부를 결정합니다. 클라이언트 저장 작업의 결과를 반환합니다.

<a id="api-uo-snoop"></a>
### [UO.Snoop](KO-UO-Topic-skills#uo-snoop)

[스킬](KO-UO-Topic-skills)

개체와 유사하거나 매개변수가 지정되지 않은 경우 십자선으로 표시되는 빈 컨테이너를 엽니다.

<a id="api-uo-sound"></a>
### [UO.Sound](KO-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

sndnumber에 따라 게임 사운드를 재생합니다.

<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](KO-UO-Topic-skills#uo-stealthcnt)

[스킬](KO-UO-Topic-skills)

스텔스 모드에서 캐릭터가 걸은 걸음 수를 반환합니다.

<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

Returns information about the actual product version and embedded ClassicUO / BadNewbie / C# IDE runtime as `[productName, productVersion, clientPath]`. The version is sourced from the current C# IDE product version instead of the old hard-coded compatibility value `1.0`.

<a id="api-uo-Convert.ToString"></a>
### UO.Str

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](KO-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

10분의 1초 안에 저장된 라벨 Timer을 반환합니다. 이 구현에서는 특히 Move() 테스트가 성공할 때 업데이트됩니다. 이는 별도의 애니메이션 프레임 카운터가 아닙니다.

<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](KO-UO-Topic-items-Part-2#uo-ticksuse)

[아이템](KO-UO-Topic-items)

객체 적용을 위해 저장된 라벨 UO.Timer을 반환합니다. 단위는 10분의 1초입니다.

<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](KO-UO-Topic-character-Part-4#uo-togglefly)

[캐릭터](KO-UO-Topic-character)

가고일 캐릭터의 비행 모드를 전환합니다.

<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](KO-UO-Topic-character-Part-5#uo-unsetarm)

[캐릭터](KO-UO-Topic-character)

저장된 무기 세트 Name를 메모리에서 제거합니다.

<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](KO-UO-Topic-containers#uo-unsetcatchbag)

[컨테이너](KO-UO-Topic-containers)

현재의 "캐치백"을 재설정합니다.

<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](KO-UO-Topic-items-Part-2#uo-usefromground)

[아이템](KO-UO-Topic-items)

지면에서 지정된 종류와 색상의 물체를 찾아 사용(double-클릭)합니다.

<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](KO-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[캐릭터](KO-UO-Topic-character)

지정된 모빌의 캐릭터 상태 스크롤(종이인형 창의 캐릭터 상태)을 엽니다.

<a id="api-uo-useproxy"></a>
### [UO.UseProxy](KO-UO-Topic-proxy#uo-useproxy)

[프록시](KO-UO-Topic-proxy)

Compatibility query for proxy mode. The current ClassicUO/C# embedded runtime does not expose a separate proxy transport, so this returns `0` rather than pretending the normal game connection is a proxy.

<a id="api-uo-userec"></a>
### [UO.UseRec](KO-UO-Topic-record-playback#uo-userec)

[녹화/재생](KO-UO-Topic-record-playback)

Replays the command and typed arguments stored by the `UO.SetRec()` recorder through the same legacy compatibility dispatcher. Replay does not consume the recording, so the same action can be executed repeatedly. If no valid recording exists, `UO.UseRec()` performs no action and reports the missing recording in a connected client.

<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](KO-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터에 대한 캐릭터 상태 스크롤러(페이퍼돌 창에서)를 엽니다.

<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](KO-UO-Topic-quests-virtues#uo-usevirtue)

[퀘스트와 미덕](KO-UO-Topic-quests-virtues)

지정된 미덕을 활성화합니다.

<a id="api-uo-version"></a>
### [UO.Version](KO-UO-Topic-diagnostics-introspection#uo-version)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

Prints the real C# product version from the active ClassicUO / BadNewbie / C# IDE client. The value is sourced from the live product-version bridge and is not a hard-coded compatibility placeholder.
