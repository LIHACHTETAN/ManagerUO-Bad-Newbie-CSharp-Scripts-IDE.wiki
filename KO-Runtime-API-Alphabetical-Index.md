[Українська](Runtime-API-Alphabetical-Index) · [Русский](RU-Runtime-API-Alphabetical-Index) · [English](EN-Runtime-API-Alphabetical-Index) · [Deutsch](DE-Runtime-API-Alphabetical-Index) · [Français](FR-Runtime-API-Alphabetical-Index) · [Italiano](IT-Runtime-API-Alphabetical-Index) · [Español](ES-Runtime-API-Alphabetical-Index) · [繁體中文](ZH-TW-Runtime-API-Alphabetical-Index) · [日本語](JA-Runtime-API-Alphabetical-Index) · [한국어](KO-Runtime-API-Alphabetical-Index)

# 게임 API UO: 알파벳순 색인

[게임 클라이언트 이벤트](KO-CSharp-Events#uo-client-events)



[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

등록된 모든 C#-이름은 별도의 카드에 표시됩니다. C#에 있는 이름의 대/소문자가 중요합니다. 서명과 허용되는 값은 카드에 나와 있습니다.

[UO 명령을 쓰는 경우](KO-API-When-to-Use)

<!-- UO-ALPHABET-NAV -->
<!-- UO-PURPOSE-SUMMARIES -->

[A](KO-Runtime-API-Alphabetical-Index#uo-letter-a) · [B](KO-Runtime-API-Alphabetical-Index#uo-letter-b) · [C](KO-Runtime-API-Alphabetical-Index#uo-letter-c) · [D](KO-Runtime-API-Alphabetical-Index#uo-letter-d) · [E](KO-Runtime-API-Alphabetical-Index#uo-letter-e) · [F](KO-Runtime-API-Alphabetical-Index#uo-letter-f) · [G](KO-Runtime-API-Alphabetical-Index#uo-letter-g) · [H](KO-Runtime-API-Alphabetical-Index#uo-letter-h) · [I](KO-Runtime-API-Alphabetical-Index#uo-letter-i) · [J](KO-Runtime-API-Alphabetical-Index#uo-letter-j) · [K](KO-Runtime-API-Alphabetical-Index#uo-letter-k) · [L](KO-Runtime-API-Alphabetical-Index#uo-letter-l) · [M](KO-Runtime-API-Alphabetical-Index#uo-letter-m) · [N](KO-Runtime-API-Alphabetical-Index#uo-letter-n) · [O](KO-Runtime-API-Alphabetical-Index#uo-letter-o) · [P](KO-Runtime-API-Alphabetical-Index#uo-letter-p) · [Q](KO-Runtime-API-Alphabetical-Index#uo-letter-q) · [R](KO-Runtime-API-Alphabetical-Index#uo-letter-r) · [S](KO-Runtime-API-Alphabetical-Index#uo-letter-s) · [T](KO-Runtime-API-Alphabetical-Index#uo-letter-t) · [U](KO-Runtime-API-Alphabetical-Index#uo-letter-u) · [V](KO-Runtime-API-Alphabetical-Index#uo-letter-v) · [W](KO-Runtime-API-Alphabetical-Index#uo-letter-w) · [X](KO-Runtime-API-Alphabetical-Index#uo-letter-x) · [Y](KO-Runtime-API-Alphabetical-Index#uo-letter-y) · [Z](KO-Runtime-API-Alphabetical-Index#uo-letter-z)

<a name="uo-letter-a"></a>

## A

- [UO.ActivateHandle](KO-UO-Commands-01#entry-api-uo-activatehandle) — Windows/SDL에 현재 클라이언트 창을 앞으로 가져오도록 요청합니다. 논쟁이나 결과가 없습니다. 이는 아이템, 스킬 또는 대상 애플리케이션이 아닌 창 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.
- [UO.AddChatUserIgnore](KO-UO-Commands-01#entry-api-uo-addchatuserignore) — 로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.
- [UO.AddDir](KO-UO-Commands-01#entry-api-uo-adddir) — 값은 현재 런타임 상태의 목록 `AddDir`에 추가됩니다. 호출 자체는 모션 패킷을 전달하지 않고, 캐릭터를 이동하지 않으며, 이 목록을 읽기 위한 문서화된 공개 getter가 없습니다.
- [UO.AddFigure](KO-UO-Commands-01#entry-api-uo-addfigure) — ClassicUO 세계 지도에 지역 그림을 추가하고 해당 ID를 반환합니다. 수치는 클라이언트 측에 저장되며 게임 서버에는 통보되지 않습니다.
- [UO.AddFindList](KO-UO-Commands-01#entry-api-uo-addfindlist) — UO.FindList의 명명된 집합에 type/hue 규칙을 추가합니다. 이 세트를 사용하면 여러 유형의 개체 또는 모바일을 반복적으로 검색할 수 있으며 추가된 순서에 따라 유형의 우선순위를 설정할 수 있습니다.
- [UO.AddGate](KO-UO-Commands-01#entry-api-uo-addgate) — 값은 현재 런타임 상태의 목록 `AddGate`에 추가됩니다. ClassicUO에서 이 호환성 목록은 게임 작업을 호출하지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.
- [UO.AddGumpIgnoreByID](KO-UO-Commands-01#entry-api-uo-addgumpignorebyid) — `UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 숫자 ID gump를 추가합니다.
- [UO.AddGumpIgnoreBySerial](KO-UO-Commands-01#entry-api-uo-addgumpignorebyserial) — `UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 serial gump를 추가합니다.
- [UO.AddIgnoreList](KO-UO-Commands-01#entry-api-uo-addignorelist) — 검색 시 건너뛰어야 하는 항목의 명명된 세트를 준비합니다. 예를 들어 금색을 선택하지 않거나 특정 색상의 항목을 선택하지 마세요. 규칙은 type 및 hue로 지정되므로 나중에 나타나는 개체를 포함하여 모든 적합한 개체에 적용됩니다. 설정 후 SelectIgnoreList를 통해 다이얼링을 활성화하세요.
- [UO.AddJournalIgnore](KO-UO-Commands-01#entry-api-uo-addjournalignore) — ClassicUO 게임 로그 항목에 대한 로컬 텍스트 필터를 추가합니다.
- [UO.AddObject](KO-UO-Commands-01#entry-api-uo-addobject) — 나중에 스크립트에서 사용할 수 있도록 명명된 serial 개체를 저장합니다. 두 개의 인수 형식은 개체를 즉시 지정합니다. 단일 인수는 커서로 개체를 선택하도록 트리거합니다.
- [UO.AddRecall](KO-UO-Commands-01#entry-api-uo-addrecall) — 값은 현재 런타임 상태의 목록 `AddRecall`에 추가됩니다. ClassicUO에서 이 호환성 목록 자체는 게임 명령을 보내지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.
- [UO.AddStep](KO-UO-Commands-01#entry-api-uo-addstep) — 각 호출은 현재 런타임 상태의 목록 `AddStep`에 인수의 문자열 표현을 추가합니다. 이 레거시 항목은 모션 명령을 보내지 않으며 현재 구현에는 공개 getter가 없습니다.
- [UO.AddToJournal](KO-UO-Commands-01#entry-api-uo-addtojournal) — 스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.
- [UO.AddToSystemJournal](KO-UO-Commands-01#entry-api-uo-addtosystemjournal) — 스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.
- [UO.AddToSystemJournalEx](KO-UO-Commands-01#entry-api-uo-addtosystemjournalex) — 게임 창에 로컬 라인을 출력하고 지정된 디자인의 대략적인 표시를 기록합니다. 구별 가능한 스크립트 진단 메시지에 유용합니다.
- [UO.AddType](KO-UO-Commands-01#entry-api-uo-addtype) — 항목 또는 본문 그래픽 유형 mobile에 대한 친숙한 이름을 저장합니다.
- [UO.AddUserStatic](KO-UO-Commands-01#entry-api-uo-adduserstatic) — 로컬 스크립트 상태에 사용자 정의 정적 항목을 추가합니다. 숫자 graphic는 PathFinder의 로컬 장애물 확인에 사용됩니다. 개체가 서버에 생성되지 않습니다. 번호가 지정되지 않은 텍스트가 포함된 2개의 인수 호출은 레거시 값을 유지하고 패스파인더에 정적을 추가하지 않습니다.
- [UO.Alarm](KO-UO-Commands-01#entry-api-uo-alarm) — Alarm라는 단어를 로컬 syslog ClassicUO에 인쇄합니다. 스크립트에서 조건 발생에 대한 참고 사항으로 사용합니다.
- [UO.Alive](KO-UO-Commands-01#entry-api-uo-alive) — 사망 흔적이 없는 물체의 존재 여부를 확인합니다.
- [UO.AllPrice](KO-UO-Commands-01#entry-api-uo-allprice) — 공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.
- [UO.AlwaysRun](KO-UO-Commands-01#entry-api-uo-alwaysrun) — 이 실행의 항상 달리기 정책.
- [UO.ApiNameExists](KO-UO-Commands-01#entry-api-uo-apinameexists) — 호출되는 네이티브 함수의 이름이 등록되었는지 확인합니다.
- [UO.ApiParameterExists](KO-UO-Commands-01#entry-api-uo-apiparameterexists) — 런타임 값이나 명명된 개체가 등록되어 있는지 확인합니다.
- [UO.ApiSignatureExists](KO-UO-Commands-01#entry-api-uo-apisignatureexists) — 주어진 개수의 인수로 이름 등록을 테스트합니다.
- [UO.Arm](KO-UO-Commands-01#entry-api-uo-arm) — 이전에 저장한 명명된 무기 및 방패 세트를 복원합니다.
- [UO.Armor](KO-UO-Commands-01#entry-api-uo-armor) — 현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.
- [UO.Attack](KO-UO-Commands-01#entry-api-uo-attack) — 특정 serial에 공격 요청을 보냅니다. 사용자가 이미 대상을 선택했거나 다른 팀에서 찾은 경우에 적합합니다. 여기서는 의류/거리에 따른 독립적인 검색이 없습니다.
- [UO.AttackNearest](KO-UO-Commands-02#entry-api-uo-attacknearest) — 하나의 적합한 전투 대상을 선택하고 이를 공격 처리자에게 전달합니다. 필터는 허용되는 문자를 제한합니다. custom classMask는 장비와 클래스 우선순위를 가장 가까운 클래스 내 선택으로 설정합니다.
- [UO.AutoBuy](KO-UO-Commands-02#entry-api-uo-autobuy) — 이 실행의 default 목록 규칙을 만들거나 갱신하거나 삭제합니다. 새 규칙은 활성화하지만 비활성 목록을 자동으로 켜지는 않습니다. GUI 프로필은 바뀌지 않습니다.
- [UO.AutoBuyDelay](KO-UO-Commands-02#entry-api-uo-autobuydelay) — 인수가 없으면 읽고 인수 하나로 변경 — 자동 구매 지연.
- [UO.AutoBuyEnabled](KO-UO-Commands-02#entry-api-uo-autobuyenabled) — 인수가 없으면 읽고 인수 하나로 변경 — 자동 구매.
- [UO.AutoBuyEx](KO-UO-Commands-02#entry-api-uo-autobuyex) — 이 실행의 default 목록 규칙을 만들거나 갱신하거나 삭제합니다. 새 규칙은 활성화하지만 비활성 목록을 자동으로 켜지는 않습니다. GUI 프로필은 바뀌지 않습니다.
- [UO.AutoBuyLists](KO-UO-Commands-02#entry-api-uo-autobuylists) — 인수가 없으면 읽고 인수 하나로 변경 — 구매 규칙 목록.
- [UO.AutoBuyRules](KO-UO-Commands-02#entry-api-uo-autobuyrules) — 인수가 없으면 읽고 인수 하나로 변경 — 구매 규칙.
- [UO.AutoCloseDoorDelayMs](KO-UO-Commands-02#entry-api-uo-autoclosedoordelayms) — 인수가 없으면 읽고 인수 하나로 변경 — 문 닫기 지연.
- [UO.AutoCloseDoors](KO-UO-Commands-02#entry-api-uo-autoclosedoors) — 인수가 없으면 읽고 인수 하나로 변경 — 지나간 문 자동 닫기.
- [UO.AutoloadFile](KO-UO-Commands-02#entry-api-uo-autoloadfile) — 인수가 없으면 읽고 인수 하나로 변경 — 시작 파일 선택.
- [UO.AutoLootBagSerial](KO-UO-Commands-02#entry-api-uo-autolootbagserial) — 인수가 없으면 읽고 인수 하나로 변경 — 전리품 대상 가방.
- [UO.AutoLootDelay](KO-UO-Commands-02#entry-api-uo-autolootdelay) — 인수가 없으면 읽고 인수 하나로 변경 — 전리품 획득 지연.
- [UO.AutoLootEnabled](KO-UO-Commands-02#entry-api-uo-autolootenabled) — 인수가 없으면 읽고 인수 하나로 변경 — 자동 전리품 획득.
- [UO.AutoLootFromGround](KO-UO-Commands-02#entry-api-uo-autolootfromground) — 인수가 없으면 읽고 인수 하나로 변경 — 바닥 물건 획득.
- [UO.AutoLootLists](KO-UO-Commands-02#entry-api-uo-autolootlists) — 인수가 없으면 읽고 인수 하나로 변경 — 전리품 규칙 목록.
- [UO.AutoLootRange](KO-UO-Commands-02#entry-api-uo-autolootrange) — 인수가 없으면 읽고 인수 하나로 변경 — 획득 반경.
- [UO.AutoLootRules](KO-UO-Commands-02#entry-api-uo-autolootrules) — 인수가 없으면 읽고 인수 하나로 변경 — 전리품 규칙.
- [UO.AutoMenu](KO-UO-Commands-02#entry-api-uo-automenu) — 업데이트 시 제목에 `prompt`가 포함된 열린 메뉴와 텍스트에 `choice`가 포함된 항목을 대소문자 구분 없이 찾습니다. 소유자가 활성 상태인 동안 또는 명시적 취소 전까지 다시 응답할 수 있습니다.
- [UO.AutoNavigateAroundObstacles](KO-UO-Commands-02#entry-api-uo-autonavigatearoundobstacles) — 인수가 없으면 읽고 인수 하나로 변경 — Step 명령의 장애물 회피.
- [UO.AutoSell](KO-UO-Commands-02#entry-api-uo-autosell) — 이 실행의 default 목록 규칙을 만들거나 갱신하거나 삭제합니다. 새 규칙은 활성화하지만 비활성 목록을 자동으로 켜지는 않습니다. GUI 프로필은 바뀌지 않습니다.
- [UO.AutoSellDelay](KO-UO-Commands-02#entry-api-uo-autoselldelay) — 인수가 없으면 읽고 인수 하나로 변경 — 자동 판매 지연.
- [UO.AutoSellEnabled](KO-UO-Commands-02#entry-api-uo-autosellenabled) — 인수가 없으면 읽고 인수 하나로 변경 — 자동 판매.
- [UO.AutoSellLists](KO-UO-Commands-02#entry-api-uo-autoselllists) — 인수가 없으면 읽고 인수 하나로 변경 — 판매 규칙 목록.
- [UO.AutoSellRules](KO-UO-Commands-02#entry-api-uo-autosellrules) — 인수가 없으면 읽고 인수 하나로 변경 — 판매 규칙.

<a name="uo-letter-b"></a>

## B

- [UO.Backpack](KO-UO-Commands-02#entry-api-uo-backpack) — 현재 캐릭터가 장착한 배낭의 ID를 반환합니다.
- [UO.BandageSelf](KO-UO-Commands-02#entry-api-uo-bandageself) — 캐릭터를 UO.Wait-타겟으로 설정하고 배낭에서 선택한 `0x0E21` 유형의 붕대를 사용합니다. 작업은 클라이언트에 의해 전송되고 서버에 의해 비동기적으로 실행됩니다.
- [UO.BookClearText](KO-UO-Commands-02#entry-api-uo-bookcleartext) — 열려 있는 편집 가능한 책의 모든 페이지에서 텍스트를 제거하고 제목과 저자를 유지합니다.
- [UO.BookGetPageText](KO-UO-Commands-02#entry-api-uo-bookgetpagetext) — 마지막으로 펼쳤던 책의 한 페이지 내용을 읽습니다.
- [UO.BookSetHeader](KO-UO-Commands-02#entry-api-uo-booksetheader) — 열려 있는 편집 가능한 책의 제목과 저자를 지정합니다.
- [UO.BookSetPageText](KO-UO-Commands-02#entry-api-uo-booksetpagetext) — 열려 있는 편집 가능한 책의 한 페이지 텍스트를 바꿉니다.
- [UO.BookSetText](KO-UO-Commands-02#entry-api-uo-booksettext) — 열려 있는 편집 가능한 책의 첫 번째 페이지에서 텍스트를 씁니다.
- [UO.Bow](KO-UO-Commands-02#entry-api-uo-bow) — GameActions.EmoteAction을 통해 활 캐릭터의 동작을 보냅니다.
- [UO.Buy](KO-UO-Commands-02#entry-api-uo-buy) — 이 실행의 default 목록 규칙을 만들거나 갱신하거나 삭제합니다. 새 규칙은 활성화하지만 비활성 목록을 자동으로 켜지는 않습니다. GUI 프로필은 바뀌지 않습니다.

<a name="uo-letter-c"></a>

## C

- [UO.CalcDir](KO-UO-Commands-03#entry-api-uo-calcdir) — 한 세계 지점에서 다른 세계 지점으로의 방향을 계산합니다. 캐릭터가 움직이지 않습니다.
- [UO.CallSub](KO-UO-Commands-03#entry-api-uo-callsub) — RegisterRoutine(이름, 핸들러)를 통해 현재 실행에 이전에 등록된 C# 대리자를 시작합니다. 호출은 도우미가 완료되기 전에 제어를 반환합니다. 등록된 하나의 작업을 자체적으로 부과할 수는 없습니다.
- [UO.CancelAllMenuHooks](KO-UO-Commands-03#entry-api-uo-cancelallmenuhooks) — 이전 클라이언트 서버 메뉴에서 등록된 모든 자동 후크를 제거합니다.
- [UO.CancelGump](KO-API-UO-CancelGump) — 호환 가능한 리졸버 CloseSimpleGump를 통해 선택한 서버 Gump를 닫습니다.
- [UO.CancelMenu](KO-API-UO-CancelMenu) — 이전 클라이언트 서버 메뉴에서 등록된 모든 자동 후크를 제거합니다.
- [UO.CancelMove](KO-UO-Commands-03#entry-api-uo-cancelmove) — MoveOff를 통한 스크립트의 추가 이동 허용을 비활성화합니다.
- [UO.CancelTarget](KO-API-UO-CancelTarget) — 활성 커서를 취소하고 준비된 십자선 반응을 지웁니다.
- [UO.CancelTrade](KO-UO-Commands-03#entry-api-uo-canceltrade) — 선택한 거래소를 취소하고 창을 닫습니다.
- [UO.CancelWaitTarget](KO-UO-Commands-03#entry-api-uo-cancelwaittarget) — 준비된 십자선 반응을 지웁니다.
- [UO.CanChangeName](KO-UO-Commands-03#entry-api-uo-canchangename) — mobile 이름을 바꿀 수 있는 클라이언트의 알려진 표시를 확인합니다.
- [UO.Cast](KO-UO-Commands-03#entry-api-uo-cast) — 이름으로 주문의 사용을 요청합니다. 정확히 하나의 매개변수: spellName(예: UO.Cast("Heal")). 대상은 별도로 선택됩니다. 마우스로 표시된 십자선을 사용하거나 Cast 전 WaitTargetObject를 통해 선택합니다. 요청을 수락한다고 해서 성공적인 효과가 확인되는 것은 아닙니다.
- [UO.CastAbility](KO-UO-Commands-03#entry-api-uo-castability) — UseAbility를 통해 현재 무기의 현재 선택된 능력을 전환합니다. 이미 선택한 능력을 다시 호출하면 선택이 취소됩니다.
- [UO.CastToObject](KO-UO-Commands-03#entry-api-uo-casttoobject) — 대기 중인 대상을 배치하고 이름이나 숫자 ID로 주문을 보냅니다.
- [UO.ChangeJournalLength](KO-UO-Commands-03#entry-api-uo-changejournallength) — 유지되는 클라이언트 로그 기록 제한을 변경합니다.
- [UO.ChangeProfile](KO-UO-Commands-03#entry-api-uo-changeprofile) — 세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.
- [UO.CharacterTitle](KO-UO-Commands-03#entry-api-uo-charactertitle) — 캐릭터의 제목을 읽습니다.
- [UO.CharName](KO-UO-Commands-03#entry-api-uo-charname) — 캐릭터의 이름을 읽습니다.
- [UO.CharPrint](KO-UO-Commands-03#entry-api-uo-charprint) — 로드된 개체 위에 사용자에게만 표시되는 비문(예: 선택한 대상의 표시 또는 캐릭터 위의 경고)을 만듭니다. 이것은 캐릭터의 말이나 게임창 하단의 메시지가 아닙니다.
- [UO.CharTitle](KO-UO-Commands-03#entry-api-uo-chartitle) — 캐릭터의 제목을 읽습니다.
- [UO.CheckLag](KO-UO-Commands-03#entry-api-uo-checklag) — 할당된 시간 내에 게임 서버로부터 새로운 응답을 받았는지 확인합니다. 네트워크 지연 후 스크립트를 계속하기 전에 편리합니다.
- [UO.CheckLOS](KO-UO-Commands-03#entry-api-uo-checklos) — CheckPortableLineOfSight를 통해 두 지도 지점 사이의 선의 로컬 통과 가능성을 확인합니다.
- [UO.CircleTrans](KO-UO-Commands-03#entry-api-uo-circletrans) — 활성 프로필의 투명도 원 설정을 읽거나 변경합니다.
- [UO.ClearBadLocationList](KO-UO-Commands-03#entry-api-uo-clearbadlocationlist) — SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다.
- [UO.ClearBadObjectList](KO-UO-Commands-03#entry-api-uo-clearbadobjectlist) — 현재 런타임에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다.
- [UO.ClearChatUserIgnore](KO-UO-Commands-03#entry-api-uo-clearchatuserignore) — 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.
- [UO.ClearClassMask](KO-UO-Commands-03#entry-api-uo-clearclassmask) — 현재 스크립트 런타임의 하나의 사용자 정의 장비 규칙 또는 모든 규칙을 제거합니다. 세트를 재구성하거나 임시 우선순위를 비활성화하기 전에 유용합니다.
- [UO.ClearContextMenu](KO-UO-Commands-03#entry-api-uo-clearcontextmenu) — 현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.
- [UO.ClearFigures](KO-UO-Commands-03#entry-api-uo-clearfigures) — 모든 사용자 정의 지도 모양과 해당 런타임 항목을 삭제합니다.
- [UO.ClearFindList](KO-UO-Commands-03#entry-api-uo-clearfindlist) — 현재 런타임의 명명된 검색 세트 하나 또는 모든 세트 AddFindList의 정의를 제거합니다. 규칙이 쌓이는 것을 방지하기 위해 필터를 재구성하기 전에 사용됩니다.
- [UO.ClearGumpsIgnore](KO-UO-Commands-03#entry-api-uo-cleargumpsignore) — 무시된 gump ID 및 gump serial 런타임 세트를 모두 지웁니다.
- [UO.ClearIgnoreList](KO-UO-Commands-03#entry-api-uo-clearignorelist) — 검색 예외를 재설정합니다. 이름 포함 - 단 하나의 세트 type/hue. 인수 없음 - 모든 명명된 집합과 Ignore를 통해 추가된 모든 serial. 깨끗한 규칙으로 새로운 정렬을 시작하는 것이 유용합니다.
- [UO.ClearInfoWindow](KO-UO-Commands-03#entry-api-uo-clearinfowindow) — 클라이언트 텍스트 창의 줄을 지웁니다.
- [UO.ClearJournal](KO-UO-Commands-03#entry-api-uo-clearjournal) — 공유 로컬 로그에서 줄을 제거합니다.
- [UO.ClearJournalIgnore](KO-UO-Commands-03#entry-api-uo-clearjournalignore) — 모든 텍스트 필터 JournalManager를 제거합니다.
- [UO.ClearShopList](KO-UO-Commands-04#entry-api-uo-clearshoplist) — 이 소유자의 구매/판매 규칙을 비우고 두 자동화를 끕니다. 목록 정의와 전리품 규칙은 유지하며 이미 서버에 전송한 요청은 취소하지 않습니다.
- [UO.ClearSystemJournal](KO-UO-Commands-04#entry-api-uo-clearsystemjournal) — 작성자 이름이 System인 줄을 제거합니다.
- [UO.ClearUserStatics](KO-UO-Commands-04#entry-api-uo-clearuserstatics) — 모든 사용자 정적 런타임 항목과 로컬 정적 관리자 개체를 제거합니다.
- [UO.Click](KO-UO-Commands-04#entry-api-uo-click) — GameActions.SingleClick를 통해 개체에 대한 단일 클릭을 보냅니다.
- [UO.ClickOnObject](KO-UO-Commands-04#entry-api-uo-clickonobject) — GameActions.SingleClick를 통해 개체에 대한 단일 클릭을 보냅니다.
- [UO.ClientHide](KO-UO-Commands-04#entry-api-uo-clienthide) — serial 로드된 아이템이나 ClassicUO 디스플레이의 기타 캐릭터(컨테이너, 종이인형, 장착된 아이템 포함)를 숨깁니다.
- [UO.ClientInfo](KO-UO-Commands-04#entry-api-uo-clientinfo) — 실행 중인 클라이언트에 대한 간략한 정보를 읽습니다.
- [UO.ClientMarkChar](KO-UO-Commands-04#entry-api-uo-clientmarkchar) — 클라이언트 라벨 LastTarget 및/또는 LastAttack을 업데이트합니다.
- [UO.ClientPath](KO-UO-Commands-04#entry-api-uo-clientpath) — 클라이언트 설치/실행 가능 디렉터리를 반환합니다.
- [UO.ClientPrint](KO-UO-Commands-04#entry-api-uo-clientprint) — 스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.
- [UO.ClientPrintEx](KO-UO-Commands-04#entry-api-uo-clientprintex) — 로드된 개체 위에 사용자에게만 표시되는 비문(예: 선택한 대상의 표시 또는 캐릭터 위의 경고)을 만듭니다. 이것은 캐릭터의 말이나 게임창 하단의 메시지가 아닙니다.
- [UO.ClientProfilePath](KO-UO-Commands-04#entry-api-uo-clientprofilepath) — 현재 클라이언트 프로필 디렉터리를 반환합니다.
- [UO.ClientRequestObjectTarget](KO-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) — 항목이나 문자를 수동으로 선택하기 위한 로컬 십자선을 엽니다.
- [UO.ClientRequestTileTarget](KO-UO-Commands-04#entry-api-uo-clientrequesttiletarget) — 점/타일 또는 개체를 수동으로 선택하기 위한 로컬 십자선을 엽니다.
- [UO.ClientTargetResponse](KO-UO-Commands-04#entry-api-uo-clienttargetresponse) — 마지막 로컬 ClientRequest*의 결과를 배열에 복사합니다.
- [UO.ClientTargetResponsePresent](KO-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) — 마지막 로컬 선택 요청에 대한 응답이 수신되었는지 확인합니다.
- [UO.CloseClientGump](KO-UO-Commands-04#entry-api-uo-closeclientgump) — ServerSerial가 전달된 ID와 일치하는 로컬 서버 검프를 제거합니다.
- [UO.CloseClientUIWindow](KO-UO-Commands-04#entry-api-uo-closeclientuiwindow) — 특정 개체에 대해 지정된 유형의 로컬 클라이언트 창을 닫습니다. 예를 들어, 캐릭터의 종이 인형, 상태, 배낭 창 등을 제거할 수 있습니다. 이 명령은 게임 클라이언트를 닫지 않으며 서버 검프 버튼에 응답하지 않습니다.
- [UO.CloseHandle](KO-UO-Commands-04#entry-api-uo-closehandle) — Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다.
- [UO.CloseMenu](KO-UO-Commands-04#entry-api-uo-closemenu) — CancelForBadNewbie를 통해 활성화된 모든 이전 서버 메뉴를 취소합니다.
- [UO.CloseSimpleGump](KO-UO-Commands-04#entry-api-uo-closesimplegump) — 엄격한 인덱스에 의해 닫힐 수 있는 서버 검프를 로컬에서 닫습니다.
- [UO.CloseUO](KO-UO-Commands-04#entry-api-uo-closeuo) — Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다.
- [UO.ColdResist](KO-UO-Commands-04#entry-api-uo-coldresist) — 현재 캐릭터의 저항 필드: 콜드를 읽습니다.
- [UO.ColorPrint](KO-UO-Commands-04#entry-api-uo-colorprint) — 스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.
- [UO.CommandPrefix](KO-UO-Commands-04#entry-api-uo-commandprefix) — 인수가 없으면 읽고 인수 하나로 변경 — 채팅 명령 접두사.
- [UO.ConColor](KO-UO-Commands-04#entry-api-uo-concolor) — 이 스크립트 런타임의 후속 시스템 메시지에 대해 UO hue를 설정합니다.
- [UO.ConfirmTrade](KO-UO-Commands-04#entry-api-uo-confirmtrade) — 선택한 교환에 대한 사용자 정의 동의 플래그를 설정합니다.
- [UO.Connect](KO-API-UO-Connect) — 현재 클라이언트 세션의 연결 또는 재연결을 요청합니다.
- [UO.Connected](KO-API-UO-Connected) — 현재 세션이 게임 세계에 있는지, 게임 연결이 열려 있는지 확인합니다. 캐릭터 행동 전이나 입장 대기 중에 사용하세요.
- [UO.ConnectedTime](KO-UO-Commands-04#entry-api-uo-connectedtime) — 캐릭터가 마지막으로 월드에 성공적으로 진입한 달력 스탬프를 반환합니다. 동일한 작업을 계속하기 전에 대기하거나 일시 중지하는 동안 연결이 변경되었는지 이해하는 데 도움이 됩니다.
- [UO.ConsoleEntryReply](KO-UO-Commands-04#entry-api-uo-consoleentryreply) — MessageManager.SendServerPromptResponse를 통해 활성 서버 프롬프트에 텍스트로 응답합니다.
- [UO.ConsoleEntryUnicodeReply](KO-UO-Commands-04#entry-api-uo-consoleentryunicodereply) — MessageManager.SendServerPromptResponse를 통해 활성 서버 프롬프트에 텍스트로 응답합니다.
- [UO.ConsolePrint](KO-UO-Commands-04#entry-api-uo-consoleprint) — 스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.
- [UO.ContainerOf](KO-UO-Commands-04#entry-api-uo-containerof) — 항목의 직계 상위 항목을 읽습니다.
- [UO.ContainerOff](KO-UO-Commands-04#entry-api-uo-containeroff) — 지정된 수신 런타임 컨테이너를 재설정합니다.
- [UO.ConvertIntegerToFlags](KO-UO-Commands-05#entry-api-uo-convertintegertoflags) — 타일 ​​플래그의 숫자 마스크를 열거형 이름 배열 TileFlag로 구문 분석합니다.
- [UO.Count](KO-UO-Commands-05#entry-api-uo-count) — 검색을 수행하고 찾은 항목의 단위를 요약합니다.
- [UO.CountEx](KO-API-UO-CountEx) — 컨테이너 바로 안의 아이템 수량을 세며 중첩 가방은 검색하지 않습니다. 지면에서는 일치하는 캐릭터/NPC도 각각 1개로 셉니다. FindDistance, FindVertical, Ignore는 계속 적용됩니다. FindItem, FindCount, FindFullQuantity, GetFoundItems는 바꾸지 않습니다.
- [UO.CountGround](KO-UO-Commands-05#entry-api-uo-countground) — 검색을 수행하고 찾은 항목의 단위를 요약합니다.

<a name="uo-letter-d"></a>

## D

- [UO.Date](KO-UO-Commands-05#entry-api-uo-date) — 숫자 YYMMDD를 사용하여 컴퓨터의 현지 달력 날짜를 읽습니다. 일련의 일일 활동 이름을 지정하거나 날짜 변경을 감지하는 데 유용합니다.
- [UO.Dead](KO-UO-Commands-05#entry-api-uo-dead) — 캐릭터 사망을 확인합니다.
- [UO.DeleteFindList](KO-UO-Commands-05#entry-api-uo-deletefindlist) — 지정된 목록, list/type 또는 list/type/color 접두사와 일치하는 모든 정의를 제거합니다. 설정된 규칙의 나머지 부분을 유지하면서 한 가지 유형의 항목 또는 특정 hue를 제거할 수 있습니다.
- [UO.DeleteIgnoreList](KO-UO-Commands-05#entry-api-uo-deleteignorelist) — 전체 명명된 필터 또는 그 안에 있는 선택된 규칙을 제거합니다. 다른 예외는 유지하면서 특정 type 또는 hue를 검색에 다시 허용해야 할 때 사용하세요.
- [UO.DeleteJournal](KO-UO-Commands-05#entry-api-uo-deletejournal) — 공유 로컬 로그에서 줄을 제거합니다.
- [UO.DeleteObject](KO-UO-Commands-05#entry-api-uo-deleteobject) — 런타임 테이블에서 저장된 개체 이름을 제거합니다.
- [UO.Dex](KO-UO-Commands-05#entry-api-uo-dex) — 캐릭터의 현재 민첩성(Dexterity, DEX)을 읽어옵니다.
- [UO.Dexterity](KO-UO-Commands-05#entry-api-uo-dexterity) — 캐릭터의 현재 민첩성(Dexterity, DEX)을 읽어옵니다.
- [UO.Dir](KO-UO-Commands-05#entry-api-uo-dir) — 클라이언트 모델에서 캐릭터 방향을 읽습니다.
- [UO.Direction](KO-UO-Commands-05#entry-api-uo-direction) — 클라이언트 모델에서 캐릭터 방향을 읽습니다.
- [UO.Disarm](KO-UO-Commands-05#entry-api-uo-disarm) — 손에서 무기와 방패를 제거합니다: 레이어 1 및 2. 의류에 영향을 미치지 않습니다.
- [UO.Disconnect](KO-API-UO-Disconnect) — 현재 또는 설치된 클라이언트 전송의 연결을 끊고 다시 연결하기 위한 스크립트를 준비합니다.
- [UO.DisconnectedTime](KO-API-UO-DisconnectedTime) — 마지막으로 게임 연결이 끊어졌을 때의 달력 스탬프를 반환합니다. 중단을 진단하고 연결 완료 기간을 추정하는 데 필요하며 로그인 시도 횟수를 결정하는 데는 필요하지 않습니다.
- [UO.Dismount](KO-API-UO-Dismount) — Mount와 Dismount는 수동 더블 클릭이나 전투 모드 공격 처리를 거치지 않고 개체 사용 요청을 전송합니다. int는 Mount 레이어의 현재 아이템 serial이며 성공 여부가 아닙니다.
- [UO.Dist](KO-UO-Commands-05#entry-api-uo-dist) — 두 월드 포인트 사이의 셀 거리(절대 차이 X 및 Y 중 가장 큰 값)를 계산합니다.
- [UO.Drag](KO-UO-Commands-05#entry-api-uo-drag) — 특정 항목을 커서로 올립니다. 별도의 4개 인수 형식은 Windows 창에서 마우스를 드래그합니다.
- [UO.DragItem](KO-UO-Commands-05#entry-api-uo-dragitem) — 특정 항목을 선택하고 이번 런타임 동안 DropItem 동안 기억합니다.
- [UO.Dress](KO-UO-Commands-05#entry-api-uo-dress) — 이전에 저장한 이름의 의류 세트를 복원합니다.
- [UO.DressSavedSet](KO-UO-Commands-05#entry-api-uo-dresssavedset) — 이름 없이 UO.SetDress()를 호출하여 저장한 옷 세트를 복원합니다.
- [UO.DressSpeed](KO-UO-Commands-05#entry-api-uo-dressspeed) — 현재 런타임에서 옷 입기/벗기 작업 사이의 일시 중지를 읽거나 설정합니다. 서버 규칙에 대해 일련의 작업을 너무 빨리 보내는 것을 방지하는 데 도움이 됩니다.
- [UO.Drop](KO-UO-Commands-05#entry-api-uo-drop) — 기본적으로 지정된 아이템을 캐릭터 아래의 지면으로 완전히 전송합니다.
- [UO.DropCheckCoord](KO-UO-Commands-05#entry-api-uo-dropcheckcoord) — 아이템을 땅에 떨어뜨릴 때 좌표 범위 확인을 읽거나 변경합니다.
- [UO.DropDelay](KO-UO-Commands-05#entry-api-uo-dropdelay) — 아이템 전송에 사용되는 GrabDelay 런타임 지연을 읽거나 변경합니다.
- [UO.DropHere](KO-UO-Commands-05#entry-api-uo-drophere) — 지정된 아이템/스택 전체를 캐릭터의 현재 지점에 있는 지면으로 옮깁니다.
- [UO.DropItem](KO-UO-Commands-05#entry-api-uo-dropitem) — 동일한 런타임에서 이전에 Drag/DragItem로 선택한 항목을 재설정합니다.
- [UO.Dump](KO-UO-Commands-05#entry-api-uo-dump) — 클라이언트에 알려진 개체의 진단 스냅샷을 인쇄합니다.
- [UO.Dye](KO-UO-Commands-06#entry-api-uo-dye) — 전송된 컬러링 아이템을 사용합니다. 두 번째 인수는 UO.Wait-target 객체를 미리 설정합니다.

<a name="uo-letter-e"></a>

## E

- [UO.EasyObject](KO-UO-Commands-06#entry-api-uo-easyobject) — 대화형 대상 쿼리 없이 개체 이름을 저장합니다.
- [UO.EmoteAction](KO-UO-Commands-06#entry-api-uo-emoteaction) — 캐릭터 액션/애니메이션 문자열 이름을 GameActions.EmoteAction로 보냅니다.
- [UO.EmptyContainer](KO-UO-Commands-06#entry-api-uo-emptycontainer) — 상자, 가방, 시체 등의 직접적인 내용물을 모두 지정된 용기로 옮깁니다. 첫 번째 매개변수는 항상 밀리초 단위의 지연입니다. 소스가 지정되지 않으면 로컬 범위가 나타납니다. 소스 컨테이너를 선택합니다. 기본 목적지는 현재 캐릭터의 배낭입니다.
- [UO.EnergyResist](KO-UO-Commands-06#entry-api-uo-energyresist) — 현재 캐릭터의 저항장인 에너지를 읽습니다.
- [UO.Equip](KO-UO-Commands-06#entry-api-uo-equip) — 선택한 아이템을 캐릭터의 지정된 레이어에 장착합니다.
- [UO.EquipDressSet](KO-UO-Commands-06#entry-api-uo-equipdressset) — 대체 이름 DressSavedSet: 이름이 지정되지 않은 동일한 옷 세트를 복원합니다.
- [UO.EquipItems](KO-UO-Commands-06#entry-api-uo-equipitems) — 하나의 아이템 또는 여러 아이템을 장착하세요. 각 아이템의 레이어는 웨어러블 데이터에 따라 결정되므로 백팩에도 착용할 수 있습니다.
- [UO.EquipLastWeapon](KO-UO-Commands-06#entry-api-uo-equiplastweapon) — 마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다.
- [UO.EquipT](KO-UO-Commands-06#entry-api-uo-equipt) — 가방에서 그래픽 유형으로 아이템을 찾고 지정한 슬롯에 장착을 요청합니다.
- [UO.Equipt](KO-UO-Commands-06#entry-api-uo-equipt-integer) — 숫자 슬롯과 그래픽 유형으로 장착을 요청하고 클라이언트가 수락했는지 반환합니다.
- [UO.EUO2ID](KO-UO-Commands-06#entry-api-uo-euo2id) — A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.
- [UO.EUO2Inj](KO-UO-Commands-06#entry-api-uo-euo2inj) — A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.
- [UO.EUO2Type](KO-UO-Commands-06#entry-api-uo-euo2type) — A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.
- [UO.Exec](KO-UO-Commands-06#entry-api-uo-exec) — 텍스트 게임 명령을 실행하거나 등록된 C# 대리자 또는 로드된 C# 파일을 실행합니다.
- [UO.Exists](KO-UO-Commands-06#entry-api-uo-exists) — 클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.
- [UO.ExtChangeProfile](KO-UO-Commands-06#entry-api-uo-extchangeprofile) — 세션 연결이 끊어지면 다음 셀프 클라이언트 연결을 위해 선택한 프로필을 변경합니다.
- [UO.ExtendedInfo](KO-UO-Commands-06#entry-api-uo-extendedinfo) — 현재 클라이언트 연결 구성의 4개 필드를 반환합니다.

<a name="uo-letter-f"></a>

## F

- [UO.FillInfoWindow](KO-UO-Commands-06#entry-api-uo-fillinfowindow) — 텍스트 창에 한 줄을 추가하여 표시합니다.
- [UO.FillNewWindow](KO-UO-Commands-06#entry-api-uo-fillnewwindow) — 클라이언트 텍스트 창의 내용을 지정한 텍스트로 바꾸고 창을 표시합니다.
- [UO.FilterSpeech](KO-UO-Commands-06#entry-api-uo-filterspeech) — 클라이언트 음성 필터를 활성화하거나 비활성화합니다.
- [UO.FilterWeather](KO-UO-Commands-06#entry-api-uo-filterweather) — 클라이언트 날씨 필터를 활성화하거나 비활성화합니다.
- [UO.FindAnyType](KO-UO-Commands-07#entry-api-uo-findanytype) — 주어진 graphic 몸체 중 하나와 가장 가까운 로드된 mobile를 찾습니다. 특정 유형의 생물을 검색하는 데 사용됩니다. 이 팀은 상자나 땅에 있는 아이템을 찾지 않습니다. FindType/FindList가 필요합니다.
- [UO.FindAtCoord](KO-UO-Commands-07#entry-api-uo-findatcoord) — 현재 지도의 정확한 X/Y 타일 하나에서 로드된 세계 객체를 검색합니다.
- [UO.FindByNotoriety](KO-UO-Commands-07#entry-api-uo-findbynotoriety) — 지정된 악명 상태 중 하나와 가장 가까운 다른 문자/NPC를 찾습니다. 먼저 적, 아군 또는 관찰된 대상을 선택한 다음 공격할지 아니면 따라갈지 별도로 결정해야 할 때 유용합니다.
- [UO.FindCount](KO-UO-Commands-07#entry-api-uo-findcount) — ID가 전달되면 지정된 스택에 있는 1의 개수를 읽습니다. 인수가 없는 형식은 마지막 검색의 개체 수라는 별도의 의미를 유지합니다.
- [UO.FindDistance](KO-UO-Commands-07#entry-api-uo-finddistance) — 기본 수평 검색 반경을 읽거나 수정합니다.
- [UO.FindFullQuantity](KO-UO-Commands-07#entry-api-uo-findfullquantity) — 마지막 검색 스냅샷의 총 단위 수를 읽습니다.
- [UO.FindItem](KO-UO-Commands-07#entry-api-uo-finditem) — 마지막 정규 검색의 첫 번째 결과의 serial를 읽습니다.
- [UO.FindList](KO-UO-Commands-08#entry-api-uo-findlist) — 여러 type/hue에서 다운로드한 항목이나 모바일을 검색합니다. 첫 번째 serial를 문자열로 반환하고 FindItem, FindCount 및 GetFoundItems에 대해 정렬된 전체 결과를 저장합니다.
- [UO.FindMan](KO-UO-Commands-08#entry-api-uo-findman) — 악명, 거리, 키, 신체 및 hue를 기준으로 serial를 찾습니다. 자동 공격 없이 대상을 미리 선택하는 데 사용됩니다.
- [UO.FindMobile](KO-UO-Commands-08#entry-api-uo-findmobile) — 결합 문자열 필터를 사용하여 가장 가까운 로드된 캐릭터/생물을 찾습니다. 플레이어 자신은 제외됩니다.
- [UO.FindNotoriety](KO-UO-Commands-08#entry-api-uo-findnotoriety) — 또 다른 mobile를 하나씩 body/type 찾아 악명을 허용합니다. 올바른 태도를 지닌 특정 성격이 필요할 때 적합합니다. 고급 모양을 사용하면 반경, 높이 및 hue를 제한할 수 있습니다. 이것은 공격이 아닌 개체 선택일 뿐입니다.
- [UO.FindQuantity](KO-UO-Commands-08#entry-api-uo-findquantity) — 첫 번째 검색 결과에서 현재 수량을 읽습니다.
- [UO.FindType](KO-UO-Commands-08#entry-api-uo-findtype) — 클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 16진수 문자열 serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 이 명령 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.
- [UO.FindTypeEx](KO-UO-Commands-08#entry-api-uo-findtypeex) — 컨테이너나 지면에서 하나의 그래픽과 색상을 검색하고 찾은 하나를 반환합니다 ID.
- [UO.FindTypesArrayEx](KO-UO-Commands-08#entry-api-uo-findtypesarrayex) — 한 번의 순회에서 다양한 그래픽, 색상 및 컨테이너를 검색하고 찾은 항목 ID을 반환합니다. 전체 목록은 GetFoundItems를 통해 읽습니다.
- [UO.FindVertical](KO-UO-Commands-08#entry-api-uo-findvertical) — 기본 검색에서 허용되는 높이 차이를 읽거나 수정합니다.
- [UO.FireResist](KO-UO-Commands-08#entry-api-uo-fireresist) — 현재 캐릭터의 저항 필드인 불을 읽습니다.
- [UO.Flying](KO-UO-Commands-08#entry-api-uo-flying) — 캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.
- [UO.Follow](KO-API-UO-Follow) — 로드된 캐릭터/NPC의 배경 추적 또는 X, Y, Z 지점으로의 이동을 활성화합니다. 이동 중에 클라이언트는 전송된 중지 조건을 확인합니다. 호출 직후 스크립트가 계속 실행됩니다.
- [UO.FollowAccuracyZ](KO-API-UO-FollowAccuracyZ) — 캐릭터나 NPC의 ID로 `Follow`할 때 허용할 최대 Z 높이 차이를 읽거나 설정합니다.
- [UO.Followers](KO-UO-Commands-08#entry-api-uo-followers) — 캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
- [UO.FollowersMax](KO-UO-Commands-08#entry-api-uo-followersmax) — 캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
- [UO.FollowState](KO-API-UO-FollowState) — 현재 실행 중인 스크립트가 시작한 `UO.Follow`의 상태를 조회합니다.
- [UO.FontColor](KO-UO-Commands-08#entry-api-uo-fontcolor) — hue를 이 스크립트의 후속 로컬 UO.UOAMessage로 설정합니다. 캐릭터의 음성 색상, 일반 UO.Print, InfoFindList 또는 IDE 테마를 변경하지 않습니다.
- [UO.Forget](KO-UO-Commands-08#entry-api-uo-forget) — 메시지 없이 런타임 개체에서 저장된 이름을 제거합니다.
- [UO.FoundedParamId](KO-UO-Commands-08#entry-api-uo-foundedparamid) — 일치하는 검색 패턴 대안의 수를 반환합니다.
- [UO.Frozen](KO-UO-Commands-08#entry-api-uo-frozen) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.FunRunning](KO-UO-Commands-09#entry-api-uo-funrunning) — 등록된 지정된 이름의 C#-콜백이 실행되는지 확인합니다. 결과 1는 수동 일시 중지를 활성화합니다. 완료되거나 취소된 작업은 0를 제공합니다.

<a name="uo-letter-g"></a>

## G

- [UO.GameServerIPString](KO-UO-Commands-09#entry-api-uo-gameserveripstring) — 클라이언트의 전역 설정에서 구성된 서버 주소를 읽습니다.
- [UO.GetAbilityID](KO-UO-Commands-09#entry-api-uo-getabilityid) — ID 클라이언트 디렉터리에서 무기 능력 이름이나 숫자 문자열을 확인합니다.
- [UO.GetAbilityName](KO-UO-Commands-09#entry-api-uo-getabilityname) — ID 디렉토리에서 무기 능력의 이름을 반환합니다.
- [UO.GetActiveAbility](KO-UO-Commands-09#entry-api-uo-getactiveability) — 캐릭터가 활성화한 전투 능력의 이름을 읽습니다.
- [UO.GetAlive](KO-UO-Commands-09#entry-api-uo-getalive) — 사망 흔적이 없는 물체의 존재 여부를 확인합니다.
- [UO.GetAltName](KO-UO-Commands-09#entry-api-uo-getaltname) — 클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다.
- [UO.GetArmor](KO-UO-Commands-09#entry-api-uo-getarmor) — 현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.
- [UO.GetArrayLength](KO-UO-Commands-09#entry-api-uo-getarraylength) — 제한된 반복과 안전한 인덱스 읽기를 위해 즉시 배열 셀을 계산합니다.
- [UO.GetARStatus](KO-UO-Commands-09#entry-api-uo-getarstatus) — 현재 관리자 세션 또는 글로벌 클라이언트의 자동 재연결을 위한 플래그를 읽습니다.
- [UO.GetAutoBuyDelay](KO-UO-Commands-09#entry-api-uo-getautobuydelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.GetAutoSellDelay](KO-UO-Commands-09#entry-api-uo-getautoselldelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.GetBuffBarInfo](KO-UO-Commands-09#entry-api-uo-getbuffbarinfo) — 현재 캐릭터의 버프 아이콘 스냅샷을 반환합니다.
- [UO.GetCharsListForShard](KO-UO-Commands-09#entry-api-uo-getcharslistforshard) — 클라이언트에 알려진 현재 샤드의 캐릭터 이름을 반환합니다.
- [UO.GetCliloc](KO-UO-Commands-09#entry-api-uo-getcliloc) — OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.
- [UO.GetClilocByID](KO-UO-Commands-09#entry-api-uo-getclilocbyid) — 게임 파일의 cliloc 템플릿을 변환하고 전달된 매개변수를 대체합니다.
- [UO.GetColdResist](KO-UO-Commands-09#entry-api-uo-getcoldresist) — 현재 캐릭터의 저항 필드: 콜드를 읽습니다.
- [UO.GetColor](KO-UO-Commands-09#entry-api-uo-getcolor) — hue 개체를 읽고 16진수 문자열로 형식을 지정합니다.
- [UO.GetContent](KO-UO-Commands-09#entry-api-uo-getcontent) — 컨테이너나 지상에 적재된 물품의 내용물을 직접 읽어냅니다.
- [UO.GetContextMenu](KO-UO-Commands-09#entry-api-uo-getcontextmenu) — 현재 상황에 맞는 메뉴 모델의 항목 문자열을 읽습니다.
- [UO.GetDead](KO-UO-Commands-09#entry-api-uo-getdead) — 캐릭터 사망을 확인합니다.
- [UO.GetDex](KO-UO-Commands-09#entry-api-uo-getdex) — 캐릭터의 현재 민첩성(Dexterity, DEX)을 읽어옵니다.
- [UO.GetDexterity](KO-UO-Commands-09#entry-api-uo-getdexterity) — 캐릭터의 현재 민첩성(Dexterity, DEX)을 읽어옵니다.
- [UO.GetDir](KO-UO-Commands-09#entry-api-uo-getdir) — 클라이언트 모델에서 캐릭터 방향을 읽습니다.
- [UO.GetDirection](KO-UO-Commands-10#entry-api-uo-getdirection) — 클라이언트 모델에서 캐릭터 방향을 읽습니다.
- [UO.GetDistance](KO-UO-Commands-10#entry-api-uo-getdistance) — 최대 X/Y 차이를 기준으로 셀 내 거리를 측정합니다. 이는 길찾기가 없는 기하학적 추정입니다.
- [UO.GetEasyUO](KO-UO-Commands-10#entry-api-uo-geteasyuo) — 사용자의 Windows 레지스트리 EasyUO에서 문자열을 읽습니다.
- [UO.GetEnergyResist](KO-UO-Commands-10#entry-api-uo-getenergyresist) — 현재 캐릭터의 저항장인 에너지를 읽습니다.
- [UO.GetEquipment](KO-UO-Commands-10#entry-api-uo-getequipment) — 0이 아닌 객체 레이어의 장비 목록을 읽습니다.
- [UO.GetFindedList](KO-UO-Commands-10#entry-api-uo-getfindedlist) — 마지막 일반 검색 목록 ID의 복사본을 만듭니다.
- [UO.GetFireResist](KO-UO-Commands-10#entry-api-uo-getfireresist) — 현재 캐릭터의 저항 필드인 불을 읽습니다.
- [UO.GetFlags](KO-UO-Commands-10#entry-api-uo-getflags) — 알려진 로컬 개체에서 Entity.Flags 비트마스크를 읽습니다.
- [UO.GetFlying](KO-UO-Commands-10#entry-api-uo-getflying) — 캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.
- [UO.GetFollowers](KO-UO-Commands-10#entry-api-uo-getfollowers) — 캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
- [UO.GetFollowersMax](KO-UO-Commands-10#entry-api-uo-getfollowersmax) — 캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
- [UO.GetFoundedText](KO-UO-Commands-10#entry-api-uo-getfoundedtext) — 선택한 로그 항목의 텍스트를 반환합니다.
- [UO.GetFoundedTextColor](KO-UO-Commands-10#entry-api-uo-getfoundedtextcolor) — 선택한 로그 항목의 색상을 반환합니다.
- [UO.GetFoundedTextID](KO-UO-Commands-10#entry-api-uo-getfoundedtextid) — 일치하는 검색 패턴 대안의 수를 반환합니다.
- [UO.GetFoundedTextIndex](KO-UO-Commands-10#entry-api-uo-getfoundedtextindex) — 선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.
- [UO.GetFoundedTextSerial](KO-UO-Commands-10#entry-api-uo-getfoundedtextserial) — 선택한 저널 항목의 저자를 serial 반환합니다.
- [UO.GetFoundedTextTimer](KO-UO-Commands-10#entry-api-uo-getfoundedtexttimer) — 선택한 로그 항목의 밀리초 타임스탬프를 반환합니다.
- [UO.GetFoundItems](KO-UO-Commands-10#entry-api-uo-getfounditems) — 마지막 일반 검색 목록 ID의 복사본을 만듭니다.
- [UO.GetFrozen](KO-UO-Commands-10#entry-api-uo-getfrozen) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.GetGlobal](KO-API-UO-GetGlobal) — 스크립트와 프로필이 공유하는 텍스트 값을 키로 읽습니다.
- [UO.GetGlobalShared](KO-API-UO-GetGlobalShared) — 스크립트와 프로필이 공유하는 텍스트 값을 키로 읽습니다.
- [UO.GetGold](KO-UO-Commands-10#entry-api-uo-getgold) — 현재 캐릭터의 상태에서 골드의 양을 읽어옵니다.
- [UO.GetGraphic](KO-UO-Commands-10#entry-api-uo-getgraphic) — 항목의 graphic 또는 문자의 body을 읽고 16진수 텍스트로 반환합니다.
- [UO.GetGump](KO-API-UO-GetGump) — 선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다.
- [UO.GetGumpButtonsDescription](KO-UO-Commands-10#entry-api-uo-getgumpbuttonsdescription) — 일반 서버 검프 버튼에 대한 설명을 반환합니다.
- [UO.GetGumpCount](KO-UO-Commands-10#entry-api-uo-getgumpcount) — 짧은 버전 GetGumpsCount: 활성 서버 검프 수.
- [UO.GetGumpFullLines](KO-UO-Commands-10#entry-api-uo-getgumpfulllines) — 중첩된 서버 검프를 포함하여 모든 살아있는 요소에 대한 설명을 반환합니다.
- [UO.GetGumpID](KO-UO-Commands-10#entry-api-uo-getgumpid) — 서버 검프 인덱스에서 GumpID 창 유형 ID를 읽습니다.
- [UO.GetGumpInfo](KO-API-UO-GetGumpInfo) — 단일 서버 Gump의 식별자 및 요소에 대한 일관된 스냅샷을 반환합니다.
- [UO.GetGumpsCount](KO-UO-Commands-11#entry-api-uo-getgumpscount) — 활성 서버 검프 수를 반환합니다.
- [UO.GetGumpSerial](KO-UO-Commands-10#entry-api-uo-getgumpserial) — 서버 검프 인덱스로 serial 인스턴스/창 소유자를 읽습니다.
- [UO.GetGumpShortLines](KO-UO-Commands-10#entry-api-uo-getgumpshortlines) — 서버 Gump의 텍스트 요소 및 버튼에 대한 설명을 반환합니다.
- [UO.GetGumpTextLines](KO-UO-Commands-11#entry-api-uo-getgumptextlines) — 레이블, HTML, 입력 필드 및 서버 검프 스위치 레이블의 비어 있지 않은 텍스트를 반환합니다.
- [UO.GetHidden](KO-UO-Commands-11#entry-api-uo-gethidden) — 캐릭터의 스텔스를 테스트합니다.
- [UO.GetHP](KO-UO-Commands-11#entry-api-uo-gethp) — 로컬 모델에서 현재 상태를 읽습니다.
- [UO.GetIgnoreList](KO-UO-Commands-11#entry-api-uo-getignorelist) — Ignore를 통해 serial 필터에 추가된 특정 ID을 보여줍니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의 명명된 규칙 type/hue은 이 배열에 포함되지 않습니다.
- [UO.GetInfo](KO-UO-Commands-11#entry-api-uo-getinfo) — 정확한 문자 선택기에 대해서만 문자 이름을 반환합니다.
- [UO.GetInt](KO-UO-Commands-11#entry-api-uo-getint) — 캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.
- [UO.GetIntelligence](KO-UO-Commands-11#entry-api-uo-getintelligence) — 캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.
- [UO.GetJournal](KO-UO-Commands-11#entry-api-uo-getjournal) — 현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대한 해당 항목을 선택합니다.
- [UO.GetJournalColor](KO-UO-Commands-11#entry-api-uo-getjournalcolor) — 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 hue 필드를 읽습니다.
- [UO.GetJournalSerial](KO-UO-Commands-11#entry-api-uo-getjournalserial) — 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다.
- [UO.GetLandscapeTile](KO-UO-Commands-11#entry-api-uo-getlandscapetile) — 현재 카드의 한 셀의 토지를 읽습니다.
- [UO.GetLandTileAt](KO-UO-Commands-11#entry-api-uo-getlandtileat) — 선택한 셀의 확장된 토지 기록을 반환합니다.
- [UO.GetLandTileData](KO-UO-Commands-11#entry-api-uo-getlandtiledata) — 타일데이터에서 확장된 토지 참조 레코드를 읽습니다.
- [UO.GetLandTilesArray](KO-UO-Commands-11#entry-api-uo-getlandtilesarray) — 직사각형의 graphic/type에 있는 육지 타일을 검색합니다.
- [UO.GetLandTilesArrayEx](KO-UO-Commands-11#entry-api-uo-getlandtilesarrayex) — 직사각형의 graphic/type에 있는 육지 타일을 검색합니다.
- [UO.GetLastMenuItems](KO-UO-Commands-11#entry-api-uo-getlastmenuitems) — 이미 열려 있는 기존 서버 메뉴의 항목을 읽어옵니다.
- [UO.GetLayer](KO-UO-Commands-11#entry-api-uo-getlayer) — 아이템이 사용하는 장비 슬롯의 이름을 읽습니다.
- [UO.GetLayerCount](KO-UO-Commands-11#entry-api-uo-getlayercount) — 하나의 셀에 있는 비지구 기하학 기록을 계산합니다.
- [UO.GetLife](KO-UO-Commands-11#entry-api-uo-getlife) — 로컬 모델에서 현재 상태를 읽습니다.
- [UO.GetLocked](KO-UO-Commands-11#entry-api-uo-getlocked) — mobile 마비를 확인합니다.
- [UO.GetLuck](KO-UO-Commands-11#entry-api-uo-getluck) — 캐릭터의 상태 카운터(행운 포인트)를 읽습니다.
- [UO.GetMana](KO-UO-Commands-11#entry-api-uo-getmana) — 로컬 모델에서 현재 마나를 읽습니다.
- [UO.GetMapCell](KO-UO-Commands-11#entry-api-uo-getmapcell) — 하나의 지도 사각형에서 graphic, 높이 및 토지 플래그를 읽습니다.
- [UO.GetMaxHP](KO-UO-Commands-11#entry-api-uo-getmaxhp) — 로컬 모델에서 최대 상태를 읽습니다.
- [UO.GetMaxLife](KO-UO-Commands-11#entry-api-uo-getmaxlife) — 로컬 모델에서 최대 상태를 읽습니다.
- [UO.GetMaxMana](KO-UO-Commands-11#entry-api-uo-getmaxmana) — 로컬 모델에서 최대 마나를 읽습니다.
- [UO.GetMaxStam](KO-UO-Commands-12#entry-api-uo-getmaxstam) — 로컬 모델에서 최대 내구성을 읽습니다.
- [UO.GetMaxStamina](KO-UO-Commands-12#entry-api-uo-getmaxstamina) — 로컬 모델에서 최대 내구성을 읽습니다.
- [UO.GetMaxWeight](KO-UO-Commands-12#entry-api-uo-getmaxweight) — 캐릭터의 상태 카운터(돌의 최대 무게)를 읽습니다.
- [UO.GetMenuItems](KO-UO-Commands-12#entry-api-uo-getmenuitems) — 이미 열려 있는 기존 서버 메뉴의 항목을 읽어옵니다.
- [UO.GetMenuItemsEx](KO-UO-Commands-12#entry-api-uo-getmenuitemsex) — 이미 열려 있는 기존 서버 메뉴의 항목을 읽어옵니다.
- [UO.GetMobile](KO-UO-Commands-12#entry-api-uo-getmobile) — 부동산에 대한 간략한 기록을 하나씩 수집합니다 ID.
- [UO.GetMobiles](KO-UO-Commands-12#entry-api-uo-getmobiles) — 일치하는 로드된 문자/NPC의 배열 ID을 가져옵니다. 스크립트가 여러 대상을 확인하거나, 자체 대상을 선택하거나, 환경을 계산하거나, 작업 전에 자체 조건을 추가해야 할 때 필요합니다.
- [UO.GetMultiAllParts](KO-UO-Commands-12#entry-api-uo-getmultiallparts) — 한 집의 구성 요소에 대한 기록을 읽습니다.
- [UO.GetMultiPartsAtPosition](KO-UO-Commands-12#entry-api-uo-getmultipartsatposition) — 지정된 월드 셀에 있는 주택의 구성 요소를 읽습니다.
- [UO.GetMultis](KO-UO-Commands-12#entry-api-uo-getmultis) — 클라이언트가 홈/멀티로 인식한 로드된 개체 목록입니다.
- [UO.GetName](KO-UO-Commands-12#entry-api-uo-getname) — 클라이언트가 알고 있는 아이템이나 캐릭터의 이름을 읽습니다.
- [UO.GetNextStepZ](KO-UO-Commands-12#entry-api-uo-getnextstepz) — 지정된 방향에서 다음 단계의 예상 높이를 계산합니다.
- [UO.GetNotoriety](KO-UO-Commands-12#entry-api-uo-getnotoriety) — 클라이언트 모델에서 캐릭터의 평판을 읽습니다.
- [UO.GetParalisa](KO-UO-Commands-12#entry-api-uo-getparalisa) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.GetParalysed](KO-UO-Commands-12#entry-api-uo-getparalysed) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.GetParalyzed](KO-UO-Commands-12#entry-api-uo-getparalyzed) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.GetParent](KO-UO-Commands-12#entry-api-uo-getparent) — 항목의 직계 상위 항목을 읽습니다.
- [UO.GetPathArray](KO-UO-Commands-12#entry-api-uo-getpatharray) — 이동을 수행하지 않고 캐릭터의 현재 위치에서 X/Y까지의 경로를 반환합니다.
- [UO.GetPathArray3D](KO-UO-Commands-12#entry-api-uo-getpatharray3d) — 높이 제어 및 추가 필터를 사용하여 세계의 두 지점 사이의 전체 경로 배열을 계산합니다.
- [UO.GetPauseScriptOnDisconnectStatus](KO-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) — 현재 C# 실행 소유자의 연결 해제 시 일시 중지 정책을 읽습니다.
- [UO.GetPetsCurrent](KO-UO-Commands-12#entry-api-uo-getpetscurrent) — 캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
- [UO.GetPetsMax](KO-UO-Commands-12#entry-api-uo-getpetsmax) — 캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
- [UO.GetPhysicalResist](KO-UO-Commands-13#entry-api-uo-getphysicalresist) — 현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.
- [UO.GetPing](KO-UO-Commands-13#entry-api-uo-getping) — 게임 서버 응답 지연을 읽습니다. 인수가 없으면 마지막 차원을 사용합니다. 시간 초과가 발생하면 새로운 응답을 요청합니다.
- [UO.GetPlayerStatusText](KO-UO-Commands-13#entry-api-uo-getplayerstatustext) — 개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다.
- [UO.GetPoisoned](KO-UO-Commands-13#entry-api-uo-getpoisoned) — 캐릭터의 중독 상태를 확인합니다.
- [UO.GetPoisonResist](KO-UO-Commands-13#entry-api-uo-getpoisonresist) — 현재 캐릭터의 저항 필드인 독을 읽습니다.
- [UO.GetPrice](KO-UO-Commands-13#entry-api-uo-getprice) — serial 항목에 대해 클라이언트에게 알려진 Item.Price를 읽습니다.
- [UO.GetProfile](KO-UO-Commands-13#entry-api-uo-getprofile) — 프로필 창에 대해 서버가 보내는 공개 문자 설명을 읽습니다. 메모를 읽거나 선택한 캐릭터의 설명에서 텍스트를 검색하는 데 유용합니다. 이는 관리자 프로필 설정이 아닙니다.
- [UO.GetQuantity](KO-UO-Commands-13#entry-api-uo-getquantity) — 하나의 항목 스택에 있는 단위 수를 읽습니다.
- [UO.GetQuestArrow](KO-UO-Commands-13#entry-api-uo-getquestarrow) — 서버 작업 화살표의 위치를 ​​읽습니다. 서버에서 수신한 화살표가 가리키는 위치를 스크립트가 알 수 있도록 합니다. Track 명령을 읽지 않습니다.
- [UO.GetRace](KO-UO-Commands-13#entry-api-uo-getrace) — 클라이언트 모델에서 캐릭터의 인종을 읽습니다.
- [UO.GetResist](KO-UO-Commands-13#entry-api-uo-getresist) — 숫자 또는 문자열 선택기를 사용하여 캐릭터의 저항 중 하나를 읽습니다.
- [UO.GetResistCold](KO-UO-Commands-13#entry-api-uo-getresistcold) — 현재 캐릭터의 저항 필드: 콜드를 읽습니다.
- [UO.GetResistEnergy](KO-UO-Commands-13#entry-api-uo-getresistenergy) — 현재 캐릭터의 저항장인 에너지를 읽습니다.
- [UO.GetResistFire](KO-UO-Commands-13#entry-api-uo-getresistfire) — 현재 캐릭터의 저항 필드인 불을 읽습니다.
- [UO.GetResistPhysical](KO-UO-Commands-13#entry-api-uo-getresistphysical) — 현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.
- [UO.GetResistPoison](KO-UO-Commands-13#entry-api-uo-getresistpoison) — 현재 캐릭터의 저항 필드인 독을 읽습니다.
- [UO.GetRun](KO-UO-Commands-13#entry-api-uo-getrun) — 마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.
- [UO.GetRunMountTimer](KO-UO-Commands-13#entry-api-uo-getrunmounttimer) — 한 말의 달리기 단계에 대해 구성된 간격을 밀리초 단위로 표시합니다. 일시적으로 속도를 늦추기 전에 모드 확인, 타이밍 예측, 설정 저장에 유용합니다.
- [UO.GetRunUnMountTimer](KO-UO-Commands-13#entry-api-uo-getrununmounttimer) — 구성된 한 걸음의 간격을 밀리초 단위로 표시합니다. 일시적으로 속도를 늦추기 전에 모드 확인, 타이밍 예측, 설정 저장에 유용합니다.
- [UO.GetScriptName](KO-UO-Commands-13#entry-api-uo-getscriptname) — 활성 실행의 표시 이름을 읽습니다.
- [UO.GetScriptPath](KO-UO-Commands-13#entry-api-uo-getscriptpath) — 활성 시작 소스 파일의 경로를 읽습니다.
- [UO.GetScriptsCount](KO-UO-Commands-13#entry-api-uo-getscriptscount) — 이 클라이언트의 활성 실행을 계산합니다.
- [UO.GetScriptsList](KO-UO-Commands-13#entry-api-uo-getscriptslist) — 현재 숫자 스크립트 인덱스를 반환합니다.
- [UO.GetScriptState](KO-UO-Commands-13#entry-api-uo-getscriptstate) — 인덱스별로 실행 상태를 읽습니다.
- [UO.GetSerial](KO-UO-Commands-13#entry-api-uo-getserial) — 개체 이름을 serial로 확인하고 serial 형식을 16진수 문자열로 지정합니다.
- [UO.GetSex](KO-UO-Commands-13#entry-api-uo-getsex) — 클라이언트 모델에서 성별 및 인종 코드를 읽습니다.
- [UO.GetShopList](KO-UO-Commands-14#entry-api-uo-getshoplist) — NPC 판매자의 마지막 활성 제안 제품을 읽습니다. 매수, 매도 전 종류, 수량, 가격을 확인할 수 있습니다.
- [UO.GetSkillCap](KO-UO-Commands-14#entry-api-uo-getskillcap) — 서버로부터 받은 스킬 리미트를 읽어옵니다.
- [UO.GetSkillCurrentValue](KO-UO-Commands-14#entry-api-uo-getskillcurrentvalue) — 수식어가 포함된 스킬의 유효 값을 읽습니다.
- [UO.GetSkillLockState](KO-UO-Commands-14#entry-api-uo-getskilllockstate) — 로컬 스킬 체인지 모드를 읽습니다.
- [UO.GetSkillValue](KO-UO-Commands-14#entry-api-uo-getskillvalue) — 수식어 없이 스킬의 기본 값을 읽습니다.
- [UO.GetStam](KO-UO-Commands-14#entry-api-uo-getstam) — 로컬 모델에서 현재 체력을 읽습니다.
- [UO.GetStamina](KO-UO-Commands-14#entry-api-uo-getstamina) — 로컬 모델에서 현재 체력을 읽습니다.
- [UO.GetStaticArt](KO-UO-Commands-14#entry-api-uo-getstaticart) — 설치된 Ultima Online 그래픽 파일에서 단일 그래픽 이미지를 가져와 BMP 형식으로 메모리에 반환합니다. 게임 리소스, 아이콘 크기를 확인하고, 픽셀 색상을 읽고, 항목의 색상 버전을 비교하는 데 유용합니다. 명령어 자체로는 창을 열거나, 파일을 저장하거나, 월드에 있는 아이템을 검색하는 기능은 없습니다.
- [UO.GetStaticTileAt](KO-UO-Commands-14#entry-api-uo-getstatictileat) — 선택한 셀의 지면 위 한 레코드의 확장 레코드를 반환합니다.
- [UO.GetStaticTileData](KO-UO-Commands-14#entry-api-uo-getstatictiledata) — 타일데이터에서 정적 확장 참조 항목 graphic를 읽습니다.
- [UO.GetStaticTiles](KO-UO-Commands-14#entry-api-uo-getstatictiles) — 현재 지도의 한 셀에 있는 지상 항목을 읽습니다.
- [UO.GetStaticTilesArray](KO-UO-Commands-14#entry-api-uo-getstatictilesarray) — 직사각형 내에서 graphic/type로 정적/다중/항목 항목을 검색합니다.
- [UO.GetStaticTilesArrayEx](KO-UO-Commands-14#entry-api-uo-getstatictilesarrayex) — 직사각형 내에서 graphic/type로 정적/다중/항목 항목을 검색합니다.
- [UO.GetStatLockState](KO-UO-Commands-14#entry-api-uo-getstatlockstate) — 국부적인 특성 변화 모드를 읽습니다.
- [UO.GetStatus](KO-UO-Commands-14#entry-api-uo-getstatus) — 지정된 mobile의 상태에 대한 서버 요청을 보냅니다.
- [UO.GetStr](KO-UO-Commands-14#entry-api-uo-getstr) — 캐릭터의 현재 파워(Strength, Str)를 읽어옵니다.
- [UO.GetStrength](KO-UO-Commands-14#entry-api-uo-getstrength) — 캐릭터의 현재 파워(Strength, Str)를 읽어옵니다.
- [UO.GetSurfaceZ](KO-UO-Commands-14#entry-api-uo-getsurfacez) — 셀 내 지표면의 평균 높이를 읽습니다.
- [UO.GetTileFlags](KO-UO-Commands-14#entry-api-uo-gettileflags) — 타일데이터 항목에서 비트마스크 graphic 속성을 읽습니다.
- [UO.GetTileHeight](KO-UO-Commands-14#entry-api-uo-gettileheight) — 타일데이터 항목에서 높이 graphic를 읽습니다.
- [UO.GetTileLayer](KO-UO-Commands-14#entry-api-uo-gettilelayer) — 타일데이터 항목에서 장비 레이어 번호를 읽습니다.
- [UO.GetTileName](KO-UO-Commands-14#entry-api-uo-gettilename) — 타일데이터 항목에서 이름 graphic을 읽습니다.
- [UO.GetTileXYM](KO-UO-Commands-14#entry-api-uo-gettilexym) — 현재 로드된 게임 카드 셀의 개체 체인에서 일치하는 graphic ID를 읽습니다.
- [UO.GetTitle](KO-UO-Commands-14#entry-api-uo-gettitle) — 클라이언트에게 알려진 캐릭터의 직함(예: 이름 뒤의 직업 또는 서명)을 읽습니다.
- [UO.GetTooltip](KO-UO-Commands-14#entry-api-uo-gettooltip) — OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.
- [UO.GetTooltipRec](KO-UO-Commands-14#entry-api-uo-gettooltiprec) — 구조화된 속성을 읽습니다: cliloc ID 및 각 항목의 매개변수 OPL.
- [UO.GetTradeContainer](KO-UO-Commands-15#entry-api-uo-gettradecontainer) — 두 교환 컨테이너 중 하나의 숫자 serial를 반환합니다.
- [UO.GetTradeOpponent](KO-UO-Commands-15#entry-api-uo-gettradeopponent) — 파트너 캐릭터의 숫자 serial를 반환합니다.
- [UO.GetTradeOpponentName](KO-UO-Commands-15#entry-api-uo-gettradeopponentname) — 교환창과 함께 받은 파트너명을 반환합니다.
- [UO.GetType](KO-UO-Commands-15#entry-api-uo-gettype) — 항목의 숫자 graphic 또는 문자의 body를 읽습니다.
- [UO.GetUserCodepage](KO-UO-Commands-15#entry-api-uo-getusercodepage) — 프로필 설정을 읽지 않고 Encoding.Default.CodePage를 반환합니다.
- [UO.GetUserStatic](KO-UO-Commands-15#entry-api-uo-getuserstatic) — 저장된 사용자 정적 레코드를 읽습니다.
- [UO.GetUserStatics](KO-UO-Commands-15#entry-api-uo-getuserstatics) — 상태를 읽습니다.UserStatics.
- [UO.GetWalkMountTimer](KO-UO-Commands-15#entry-api-uo-getwalkmounttimer) — 말을 타고 걷는 한 걸음의 구성된 간격을 밀리초 단위로 표시합니다. 일시적으로 속도를 늦추기 전에 모드 확인, 타이밍 예측, 설정 저장에 유용합니다.
- [UO.GetWalkUnmountTimer](KO-UO-Commands-15#entry-api-uo-getwalkunmounttimer) — 구성된 한 걸음의 간격을 밀리초 단위로 표시합니다. 일시적으로 속도를 늦추기 전에 모드 확인, 타이밍 예측, 설정 저장에 유용합니다.
- [UO.GetWeaponAbilities](KO-UO-Commands-15#entry-api-uo-getweaponabilities) — Bridge는 Player.Abilities를 읽고 ((byte)값 & 0x7F)를 적용하고 양수 ID를 원래 순서대로 저장합니다.
- [UO.GetWeight](KO-UO-Commands-15#entry-api-uo-getweight) — 캐릭터의 상태 카운터(현재 돌의 무게)를 읽습니다.
- [UO.GetWord](KO-UO-Commands-15#entry-api-uo-getword) — 텍스트에서 단일 단어나 필드를 가져옵니다. 좌표, 우선순위 목록 또는 저장된 스크립트 설정을 구문 분석하는 데 유용합니다.
- [UO.GetWordCount](KO-UO-Commands-15#entry-api-uo-getwordcount) — 비어 있지 않은 텍스트 필드의 수를 셉니다. 구문 분석하기 전에 좌표 수를 확인하고 목록 열거 범위를 결정할 수 있습니다.
- [UO.GetWorldCell](KO-UO-Commands-15#entry-api-uo-getworldcell) — 선택한 지역에 확장된 지상 기록, 지상 기록, 로드된 월드 아이템을 읽습니다.
- [UO.GetWorldItems](KO-UO-Commands-15#entry-api-uo-getworlditems) — 월드 아이템 또는 선택한 컨테이너의 배열 ID을 반환합니다.
- [UO.GetWorldNum](KO-UO-Commands-15#entry-api-uo-getworldnum) — 클라이언트 모델에서 현재 카드 번호를 읽습니다.
- [UO.GetWorldTilesArray](KO-UO-Commands-15#entry-api-uo-getworldtilesarray) — 선택한 지역에 확장된 지상 기록, 지상 기록, 로드된 월드 아이템을 읽습니다.
- [UO.GetX](KO-UO-Commands-15#entry-api-uo-getx) — 로드된 개체 또는 현재 문자의 X 필드를 읽습니다.
- [UO.GetY](KO-UO-Commands-15#entry-api-uo-gety) — 로드된 개체 또는 현재 문자의 Y 필드를 읽습니다.
- [UO.GetYellowBar](KO-UO-Commands-15#entry-api-uo-getyellowbar) — 노란색 체력 바 플래그 mobile를 확인합니다.
- [UO.GetZ](KO-UO-Commands-15#entry-api-uo-getz) — 로드된 개체 또는 현재 문자의 Z 필드를 읽습니다.
- [UO.GListClear](KO-UO-Commands-09#entry-api-uo-glistclear) — 새로운 일련의 작업을 수행하기 전에 전체 임시 목록을 지웁니다.
- [UO.GListGet](KO-UO-Commands-09#entry-api-uo-glistget) — 규칙 또는 카운터 이름별로 임시 목록에서 값을 읽습니다.
- [UO.GListPosName](KO-UO-Commands-09#entry-api-uo-glistposname) — 규칙을 열거하기 위해 위치별로 레코드 이름을 읽습니다.
- [UO.GListPosValue](KO-UO-Commands-09#entry-api-uo-glistposvalue) — 미리 채워진 목록에서 graphic와 같은 위치별 항목 값을 읽습니다.
- [UO.GListSet](KO-UO-Commands-09#entry-api-uo-glistset) — 임시 목록에 명명된 값을 씁니다(예: graphic 전리품 규칙 또는 항목 처리 카운터).
- [UO.GListSize](KO-UO-Commands-09#entry-api-uo-glistsize) — 비어 있는지 확인하거나 무차별 대입을 제한하기 위해 임시 목록에서 명명된 항목의 수를 계산합니다.
- [UO.GlobalChatActiveChannel](KO-UO-Commands-15#entry-api-uo-globalchatactivechannel) — ChatManager.CurrentChannelName을 읽습니다.
- [UO.GlobalChatChannelsList](KO-UO-Commands-15#entry-api-uo-globalchatchannelslist) — Bridge는 ChatManager.Channels.Keys.OrderBy(이름 => 이름)을 반환합니다.
- [UO.GlobalChatJoinChannel](KO-UO-Commands-15#entry-api-uo-globalchatjoinchannel) — 글로벌 채팅 채널에 입장을 요청합니다.
- [UO.GlobalChatLeaveChannel](KO-UO-Commands-15#entry-api-uo-globalchatleavechannel) — 글로벌 채팅 채널 탈퇴를 요청합니다.
- [UO.GlobalChatSendMsg](KO-UO-Commands-15#entry-api-uo-globalchatsendmsg) — 글로벌 채팅에 메시지를 보냅니다.
- [UO.Gold](KO-UO-Commands-15#entry-api-uo-gold) — 현재 캐릭터의 상태에서 골드의 양을 읽어옵니다.
- [UO.Grab](KO-UO-Commands-16#entry-api-uo-grab) — 지정된/수신 컨테이너로 항목을 전송하거나 항목 선택을 엽니다.
- [UO.Ground](KO-UO-Commands-16#entry-api-uo-ground) — 검색 컨테이너 매개변수 또는 전송 대상에 대한 특수 토지 지정자를 반환합니다.
- [UO.GumpAutoCheckBox](KO-UO-Commands-16#entry-api-uo-gumpautocheckbox) — 첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.
- [UO.GumpAutoRadiobutton](KO-UO-Commands-16#entry-api-uo-gumpautoradiobutton) — 첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.
- [UO.GumpAutoTextEntry](KO-UO-Commands-16#entry-api-uo-gumpautotextentry) — 첫 번째 적합한 서버 검프에서 요소의 값을 한 번 설정합니다. 요소가 아직 존재하지 않으면 대기 시간을 저장합니다.
- [UO.GumpExists](KO-UO-Commands-16#entry-api-uo-gumpexists) — 하나의 선택기 또는 정확한 쌍 serial/GumpID를 사용하여 서버 Gump가 있는지 확인합니다.
- [UO.GumpObject](KO-UO-Commands-16#entry-api-uo-gumpobject) — 후속 호출을 위해 기존 서버 Gump를 선택합니다.

<a name="uo-letter-h"></a>

## H

- [UO.Help](KO-UO-Commands-16#entry-api-uo-help) — C# Scripts IDE에 대한 로컬 도움말을 표시합니다.
- [UO.HelpRequest](KO-UO-Commands-16#entry-api-uo-helprequest) — 서버 도움말 메뉴를 요청합니다.
- [UO.Hex2Int](KO-UO-Commands-16#entry-api-uo-hex2int) — 숫자 값이나 숫자 텍스트를 int로 변환합니다.
- [UO.Hidden](KO-UO-Commands-16#entry-api-uo-hidden) — 캐릭터의 스텔스를 테스트합니다.
- [UO.Hide](KO-API-UO-Hide) — Hide는 로드된 물체를 로컬에서 숨기며 Hiding 기술을 사용하지 않습니다. Resend/Resync는 이 숨김을 해제하고 이전 그리기 상태를 복원합니다. Hide를 반복한 경우도 같습니다. 물체 데이터와 서버 Hidden 플래그는 바뀌지 않습니다.
- [UO.HighJournal](KO-UO-Commands-16#entry-api-uo-highjournal) — 사용 가능한 최대 로그 인덱스를 반환합니다.
- [UO.HP](KO-UO-Commands-16#entry-api-uo-hp) — 로컬 모델에서 현재 상태를 읽습니다.
- [UO.HTTP_Body](KO-UO-Commands-16#entry-api-uo-http_body) — 이 스크립트의 마지막 HTTP 응답 텍스트를 읽습니다. 예를 들어 HTTP_Get 후에 설정으로 JSON를 구문 분석하거나 서비스 응답을 예상 문자열과 비교할 수 있습니다. 판독 자체는 네트워크로 이동하지 않습니다.
- [UO.HTTP_Get](KO-UO-Commands-16#entry-api-uo-http_get) — HTTP/HTTPS에 데이터를 로드합니다. 서비스에서 설정을 읽거나 파일을 수신하는 데 적합합니다. 게임 연결을 관리하거나 다운로드한 코드를 실행하지 않습니다.
- [UO.HTTP_Header](KO-UO-Commands-16#entry-api-uo-http_header) — 이 스크립트의 마지막 HTTP 응답 헤더(예: Content-Type)를 읽어 선언된 데이터 형식을 찾습니다. 이는 응답 본문, 요청 헤더 또는 숫자 코드 HTTP이 아닙니다.
- [UO.HTTP_Post](KO-UO-Commands-16#entry-api-uo-http_post) — POST 메서드를 사용하여 HTTP 서비스에 텍스트를 보내고 응답 텍스트를 반환합니다. 예를 들어 스크립트는 경로 중지를 보고할 수 있습니다. 이는 이미 만들어진 Telegram/Discord 명령이 아닙니다. 해당 프로토콜, 인증 및 요청 형식은 별도의 지원이 필요합니다.

<a name="uo-letter-i"></a>

## I

- [UO.Ignore](KO-UO-Commands-16#entry-api-uo-ignore) — 일반 검색 무시 목록에서 serial를 추가하거나 제거합니다.
- [UO.IgnoreDistanceCheck](KO-UO-Commands-16#entry-api-uo-ignoredistancecheck) — 인수가 없으면 읽고 인수 하나로 변경 — 로컬 거리 검사 건너뛰기.
- [UO.IgnoreOff](KO-UO-Commands-16#entry-api-uo-ignoreoff) — 일반 무시 목록에서 하나의 serial을 제거합니다.
- [UO.IgnoreReset](KO-UO-Commands-16#entry-api-uo-ignorereset) — 무시된 serial의 일반 목록을 지웁니다.
- [UO.IgnoreStaminaCheck](KO-UO-Commands-16#entry-api-uo-ignorestaminacheck) — 인수가 없으면 읽고 인수 하나로 변경 — 로컬 기력 기준 건너뛰기.
- [UO.Info](KO-API-UO-Info) — 로드된 아이템이나 생물의 정보를 표시합니다. 스크립트에는 텍스트를 반환합니다.
- [UO.InfoColor](KO-API-UO-InfoColor) — 아이템이나 캐릭터의 색을 확인합니다. 인수가 없으면 채팅에서는 대상을 선택하고 스크립트에서는 마지막 대상을 읽습니다.
- [UO.InfoFindList](KO-API-UO-InfoFindList) — 저장된 검색 목록 항목과 개수를 표시합니다.
- [UO.InfoGump](KO-API-UO-InfoGump) — ID나 인덱스로 열린 게임 창을 확인합니다. 인수가 없으면 마지막 창을 선택합니다.
- [UO.InfoGumps](KO-API-UO-InfoGumps) — 열린 게임 창의 목록을 보여 줍니다.
- [UO.InfoTile](KO-API-UO-InfoTile) — 지도 칸의 정보를 읽습니다. 스크립트에서 인수를 생략하면 캐릭터 아래 칸을 읽습니다.
- [UO.Inj2EUO](KO-UO-Commands-16#entry-api-uo-inj2euo) — EasyUO의 경우 32비트 숫자 serial를 문자 A..Z로 인코딩합니다.
- [UO.InJournal](KO-UO-Commands-16#entry-api-uo-injournal) — 로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.
- [UO.InJournalBetweenTimes](KO-UO-Commands-16#entry-api-uo-injournalbetweentimes) — 두 실행 타임스탬프 사이의 문자열을 검색하고 일치하는 최신 항목을 저장합니다.
- [UO.InParty](KO-UO-Commands-16#entry-api-uo-inparty) — 클라이언트의 파티 상태를 기준으로 현재 그룹의 존재 여부를 확인합니다.
- [UO.Int](KO-UO-Commands-17#entry-api-uo-int) — 캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.
- [UO.Int2Hex](KO-UO-Commands-17#entry-api-uo-int2hex) — int 형식을 16진수 serial 문자열로 지정합니다.
- [UO.Intelligence](KO-UO-Commands-17#entry-api-uo-intelligence) — 캐릭터의 현재 지능(Intelligence, INT)을 읽어옵니다.
- [UO.InviteToParty](KO-UO-Commands-17#entry-api-uo-invitetoparty) — 그룹에 가입할 캐릭터의 초대를 요청합니다.
- [UO.IsActiveSpellAbility](KO-UO-Commands-17#entry-api-uo-isactivespellability) — 서버가 선택한 능력/주문의 활성 상태를 보고했는지 확인합니다. 채널링 능력을 다시 활성화하기 전에 유용합니다. 아무 것도 켜지지 않으며, 대상을 시전하거나 선택하지도 않습니다.
- [UO.IsAlive](KO-UO-Commands-17#entry-api-uo-isalive) — 사망 흔적이 없는 물체의 존재 여부를 확인합니다.
- [UO.IsContainer](KO-UO-Commands-17#entry-api-uo-iscontainer) — 로드된 항목의 그래픽 유형 타일데이터에서 컨테이너 플래그를 확인합니다.
- [UO.IsDead](KO-UO-Commands-17#entry-api-uo-isdead) — 캐릭터 사망을 확인합니다.
- [UO.IsFemale](KO-UO-Commands-17#entry-api-uo-isfemale) — 여성 성별 속성 mobile을 확인합니다.
- [UO.IsFlying](KO-UO-Commands-17#entry-api-uo-isflying) — 캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.
- [UO.IsFrozen](KO-UO-Commands-17#entry-api-uo-isfrozen) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.IsGump](KO-UO-Commands-17#entry-api-uo-isgump) — 활성 서버 검프가 하나 이상 있는지 확인합니다.
- [UO.IsGumpCanBeClosed](KO-UO-Commands-17#entry-api-uo-isgumpcanbeclosed) — 서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.
- [UO.IsHidden](KO-UO-Commands-17#entry-api-uo-ishidden) — 캐릭터의 스텔스를 테스트합니다.
- [UO.IsHouse](KO-UO-Commands-17#entry-api-uo-ishouse) — 로드된 개체(집, 배 또는 기타 다중 타일 구조)에 대한 다중 플래그를 확인합니다.
- [UO.IsMineTile](KO-UO-Commands-17#entry-api-uo-isminetile) — 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.
- [UO.IsMovable](KO-UO-Commands-17#entry-api-uo-ismovable) — 클래식 UO 선택 규칙을 사용하여 알려진 항목의 이식성의 로컬 징후를 확인합니다.
- [UO.IsMoving](KO-UO-Commands-17#entry-api-uo-ismoving) — 클라이언트 지도에서 캐릭터의 현재 이동 상태를 읽습니다.
- [UO.IsNPC](KO-UO-Commands-17#entry-api-uo-isnpc-explicit) — 지정한 ID가 로드된 생물 또는 플레이어에 해당하는지 확인합니다.
- [UO.IsNpc](KO-UO-Commands-17#entry-api-uo-isnpc) — 생물이나 플레이어가 로드되었는지 확인합니다. 인수가 없으면 자신의 캐릭터를 검사합니다.
- [UO.IsObjectExists](KO-UO-Commands-17#entry-api-uo-isobjectexists) — 클라이언트의 로컬 세계에 삭제되지 않은 개체가 있는지 확인합니다.
- [UO.IsOnline](KO-UO-Commands-17#entry-api-uo-isonline) — 현재 세션이 게임 세계에 있는지, 게임 연결이 열려 있는지 확인합니다. 캐릭터 행동 전이나 입장 대기 중에 사용하세요.
- [UO.IsParalysed](KO-UO-Commands-17#entry-api-uo-isparalysed) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.IsParalyzed](KO-UO-Commands-17#entry-api-uo-isparalyzed) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.IsPoisoned](KO-UO-Commands-17#entry-api-uo-ispoisoned) — 캐릭터의 중독 상태를 확인합니다.
- [UO.IsRunning](KO-UO-Commands-17#entry-api-uo-isrunning) — 마지막으로 알려진 방향 mobile에서 실행 플래그를 확인합니다.
- [UO.IsTrade](KO-UO-Commands-18#entry-api-uo-istrade) — 보안 교환 창이 열려 있는지 확인합니다.
- [UO.IsTreeTile](KO-UO-Commands-18#entry-api-uo-istreetile) — 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.
- [UO.IsWaitTargetActive](KO-UO-Commands-18#entry-api-uo-iswaittargetactive) — 준비된 응답이 대상 대기열에 남아 있는지 확인합니다.
- [UO.IsWarMode](KO-UO-Commands-18#entry-api-uo-iswarmode) — 전투 자세를 확인합니다 mobile.
- [UO.IsWaterTile](KO-UO-Commands-18#entry-api-uo-iswatertile) — 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.
- [UO.IsWorldCellPassable](KO-UO-Commands-18#entry-api-uo-isworldcellpassable) — 인접한 월드 셀로의 전환 하나를 확인하고 높이와 함께 통과 가능한 플래그를 반환합니다.
- [UO.IsYellowHits](KO-UO-Commands-18#entry-api-uo-isyellowhits) — 노란색 체력 바 플래그 mobile를 확인합니다.

<a name="uo-letter-j"></a>

## J

- [UO.Journal](KO-UO-Commands-18#entry-api-uo-journal) — 현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대한 해당 항목을 선택합니다.
- [UO.JournalColor](KO-UO-Commands-18#entry-api-uo-journalcolor) — 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 hue 필드를 읽습니다.
- [UO.JournalSerial](KO-UO-Commands-18#entry-api-uo-journalserial) — 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다.
- [UO.JournalTimer](KO-UO-Commands-18#entry-api-uo-journaltimer) — 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 타임스탬프 필드를 읽습니다.

<a name="uo-letter-k"></a>

## K

- [UO.KeepGumpOpen](KO-UO-Commands-18#entry-api-uo-keepgumpopen) — 게임 창 열린 상태 유지.
- [UO.KeyPress](KO-UO-Commands-18#entry-api-uo-keypress) — 하나 이상의 가상 키 누르기를 합성합니다.

<a name="uo-letter-l"></a>

## L

- [UO.LastAttack](KO-API-UO-LastAttack) — 마지막 공격 대상의 serial를 읽어옵니다.
- [UO.LastContainer](KO-API-UO-LastContainer) — 마지막 컨테이너의 serial를 읽습니다.
- [UO.LastGump](KO-UO-Commands-18#entry-api-uo-lastgump) — 선택한 서버 Gump의 한 필드를 읽습니다. 이 스크립트에 의해 선택된 창이나 현재 목록의 마지막 요소를 사용합니다.
- [UO.LastJournalMessage](KO-UO-Commands-18#entry-api-uo-lastjournalmessage) — 최신 로컬 로그 항목의 텍스트를 읽습니다.
- [UO.LastMessage](KO-UO-Commands-18#entry-api-uo-lastmessage) — 최신 로컬 로그 항목의 텍스트를 읽습니다.
- [UO.LastObject](KO-API-UO-LastObject) — 마지막으로 사용한 객체의 serial를 읽습니다.
- [UO.LastStatus](KO-UO-Commands-18#entry-api-uo-laststatus) — 클라이언트가 상태를 수락한 마지막 개체의 serial를 반환합니다.
- [UO.LastStatusX](KO-UO-Commands-18#entry-api-uo-laststatusx) — 마지막으로 승인된 상태 객체의 저장된 X 좌표를 반환합니다.
- [UO.LastStatusY](KO-UO-Commands-18#entry-api-uo-laststatusy) — 마지막으로 승인된 상태 객체의 저장된 Y 좌표를 반환합니다.
- [UO.LastStepQUsedDoor](KO-UO-Commands-18#entry-api-uo-laststepquseddoor) — 마지막 StepQ 명령의 도어 열기 시도 플래그를 읽거나 수동으로 변경합니다.
- [UO.LastTarget](KO-UO-Commands-18#entry-api-uo-lasttarget) — 마지막으로 저장된 대상 객체의 serial를 읽어옵니다.
- [UO.LastTargetX](KO-UO-Commands-18#entry-api-uo-lasttargetx) — 마지막 대상을 선택했을 때 저장된 X 좌표를 읽어옵니다.
- [UO.LastTargetY](KO-UO-Commands-18#entry-api-uo-lasttargety) — 마지막 대상을 선택했을 때 저장된 Y 좌표를 읽어옵니다.
- [UO.LastTile](KO-UO-Commands-18#entry-api-uo-lasttile) — 마지막으로 저장된 타일 대상을 읽습니다.
- [UO.Launch](KO-UO-Commands-18#entry-api-uo-launch) — Windows에서 외부 프로그램을 실행하거나 문서를 엽니다.
- [UO.LClick](KO-UO-Commands-18#entry-api-uo-lclick) — 단일 마우스 클릭을 합성합니다: 왼쪽 버튼.
- [UO.LDblClick](KO-UO-Commands-18#entry-api-uo-ldblclick) — 더블 마우스 클릭을 합성합니다: 왼쪽 버튼.
- [UO.Life](KO-UO-Commands-18#entry-api-uo-life) — 로컬 모델에서 현재 상태를 읽습니다.
- [UO.Light](KO-UO-Commands-18#entry-api-uo-light) — 클라이언트의 전체 조명을 로컬로 설정합니다.
- [UO.LimitMove](KO-API-UO-LimitMove) — UO.LimitMove()는 목적지까지의 최대 타일 거리를 반환합니다. UO.LimitMove(distance)는 값을 바꾸고 새 값을 반환합니다. 초깃값은 2000입니다. 0은 거리 제한 해제이며, 음수는 오류를 발생시키고 기존 값을 유지합니다.
- [UO.LineCount](KO-UO-Commands-19#entry-api-uo-linecount) — 마지막 검색에서 일치하는 행 수를 읽습니다.
- [UO.LineID](KO-UO-Commands-19#entry-api-uo-lineid) — 선택한 저널 항목의 저자의 숫자 serial를 반환합니다.
- [UO.LineIndex](KO-UO-Commands-19#entry-api-uo-lineindex) — 선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.
- [UO.LineMsgType](KO-UO-Commands-19#entry-api-uo-linemsgtype) — 선택한 로그 항목의 네트워크 메시지 유형을 반환합니다.
- [UO.LineName](KO-UO-Commands-19#entry-api-uo-linename) — 선택한 분개 항목의 저자 이름을 반환합니다.
- [UO.LineTextColor](KO-UO-Commands-19#entry-api-uo-linetextcolor) — 선택한 로그 항목의 숫자 색상을 반환합니다.
- [UO.LineTextFont](KO-UO-Commands-19#entry-api-uo-linetextfont) — 선택한 로그 항목의 글꼴을 반환합니다.
- [UO.LineTime](KO-UO-Commands-19#entry-api-uo-linetime) — 선택한 로그 항목의 달력 타임스탬프를 반환합니다.
- [UO.LineType](KO-UO-Commands-19#entry-api-uo-linetype) — 선택한 로그 항목의 텍스트 카테고리를 반환합니다.
- [UO.LoadHotkeys](KO-UO-Commands-19#entry-api-uo-loadhotkeys) — 저장된 매크로와 단축키를 로드합니다.
- [UO.LOSOptions](KO-UO-Commands-18#entry-api-uo-losoptions) — 로컬 매개변수 마스크 LOS 런타임을 읽거나 저장합니다.
- [UO.LowJournal](KO-UO-Commands-19#entry-api-uo-lowjournal) — 사용 가능한 최소 로그 인덱스를 반환합니다.
- [UO.Luck](KO-UO-Commands-19#entry-api-uo-luck) — 캐릭터의 상태 카운터(행운 포인트)를 읽습니다.

<a name="uo-letter-m"></a>

## M

- [UO.MakeFakeItem](KO-UO-Commands-19#entry-api-uo-makefakeitem) — 로컬 클라이언트 항목만 생성하거나 수정합니다.
- [UO.Mana](KO-UO-Commands-19#entry-api-uo-mana) — 로컬 모델에서 현재 마나를 읽습니다.
- [UO.MassMove](KO-UO-Commands-19#entry-api-uo-massmove) — 선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. MassMove를 활성화한 후 마우스로 적절한 항목 하나를 드래그하면 소스 컨테이너가 결정됩니다.
- [UO.MassPriceMove](KO-UO-Commands-19#entry-api-uo-masspricemove) — 공급업체 재고의 자동 가격 책정을 통해 하나의 TYPE 품목을 대량으로 이전할 수 있습니다. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 완전히 전송되며 하나의 항목으로 간주됩니다. 가격을 요청한 후 클라이언트는 응답하고 그 후에야 대기열을 계속합니다.
- [UO.MaxHP](KO-UO-Commands-19#entry-api-uo-maxhp) — 로컬 모델에서 최대 상태를 읽습니다.
- [UO.MaxLife](KO-UO-Commands-19#entry-api-uo-maxlife) — 로컬 모델에서 최대 상태를 읽습니다.
- [UO.MaxMana](KO-UO-Commands-19#entry-api-uo-maxmana) — 로컬 모델에서 최대 마나를 읽습니다.
- [UO.MaxStam](KO-UO-Commands-19#entry-api-uo-maxstam) — 로컬 모델에서 최대 내구성을 읽습니다.
- [UO.MaxStamina](KO-UO-Commands-19#entry-api-uo-maxstamina) — 로컬 모델에서 최대 내구성을 읽습니다.
- [UO.MaxWeight](KO-UO-Commands-19#entry-api-uo-maxweight) — 캐릭터의 상태 카운터(돌의 최대 무게)를 읽습니다.
- [UO.MenuHookPresent](KO-UO-Commands-19#entry-api-uo-menuhookpresent) — `UO.MenuHookPresent()`는 만료된 등록을 제거하고 이 클라이언트에 어느 소유자의 활성 규칙이라도 있으면 `1`, 없으면 `0`을 반환합니다.
- [UO.MenuPresent](KO-UO-Commands-19#entry-api-uo-menupresent) — MenuPresent가 WaitingMenu에게 직접 전화를 겁니다.
- [UO.Messenger](KO-UO-Commands-20#entry-api-uo-messenger) — 문자 알림 및 Telegram, Discord 또는 Viber 메시지 수신을 위한 개체를 생성합니다. 예를 들어 스크립트는 리소스 수집 종료를 알리거나 미리 지정된 사용자의 중지 요청을 확인할 수 있습니다. 개체를 생성해도 아직 봇에 연결되지 않으며 아무 것도 보내지 않습니다.
- [UO.MFGI](KO-UO-Commands-19#entry-api-uo-mfgi) — 현재 검색 결과 목록을 인쇄합니다.
- [UO.MobileCanBeRenamed](KO-UO-Commands-20#entry-api-uo-mobilecanberenamed) — mobile 이름을 바꿀 수 있는 클라이언트의 알려진 표시를 확인합니다.
- [UO.Morph](KO-UO-Commands-20#entry-api-uo-morph) — 현재 캐릭터의 graphic를 로컬에서 변경합니다.
- [UO.Mount](KO-API-UO-Mount) — Mount와 Dismount는 수동 더블 클릭이나 전투 모드 공격 처리를 거치지 않고 개체 사용 요청을 전송합니다. int는 Mount 레이어의 현재 아이템 serial이며 성공 여부가 아닙니다.
- [UO.Move](KO-API-UO-Move) — 클라이언트 지도에서 캐릭터의 현재 이동 상태를 읽습니다.
- [UO.moveBetweenTwoCorners](KO-UO-Commands-27#entry-api-uo-movebetweentwocorners) — 두 개의 측면 사각형이 차단된 대각선 해상도입니다.
- [UO.MoveBoat](KO-UO-Commands-20#entry-api-uo-moveboat) — 보트의 방향과 속도를 요청합니다.
- [UO.moveCheckStamina](KO-UO-Commands-27#entry-api-uo-movecheckstamina) — 이 실행의 이동 최소 기력.
- [UO.moveExitOnDisconnect](KO-API-UO-moveExitOnDisconnect) — 연결이 끊어지면 이동을 중지/거부합니다.
- [UO.moveHeuristicMult](KO-UO-Commands-27#entry-api-uo-moveheuristicmult) — 패스파인더 경험적 승수(%)입니다.
- [UO.moveHiddenObstacleRadius](KO-API-UO-moveHiddenObstacleRadius) — 현재 실행에서 보이지 않는 장애물의 우회 반경을 읽거나 설정합니다. 초기값은 10칸입니다.
- [UO.MoveItem](KO-UO-Commands-20#entry-api-uo-moveitem) — serial로 하나의 특정 아이템/스택을 운반합니다. 포획하여 컨테이너나 땅에 떨어뜨립니다.
- [UO.MoveItems](KO-UO-Commands-20#entry-api-uo-moveitems) — 모든 적합한 품목을 한 컨테이너에서 다른 컨테이너로 또는 지상으로 직접 옮깁니다. 항목은 graphic 및 hue에 의해 선택됩니다. 각 스택은 완전히 전송됩니다. 이것은 물건을 옮기는 것이지 캐릭터 걷기나 MassMove의 대화형 활성화가 아닙니다.
- [UO.MoveOff](KO-UO-Commands-20#entry-api-uo-moveoff) — 런타임 상태에서 MoveEnabled 플래그를 변경합니다. 이것은 범용 문자 잠금이 아닙니다: MoveXYZ, Step 및 마우스는 이 플래그로 제어되지 않습니다.
- [UO.MoveOn](KO-UO-Commands-20#entry-api-uo-moveon) — 런타임 상태에서 MoveEnabled 플래그를 변경합니다. 이것은 범용 문자 잠금이 아닙니다: MoveXYZ, Step 및 마우스는 이 플래그로 제어되지 않습니다.
- [UO.moveOpenDoor](KO-UO-Commands-27#entry-api-uo-moveopendoor) — 이동 방향으로 문을 열려고 시도합니다.
- [UO.MoverStop](KO-UO-Commands-20#entry-api-uo-moverstop) — Pathfinder의 자동 경로를 중지합니다.
- [UO.moveThroughCorner](KO-UO-Commands-27#entry-api-uo-movethroughcorner) — 한쪽 셀이 차단된 셀 사이의 대각선 해상도입니다.
- [UO.moveThroughNPC](KO-UO-Commands-28#entry-api-uo-movethroughnpc) — 문자 통과 시도를 허용합니다.
- [UO.moveTurnCost](KO-UO-Commands-28#entry-api-uo-moveturncost) — 경로를 찾을 때 방향을 바꾸는 데 추가 비용이 듭니다.
- [UO.MoveXY](KO-API-UO-MoveXY) — 5개의 필수 매개변수를 사용하여 캐릭터를 X/Y로 이동하고 결과를 기다립니다. 필수 인수 5개 다음에 표시된 순서대로 선택 인수를 최대 8개까지 전달할 수 있습니다.
- [UO.MoveXYZ](KO-API-UO-MoveXYZ) — 별도의 수평 및 수직 허용 오차가 있는 세계의 한 지점으로 캐릭터를 이동합니다.
- [UO.Moving](KO-UO-Commands-20#entry-api-uo-moving) — 클라이언트 지도에서 캐릭터의 현재 이동 상태를 읽습니다.
- [UO.Msg](KO-UO-Commands-20#entry-api-uo-msg) — 스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.

<a name="uo-letter-n"></a>

## N

- [UO.Name](KO-UO-Commands-20#entry-api-uo-name) — 캐릭터의 이름을 읽습니다.
- [UO.Notoriety](KO-UO-Commands-20#entry-api-uo-notoriety) — 클라이언트 모델에서 캐릭터의 평판을 읽습니다.
- [UO.NumGumpButton](KO-UO-Commands-20#entry-api-uo-numgumpbutton) — 엄격한 창 인덱스와 정확한 ButtonID를 기반으로 기존 서버 검프 버튼을 활성화합니다.
- [UO.NumGumpCheckBox](KO-UO-Commands-20#entry-api-uo-numgumpcheckbox) — 서버 검프의 플래그 상태를 인덱스별로 설정합니다.
- [UO.NumGumpRadiobutton](KO-UO-Commands-20#entry-api-uo-numgumpradiobutton) — 인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.
- [UO.NumGumpTextEntry](KO-UO-Commands-20#entry-api-uo-numgumptextentry) — 서버 검프의 입력 필드 텍스트를 인덱스별로 설정합니다.

<a name="uo-letter-o"></a>

## O

- [UO.ObjAtLayer](KO-UO-Commands-20#entry-api-uo-objatlayer) — 자신의 캐릭터 장비 중 지정된 레이어에 있는 아이템을 찾습니다.
- [UO.ObjAtLayerEx](KO-UO-Commands-20#entry-api-uo-objatlayerex) — 지정된 로드된 캐릭터에 대해 지정된 레이어의 항목/컨테이너를 읽습니다.
- [UO.ObstacleLookAhead](KO-UO-Commands-20#entry-api-uo-obstaclelookahead) — 인수가 없으면 읽고 인수 하나로 변경 — 경로 앞부분 확인.
- [UO.ObstacleScanDistance](KO-UO-Commands-20#entry-api-uo-obstaclescandistance) — 인수가 없으면 읽고 인수 하나로 변경 — 측면 우회 범위.
- [UO.Online](KO-UO-Commands-20#entry-api-uo-online) — 현재 세션이 게임 세계에 있는지, 게임 연결이 열려 있는지 확인합니다. 캐릭터 행동 전이나 입장 대기 중에 사용하세요.
- [UO.OpenContainer](KO-API-UO-OpenContainer) — 컨테이너 열기를 요청합니다.
- [UO.OpenDoor](KO-UO-Commands-20#entry-api-uo-opendoor) — 캐릭터에게 문을 열어달라고 요청합니다.
- [UO.OpenIDE](KO-API-UO-OpenIDE) — Bridge.OpenIDE는 요청된 경로를 준비한 다음 Invoke 호출 BadNewbieScriptEditorGump.Open(_world,requested)을 호출합니다. 파일의 스크립트는 OpenIDE 명령으로 실행되지 않습니다.

<a name="uo-letter-p"></a>

## P

- [UO.Paralyzed](KO-UO-Commands-20#entry-api-uo-paralyzed) — 클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.
- [UO.PartyAcceptInvite](KO-UO-Commands-20#entry-api-uo-partyacceptinvite) — 저장된 그룹 초대를 수락합니다.
- [UO.PartyCanLootMe](KO-UO-Commands-20#entry-api-uo-partycanlootme) — 파티원이 시체에서 아이템을 제거할 수 있는지 여부를 변경합니다.
- [UO.PartyDeclineInvite](KO-UO-Commands-20#entry-api-uo-partydeclineinvite) — 저장된 그룹 초대를 거절합니다.
- [UO.PartyLeave](KO-UO-Commands-20#entry-api-uo-partyleave) — 현재 캐릭터에게 그룹 탈퇴를 요청합니다.
- [UO.PartyMembersList](KO-UO-Commands-20#entry-api-uo-partymemberslist) — Bridge는 비어 있지 않은 Party.Members 항목을 필터링하고 목록 순서대로 serial 저장합니다.
- [UO.PartyPrivateMessageTo](KO-UO-Commands-21#entry-api-uo-partyprivatemessageto) — 그룹 구성원에게 비공개 메시지를 보냅니다.
- [UO.PartySay](KO-UO-Commands-21#entry-api-uo-partysay) — 전체 그룹에 메시지를 보냅니다.
- [UO.PauseResumeScript](KO-API-UO-PauseResumeScript) — 하나의 활성 실행을 수동으로 일시 중지합니다. 현재 진행 상황을 잃지 않고 채굴이나 다른 절차를 일시적으로 중지하는 데 사용합니다.
- [UO.PauseScriptsOnDisconnect](KO-API-UO-PauseScriptsOnDisconnect) — 인수가 없으면 읽고 인수 하나로 변경 — 연결 끊김 후 일시 중지.
- [UO.PetsCurrent](KO-UO-Commands-21#entry-api-uo-petscurrent) — 캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
- [UO.PetsMax](KO-UO-Commands-21#entry-api-uo-petsmax) — 캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
- [UO.PhysicalResist](KO-UO-Commands-21#entry-api-uo-physicalresist) — 현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.
- [UO.Picking](KO-UO-Commands-21#entry-api-uo-picking) — 클라이언트의 커서가 주운 아이템에 의해 점유되어 있는지 확인합니다.
- [UO.PlayWav](KO-UO-Commands-21#entry-api-uo-playwav) — 로컬 오디오 파일을 재생합니다.
- [UO.Poison](KO-UO-Commands-21#entry-api-uo-poison) — 필요한 경우 특정 대상에게 중독 기술을 사용합니다.
- [UO.Poisoned](KO-UO-Commands-21#entry-api-uo-poisoned) — 캐릭터의 중독 상태를 확인합니다.
- [UO.PoisonResist](KO-UO-Commands-21#entry-api-uo-poisonresist) — 현재 캐릭터의 저항 필드인 독을 읽습니다.
- [UO.PredictedDirection](KO-UO-Commands-21#entry-api-uo-predicteddirection) — 캐릭터가 이미 대기 중인 단계 이후에 예상되는 방향을 읽습니다.
- [UO.PredictedX](KO-UO-Commands-21#entry-api-uo-predictedx) — 캐릭터가 이미 대기 중인 단계 이후에 예측된 X 좌표를 읽습니다.
- [UO.PredictedY](KO-UO-Commands-21#entry-api-uo-predictedy) — 캐릭터가 이미 대기 중인 단계 이후에 예측된 Y 좌표를 읽습니다.
- [UO.PredictedZ](KO-UO-Commands-21#entry-api-uo-predictedz) — 캐릭터가 이미 대기열에 넣은 단계 이후에 예측된 Z 높이를 읽습니다.
- [UO.Press](KO-UO-Commands-21#entry-api-uo-press) — 하나 이상의 가상 키 누르기를 합성합니다.
- [UO.Print](KO-UO-Commands-21#entry-api-uo-print) — 스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.
- [UO.PrivateGetTile](KO-UO-Commands-21#entry-api-uo-privategettile) — 로컬 셀에서 주어진 범위의 첫 번째 graphic를 검색합니다.
- [UO.ProfileName](KO-API-UO-ProfileName) — 현재 프로필의 이름을 읽습니다.
- [UO.ProfileShardName](KO-API-UO-ProfileShardName) — 샤드 이름을 읽습니다.
- [UO.ProxyIP](KO-UO-Commands-21#entry-api-uo-proxyip) — 연결하기 전에 현재 프로필의 프록시 주소를 읽어 선택한 경로를 확인합니다.
- [UO.ProxyPort](KO-UO-Commands-21#entry-api-uo-proxyport) — 현재 프로필의 프록시 포트를 읽어 주소/포트 쌍을 확인합니다.

<a name="uo-letter-q"></a>

## Q

- [UO.QuestRequest](KO-UO-Commands-21#entry-api-uo-questrequest) — 서버작업 메뉴를 요청합니다.

<a name="uo-letter-r"></a>

## R

- [UO.Race](KO-UO-Commands-21#entry-api-uo-race) — 클라이언트 모델에서 캐릭터의 인종을 읽습니다.
- [UO.Random](KO-UO-Commands-21#entry-api-uo-random) — 임의의 정수를 반환합니다. 새로운 양식 UO.Random(min, max)는 최소부터 최대까지의 숫자를 선택합니다. 이전 형식 UO.Random(max)은 그대로 유지됩니다. 즉, 0에서 max−1까지 선택됩니다. 결과는 변수에 저장되어 지연, 좌표, 인덱스 또는 조건으로 사용될 수 있습니다.
- [UO.RClick](KO-UO-Commands-21#entry-api-uo-rclick) — 단일 마우스 클릭을 합성합니다: 오른쪽 버튼.
- [UO.RDblClick](KO-UO-Commands-21#entry-api-uo-rdblclick) — 더블 마우스 클릭을 합성합니다: 오른쪽 버튼.
- [UO.ReadStaticsXY](KO-UO-Commands-21#entry-api-uo-readstaticsxy) — 셀에 있는 현재 카드의 플랫 정적 레코드를 읽습니다.
- [UO.ReceiveObjectName](KO-UO-Commands-21#entry-api-uo-receiveobjectname) — 원클릭 요청으로 객체의 이름을 요청합니다.
- [UO.RemoveEarrings](KO-UO-Commands-21#entry-api-uo-removeearrings) — Ear 레이어에서 항목 제거를 요청합니다.
- [UO.RemoveFigure](KO-UO-Commands-21#entry-api-uo-removefigure) — ID로 지역 지도 그림을 삭제합니다.
- [UO.RemoveFromParty](KO-UO-Commands-21#entry-api-uo-removefromparty) — serial까지 그룹 회원 삭제를 요청합니다.
- [UO.RemoveHat](KO-UO-Commands-22#entry-api-uo-removehat) — 모자 레이어에서 항목 제거를 요청합니다.
- [UO.RemoveNeckless](KO-UO-Commands-22#entry-api-uo-removeneckless) — Neck 레이어에서 항목을 제거하도록 요청합니다.
- [UO.RemoveRing](KO-UO-Commands-22#entry-api-uo-removering) — 링 레이어에서 항목 제거를 요청합니다.
- [UO.RemoveUserStatic](KO-UO-Commands-22#entry-api-uo-removeuserstatic) — ID에서 사용자 정적 레코드를 삭제합니다.
- [UO.Rename](KO-UO-Commands-22#entry-api-uo-rename) — 캐릭터/펫 이름 변경을 요청합니다.
- [UO.RenameMobile](KO-UO-Commands-22#entry-api-uo-renamemobile) — 캐릭터/펫 이름 변경을 요청합니다.
- [UO.ReqProfile](KO-UO-Commands-22#entry-api-uo-reqprofile) — 캐릭터의 알려진 프로필 텍스트를 인쇄합니다.
- [UO.RequestContextMenu](KO-UO-Commands-22#entry-api-uo-requestcontextmenu) — 개체의 상황에 맞는 메뉴를 요청합니다.
- [UO.RequestStats](KO-UO-Commands-22#entry-api-uo-requeststats) — serial로 캐릭터의 상태를 요청합니다.
- [UO.ReqVirtuesGump](KO-UO-Commands-22#entry-api-uo-reqvirtuesgump) — 캐릭터의 미덕 창을 요청합니다.
- [UO.Resend](KO-API-UO-Resend) — 세계를 다시 동기화하라는 요청을 보냅니다.
- [UO.ResetProfile](KO-UO-Commands-22#entry-api-uo-resetprofile) — 활성 프로필을 기본값으로 재설정합니다.
- [UO.ResistCold](KO-UO-Commands-22#entry-api-uo-resistcold) — 현재 캐릭터의 저항 필드: 콜드를 읽습니다.
- [UO.ResistEnergy](KO-UO-Commands-22#entry-api-uo-resistenergy) — 현재 캐릭터의 저항장인 에너지를 읽습니다.
- [UO.ResistFire](KO-UO-Commands-22#entry-api-uo-resistfire) — 현재 캐릭터의 저항 필드인 불을 읽습니다.
- [UO.ResistPhysical](KO-UO-Commands-22#entry-api-uo-resistphysical) — 현재 캐릭터의 저항 필드(물리 방어구/저항)를 읽습니다.
- [UO.ResistPoison](KO-UO-Commands-22#entry-api-uo-resistpoison) — 현재 캐릭터의 저항 필드인 독을 읽습니다.

<a name="uo-letter-s"></a>

## S

- [UO.Salute](KO-UO-Commands-22#entry-api-uo-salute) — 인사말 애니메이션을 요청합니다.
- [UO.SaveConfig](KO-UO-Commands-22#entry-api-uo-saveconfig) — 현재 ClassicUO 프로필을 저장합니다.
- [UO.SaveHotkeys](KO-UO-Commands-22#entry-api-uo-savehotkeys) — 매크로와 단축키를 저장합니다.
- [UO.Say](KO-UO-Commands-22#entry-api-uo-say) — 캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.
- [UO.SayU](KO-UO-Commands-22#entry-api-uo-sayu) — 캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.
- [UO.ScanInt](KO-UO-Commands-22#entry-api-uo-scanint) — 문자열의 position에서 시작하여 첫 번째 부호 있는 double/hex 숫자를 찾습니다.
- [UO.SelectGump](KO-UO-Commands-22#entry-api-uo-selectgump) — 후속 호출을 위해 기존 서버 Gump를 선택합니다.
- [UO.SelectIgnoreList](KO-UO-Commands-22#entry-api-uo-selectignorelist) — 활성 명명된 검색 필터를 토글합니다. 저장된 규칙을 삭제하지 않고 마이닝, 정렬 및 타겟팅 간의 예외 집합을 변경하는 것이 유용합니다. 이 명령은 검색 자체를 수행하지 않습니다.
- [UO.Self](KO-UO-Commands-22#entry-api-uo-self) — 현재 문자의 ID를 반환합니다.
- [UO.Sell](KO-UO-Commands-22#entry-api-uo-sell) — 이 실행의 default 목록 규칙을 만들거나 갱신하거나 삭제합니다. 새 규칙은 활성화하지만 비활성 목록을 자동으로 켜지는 않습니다. GUI 프로필은 바뀌지 않습니다.
- [UO.SendGumpSelect](KO-UO-Commands-22#entry-api-uo-sendgumpselect) — 선택한 서버 Gump의 ButtonID를 보냅니다.
- [UO.SendShopReply](KO-UO-Commands-22#entry-api-uo-sendshopreply) — NPC 판매자의 마지막 활성 제안으로 제품 선택을 보냅니다. 거래 방향은 NPC에서 구매하거나 그에게 판매하는 제안에 따라 결정됩니다.
- [UO.ServerPrint](KO-UO-Commands-22#entry-api-uo-serverprint) — 스크립트 진행 또는 중지 조건에 대한 로컬 메시지를 표시합니다. 보시다시피 다른 플레이어는 아닙니다.
- [UO.Set](KO-UO-Commands-22#entry-api-uo-set) — 세 가지 레거시 설정 중 하나를 변경합니다.
- [UO.SetARExtParams](KO-UO-Commands-23#entry-api-uo-setarextparams) — 샤드 목록에서 서버를 지정하고 후속 로그인을 위한 캐릭터를 지정합니다. 동일한 계정의 특정 캐릭터로 스크립트를 다시 연결해야 할 때 유용합니다.
- [UO.SetArm](KO-UO-Commands-23#entry-api-uo-setarm) — 명명된 세트의 현재 무기와 방패를 기억합니다.
- [UO.SetARStatus](KO-UO-Commands-23#entry-api-uo-setarstatus) — 자동 재연결을 활성화하거나 비활성화합니다.
- [UO.SetAutoBuyDelay](KO-UO-Commands-23#entry-api-uo-setautobuydelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.SetAutoSellDelay](KO-UO-Commands-23#entry-api-uo-setautoselldelay) — `owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.
- [UO.SetBadLocation](KO-UO-Commands-23#entry-api-uo-setbadlocation) — 다음 경로 MoveXY, MoveXYZ에 대한 금지 셀 목록에 X/Y를 추가하고 GetPathArray/GetPathArray3D를 요청합니다.
- [UO.SetBadObject](KO-UO-Commands-23#entry-api-uo-setbadobject) — 다음 경로에서 제외하고 graphic 및 hue에 의해 선택된 로드된 세계 개체 주변의 셀 경로를 쿼리합니다.
- [UO.SetCatchBag](KO-UO-Commands-23#entry-api-uo-setcatchbag) — `Grab`으로 옮기는 아이템을 받을 보관함을 지정합니다.
- [UO.SetClassMask](KO-UO-Commands-23#entry-api-uo-setclassmask) — classMask에 대한 사용자 정의 장비 클래스를 UO.AttackNearest로 생성하거나 교체합니다. 이름과 graphic/type 항목을 선택합니다. 내장된 직책은 필요하지 않습니다.
- [UO.SetContextMenuHook](KO-UO-Commands-23#entry-api-uo-setcontextmenuhook) — 상황에 맞는 메뉴 항목의 일회성 선택을 등록합니다.
- [UO.SetDefault](KO-UO-Commands-23#entry-api-uo-setdefault) — 런타임 상태에 명명된 별칭 serial을 저장합니다.
- [UO.SetDress](KO-UO-Commands-23#entry-api-uo-setdress) — 이후의 복원을 위해 현재 착용하고 있는 의복과 갑옷을 기억합니다.
- [UO.SetDressSpeed](KO-UO-Commands-23#entry-api-uo-setdressspeed) — 옷 갈아입기 요청 사이에 일시 중지를 설정합니다.
- [UO.SetEasyUO](KO-UO-Commands-23#entry-api-uo-seteasyuo) — Windows 레지스트리 EasyUO에 문자열 값을 씁니다.
- [UO.SetEvent](KO-UO-Commands-23#entry-api-uo-setevent) — 캐릭터 상태 변화 모니터링을 활성화 또는 비활성화하고 일회성 또는 반복 반응을 선택할 수 있습니다. 예를 들어, 사망 후 남은 대상을 한 번 취소하거나 체력 부족 경고를 받을 수 있습니다. 핸들러는 조건과 별도로 지정됩니다. 메인 스크립트는 계속해서 UO.Wait를 실행해야 합니다.
- [UO.SetEventProc](KO-UO-Commands-23#entry-api-uo-seteventproc) — 관찰된 상태가 변경될 때 클라이언트가 실행할 절차를 지정합니다. 예를 들어 체력이 손실되거나 마나가 변경되거나 새로운 mobile가 나타나는 경우입니다.
- [UO.SetGlobal](KO-API-UO-SetGlobal) — 스크립트와 프로필이 공유하는 텍스트 값을 키로 저장합니다.
- [UO.SetGlobalShared](KO-API-UO-SetGlobalShared) — 스크립트와 프로필이 공유하는 텍스트 값을 키로 저장합니다.
- [UO.SetGump](KO-UO-Commands-23#entry-api-uo-setgump) — 기존 서버 검프의 필드를 변경합니다.
- [UO.SetJournalLine](KO-UO-Commands-23#entry-api-uo-setjournalline) — 줄의 텍스트를 변경합니다. 별도의 단일 인수 형식은 검색의 하한을 지정합니다.
- [UO.SetMulPath](KO-UO-Commands-23#entry-api-uo-setmulpath) — 런타임에 경로 문자열 mulPath을 저장합니다.
- [UO.SetPauseScriptOnDisconnectStatus](KO-UO-Commands-23#entry-api-uo-setpausescriptondisconnectstatus) — 현재 C# 실행 소유자의 연결 해제 시 일시 중지 정책을 바꿉니다.
- [UO.SetRec](KO-UO-Commands-23#entry-api-uo-setrec) — 다음 레거시 명령 UO의 기록을 준비합니다.
- [UO.SetReceivingContainer](KO-UO-Commands-23#entry-api-uo-setreceivingcontainer) — 향후 Grab에 대한 수신 컨테이너를 지정합니다.
- [UO.SetRunMountTimer](KO-UO-Commands-23#entry-api-uo-setrunmounttimer) — 말을 타고 달리는 걸음 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.
- [UO.SetRunUnmountTimer](KO-UO-Commands-23#entry-api-uo-setrununmounttimer) — 걷는 보폭 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.
- [UO.SetScriptName](KO-UO-Commands-23#entry-api-uo-setscriptname) — 하나의 활성 실행의 표시 이름을 변경합니다. 목록과 GetScriptName를 통해 실행 중인 작업을 구별하는 데 도움이 됩니다.
- [UO.SetSeason](KO-UO-Commands-24#entry-api-uo-setseason) — 표시된 계절을 로컬에서 변경합니다.
- [UO.SetShowZ](KO-UO-Commands-24#entry-api-uo-setshowz) — 로컬 플래그 showZ 런타임을 변경합니다.
- [UO.SetSilentMode](KO-UO-Commands-24#entry-api-uo-setsilentmode) — 로컬 플래그 SilentMode 런타임을 변경합니다.
- [UO.SetSkillLockState](KO-UO-Commands-24#entry-api-uo-setskilllockstate) — 스킬 모드로의 변경을 요청합니다.
- [UO.SetStatLockState](KO-UO-Commands-24#entry-api-uo-setstatlockstate) — 특성 모드로의 변경을 요청합니다.
- [UO.SetStatState](KO-UO-Commands-24#entry-api-uo-setstatstate) — 특성 모드로의 변경을 요청합니다.
- [UO.SetWalkMountTimer](KO-UO-Commands-24#entry-api-uo-setwalkmounttimer) — 말을 타고 걷기 위한 걸음 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.
- [UO.SetWalkUnmountTimer](KO-UO-Commands-24#entry-api-uo-setwalkunmounttimer) — 걷는 단계 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.
- [UO.SetWarMode](KO-UO-Commands-24#entry-api-uo-setwarmode) — 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.
- [UO.Sex](KO-UO-Commands-24#entry-api-uo-sex) — 클라이언트 모델에서 성별 및 인종 코드를 읽습니다.
- [UO.ShardName](KO-API-UO-ShardName) — 샤드 이름을 읽습니다.
- [UO.ShardPath](KO-API-UO-ShardPath) — 현재 프로필의 경로를 읽습니다.
- [UO.Shop](KO-UO-Commands-24#entry-api-uo-shop) — 지역 무역 라인 목록을 인쇄합니다.
- [UO.ShowJournal](KO-UO-Commands-24#entry-api-uo-showjournal) — 로컬 클라이언트 로그 창을 엽니다.
- [UO.ShutdownWindows](KO-UO-Commands-24#entry-api-uo-shutdownwindows) — 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.
- [UO.SingleProcedureExecution](KO-API-UO-SingleProcedureExecution) — 인수가 없으면 읽고 인수 하나로 변경 — 단일 프로시저 시작 제한.
- [UO.SingleProcedurePerFile](KO-API-UO-SingleProcedurePerFile) — 인수가 없으면 읽고 인수 하나로 변경 — 같은 파일의 프로시저 순차 실행.
- [UO.SkillLockState](KO-UO-Commands-24#entry-api-uo-skilllockstate) — 스킬 모드로의 변경을 요청합니다.
- [UO.SkillVal](KO-UO-Commands-24#entry-api-uo-skillval) — 스킬이나 모드/성장의 레거시 가치를 읽습니다.
- [UO.Snap](KO-UO-Commands-24#entry-api-uo-snap) — 클라이언트 그래픽 창의 스냅샷을 저장합니다.
- [UO.Snoop](KO-UO-Commands-24#entry-api-uo-snoop) — 일반적으로 열도록 요청하는 컨테이너/객체를 사용합니다.
- [UO.Sound](KO-UO-Commands-24#entry-api-uo-sound) — 클라이언트 리소스의 ID에서 사운드를 재생합니다.
- [UO.Specmove](KO-UO-Commands-24#entry-api-uo-specmove) — 한 단계 요청을 브리지에 직접 보냅니다.
- [UO.Stam](KO-UO-Commands-24#entry-api-uo-stam) — 로컬 모델에서 현재 체력을 읽습니다.
- [UO.Stamina](KO-UO-Commands-24#entry-api-uo-stamina) — 로컬 모델에서 현재 체력을 읽습니다.
- [UO.StartScript](KO-UO-Commands-24#entry-api-uo-startscript) — 경로로 C# 스크립트를 시작하고 활성 실행 수 또는 오류 코드를 반환합니다.
- [UO.StealthCnt](KO-UO-Commands-24#entry-api-uo-stealthcnt) — 캐릭터의 로컬 스텔스 오프셋 카운터를 읽습니다.
- [UO.Step](KO-UO-Commands-24#entry-api-uo-step) — 단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.
- [UO.StepQ](KO-UO-Commands-24#entry-api-uo-stepq) — 대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있고 확인될 때까지 기다릴 수 있습니다.
- [UO.StopAllScripts](KO-UO-Commands-24#entry-api-uo-stopallscripts) — 현재 세션 실행에서만 작동합니다. 실행되지 않은 열린 탭은 활성 실행이 아닙니다. 중지해도 원본 파일이 삭제되거나 서버 연결이 끊어지지는 않습니다.
- [UO.StopBoat](KO-UO-Commands-24#entry-api-uo-stopboat) — 보트의 이동을 중지하도록 요청합니다.
- [UO.StopScript](KO-UO-Commands-24#entry-api-uo-stopscript) — 일시 중지된 실행을 포함하여 하나의 활성 실행 취소를 요청합니다. 나중에 계속하기보다는 이 실행을 완료해야 할 때 사용합니다.
- [UO.Str](KO-API-UO-Str) — 캐릭터의 현재 힘(Strength)을 읽습니다.
- [UO.Strength](KO-UO-Commands-24#entry-api-uo-strength) — 캐릭터의 현재 파워(Strength, Str)를 읽어옵니다.
- [UO.SubExists](KO-UO-Commands-25#entry-api-uo-subexists) — 지정된 이름을 가진 C# 대리자가 현재 실행에 등록되어 있는지 확인합니다. 이는 리플렉션을 통해 임의의 메서드를 자동으로 검색하지 않고 지정된 세션에 대한 콜백 함수의 레지스트리입니다. 명시적으로 로드된 파일 입력도 키로 액세스할 수 있습니다.

<a name="uo-letter-t"></a>

## T

- [UO.Target](KO-UO-Commands-25#entry-api-uo-target) — 예상 대상을 취소/설정하거나 명시적인 대상 패킷을 보냅니다.
- [UO.TargetByResource](KO-UO-Commands-25#entry-api-uo-targetbyresource) — graphic에서 아이템을 검색하여, 주어진 대상을 준비하고, 찾은 아이템을 사용합니다.
- [UO.TargetID](KO-UO-Commands-25#entry-api-uo-targetid) — 현재 대상 커서의 ID를 읽습니다.
- [UO.Targeting](KO-UO-Commands-25#entry-api-uo-targeting) — 클라이언트에서 활성 대상 선택 커서를 확인합니다.
- [UO.TargetPresent](KO-API-UO-TargetPresent) — 클라이언트에서 활성 대상 선택 커서를 확인합니다.
- [UO.TargetToObject](KO-API-UO-TargetToObject) — 이미 활성화된 서버 대상 serial 개체에 즉시 응답합니다.
- [UO.TargetToTile](KO-API-UO-TargetToTile) — 타일 ​​좌표를 사용하여 이미 활성화된 서버 대상에 즉시 응답합니다.
- [UO.TargetToXYZ](KO-UO-Commands-25#entry-api-uo-targettoxyz) — 타일 ​​좌표를 사용하여 이미 활성화된 서버 대상에 즉시 응답합니다.
- [UO.Terminate](KO-UO-Commands-25#entry-api-uo-terminate) — 지정한 실행, 마지막 실행 또는 모든 실행의 중지를 요청합니다.
- [UO.TerminateAll](KO-UO-Commands-25#entry-api-uo-terminateall) — 현재 세션의 모든 실행을 중지하도록 요청합니다.
- [UO.TextClear](KO-UO-Commands-25#entry-api-uo-textclear) — 로컬 텍스트 창의 버퍼를 지웁니다.
- [UO.TextClose](KO-UO-Commands-25#entry-api-uo-textclose) — 로컬 텍스트 창을 닫고 버퍼를 저장합니다.
- [UO.TextOpen](KO-UO-Commands-25#entry-api-uo-textopen) — 로컬 텍스트 창을 엽니다.
- [UO.TextPrint](KO-UO-Commands-25#entry-api-uo-textprint) — 로컬 텍스트 창에 줄을 추가하고 엽니다.
- [UO.TicksAnim](KO-API-UO-TicksAnim) — 저장된 마크 TicksAnim를 읽습니다.
- [UO.TicksDead](KO-UO-Commands-25#entry-api-uo-ticksdead) — 처음으로 인지된 죽음을 읽거나 표시합니다.
- [UO.TicksSkill](KO-API-UO-TicksSkill) — 저장된 마크 TicksSkill를 읽습니다.
- [UO.TicksSpell](KO-API-UO-TicksSpell) — 저장된 마크 TicksSpell를 읽습니다.
- [UO.TicksTarget](KO-UO-Commands-25#entry-api-uo-tickstarget) — WaitTargetObject/WaitTargetTile 및 해당 호출 셸을 통해 대상의 마지막 프로비저닝 타임스탬프를 읽습니다.
- [UO.TicksUse](KO-API-UO-TicksUse) — 저장된 마크 TicksUse를 읽습니다.
- [UO.Time](KO-UO-Commands-25#entry-api-uo-time) — 숫자 HHMMSS를 사용하여 컴퓨터의 현지 시간을 읽습니다. 지속시간 측정이 아닌 허용 작동시간을 선택하는데 편리합니다.
- [UO.Timer](KO-UO-Commands-25#entry-api-uo-timer) — 현재 런타임의 실행 시간을 10분의 1초 단위로 읽습니다. 자신의 지연 및 동작 표시에 적합합니다.
- [UO.ToggleFly](KO-UO-Commands-25#entry-api-uo-togglefly) — 자신의 가고일 비행을 지상에서 비행으로, 비행에서 지상으로 전환하도록 요청합니다. 이는 액션이며, UO.Flying()는 상태만 확인합니다. 이 명령은 특정 모드가 필요한 경로 이전에 유용합니다.
- [UO.Track](KO-UO-Commands-25#entry-api-uo-track) — 좌표에 대한 로컬 화살표를 생성하거나 제거합니다. 반환 장소를 표시하는 데 도움이 됩니다. 추적 스킬을 발동하지 않으며, 생물을 검색하지 않으며, 캐릭터를 움직이지 않습니다.
- [UO.TradeCheck](KO-UO-Commands-25#entry-api-uo-tradecheck) — 동의 플래그를 읽습니다. 3개의 매개변수 형식은 자체 확인란도 수정합니다.
- [UO.TradeContainer](KO-UO-Commands-25#entry-api-uo-tradecontainer) — 교환 컨테이너의 serial를 16진수 문자열로 반환합니다.
- [UO.TradeCount](KO-UO-Commands-25#entry-api-uo-tradecount) — 열린 교환 창 수를 반환합니다.
- [UO.TradeName](KO-UO-Commands-25#entry-api-uo-tradename) — 교환창의 파트너 이름을 0부터 인덱스로 반환합니다.
- [UO.TradeOpponent](KO-UO-Commands-25#entry-api-uo-tradeopponent) — 파트너 컨테이너의 serial을 16진수 문자열로 반환합니다. ID 문자가 아닙니다.

<a name="uo-letter-u"></a>

## U

- [UO.Undress](KO-UO-Commands-25#entry-api-uo-undress) — 레이어에서 옷과 갑옷을 제거합니다 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. 손, 머리카락, 수염, 배낭, 탈것, 뱅크는 영향을 받지 않습니다.
- [UO.Unequip](KO-UO-Commands-25#entry-api-uo-unequip) — 지정된 레이어의 항목을 자신의 배낭으로 제거합니다.
- [UO.UnequipItems](KO-UO-Commands-26#entry-api-uo-unequipitems) — 나열된 개인 물품을 배낭에 넣습니다. 다른 사람의 항목 ID은 동일한 레이어에 있는 항목을 제거하지 않습니다.
- [UO.UnsetArm](KO-UO-Commands-26#entry-api-uo-unsetarm) — 캐릭터를 무장 해제하지 않고 명명된 무기 세트에 대한 항목을 제거합니다.
- [UO.UnsetCatchBag](KO-UO-Commands-26#entry-api-uo-unsetcatchbag) — Grab에 대한 수신 컨테이너를 지웁니다.
- [UO.UnsetDress](KO-UO-Commands-26#entry-api-uo-unsetdress) — 항목을 제거하지 않고 명명된 옷 세트에 대한 항목을 삭제합니다.
- [UO.UnsetReceivingContainer](KO-UO-Commands-26#entry-api-uo-unsetreceivingcontainer) — 저장된 수신 컨테이너를 지웁니다.
- [UO.UOAMessage](KO-UO-Commands-25#entry-api-uo-uoamessage) — hue를 UO.FontColor로 설정하여 ClassicUO에 로컬 메시지를 인쇄합니다. 재고, 경로 상태 또는 단계 완료에 대한 스크립트 알림에 적합합니다.
- [UO.UOSay](KO-UO-Commands-25#entry-api-uo-uosay) — 캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.
- [UO.UOSayColor](KO-UO-Commands-25#entry-api-uo-uosaycolor) — 캐릭터의 일반적인 말을 서버에 보냅니다. 예를 들어 은행원에게 주소를 보내거나 애완동물에게 명령을 보냅니다.
- [UO.UpdateFigure](KO-UO-Commands-26#entry-api-uo-updatefigure) — 기존 지역 지도 그림의 설명을 대체합니다.
- [UO.UpdateObject](KO-UO-Commands-26#entry-api-uo-updateobject) — 이미 로드된 개체에 대한 업데이트를 요청합니다.
- [UO.UseAbility](KO-UO-Commands-26#entry-api-uo-useability) — 현재 무기에 사용할 수 있는 능력을 요청합니다.
- [UO.UseFromGround](KO-UO-Commands-26#entry-api-uo-usefromground) — 지상/세계에서 주어진 graphic의 객체를 검색하고 즉시 해당 애플리케이션을 호출합니다.
- [UO.UseItemOnMobile](KO-UO-Commands-26#entry-api-uo-useitemonmobile) — 캐릭터의 타겟을 준비하고 아이템을 사용합니다.
- [UO.UseObject](KO-UO-Commands-26#entry-api-uo-useobject) — serial로 객체의 사용을 요청합니다. 브리지 통화 GameActions.DoubleClick; type 항목이 검색되지 않습니다.
- [UO.UseOtherPaperdollScroll](KO-UO-Commands-26#entry-api-uo-useotherpaperdollscroll) — 브리지를 통해 지정된 serial을 사용합니다.UseObject, 일반적으로 캐릭터의 종이인형을 엽니다.
- [UO.UsePrimaryAbility](KO-UO-Commands-26#entry-api-uo-useprimaryability) — 무기의 주요 능력을 소환합니다.
- [UO.UseProxy](KO-UO-Commands-26#entry-api-uo-useproxy) — 이 세션이 프록시를 통해 연결되도록 구성되었는지 확인합니다.
- [UO.UseRec](KO-UO-Commands-26#entry-api-uo-userec) — 저장된 레거시 명령 UO을 반복합니다.
- [UO.UserObject](KO-UO-Commands-26#entry-api-uo-userobject) — serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.
- [UO.UserStaticExists](KO-UO-Commands-26#entry-api-uo-userstaticexists) — 사용자 정적 레코드에 ID가 있는지 확인합니다.
- [UO.UseSecondaryAbility](KO-UO-Commands-26#entry-api-uo-usesecondaryability) — 추가 무기 능력을 소환합니다.
- [UO.UseSelfPaperdollScroll](KO-UO-Commands-26#entry-api-uo-useselfpaperdollscroll) — 현재 캐릭터를 사용하며 일반적으로 종이인형을 엽니다.
- [UO.UseSkill](KO-UO-Commands-26#entry-api-uo-useskill) — 서버에 이름으로 스킬을 사용하도록 요청합니다. 정확히 하나의 매개변수: skillName. UO.UseSkill("Hiding")는 자신의 캐릭터를 숨기려고 합니다. 스킬에 타겟이 필요한 경우 게임 조준경으로 선택하거나 별도의 명령 WaitTargetObject로 미리 선택하세요.
- [UO.UseType](KO-UO-Commands-26#entry-api-uo-usetype) — 원하는 graphic/type 중 하나의 항목을 찾아 적용합니다. 예를 들어, 배낭에서 물약을 마시거나, 근처에 있는 배낭을 열거나, 선택한 상자의 아이템을 사용합니다. 이 명령은 캐릭터를 검색하거나 이동하지 않습니다. 항목에 범위가 필요한 경우 대상을 별도로 준비해야 합니다.
- [UO.UseVirtue](KO-UO-Commands-26#entry-api-uo-usevirtue) — 미덕의 적용을 요청합니다.
- [UO.UseWorldObject](KO-UO-Commands-26#entry-api-uo-useworldobject) — serialOrName부터 GetObject까지 활성화하고 UseObject를 호출합니다. 문자열 이름은 이름 graphic/type이 아닌 개체 별칭입니다.

<a name="uo-letter-v"></a>

## V

- [UO.VendorMenu](KO-UO-Commands-26#entry-api-uo-vendormenu) — 판매자를 이용하거나 영구 메뉴훅을 등록합니다.
- [UO.Version](KO-UO-Commands-26#entry-api-uo-version) — 제품의 이름과 런타임 버전을 인쇄합니다.
- [UO.ViewRange](KO-UO-Commands-26#entry-api-uo-viewrange) — 인수가 없으면 읽고 인수 하나로 변경 — 요청한 가시 거리.

<a name="uo-letter-w"></a>

## W

- [UO.Wait](KO-API-UO-Wait) — 지정된 밀리초 동안 현재 스크립트를 일시 중지합니다. 스크립트가 연속 루프에서 실행되는 것을 방지하기 위해 반복되는 상태 확인 사이에 유용합니다.
- [UO.WaitForClientTargetResponse](KO-UO-Commands-26#entry-api-uo-waitforclienttargetresponse) — 로컬 선택 ClientRequestObjectTarget/ClientRequestTileTarget이 완료될 때까지 기다립니다.
- [UO.WaitForTarget](KO-API-UO-WaitForTarget) — 제한 시간 내에 활성 대상 커서가 나타날 때까지 기다립니다.
- [UO.WaitGump](KO-API-UO-WaitGump) — 버튼에 대한 일련의 일회성 응답을 등록합니다. 스크립트는 즉시 계속 실행됩니다. 창이 없어도 30초 지연이 발생하지 않습니다.
- [UO.WaitGumpCheck](KO-UO-Commands-26#entry-api-uo-waitgumpcheck) — 현재 검프의 체크박스 필드를 최대 3개까지 변경합니다.
- [UO.WaitGumpEntry](KO-UO-Commands-27#entry-api-uo-waitgumpentry) — 현재 검프의 텍스트 입력 필드를 최대 3개까지 변경합니다.
- [UO.Waiting](KO-UO-Commands-27#entry-api-uo-waiting) — 준비된 응답이 대상 대기열에 남아 있는지 확인합니다.
- [UO.WaitingForJournalText](KO-API-UO-WaitingForJournalText) — 추가 비교 모드와 선택적 스킬/아이템 실행이 포함된 텍스트가 필요합니다.
- [UO.WaitingForMenu](KO-API-UO-WaitingForMenu) — 필요한 서버 메뉴 표시 횟수는 제한되어 있습니다.
- [UO.WaitingMenu](KO-UO-Commands-27#entry-api-uo-waitingmenu) — _world.ServerMenus.Snapshot().Length != 0을 읽습니다.
- [UO.WaitJournalLine](KO-UO-Commands-27#entry-api-uo-waitjournalline) — 로컬 로그에서 적절한 메시지를 기다립니다.
- [UO.WaitJournalLineSystem](KO-UO-Commands-27#entry-api-uo-waitjournallinesystem) — 작성자 시스템의 이름이 포함된 적절한 메시지를 기다립니다.
- [UO.WaitMenu](KO-UO-Commands-27#entry-api-uo-waitmenu) — 제목/항목 쌍마다 일회용 규칙 하나를 추가합니다. 2/4/6개 인수 형식은 각각 1/2/3개 규칙을 만듭니다.
- [UO.WaitTarget](KO-UO-Commands-27#entry-api-uo-waittarget) — serial를 다음 대상 요청 대기열에 넣거나 필터를 사용하여 대상을 선택합니다.
- [UO.WaitTargetGround](KO-UO-Commands-27#entry-api-uo-waittargetground) — graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.
- [UO.WaitTargetLast](KO-UO-Commands-27#entry-api-uo-waittargetlast) — 별칭 lasttarget를 통해 다음 서버 대상에 대한 응답을 준비합니다.
- [UO.WaitTargetObject](KO-UO-Commands-27#entry-api-uo-waittargetobject) — 서버 시야에 대해 하나 또는 두 개의 연속 serial 응답을 준비합니다.
- [UO.WaitTargetObjectType](KO-UO-Commands-27#entry-api-uo-waittargetobjecttype) — 주어진 물체와 땅에서 발견된 물체라는 두 개의 연속된 표적을 준비합니다.
- [UO.WaitTargetSelf](KO-UO-Commands-27#entry-api-uo-waittargetself) — 별칭 self를 통해 다음 서버 대상에 대한 응답을 준비합니다.
- [UO.WaitTargetTile](KO-UO-Commands-27#entry-api-uo-waittargettile) — 선택적 타일 그래픽을 사용하여 좌표 대상을 준비합니다.
- [UO.WaitTargetType](KO-UO-Commands-27#entry-api-uo-waittargettype) — graphic/hue에서 항목을 검색하여 다음 대상의 대기열에 배치합니다.
- [UO.WaitTargetXYZ](KO-UO-Commands-27#entry-api-uo-waittargetxyz) — 다음 서버 시각을 위해 graphic=0로 좌표 대상을 준비합니다.
- [UO.WaitTextEntry](KO-UO-Commands-27#entry-api-uo-waittextentry) — 현재 검프의 텍스트 항목에 텍스트를 쓰려고 합니다.
- [UO.WarMode](KO-UO-Commands-27#entry-api-uo-warmode) — 캐릭터의 전투 모드를 읽거나 쿼리합니다.
- [UO.WarTargetID](KO-API-UO-WarTargetID) — 마지막 공격 대상의 serial를 읽어옵니다.
- [UO.WearItem](KO-UO-Commands-27#entry-api-uo-wearitem) — 선택한 아이템을 캐릭터의 넘버 레이어에 장착합니다.
- [UO.Weight](KO-UO-Commands-27#entry-api-uo-weight) — 캐릭터의 상태 카운터(현재 돌의 무게)를 읽습니다.
- [UO.WorldNum](KO-UO-Commands-27#entry-api-uo-worldnum) — 클라이언트 모델에서 현재 카드 번호를 읽습니다.

<a name="uo-letter-x"></a>

## X

- [UO.X](KO-UO-Commands-27#entry-api-uo-x) — 클라이언트 모델에서 X 좌표를 읽습니다.

<a name="uo-letter-y"></a>

## Y

- [UO.Y](KO-UO-Commands-27#entry-api-uo-y) — 클라이언트 모델에서 Y 좌표를 읽습니다.

<a name="uo-letter-z"></a>

## Z

- [UO.Z](KO-UO-Commands-27#entry-api-uo-z) — 클라이언트 모델에서 Z 높이를 읽습니다.

<!-- GAMEPLAY-API -->

## 실행 상태와 게임 설정

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)
