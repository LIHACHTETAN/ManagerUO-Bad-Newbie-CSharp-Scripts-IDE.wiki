[Українська](Runtime-API-04-Gumps-and-Menus) · [Русский](RU-Runtime-API-04-Gumps-and-Menus) · [English](EN-Runtime-API-04-Gumps-and-Menus) · [Deutsch](DE-Runtime-API-04-Gumps-and-Menus) · [Français](FR-Runtime-API-04-Gumps-and-Menus) · [Italiano](IT-Runtime-API-04-Gumps-and-Menus) · [Español](ES-Runtime-API-04-Gumps-and-Menus) · [繁體中文](ZH-TW-Runtime-API-04-Gumps-and-Menus) · [日本語](JA-Runtime-API-04-Gumps-and-Menus) · [한국어](KO-Runtime-API-04-Gumps-and-Menus)

# 런타임 API - 검프 및 메뉴

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-automenu"></a>
### [UO.AutoMenu](KO-UO-Topic-menus-context-menus#uo-automenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

영구 메뉴 후크 등록: 적절한 캡션이 있는 서버 메뉴가 나타나면 클라이언트는 적절한 항목을 선택합니다. 호출은 메뉴를 열지 않으며 동기적으로 기다리지 않습니다.


<a id="api-uo-cancelallmenuhooks"></a>
### [UO.CancelAllMenuHooks](KO-UO-Topic-menus-context-menus#uo-cancelallmenuhooks)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

이전 클라이언트 서버 메뉴에서 등록된 모든 자동 후크를 제거합니다.


<a id="api-uo-cancelgump"></a>
### [UO.CancelGump](KO-UO-Topic-gumps#uo-cancelgump)

[Gump 창](KO-UO-Topic-gumps)

호환 가능한 리졸버 CloseSimpleGump를 통해 선택한 서버 Gump를 닫습니다.


<a id="api-uo-cancelmenu"></a>
### [UO.CancelMenu](KO-UO-Topic-menus-context-menus#uo-cancelmenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

이전 클라이언트 서버 메뉴에서 등록된 모든 자동 후크를 제거합니다.


<a id="api-uo-closeclientgump"></a>
### [UO.CloseClientGump](KO-UO-Topic-gumps#uo-closeclientgump)

[Gump 창](KO-UO-Topic-gumps)

ServerSerial가 전달된 ID와 일치하는 로컬 서버 검프를 제거합니다.


<a id="api-uo-closemenu"></a>
### [UO.CloseMenu](KO-UO-Topic-menus-context-menus#uo-closemenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

CancelForBadNewbie를 통해 활성화된 모든 이전 서버 메뉴를 취소합니다.


<a id="api-uo-closesimplegump"></a>
### [UO.CloseSimpleGump](KO-UO-Topic-client-ui#uo-closesimplegump)

[Client UI](KO-UO-Topic-client-ui)

엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다.


<a id="api-uo-getgump"></a>
### [UO.GetGump](KO-UO-Topic-gumps#uo-getgump)

[Gump 창](KO-UO-Topic-gumps)

선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다.


<a id="api-uo-getgumpbuttonsdescription"></a>
### [UO.GetGumpButtonsDescription](KO-UO-Topic-gumps#uo-getgumpbuttonsdescription)

[Gump 창](KO-UO-Topic-gumps)

일반 서버 검프 버튼에 대한 설명을 반환합니다.


<a id="api-uo-getgumpcount"></a>
### [UO.GetGumpCount](KO-UO-Topic-gumps#uo-getgumpcount)

[Gump 창](KO-UO-Topic-gumps)

짧은 버전 GetGumpsCount: 활성 서버 검프 수.


<a id="api-uo-getgumpfulllines"></a>
### [UO.GetGumpFullLines](KO-UO-Topic-gumps#uo-getgumpfulllines)

[Gump 창](KO-UO-Topic-gumps)

중첩된 서버 검프를 포함하여 모든 살아있는 요소에 대한 설명을 반환합니다.


<a id="api-uo-getgumpid"></a>
### [UO.GetGumpID](KO-UO-Topic-gumps#uo-getgumpid)

[Gump 창](KO-UO-Topic-gumps)

서버 검프 인덱스에서 GumpID 창 유형 ID를 읽습니다.


<a id="api-uo-getgumpinfo"></a>
### [UO.GetGumpInfo](KO-UO-Topic-gumps#uo-getgumpinfo)

[Gump 창](KO-UO-Topic-gumps)

단일 서버 Gump의 식별자 및 요소에 대한 일관된 스냅샷을 반환합니다.


<a id="api-uo-getgumpscount"></a>
### [UO.GetGumpsCount](KO-UO-Topic-gumps#uo-getgumpscount)

[Gump 창](KO-UO-Topic-gumps)

활성 서버 검프 수를 반환합니다.


<a id="api-uo-getgumpserial"></a>
### [UO.GetGumpSerial](KO-UO-Topic-gumps#uo-getgumpserial)

[Gump 창](KO-UO-Topic-gumps)

서버 검프 인덱스로 serial 인스턴스/창 소유자를 읽습니다.


<a id="api-uo-getgumpshortlines"></a>
### [UO.GetGumpShortLines](KO-UO-Topic-gumps#uo-getgumpshortlines)

[Gump 창](KO-UO-Topic-gumps)

서버 Gump의 텍스트 요소 및 버튼에 대한 설명을 반환합니다.


<a id="api-uo-getlastmenuitems"></a>
### [UO.GetLastMenuItems](KO-UO-Topic-menus-context-menus#uo-getlastmenuitems)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

이미 열려 있는 기존 서버 메뉴의 항목을 읽어옵니다.


<a id="api-uo-getmenuitems"></a>
### [UO.GetMenuItems](KO-UO-Topic-menus-context-menus#uo-getmenuitems)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

이미 열려 있는 기존 서버 메뉴의 항목을 읽어옵니다.


<a id="api-uo-getmenuitemsex"></a>
### [UO.GetMenuItemsEx](KO-UO-Topic-menus-context-menus#uo-getmenuitemsex)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

이미 열려 있는 기존 서버 메뉴의 항목을 읽어옵니다.


<a id="api-uo-gumpautocheckbox"></a>
### [UO.GumpAutoCheckBox](KO-UO-Topic-gumps#uo-gumpautocheckbox)

[Gump 창](KO-UO-Topic-gumps)

첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.


<a id="api-uo-gumpautoradiobutton"></a>
### [UO.GumpAutoRadiobutton](KO-UO-Topic-gumps#uo-gumpautoradiobutton)

[Gump 창](KO-UO-Topic-gumps)

첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.


<a id="api-uo-gumpexists"></a>
### [UO.GumpExists](KO-UO-Topic-gumps#uo-gumpexists)

[Gump 창](KO-UO-Topic-gumps)

하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 Gump가 있는지 확인합니다.


<a id="api-uo-gumpobject"></a>
### [UO.GumpObject](KO-UO-Topic-gumps#uo-gumpobject)

[Gump 창](KO-UO-Topic-gumps)

후속 호출을 위해 기존 서버 Gump를 선택합니다.


<a id="api-uo-infogump"></a>
### [UO.InfoGump](KO-UO-Topic-diagnostics-introspection#uo-infogump)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

GumpID, 일련번호, 위치, 크기, 페이지, 버튼 및 ButtonID, 텍스트, 입력 필드 및 라디오 버튼 등 서버 창의 세부 검사기를 엽니다. 인수가 없으면 이전에 선택했거나 마지막 활성 서버 검프가 선택됩니다. 인수는 GumpID/serial로 확인된 다음 목록 인덱스로 확인됩니다. -1만 선택/마지막 창을 의미합니다. 다른 부정적인 int는 32비트 ID(예: 0x87654321)을 유지합니다. SendGumpSelect(buttonId)에 대해 검사한 창이 선택됩니다. 적합한 창이 없으면 클라이언트는 이를 보고합니다. 이 명령은 아무것도 반환하지 않습니다.

<a id="api-uo-infogumps"></a>
### [UO.InfoGumps](KO-UO-Topic-diagnostics-introspection#uo-infogumps)

[진단 및 성찰](KO-UO-Topic-diagnostics-introspection)

인수 없이 활성 서버 창, 해당 색인, GumpID, serial 및 크기 목록을 엽니다. 클라이언트 내부 창은 이 목록에 포함되지 않습니다. InfoGumps(gump) 형식은 InfoGump(gump)와 같이 지정된 창의 세부 검사기를 엽니다. 목록에는 개봉 당시의 상태가 반영됩니다.

<a id="api-uo-isgump"></a>
### [UO.IsGump](KO-UO-Topic-gumps#uo-isgump)

[Gump 창](KO-UO-Topic-gumps)

활성 서버 검프가 하나 이상 있는지 확인합니다.


<a id="api-uo-isgumpcanbeclosed"></a>
### [UO.IsGumpCanBeClosed](KO-UO-Topic-gumps#uo-isgumpcanbeclosed)

[Gump 창](KO-UO-Topic-gumps)

서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.


<a id="api-uo-lastgump"></a>
### [UO.LastGump](KO-UO-Topic-gumps#uo-lastgump)

[Gump 창](KO-UO-Topic-gumps)

선택한 서버 Gump의 한 필드를 읽습니다. 이 스크립트에 의해 선택된 창이나 현재 목록의 마지막 요소를 사용합니다.


<a id="api-uo-menuhookpresent"></a>
### [UO.MenuHookPresent](KO-UO-Topic-menus-context-menus#uo-menuhookpresent)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

등록된 메뉴 후크의 존재를 읽습니다.


<a id="api-uo-menupresent"></a>
### [UO.MenuPresent](KO-UO-Topic-menus-context-menus#uo-menupresent)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

MenuPresent가 WaitingMenu에게 직접 전화를 겁니다.


<a id="api-uo-numgumpbutton"></a>
### [UO.NumGumpButton](KO-UO-Topic-gumps#uo-numgumpbutton)

[Gump 창](KO-UO-Topic-gumps)

엄격한 창 인덱스와 정확한 ButtonID를 기반으로 기존 서버 검프 버튼을 활성화합니다.


<a id="api-uo-numgumpcheckbox"></a>
### [UO.NumGumpCheckBox](KO-UO-Topic-gumps#uo-numgumpcheckbox)

[Gump 창](KO-UO-Topic-gumps)

서버 검프의 플래그 상태를 인덱스별로 설정합니다.


<a id="api-uo-numgumpradiobutton"></a>
### [UO.NumGumpRadiobutton](KO-UO-Topic-gumps#uo-numgumpradiobutton)

[Gump 창](KO-UO-Topic-gumps)

인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.


<a id="api-uo-reqvirtuesgump"></a>
### [UO.ReqVirtuesGump](KO-UO-Topic-quests-virtues#uo-reqvirtuesgump)

[퀘스트와 미덕](KO-UO-Topic-quests-virtues)

캐릭터의 미덕 창을 요청합니다.


<a id="api-uo-selectgump"></a>
### [UO.SelectGump](KO-UO-Topic-gumps#uo-selectgump)

[Gump 창](KO-UO-Topic-gumps)

후속 호출을 위해 기존 서버 Gump를 선택합니다.


<a id="api-uo-sendgumpselect"></a>
### [UO.SendGumpSelect](KO-UO-Topic-gumps#uo-sendgumpselect)

[Gump 창](KO-UO-Topic-gumps)

선택한 서버 Gump의 ButtonID를 보냅니다.


<a id="api-uo-setgump"></a>
### [UO.SetGump](KO-UO-Topic-gumps#uo-setgump)

[Gump 창](KO-UO-Topic-gumps)

기존 서버 검프의 필드를 변경합니다.


<a id="api-uo-waitgump"></a>
### [UO.WaitGump](KO-UO-Topic-gumps#uo-waitgump)

[Gump 창](KO-UO-Topic-gumps)

버튼에 대한 일련의 일회성 응답을 등록합니다. 스크립트는 즉시 계속 실행됩니다. 창이 없어도 30초 지연이 발생하지 않습니다.


<a id="api-uo-waitgumpcheck"></a>
### [UO.WaitGumpCheck](KO-UO-Topic-gumps#uo-waitgumpcheck)

[Gump 창](KO-UO-Topic-gumps)

현재 검프의 체크박스 필드를 최대 3개까지 변경합니다.


<a id="api-uo-waitgumpentry"></a>
### [UO.WaitGumpEntry](KO-UO-Topic-gumps#uo-waitgumpentry)

[Gump 창](KO-UO-Topic-gumps)

현재 검프의 텍스트 입력 필드를 최대 3개까지 변경합니다.


<a id="api-uo-waitingformenu"></a>
### [UO.WaitingForMenu](KO-UO-Topic-menus-context-menus#uo-waitingformenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

필요한 서버 메뉴 표시 횟수는 제한되어 있습니다.


<a id="api-uo-waitingmenu"></a>
### [UO.WaitingMenu](KO-UO-Topic-menus-context-menus#uo-waitingmenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

_world.ServerMenus.Snapshot().Length != 0을 읽습니다.


<a id="api-uo-waitmenu"></a>
### [UO.WaitMenu](KO-UO-Topic-menus-context-menus#uo-waitmenu)

[메뉴 및 컨텍스트 메뉴](KO-UO-Topic-menus-context-menus)

일회성 메뉴 후크를 최대 3개까지 등록합니다.
