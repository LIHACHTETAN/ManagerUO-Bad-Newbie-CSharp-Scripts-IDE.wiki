[Українська](Runtime-API-24-Persistent-State) · [Русский](RU-Runtime-API-24-Persistent-State) · [English](EN-Runtime-API-24-Persistent-State) · [Deutsch](DE-Runtime-API-24-Persistent-State) · [Français](FR-Runtime-API-24-Persistent-State) · [Italiano](IT-Runtime-API-24-Persistent-State) · [Español](ES-Runtime-API-24-Persistent-State) · [繁體中文](ZH-TW-Runtime-API-24-Persistent-State) · [日本語](JA-Runtime-API-24-Persistent-State) · [한국어](KO-Runtime-API-24-Persistent-State)

# 런타임 API — 지속 상태

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-adddir"></a>
### [UO.AddDir](KO-UO-Topic-movement#uo-adddir)

[이동](KO-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-addfigure"></a>
### [UO.AddFigure](KO-UO-Topic-client-ui#uo-addfigure)

[Client UI](KO-UO-Topic-client-ui)

ClassicUO 세계 지도에 지역 그림을 추가하고 해당 ID를 반환합니다. 수치는 클라이언트 측에 저장되며 게임 서버에는 통보되지 않습니다.


<a id="api-uo-addgate"></a>
### [UO.AddGate](KO-UO-Topic-magic#uo-addgate)

[마법](KO-UO-Topic-magic)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-alarm"></a>
### [UO.Alarm](KO-UO-Topic-sound-visual-environment#uo-alarm)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.

<a id="api-uo-alwaysrun"></a>
### [UO.AlwaysRun](KO-UO-Topic-movement#uo-alwaysrun)

[이동](KO-UO-Topic-movement)

현재 ClassicUO 프로필의 지속적인 실행 설정을 읽거나 변경합니다.


<a id="api-uo-apinameexists"></a>
### [UO.ApiNameExists](KO-UO-Topic-diagnostics-introspection#uo-apinameexists)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

호출되는 네이티브 함수의 이름이 등록되었는지 확인합니다.


<a id="api-uo-apiparameterexists"></a>
### [UO.ApiParameterExists](KO-UO-Topic-diagnostics-introspection#uo-apiparameterexists)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

런타임 값이나 명명된 개체가 등록되어 있는지 확인합니다.


<a id="api-uo-apisignatureexists"></a>
### [UO.ApiSignatureExists](KO-UO-Topic-diagnostics-introspection#uo-apisignatureexists)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

주어진 개수의 인수로 이름 등록을 테스트합니다.


<a id="api-uo-arm"></a>
### [UO.Arm](KO-UO-Topic-character#uo-arm)

[캐릭터](KO-UO-Topic-character)

이전에 저장한 명명된 무기 및 방패 세트를 복원합니다.


<a id="api-uo-autobuy"></a>
### [UO.AutoBuy](KO-UO-Topic-shops-vendors#uo-autobuy)

[상점 및 상인](KO-UO-Topic-shops-vendors)

현재 BadNewbie 프로필의 기본 기본 목록에서 자동 구매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).


<a id="api-uo-autobuyex"></a>
### [UO.AutoBuyEx](KO-UO-Topic-shops-vendors#uo-autobuyex)

[상점 및 상인](KO-UO-Topic-shops-vendors)

현재 BadNewbie 프로필의 기본 기본 목록에서 자동 구매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).


<a id="api-uo-autosell"></a>
### [UO.AutoSell](KO-UO-Topic-shops-vendors#uo-autosell)

[상점 및 상인](KO-UO-Topic-shops-vendors)

현재 BadNewbie 프로필의 기본 기본 목록에서 자동 판매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).


<a id="api-uo-bandageself"></a>
### [UO.BandageSelf](KO-UO-Topic-combat#uo-bandageself)

[전투](KO-UO-Topic-combat)

캐릭터를 UO.Wait-타겟으로 설정하고 배낭에서 선택한 `0x0E21` 유형의 붕대를 사용합니다. 작업은 클라이언트에 의해 전송되고 서버에 의해 비동기적으로 실행됩니다.


<a id="api-uo-booksetheader"></a>
### [UO.BookSetHeader](KO-UO-Topic-books#uo-booksetheader)

[도서](KO-UO-Topic-books)

열려 있는 편집 가능한 책의 제목과 저자를 지정합니다.


<a id="api-uo-bow"></a>
### [UO.Bow](KO-UO-Topic-speech-chat#uo-bow)

[스피치&채팅](KO-UO-Topic-speech-chat)

GameActions.EmoteAction을 통해 활 캐릭터의 동작을 보냅니다.


<a id="api-uo-buy"></a>
### [UO.Buy](KO-UO-Topic-shops-vendors#uo-buy)

[상점 및 상인](KO-UO-Topic-shops-vendors)

현재 BadNewbie 프로필의 기본 기본 목록에서 자동 구매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).


<a id="api-uo-canchangename"></a>
### [UO.CanChangeName](KO-UO-Topic-mobiles#uo-canchangename)

[캐릭터와 생물](KO-UO-Topic-mobiles)

mobile 이름을 바꿀 수 있는 클라이언트의 알려진 표시를 확인합니다.


<a id="api-uo-checklag"></a>
### [UO.CheckLag](KO-UO-Topic-client-connection#uo-checklag)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

할당된 시간 내에 게임 서버로부터 새로운 응답을 받았는지 확인합니다. 네트워크 지연 후 스크립트를 계속하기 전에 편리합니다.


<a id="api-uo-checklos"></a>
### [UO.CheckLOS](KO-UO-Topic-world-geometry#uo-checklos)

[세계 및 기하학](KO-UO-Topic-world-geometry)

CheckPortableLineOfSight를 통해 두 지도 지점 사이의 선의 로컬 통과 가능성을 확인합니다.


<a id="api-uo-circletrans"></a>
### [UO.CircleTrans](KO-UO-Topic-client-ui#uo-circletrans)

[Client UI](KO-UO-Topic-client-ui)

활성 프로필의 투명도 원 설정을 읽거나 변경합니다.


<a id="api-uo-clearfigures"></a>
### [UO.ClearFigures](KO-UO-Topic-client-ui#uo-clearfigures)

[Client UI](KO-UO-Topic-client-ui)

모든 사용자 정의 지도 모양과 해당 런타임 항목을 삭제합니다.


<a id="api-uo-clearinfowindow"></a>
### [UO.ClearInfoWindow](KO-UO-Topic-client-ui#uo-clearinfowindow)

[Client UI](KO-UO-Topic-client-ui)

클라이언트 텍스트 창의 줄을 지웁니다.


<a id="api-uo-closeuo"></a>
### [UO.CloseUO](KO-UO-Topic-client-connection#uo-closeuo)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다.


<a id="api-uo-concolor"></a>
### [UO.ConColor](KO-UO-Topic-client-ui#uo-concolor)

[Client UI](KO-UO-Topic-client-ui)

이 스크립트 런타임의 후속 시스템 메시지에 대해 UO hue를 설정합니다.


<a id="api-uo-connect"></a>
### [UO.Connect](KO-UO-Topic-client-connection#uo-connect)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

현재 클라이언트 세션의 연결 또는 재연결을 요청합니다.


<a id="api-uo-consoleentryreply"></a>
### [UO.ConsoleEntryReply](KO-UO-Topic-menus-context-menus#uo-consoleentryreply)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

MessageManager.SendServerPromptResponse를 통해 활성 서버 프롬프트에 텍스트로 응답합니다.


<a id="api-uo-consoleentryunicodereply"></a>
### [UO.ConsoleEntryUnicodeReply](KO-UO-Topic-menus-context-menus#uo-consoleentryunicodereply)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

MessageManager.SendServerPromptResponse를 통해 활성 서버 프롬프트에 텍스트로 응답합니다.


<a id="api-uo-convertintegertoflags"></a>
### [UO.ConvertIntegerToFlags](KO-UO-Topic-world-geometry#uo-convertintegertoflags)

[세계 및 기하학](KO-UO-Topic-world-geometry)

타일 ​​플래그의 숫자 마스크를 열거형 이름 배열 TileFlag로 구문 분석합니다.


<a id="api-uo-disarm"></a>
### [UO.Disarm](KO-UO-Topic-character#uo-disarm)

[캐릭터](KO-UO-Topic-character)

손에서 무기와 방패를 제거합니다: 레이어 1 및 2. 의류에 영향을 미치지 않습니다.


<a id="api-uo-disconnect"></a>
### [UO.Disconnect](KO-UO-Topic-client-connection#uo-disconnect)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

현재 또는 설치된 클라이언트 전송의 연결을 끊고 다시 연결하기 위한 스크립트를 준비합니다.


<a id="api-uo-dismount"></a>
### [UO.Dismount](KO-UO-Topic-character#uo-dismount)

[캐릭터](KO-UO-Topic-character)

말에서 내려 배낭에 "안장"을 넣으십시오. 말과 관련된 물건입니다.

<a id="api-uo-dist"></a>
### [UO.Dist](KO-UO-Topic-world-geometry#uo-dist)

[세계 및 기하학](KO-UO-Topic-world-geometry)

두 월드 포인트 사이의 셀 거리(절대 차이 X 및 Y 중 가장 큰 값)를 계산합니다.


<a id="api-uo-drag"></a>
### [UO.Drag](KO-UO-Topic-items#uo-drag)

[아이템](KO-UO-Topic-items)

특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.


<a id="api-uo-dump"></a>
### [UO.Dump](KO-UO-Topic-diagnostics-introspection#uo-dump)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다.


<a id="api-uo-dye"></a>
### [UO.Dye](KO-UO-Topic-items#uo-dye)

[아이템](KO-UO-Topic-items)

전송된 컬러링 아이템을 사용합니다. 두 번째 인수는 UO.Wait-target 객체를 미리 설정합니다.


<a id="api-uo-emoteaction"></a>
### [UO.EmoteAction](KO-UO-Topic-speech-chat#uo-emoteaction)

[스피치&채팅](KO-UO-Topic-speech-chat)

캐릭터 액션/애니메이션 문자열 이름을 GameActions.EmoteAction로 보냅니다.


<a id="api-uo-euo2id"></a>
### [UO.EUO2ID](KO-UO-Topic-conversion-compatibility#uo-euo2id)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.


<a id="api-uo-euo2inj"></a>
### [UO.EUO2Inj](KO-UO-Topic-conversion-compatibility#uo-euo2inj)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.


<a id="api-uo-exists"></a>
### [UO.Exists](KO-UO-Topic-items#uo-exists)

[아이템](KO-UO-Topic-items)

클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.


<a id="api-uo-extendedinfo"></a>
### [UO.ExtendedInfo](KO-UO-Topic-diagnostics-introspection#uo-extendedinfo)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

현재 클라이언트 연결 구성의 4개 필드를 반환합니다.


<a id="api-uo-fillinfowindow"></a>
### [UO.FillInfoWindow](KO-UO-Topic-client-ui#uo-fillinfowindow)

[Client UI](KO-UO-Topic-client-ui)

텍스트 창에 한 줄을 추가하여 표시합니다.


<a id="api-uo-fillnewwindow"></a>
### [UO.FillNewWindow](KO-UO-Topic-client-ui#uo-fillnewwindow)

[Client UI](KO-UO-Topic-client-ui)

텍스트 창을 지우고 한 줄을 추가하여 표시합니다.


<a id="api-uo-filterspeech"></a>
### [UO.FilterSpeech](KO-UO-Topic-speech-chat#uo-filterspeech)

[스피치&채팅](KO-UO-Topic-speech-chat)

클라이언트 음성 필터를 활성화하거나 비활성화합니다.


<a id="api-uo-filterweather"></a>
### [UO.FilterWeather](KO-UO-Topic-sound-visual-environment#uo-filterweather)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

클라이언트 날씨 필터를 활성화하거나 비활성화합니다.


<a id="api-uo-flying"></a>
### [UO.Flying](KO-UO-Topic-character#uo-flying)

[캐릭터](KO-UO-Topic-character)

캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.


<a id="api-uo-fontcolor"></a>
### [UO.FontColor](KO-UO-Topic-client-ui#uo-fontcolor)

[Client UI](KO-UO-Topic-client-ui)

hue를 이 스크립트의 후속 로컬 UO.UOAMessage로 설정합니다. 캐릭터의 음성 색상, 일반 UO.Print, InfoFindList 또는 IDE 테마를 변경하지 않습니다.


<a id="api-uo-forget"></a>
### [UO.Forget](KO-UO-Topic-items#uo-forget)

[아이템](KO-UO-Topic-items)

메시지 없이 런타임 개체에서 저장된 이름을 제거합니다.


<a id="api-uo-foundedparamid"></a>
### [UO.FoundedParamId](KO-UO-Topic-journal#uo-foundedparamid)

[Journal](KO-UO-Topic-journal)

일치하는 검색 패턴 대안의 수를 반환합니다.


<a id="api-uo-frozen"></a>
### [UO.Frozen](KO-UO-Topic-character#uo-frozen)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-funrunning"></a>
### [UO.FunRunning](KO-UO-Topic-scripts-runtime#uo-funrunning)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

등록된 지정된 이름의 C#-콜백이 실행되는지 확인합니다. 결과 1는 수동 일시 중지를 활성화합니다. 완료되거나 취소된 작업은 0를 제공합니다.


<a id="api-uo-gameserveripstring"></a>
### [UO.GameServerIPString](KO-UO-Topic-client-connection#uo-gameserveripstring)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

클라이언트의 전역 설정에서 구성된 서버 주소를 읽습니다.


<a id="api-uo-getaltname"></a>
### [UO.GetAltName](KO-UO-Topic-items#uo-getaltname)

[아이템](KO-UO-Topic-items)

클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다.


<a id="api-uo-getautobuydelay"></a>
### [UO.GetAutoBuyDelay](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

[상점 및 상인](KO-UO-Topic-shops-vendors)

고객 프로필에서 현재 자동 구매 지연을 읽습니다.


<a id="api-uo-getautoselldelay"></a>
### [UO.GetAutoSellDelay](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

[상점 및 상인](KO-UO-Topic-shops-vendors)

고객 프로필에서 현재 자동 판매 지연을 읽습니다.


<a id="api-uo-getbuffbarinfo"></a>
### [UO.GetBuffBarInfo](KO-UO-Topic-buffs-effects#uo-getbuffbarinfo)

[버프 및 효과](KO-UO-Topic-buffs-effects)

현재 캐릭터의 버프 아이콘 스냅샷을 반환합니다.


<a id="api-uo-getcliloc"></a>
### [UO.GetCliloc](KO-UO-Topic-localization#uo-getcliloc)

[현지화](KO-UO-Topic-localization)

OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.


<a id="api-uo-getclilocbyid"></a>
### [UO.GetClilocByID](KO-UO-Topic-localization#uo-getclilocbyid)

[현지화](KO-UO-Topic-localization)

게임 파일의 cliloc 템플릿을 변환하고 전달된 매개변수를 대체합니다.


<a id="api-uo-getcolor"></a>
### [UO.GetColor](KO-UO-Topic-items#uo-getcolor)

[아이템](KO-UO-Topic-items)

hue 개체를 읽고 16진수 문자열로 형식을 지정합니다.


<a id="api-uo-getcontent"></a>
### [UO.GetContent](KO-UO-Topic-containers#uo-getcontent)

[컨테이너](KO-UO-Topic-containers)

컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다.


<a id="api-uo-getdex"></a>
### [UO.GetDex](KO-UO-Topic-character#uo-getdex)

[캐릭터](KO-UO-Topic-character)

캐릭터의 현재 민첩성(Dexterity, DEX)을 읽어옵니다.


<a id="api-uo-getdir"></a>
### [UO.GetDir](KO-UO-Topic-movement#uo-getdir)

[이동](KO-UO-Topic-movement)

클라이언트 모델에서 캐릭터 방향을 읽습니다.


<a id="api-uo-geteasyuo"></a>
### [UO.GetEasyUO](KO-UO-Topic-profiles-configuration#uo-geteasyuo)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

사용자의 Windows 레지스트리 EasyUO에서 문자열을 읽습니다.


<a id="api-uo-getflags"></a>
### [UO.GetFlags](KO-UO-Topic-items#uo-getflags)

[아이템](KO-UO-Topic-items)

알려진 로컬 개체에서 Entity.Flags 비트마스크를 읽습니다.


<a id="api-uo-getflying"></a>
### [UO.GetFlying](KO-UO-Topic-character-Part-2#uo-getflying)

[캐릭터](KO-UO-Topic-character)

캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.


<a id="api-uo-getfrozen"></a>
### [UO.GetFrozen](KO-UO-Topic-character-Part-2#uo-getfrozen)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-getgraphic"></a>
### [UO.GetGraphic](KO-UO-Topic-items#uo-getgraphic)

[아이템](KO-UO-Topic-items)

항목의 graphic 또는 문자의 body을 읽고 16진수 텍스트로 반환합니다.


<a id="api-uo-getinfo"></a>
### [UO.GetInfo](KO-UO-Topic-diagnostics-introspection#uo-getinfo)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

정확한 문자 선택기에 대해서만 문자 이름을 반환합니다.


<a id="api-uo-getint"></a>
### [UO.GetInt](KO-UO-Topic-character-Part-2#uo-getint)

[캐릭터](KO-UO-Topic-character)

캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.


<a id="api-uo-getlocked"></a>
### [UO.GetLocked](KO-UO-Topic-items#uo-getlocked)

[아이템](KO-UO-Topic-items)

mobile 마비를 확인합니다.


<a id="api-uo-getmapcell"></a>
### [UO.GetMapCell](KO-UO-Topic-world-geometry#uo-getmapcell)

[세계 및 기하학](KO-UO-Topic-world-geometry)

하나의 지도 사각형에서 graphic, 높이 및 토지 플래그를 읽습니다.


<a id="api-uo-getmobile"></a>
### [UO.GetMobile](KO-UO-Topic-mobiles#uo-getmobile)

[캐릭터와 생물](KO-UO-Topic-mobiles)

부동산에 대한 간략한 기록을 하나씩 수집합니다 ID.


<a id="api-uo-getmobiles"></a>
### [UO.GetMobiles](KO-UO-Topic-mobiles#uo-getmobiles)

[캐릭터와 생물](KO-UO-Topic-mobiles)

일치하는 로드된 문자/NPC의 배열 ID을 가져옵니다. 스크립트가 여러 대상을 확인하거나, 자체 대상을 선택하거나, 환경을 계산하거나, 작업 전에 자체 조건을 추가해야 할 때 필요합니다.


<a id="api-uo-getname"></a>
### [UO.GetName](KO-UO-Topic-items#uo-getname)

[아이템](KO-UO-Topic-items)

클라이언트가 알고 있는 아이템이나 캐릭터의 이름을 읽습니다.


<a id="api-uo-getparalisa"></a>
### [UO.GetParalisa](KO-UO-Topic-character-Part-2#uo-getparalisa)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-getparalysed"></a>
### [UO.GetParalysed](KO-UO-Topic-character-Part-2#uo-getparalysed)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-getparalyzed"></a>
### [UO.GetParalyzed](KO-UO-Topic-character-Part-2#uo-getparalyzed)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-getparent"></a>
### [UO.GetParent](KO-UO-Topic-containers#uo-getparent)

[컨테이너](KO-UO-Topic-containers)

항목의 직계 상위 항목을 읽습니다.


<a id="api-uo-getprice"></a>
### [UO.GetPrice](KO-UO-Topic-shops-vendors#uo-getprice)

[상점 및 상인](KO-UO-Topic-shops-vendors)

serial 항목에 대해 클라이언트에게 알려진 Item.Price를 읽습니다.


<a id="api-uo-getquantity"></a>
### [UO.GetQuantity](KO-UO-Topic-items#uo-getquantity)

[아이템](KO-UO-Topic-items)

하나의 항목 스택에 있는 단위 수를 읽습니다.


<a id="api-uo-getquestarrow"></a>
### [UO.GetQuestArrow](KO-UO-Topic-quests-virtues#uo-getquestarrow)

[퀘스트와 미덕](KO-UO-Topic-quests-virtues)

서버 작업 화살표의 위치를 ​​읽습니다. 서버에서 수신한 화살표가 가리키는 위치를 스크립트가 알 수 있도록 합니다. Track 명령을 읽지 않습니다.


<a id="api-uo-getresist"></a>
### [UO.GetResist](KO-UO-Topic-character-Part-2#uo-getresist)

[캐릭터](KO-UO-Topic-character)

숫자 또는 문자열 선택기를 사용하여 캐릭터의 저항 중 하나를 읽습니다.


<a id="api-uo-getrun"></a>
### [UO.GetRun](KO-UO-Topic-movement#uo-getrun)

[이동](KO-UO-Topic-movement)

마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.


<a id="api-uo-getstatlockstate"></a>
### [UO.GetStatLockState](KO-UO-Topic-character-Part-3#uo-getstatlockstate)

[캐릭터](KO-UO-Topic-character)

국부적인 특성 변화 모드를 읽습니다.


<a id="api-uo-getstr"></a>
### [UO.GetStr](KO-UO-Topic-character-Part-3#uo-getstr)

[캐릭터](KO-UO-Topic-character)

캐릭터의 현재 파워(Strength, Str)를 읽어옵니다.


<a id="api-uo-getsurfacez"></a>
### [UO.GetSurfaceZ](KO-UO-Topic-world-geometry#uo-getsurfacez)

[세계 및 기하학](KO-UO-Topic-world-geometry)

셀 내 지표면의 평균 높이를 읽습니다.


<a id="api-uo-gettitle"></a>
### [UO.GetTitle](KO-UO-Topic-character-Part-3#uo-gettitle)

[캐릭터](KO-UO-Topic-character)

클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다.


<a id="api-uo-gettooltip"></a>
### [UO.GetTooltip](KO-UO-Topic-items#uo-gettooltip)

[아이템](KO-UO-Topic-items)

OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.


<a id="api-uo-gettooltiprec"></a>
### [UO.GetTooltipRec](KO-UO-Topic-items#uo-gettooltiprec)

[아이템](KO-UO-Topic-items)

구조화된 속성을 읽습니다: cliloc ID 및 각 항목의 매개변수 OPL.


<a id="api-uo-getusercodepage"></a>
### [UO.GetUserCodepage](KO-UO-Topic-localization#uo-getusercodepage)

[현지화](KO-UO-Topic-localization)

프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.


<a id="api-uo-getword"></a>
### [UO.GetWord](KO-UO-Topic-files-json-data#uo-getword)

[파일 / JSON / 데이터](KO-UO-Topic-files-json-data)

텍스트에서 단일 단어나 필드를 가져옵니다. 좌표, 우선순위 목록 또는 저장된 스크립트 설정을 구문 분석하는 데 유용합니다.


<a id="api-uo-ground"></a>
### [UO.Ground](KO-UO-Topic-containers#uo-ground)

[컨테이너](KO-UO-Topic-containers)

검색 컨테이너 매개변수 또는 전송 대상에 대한 특수 토지 지정자를 반환합니다.


<a id="api-uo-help"></a>
### [UO.Help](KO-UO-Topic-diagnostics-introspection#uo-help)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-helprequest"></a>
### [UO.HelpRequest](KO-UO-Topic-client-ui#uo-helprequest)

[Client UI](KO-UO-Topic-client-ui)

서버 도움말 메뉴를 요청합니다.


<a id="api-uo-hex2int"></a>
### [UO.Hex2Int](KO-UO-Topic-conversion-compatibility#uo-hex2int)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

숫자 값이나 숫자 텍스트를 int로 변환합니다.


<a id="api-uo-http-body"></a>
### [UO.HTTP_Body](KO-UO-Topic-http#uo-http_body)

[HTTP](KO-UO-Topic-http)

이 스크립트의 마지막 HTTP 응답 텍스트를 읽습니다. 예를 들어 HTTP_Get 후에 설정으로 JSON를 구문 분석하거나 서비스 응답을 예상 문자열과 비교할 수 있습니다. 판독 자체는 네트워크로 이동하지 않습니다.


<a id="api-uo-http-get"></a>
### [UO.HTTP_Get](KO-UO-Topic-http#uo-http_get)

[HTTP](KO-UO-Topic-http)

HTTP/HTTPS에 데이터를 로드합니다. 서비스에서 설정을 읽거나 파일을 수신하는 데 적합합니다. 게임 연결을 관리하거나 다운로드한 코드를 실행하지 않습니다.


<a id="api-uo-http-header"></a>
### [UO.HTTP_Header](KO-UO-Topic-http#uo-http_header)

[HTTP](KO-UO-Topic-http)

이 스크립트의 마지막 HTTP 응답 헤더(예: Content-Type)를 읽어 선언된 데이터 형식을 찾습니다. 이는 응답 본문, 요청 헤더 또는 숫자 코드 HTTP이 아닙니다.


<a id="api-uo-http-post"></a>
### [UO.HTTP_Post](KO-UO-Topic-http#uo-http_post)

[HTTP](KO-UO-Topic-http)

POST 메서드를 사용하여 HTTP 서비스에 텍스트를 보내고 응답 텍스트를 반환합니다. 예를 들어 스크립트는 경로 중지를 보고할 수 있습니다. 이는 이미 만들어진 Telegram/Discord 명령이 아닙니다. 해당 프로토콜, 인증 및 요청 형식은 별도의 지원이 필요합니다.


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

EasyUO의 경우 32비트 숫자 serial를 문자 A..Z로 인코딩합니다.


<a id="api-uo-inparty"></a>
### [UO.InParty](KO-UO-Topic-party#uo-inparty)

[파티](KO-UO-Topic-party)

클라이언트의 파티 상태를 기준으로 현재 그룹의 존재 여부를 확인합니다.


<a id="api-uo-int"></a>
### [UO.Int](KO-UO-Topic-character-Part-3#uo-int)

[캐릭터](KO-UO-Topic-character)

캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.


<a id="api-uo-int2hex"></a>
### [UO.Int2Hex](KO-UO-Topic-conversion-compatibility#uo-int2hex)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

int 형식을 16진수 serial 문자열로 지정합니다.


<a id="api-uo-invitetoparty"></a>
### [UO.InviteToParty](KO-UO-Topic-party#uo-invitetoparty)

[파티](KO-UO-Topic-party)

그룹에 가입할 캐릭터의 초대를 요청합니다.


<a id="api-uo-isfemale"></a>
### [UO.IsFemale](KO-UO-Topic-character-Part-3#uo-isfemale)

[캐릭터](KO-UO-Topic-character)

여성 성별 속성 mobile을 확인합니다.


<a id="api-uo-isflying"></a>
### [UO.IsFlying](KO-UO-Topic-character-Part-3#uo-isflying)

[캐릭터](KO-UO-Topic-character)

캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.


<a id="api-uo-isfrozen"></a>
### [UO.IsFrozen](KO-UO-Topic-character-Part-3#uo-isfrozen)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-ishouse"></a>
### [UO.IsHouse](KO-UO-Topic-multis-houses#uo-ishouse)

[다세대 및 주택](KO-UO-Topic-multis-houses)

로드된 개체(집, 배 또는 기타 다중 타일 구조)에 대한 다중 플래그를 확인합니다.


<a id="api-uo-ismovable"></a>
### [UO.IsMovable](KO-UO-Topic-items#uo-ismovable)

[아이템](KO-UO-Topic-items)

클래식 UO 선택 규칙을 사용하여 알려진 항목의 이식성의 로컬 징후를 확인합니다.


<a id="api-uo-isparalysed"></a>
### [UO.IsParalysed](KO-UO-Topic-character-Part-3#uo-isparalysed)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-isparalyzed"></a>
### [UO.IsParalyzed](KO-UO-Topic-character-Part-3#uo-isparalyzed)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-isrunning"></a>
### [UO.IsRunning](KO-UO-Topic-movement#uo-isrunning)

[이동](KO-UO-Topic-movement)

마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.


<a id="api-uo-isyellowhits"></a>
### [UO.IsYellowHits](KO-UO-Topic-character-Part-3#uo-isyellowhits)

[캐릭터](KO-UO-Topic-character)

노란색 체력 바 플래그 mobile를 확인합니다.


<a id="api-uo-keypress"></a>
### [UO.KeyPress](KO-UO-Topic-mouse-keyboard#uo-keypress)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

하나 이상의 가상 키 누르기를 합성합니다.


<a id="api-uo-launch"></a>
### [UO.Launch](KO-UO-Topic-scripts-runtime#uo-launch)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-light"></a>
### [UO.Light](KO-UO-Topic-sound-visual-environment#uo-light)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

클라이언트의 전체 조명을 로컬로 설정합니다.


<a id="api-uo-lineid"></a>
### [UO.LineID](KO-UO-Topic-journal#uo-lineid)

[Journal](KO-UO-Topic-journal)

선택한 저널 항목의 저자의 숫자 serial를 반환합니다.


<a id="api-uo-lineindex"></a>
### [UO.LineIndex](KO-UO-Topic-journal#uo-lineindex)

[Journal](KO-UO-Topic-journal)

선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.


<a id="api-uo-linename"></a>
### [UO.LineName](KO-UO-Topic-journal#uo-linename)

[Journal](KO-UO-Topic-journal)

선택한 분개 항목의 저자 이름을 반환합니다.


<a id="api-uo-losoptions"></a>
### [UO.LOSOptions](KO-UO-Topic-world-geometry-Part-2#uo-losoptions)

[세계 및 기하학](KO-UO-Topic-world-geometry)

로컬 매개변수 마스크 LOS 런타임을 읽거나 저장합니다.


<a id="api-uo-mfgi"></a>
### [UO.MFGI](KO-UO-Topic-search-Part-2#uo-mfgi)

[검색](KO-UO-Topic-search)

현재 검색 결과 목록을 인쇄합니다.


<a id="api-uo-mobilecanberenamed"></a>
### [UO.MobileCanBeRenamed](KO-UO-Topic-mobiles#uo-mobilecanberenamed)

[캐릭터와 생물](KO-UO-Topic-mobiles)

mobile 이름을 바꿀 수 있는 클라이언트의 알려진 표시를 확인합니다.


<a id="api-uo-morph"></a>
### [UO.Morph](KO-UO-Topic-client-ui#uo-morph)

[Client UI](KO-UO-Topic-client-ui)

현재 캐릭터의 graphic를 로컬에서 변경합니다.


<a id="api-uo-msg"></a>
### [UO.Msg](KO-UO-Topic-speech-chat#uo-msg)

[스피치&채팅](KO-UO-Topic-speech-chat)

스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.


<a id="api-uo-opendoor"></a>
### [UO.OpenDoor](KO-UO-Topic-movement-Part-2#uo-opendoor)

[이동](KO-UO-Topic-movement)

캐릭터에게 문을 열어달라고 요청합니다.


<a id="api-uo-paralyzed"></a>
### [UO.Paralyzed](KO-UO-Topic-character-Part-4#uo-paralyzed)

[캐릭터](KO-UO-Topic-character)

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.


<a id="api-uo-partyacceptinvite"></a>
### [UO.PartyAcceptInvite](KO-UO-Topic-party#uo-partyacceptinvite)

[파티](KO-UO-Topic-party)

저장된 그룹 초대를 수락합니다.


<a id="api-uo-partycanlootme"></a>
### [UO.PartyCanLootMe](KO-UO-Topic-party#uo-partycanlootme)

[파티](KO-UO-Topic-party)

파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.


<a id="api-uo-partydeclineinvite"></a>
### [UO.PartyDeclineInvite](KO-UO-Topic-party#uo-partydeclineinvite)

[파티](KO-UO-Topic-party)

저장된 그룹 초대를 거절합니다.


<a id="api-uo-partyleave"></a>
### [UO.PartyLeave](KO-UO-Topic-party#uo-partyleave)

[파티](KO-UO-Topic-party)

현재 캐릭터에게 그룹 탈퇴를 요청합니다.


<a id="api-uo-picking"></a>
### [UO.Picking](KO-UO-Topic-items-Part-2#uo-picking)

[아이템](KO-UO-Topic-items)

클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.


<a id="api-uo-playwav"></a>
### [UO.PlayWav](KO-UO-Topic-sound-visual-environment#uo-playwav)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

로컬 오디오 파일을 재생합니다.


<a id="api-uo-predictedx"></a>
### [UO.PredictedX](KO-UO-Topic-movement-Part-2#uo-predictedx)

[이동](KO-UO-Topic-movement)

캐릭터가 이미 대기 중인 단계 이후에 예측된 X 좌표를 읽습니다.


<a id="api-uo-predictedy"></a>
### [UO.PredictedY](KO-UO-Topic-movement-Part-2#uo-predictedy)

[이동](KO-UO-Topic-movement)

캐릭터가 이미 대기 중인 단계 이후에 예측된 Y 좌표를 읽습니다.


<a id="api-uo-predictedz"></a>
### [UO.PredictedZ](KO-UO-Topic-movement-Part-2#uo-predictedz)

[이동](KO-UO-Topic-movement)

캐릭터가 이미 대기열에 넣은 단계 이후에 예측된 Z 높이를 읽습니다.


<a id="api-uo-press"></a>
### [UO.Press](KO-UO-Topic-mouse-keyboard#uo-press)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

하나 이상의 가상 키 누르기를 합성합니다.


<a id="api-uo-proxyip"></a>
### [UO.ProxyIP](KO-UO-Topic-proxy#uo-proxyip)

[프록시](KO-UO-Topic-proxy)

연결하기 전에 현재 프로필의 프록시 주소를 읽어 선택한 경로를 확인합니다.


<a id="api-uo-proxyport"></a>
### [UO.ProxyPort](KO-UO-Topic-proxy#uo-proxyport)

[프록시](KO-UO-Topic-proxy)

현재 프로필의 프록시 포트를 읽어 주소/포트 쌍을 확인합니다.


<a id="api-uo-questrequest"></a>
### [UO.QuestRequest](KO-UO-Topic-quests-virtues#uo-questrequest)

[퀘스트와 미덕](KO-UO-Topic-quests-virtues)

서버작업 메뉴를 요청합니다.


<a id="api-uo-random"></a>
### [UO.Random](KO-UO-Topic-files-json-data#uo-random)

[파일 / JSON / 데이터](KO-UO-Topic-files-json-data)

임의의 정수를 반환합니다. 새로운 양식 UO.Random(min, max)는 최소부터 최대까지의 숫자를 선택합니다. 이전 형식 UO.Random(max)은 그대로 유지됩니다. 즉, 0에서 max−1까지 선택됩니다. 결과는 변수에 저장되어 지연, 좌표, 인덱스 또는 조건으로 사용될 수 있습니다.


<a id="api-uo-rename"></a>
### [UO.Rename](KO-UO-Topic-mobiles#uo-rename)

[캐릭터와 생물](KO-UO-Topic-mobiles)

캐릭터/펫 이름 변경을 요청합니다.


<a id="api-uo-renamemobile"></a>
### [UO.RenameMobile](KO-UO-Topic-mobiles#uo-renamemobile)

[캐릭터와 생물](KO-UO-Topic-mobiles)

캐릭터/펫 이름 변경을 요청합니다.


<a id="api-uo-requeststats"></a>
### [UO.RequestStats](KO-UO-Topic-character-Part-4#uo-requeststats)

[캐릭터](KO-UO-Topic-character)

serial로 캐릭터의 상태를 요청합니다.


<a id="api-uo-resend"></a>
### [UO.Resend](KO-UO-Topic-client-connection#uo-resend)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

세계를 다시 동기화하라는 요청을 보냅니다.


<a id="api-uo-salute"></a>
### [UO.Salute](KO-UO-Topic-speech-chat#uo-salute)

[스피치&채팅](KO-UO-Topic-speech-chat)

인사말 애니메이션을 요청합니다.


<a id="api-uo-scanint"></a>
### [UO.ScanInt](KO-UO-Topic-conversion-compatibility#uo-scanint)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

문자열의 position에서 시작하여 첫 번째 부호 있는 double/hex 숫자를 찾습니다.


<a id="api-uo-set"></a>
### [UO.Set](KO-UO-Topic-profiles-configuration#uo-set)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

세 가지 레거시 설정 중 하나를 변경합니다.


<a id="api-uo-setarextparams"></a>
### [UO.SetARExtParams](KO-UO-Topic-character-Part-4#uo-setarextparams)

[캐릭터](KO-UO-Topic-character)

샤드 목록에서 서버를 지정하고 후속 로그인을 위한 캐릭터를 지정합니다. 동일한 계정의 특정 캐릭터로 스크립트를 다시 연결해야 할 때 유용합니다.


<a id="api-uo-setarm"></a>
### [UO.SetArm](KO-UO-Topic-character-Part-4#uo-setarm)

[캐릭터](KO-UO-Topic-character)

명명된 세트의 현재 무기와 방패를 기억합니다.


<a id="api-uo-setautobuydelay"></a>
### [UO.SetAutoBuyDelay](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

[상점 및 상인](KO-UO-Topic-shops-vendors)

자동 구매 지연을 설정하고 현재 프로필을 저장합니다.


<a id="api-uo-setautoselldelay"></a>
### [UO.SetAutoSellDelay](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

[상점 및 상인](KO-UO-Topic-shops-vendors)

자동 판매 지연을 설정하고 현재 프로필을 저장합니다.


<a id="api-uo-setbadlocation"></a>
### [UO.SetBadLocation](KO-UO-Topic-search-Part-2#uo-setbadlocation)

[검색](KO-UO-Topic-search)

다음 경로 MoveXY, MoveXYZ에 대한 금지 셀 목록에 X/Y를 추가하고 GetPathArray/GetPathArray3D를 요청합니다.


<a id="api-uo-setcatchbag"></a>
### [UO.SetCatchBag](KO-UO-Topic-containers#uo-setcatchbag)

[컨테이너](KO-UO-Topic-containers)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-setdefault"></a>
### [UO.SetDefault](KO-UO-Topic-profiles-configuration#uo-setdefault)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

런타임 상태에 명명된 별칭 serial을 저장합니다.


<a id="api-uo-seteasyuo"></a>
### [UO.SetEasyUO](KO-UO-Topic-profiles-configuration#uo-seteasyuo)

[프로필 및 구성](KO-UO-Topic-profiles-configuration)

Windows 레지스트리 EasyUO에 문자열 값을 씁니다.


<a id="api-uo-setevent"></a>
### [UO.SetEvent](KO-UO-Topic-scripts-runtime#uo-setevent)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

캐릭터 상태 변화 모니터링을 활성화 또는 비활성화하고 일회성 또는 반복 반응을 선택할 수 있습니다. 예를 들어, 사망 후 남은 대상을 한 번 취소하거나 체력 부족 경고를 받을 수 있습니다. 핸들러는 조건과 별도로 지정됩니다. 메인 스크립트는 계속해서 UO.Wait를 실행해야 합니다.


<a id="api-uo-seteventproc"></a>
### [UO.SetEventProc](KO-UO-Topic-scripts-runtime#uo-seteventproc)

[스크립트 및 런타임](KO-UO-Topic-scripts-runtime)

관찰된 상태가 변경될 때 클라이언트가 실행할 절차를 지정합니다. 예를 들어 체력이 손실되거나 마나가 변경되거나 새로운 mobile가 나타나는 경우입니다. 메인 사이클에서 반응을 분리할 수 있습니다. 등록 자체는 아무것도 실행하지 않습니다. 기본 스크립트는 활성 상태로 유지되어야 합니다. C#-제어점, WaitAsync 및 UO.Wait가 이벤트를 처리합니다.


<a id="api-uo-setrec"></a>
### [UO.SetRec](KO-UO-Topic-record-playback#uo-setrec)

[녹화/재생](KO-UO-Topic-record-playback)

다음 레거시 명령 UO의 기록을 준비합니다.


<a id="api-uo-setseason"></a>
### [UO.SetSeason](KO-UO-Topic-sound-visual-environment#uo-setseason)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

표시된 계절을 로컬에서 변경합니다.


<a id="api-uo-setshowz"></a>
### [UO.SetShowZ](KO-UO-Topic-client-ui#uo-setshowz)

[Client UI](KO-UO-Topic-client-ui)

로컬 플래그 showZ 런타임을 변경합니다.


<a id="api-uo-setsilentmode"></a>
### [UO.SetSilentMode](KO-UO-Topic-client-ui#uo-setsilentmode)

[Client UI](KO-UO-Topic-client-ui)

로컬 플래그 SilentMode 런타임을 변경합니다.


<a id="api-uo-setstatlockstate"></a>
### [UO.SetStatLockState](KO-UO-Topic-character-Part-4#uo-setstatlockstate)

[캐릭터](KO-UO-Topic-character)

특성 모드로의 변경을 요청합니다.


<a id="api-uo-setstatstate"></a>
### [UO.SetStatState](KO-UO-Topic-character-Part-4#uo-setstatstate)

[캐릭터](KO-UO-Topic-character)

특성 모드로의 변경을 요청합니다.


<a id="api-uo-shardname"></a>
### [UO.ShardName](KO-UO-Topic-client-connection#uo-shardname)

[클라이언트 및 연결](KO-UO-Topic-client-connection)

샤드 이름을 읽습니다.


<a id="api-uo-shutdownwindows"></a>
### [UO.ShutdownWindows](KO-UO-Topic-conversion-compatibility#uo-shutdownwindows)

[변환 및 호환성](KO-UO-Topic-conversion-compatibility)

스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.


<a id="api-uo-snap"></a>
### [UO.Snap](KO-UO-Topic-client-ui#uo-snap)

[Client UI](KO-UO-Topic-client-ui)

클라이언트 그래픽 창의 스냅샷을 저장합니다.


<a id="api-uo-snoop"></a>
### [UO.Snoop](KO-UO-Topic-skills#uo-snoop)

[스킬](KO-UO-Topic-skills)

일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.


<a id="api-uo-sound"></a>
### [UO.Sound](KO-UO-Topic-sound-visual-environment#uo-sound)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

클라이언트 리소스의 ID에서 사운드를 재생합니다.


<a id="api-uo-stealthcnt"></a>
### [UO.StealthCnt](KO-UO-Topic-skills#uo-stealthcnt)

[스킬](KO-UO-Topic-skills)

캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.


<a id="api-uo-stealthinfo"></a>
### [UO.ClientInfo](KO-UO-Topic-diagnostics-introspection#uo-clientinfo)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

실행 중인 클라이언트에 대한 간략한 정보를 읽습니다.


<a id="api-uo-Convert.ToString"></a>
### UO.Str

[캐릭터](KO-UO-Topic-character)

Reads or changes the requested mobile/player stat/state through the current ClassicUO world model and registered API bridge.

<a id="api-uo-ticksanim"></a>
### [UO.TicksAnim](KO-UO-Topic-sound-visual-environment#uo-ticksanim)

[Sound & Visual Environment](KO-UO-Topic-sound-visual-environment)

저장된 마크 TicksAnim를 읽습니다.


<a id="api-uo-ticksuse"></a>
### [UO.TicksUse](KO-UO-Topic-items-Part-2#uo-ticksuse)

[아이템](KO-UO-Topic-items)

저장된 마크 TicksUse를 읽습니다.


<a id="api-uo-togglefly"></a>
### [UO.ToggleFly](KO-UO-Topic-character-Part-4#uo-togglefly)

[캐릭터](KO-UO-Topic-character)

자신의 가고일 비행을 지상에서 비행으로, 비행에서 지상으로 전환하도록 요청합니다. 이는 액션이며, UO.Flying()는 상태만 확인합니다. 이 명령은 특정 모드가 필요한 경로 이전에 유용합니다.


<a id="api-uo-unsetarm"></a>
### [UO.UnsetArm](KO-UO-Topic-character-Part-5#uo-unsetarm)

[캐릭터](KO-UO-Topic-character)

캐릭터를 무장 해제하지 않고 명명된 무기 세트에 대한 항목을 제거합니다.


<a id="api-uo-unsetcatchbag"></a>
### [UO.UnsetCatchBag](KO-UO-Topic-containers#uo-unsetcatchbag)

[컨테이너](KO-UO-Topic-containers)

Grab에 대한 수신 컨테이너를 지웁니다.


<a id="api-uo-usefromground"></a>
### [UO.UseFromGround](KO-UO-Topic-items-Part-2#uo-usefromground)

[아이템](KO-UO-Topic-items)

지상/세계에서 주어진 graphic의 객체를 검색하고 즉시 해당 애플리케이션을 호출합니다. 일반적으로 배낭을 여는 등 가까운 물체에 사용됩니다. 이 런타임의 중요한 기능: 검색은 FindType를 기반으로 하며 동일한 body로 mobile도 찾을 수 있습니다. 이는 엄밀히 말하면 항목만 선택하는 것이 아닙니다. 명시적인 반경과 가장 가까운 선택 항목이 있는 항목의 경우 UseType(..., ground, ...)를 사용하세요.


<a id="api-uo-useotherpaperdollscroll"></a>
### [UO.UseOtherPaperdollScroll](KO-UO-Topic-character-Part-5#uo-useotherpaperdollscroll)

[캐릭터](KO-UO-Topic-character)

브리지를 통해 지정된 serial을 사용합니다.UseObject, 일반적으로 캐릭터의 종이인형을 엽니다.


<a id="api-uo-useproxy"></a>
### [UO.UseProxy](KO-UO-Topic-proxy#uo-useproxy)

[프록시](KO-UO-Topic-proxy)

이 세션이 프록시를 통해 연결되도록 구성되었는지 확인합니다.


<a id="api-uo-userec"></a>
### [UO.UseRec](KO-UO-Topic-record-playback#uo-userec)

[녹화/재생](KO-UO-Topic-record-playback)

저장된 레거시 명령 UO을 반복합니다.


<a id="api-uo-useselfpaperdollscroll"></a>
### [UO.UseSelfPaperdollScroll](KO-UO-Topic-character-Part-5#uo-useselfpaperdollscroll)

[캐릭터](KO-UO-Topic-character)

현재 캐릭터를 사용하며 일반적으로 종이인형을 엽니다.


<a id="api-uo-usevirtue"></a>
### [UO.UseVirtue](KO-UO-Topic-quests-virtues#uo-usevirtue)

[퀘스트와 미덕](KO-UO-Topic-quests-virtues)

미덕의 적용을 요청합니다.


<a id="api-uo-version"></a>
### [UO.Version](KO-UO-Topic-diagnostics-introspection#uo-version)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

제품의 이름과 런타임 버전을 인쇄합니다.
<!-- EXECUTION-OWNERSHIP -->

## 실행 상태와 게임 설정

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

GUI의 C# IDE 체크 상자는 편집기만 제어하며 엔진 실행은 제어하지 않습니다. Manager의 명시적인 세션 모듈 권한은 별도 제어입니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)
