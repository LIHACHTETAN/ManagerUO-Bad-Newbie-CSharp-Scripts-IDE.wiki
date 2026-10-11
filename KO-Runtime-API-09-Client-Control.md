[Українська](Runtime-API-09-Client-Control) · [Русский](RU-Runtime-API-09-Client-Control) · [English](EN-Runtime-API-09-Client-Control) · [Deutsch](DE-Runtime-API-09-Client-Control) · [Français](FR-Runtime-API-09-Client-Control) · [Italiano](IT-Runtime-API-09-Client-Control) · [Español](ES-Runtime-API-09-Client-Control) · [繁體中文](ZH-TW-Runtime-API-09-Client-Control) · [日本語](JA-Runtime-API-09-Client-Control) · [한국어](KO-Runtime-API-09-Client-Control)

# 런타임 API - 클라이언트 관리

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-click"></a>
### [UO.Click](KO-UO-Topic-mouse-keyboard#uo-click)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

개체를 한 번 클릭하면(십자선을 사용하는 것과 혼동하지 마십시오) 일반적으로 개체의 이름이 표시됩니다.

<a id="api-uo-clickonobject"></a>
### [UO.ClickOnObject](KO-UO-Topic-items#uo-clickonobject)

[아이템](KO-UO-Topic-items)

지정된 ObjID를 가진 개체에 대한 단일 클릭을 보냅니다.

<a id="api-uo-clienthide"></a>
### [UO.ClientHide](KO-UO-Topic-client-ui#uo-clienthide)

[Client UI](KO-UO-Topic-client-ui)

지정된 serial가 클라이언트 브리지를 통해 로컬로 숨겨집니다. 호출 후 1를 반환하므로 이 결과는 객체가 존재했거나 숨겨져 있었음을 증명하지 않습니다. 대화형 선택을 위해서는 Hide()를 사용하세요.

<a id="api-uo-hide"></a>
### [UO.Hide](KO-UO-Topic-client-ui#uo-hide)

[Client UI](KO-UO-Topic-client-ui)

인수 없이 십자선을 사용하여 항목이나 문자를 로컬로 숨길 수 있습니다. Hide(serial)는 클라이언트 측에 로드된 지정된 개체를 숨깁니다. 당신은 자신을 숨길 수 없습니다. 서버 오브젝트가 삭제되지 않으며, 은신 스킬이 적용되지 않습니다. 서버 업데이트로 인해 개체가 다시 표시될 수 있습니다.

<a id="api-uo-lclick"></a>
### [UO.LClick](KO-UO-Topic-mouse-keyboard#uo-lclick)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

포인터를 x,y로 이동하고 명령 이름에 따라 왼쪽/오른쪽 단일/더블 클릭을 에뮬레이트합니다. 좌표는 게임 세계의 셀이 아닌 클라이언트 창을 참조합니다.

<a id="api-uo-ldblclick"></a>
### [UO.LDblClick](KO-UO-Topic-mouse-keyboard#uo-ldblclick)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

포인터를 x,y로 이동하고 명령 이름에 따라 왼쪽/오른쪽 단일/더블 클릭을 에뮬레이트합니다. 좌표는 게임 세계의 셀이 아닌 클라이언트 창을 참조합니다.

<a id="api-uo-rclick"></a>
### [UO.RClick](KO-UO-Topic-mouse-keyboard#uo-rclick)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

포인터를 x,y로 이동하고 명령 이름에 따라 왼쪽/오른쪽 단일/더블 클릭을 에뮬레이트합니다. 좌표는 게임 세계의 셀이 아닌 클라이언트 창을 참조합니다.

<a id="api-uo-rdblclick"></a>
### [UO.RDblClick](KO-UO-Topic-mouse-keyboard#uo-rdblclick)

[마우스 및 키보드](KO-UO-Topic-mouse-keyboard)

포인터를 x,y로 이동하고 명령 이름에 따라 왼쪽/오른쪽 단일/더블 클릭을 에뮬레이트합니다. 좌표는 게임 세계의 셀이 아닌 클라이언트 창을 참조합니다.
