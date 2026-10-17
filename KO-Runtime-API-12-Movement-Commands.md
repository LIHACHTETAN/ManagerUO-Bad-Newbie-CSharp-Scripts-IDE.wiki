[Українська](Runtime-API-12-Movement-Commands) · [Русский](RU-Runtime-API-12-Movement-Commands) · [English](EN-Runtime-API-12-Movement-Commands) · [Deutsch](DE-Runtime-API-12-Movement-Commands) · [Français](FR-Runtime-API-12-Movement-Commands) · [Italiano](IT-Runtime-API-12-Movement-Commands) · [Español](ES-Runtime-API-12-Movement-Commands) · [繁體中文](ZH-TW-Runtime-API-12-Movement-Commands) · [日本語](JA-Runtime-API-12-Movement-Commands) · [한국어](KO-Runtime-API-12-Movement-Commands)

# 런타임 API — 이동 명령

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

각 팀은 C# 서명, 매개변수 및 몇 가지 독립적인 예시가 포함된 카드를 엽니다.

<a id="api-uo-addstep"></a>
### [UO.AddStep](KO-UO-Topic-movement#uo-addstep)

[이동](KO-UO-Topic-movement)

<!-- SOURCE-HELPER-DOCUMENTATION -->


<a id="api-uo-cancelmove"></a>
### [UO.CancelMove](KO-UO-Topic-movement#uo-cancelmove)

[이동](KO-UO-Topic-movement)

MoveOff를 통한 스크립트의 추가 이동 허용을 비활성화합니다.


<a id="api-uo-fixwalk"></a>
### [UO.FixWalk](KO-UO-Topic-movement#uo-fixwalk)

[이동](KO-UO-Topic-movement)

레거시 네이티브 클라이언트 패치 FixWalk가 필요하지 않음 ClassicUO을 알리는 알림을 인쇄합니다.


<a id="api-uo-getdirection"></a>
### [UO.GetDirection](KO-UO-Topic-movement#uo-getdirection)

[이동](KO-UO-Topic-movement)

클라이언트 모델에서 캐릭터 방향을 읽습니다.


<a id="api-uo-getnextstepz"></a>
### [UO.GetNextStepZ](KO-UO-Topic-world-geometry#uo-getnextstepz)

[세계 및 기하학](KO-UO-Topic-world-geometry)

지정된 방향에서 다음 단계의 예상 높이를 계산합니다.


<a id="api-uo-getwalkmounttimer"></a>
### [UO.GetWalkMountTimer](KO-UO-Topic-movement#uo-getwalkmounttimer)

[이동](KO-UO-Topic-movement)

말을 타고 걷는 한 걸음의 구성된 간격을 밀리초 단위로 표시합니다. 일시적으로 속도를 늦추기 전에 모드 확인, 타이밍 예측, 설정 저장에 유용합니다.


<a id="api-uo-getwalkunmounttimer"></a>
### [UO.GetWalkUnmountTimer](KO-UO-Topic-movement#uo-getwalkunmounttimer)

[이동](KO-UO-Topic-movement)

구성된 한 걸음의 간격을 밀리초 단위로 표시합니다. 일시적으로 속도를 늦추기 전에 모드 확인, 타이밍 예측, 설정 저장에 유용합니다.


<a id="api-uo-laststepquseddoor"></a>
### [UO.LastStepQUsedDoor](KO-UO-Topic-movement#uo-laststepquseddoor)

[이동](KO-UO-Topic-movement)

마지막 StepQ 명령의 도어 열기 시도 플래그를 읽거나 수동으로 변경합니다.


<a id="api-uo-massmove"></a>
### [UO.MassMove](KO-UO-Topic-items#uo-massmove)

[아이템](KO-UO-Topic-items)

선택한 유형의 항목을 일회성으로 대량 전송할 수 있습니다. MassMove를 활성화한 후 마우스로 적절한 항목 하나를 드래그하면 소스 컨테이너가 결정됩니다. 동일한 소스에서 이 유형의 다른 항목이 자동으로 이어집니다. 세 번째 매개변수는 항목의 ID가 아닌 TYPE/Graphic입니다. 모든 양식에는 첫 번째 수동 전송을 기다리는 것이 포함됩니다. 명시적인 목적지는 어디로 갈지 지정합니다.


<a id="api-uo-masspricemove"></a>
### [UO.MassPriceMove](KO-UO-Topic-shops-vendors#uo-masspricemove)

[상점 및 상인](KO-UO-Topic-shops-vendors)

공급업체 재고의 자동 가격 책정을 통해 하나의 TYPE 품목을 대량으로 이전할 수 있습니다. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 완전히 전송되며 하나의 항목으로 간주됩니다. 가격을 요청한 후 클라이언트는 응답하고 그 후에야 대기열을 계속합니다.


<a id="api-uo-move"></a>
### [UO.Move](KO-UO-Topic-movement#uo-move)

[이동](KO-UO-Topic-movement)

아직 완료되지 않은 자동 루트나 캐릭터 단계가 있는지 읽어옵니다.


<a id="api-uo-movebetweentwocorners"></a>
### [UO.moveBetweenTwoCorners](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

[이동](KO-UO-Topic-movement)

두 개의 측면 사각형이 차단된 대각선 해상도입니다.


<a id="api-uo-moveboat"></a>
### [UO.MoveBoat](KO-UO-Topic-boats#uo-moveboat)

[보트](KO-UO-Topic-boats)

보트의 방향과 속도를 요청합니다.


<a id="api-uo-moveexitondisconnect"></a>
### [UO.moveExitOnDisconnect](KO-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

[이동](KO-UO-Topic-movement)

연결이 끊어지면 이동을 중지/거부합니다.


<a id="api-uo-moveheuristicmult"></a>
### [UO.moveHeuristicMult](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

[이동](KO-UO-Topic-movement)

패스파인더 경험적 승수(%)입니다.


<a id="api-uo-moveitem"></a>
### [UO.MoveItem](KO-UO-Topic-items-Part-2#uo-moveitem)

[아이템](KO-UO-Topic-items)

serial로 하나의 특정 아이템/스택을 운반합니다. 포획하여 컨테이너나 땅에 떨어뜨립니다.


<a id="api-uo-moveitems"></a>
### [UO.MoveItems](KO-UO-Topic-items-Part-2#uo-moveitems)

[아이템](KO-UO-Topic-items)

모든 적합한 품목을 한 컨테이너에서 다른 컨테이너로 또는 지상으로 직접 옮깁니다. 항목은 graphic 및 hue에 의해 선택됩니다. 각 스택은 완전히 전송됩니다. 이것은 물건을 옮기는 것이지 캐릭터 걷기나 MassMove의 대화형 활성화가 아닙니다.


<a id="api-uo-moveoff"></a>
### [UO.MoveOff](KO-UO-Topic-movement#uo-moveoff)

[이동](KO-UO-Topic-movement)

호환되는 PMove 키 단계를 비활성화합니다.


<a id="api-uo-moveon"></a>
### [UO.MoveOn](KO-UO-Topic-movement#uo-moveon)

[이동](KO-UO-Topic-movement)

호환 가능한 PMove 주요 단계를 활성화합니다.


<a id="api-uo-moverstop"></a>
### [UO.MoverStop](KO-UO-Topic-movement#uo-moverstop)

[이동](KO-UO-Topic-movement)

Pathfinder의 자동 경로를 중지합니다.


<a id="api-uo-moveturncost"></a>
### [UO.moveTurnCost](KO-UO-Topic-movement-Part-2#uo-moveturncost)

[이동](KO-UO-Topic-movement)

경로를 찾을 때 방향을 바꾸는 데 추가 비용이 듭니다.


<a id="api-uo-movexy"></a>
### [UO.MoveXY](KO-UO-Topic-movement#uo-movexy)

[이동](KO-UO-Topic-movement)

5개의 필수 매개변수를 사용하여 캐릭터를 X/Y로 이동하고 결과를 기다립니다.


<a id="api-uo-movexyz"></a>
### [UO.MoveXYZ](KO-UO-Topic-movement#uo-movexyz)

[이동](KO-UO-Topic-movement)

별도의 수평 및 수직 허용 오차가 있는 세계의 한 지점으로 캐릭터를 이동합니다.


<a id="api-uo-pmove"></a>
### [UO.PMove](KO-UO-Topic-movement-Part-2#uo-pmove)

[이동](KO-UO-Topic-movement)

30초 제한으로 별도의 주요 단계를 통해 X/Y로 이동 명령이 호환됩니다.


<a id="api-uo-predicteddirection"></a>
### [UO.PredictedDirection](KO-UO-Topic-movement-Part-2#uo-predicteddirection)

[이동](KO-UO-Topic-movement)

캐릭터가 이미 대기 중인 단계 이후에 예상되는 방향을 읽습니다.


<a id="api-uo-removeearrings"></a>
### [UO.RemoveEarrings](KO-UO-Topic-character-Part-4#uo-removeearrings)

[캐릭터](KO-UO-Topic-character)

Ear 레이어에서 항목 제거를 요청합니다.


<a id="api-uo-removefigure"></a>
### [UO.RemoveFigure](KO-UO-Topic-client-ui#uo-removefigure)

[Client UI](KO-UO-Topic-client-ui)

ID로 지역 지도 그림을 삭제합니다.


<a id="api-uo-removefromparty"></a>
### [UO.RemoveFromParty](KO-UO-Topic-party#uo-removefromparty)

[파티](KO-UO-Topic-party)

serial까지 그룹 회원 삭제를 요청합니다.


<a id="api-uo-removehat"></a>
### [UO.RemoveHat](KO-UO-Topic-character-Part-4#uo-removehat)

[캐릭터](KO-UO-Topic-character)

모자 레이어에서 항목 제거를 요청합니다.


<a id="api-uo-removeneckless"></a>
### [UO.RemoveNeckless](KO-UO-Topic-character-Part-4#uo-removeneckless)

[캐릭터](KO-UO-Topic-character)

Neck 레이어에서 항목을 제거하도록 요청합니다.


<a id="api-uo-removering"></a>
### [UO.RemoveRing](KO-UO-Topic-character-Part-4#uo-removering)

[캐릭터](KO-UO-Topic-character)

링 레이어에서 항목 제거를 요청합니다.


<a id="api-uo-removeuserstatic"></a>
### [UO.RemoveUserStatic](KO-UO-Topic-world-geometry-Part-2#uo-removeuserstatic)

[세계 및 기하학](KO-UO-Topic-world-geometry)

ID에서 사용자 정적 레코드를 삭제합니다.


<a id="api-uo-specmove"></a>
### [UO.Specmove](KO-UO-Topic-combat#uo-specmove)

[전투](KO-UO-Topic-combat)

한 단계 요청을 브리지에 직접 보냅니다.


<a id="api-uo-step"></a>
### [UO.Step](KO-UO-Topic-movement-Part-2#uo-step)

[이동](KO-UO-Topic-movement)

단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.


<a id="api-uo-stepq"></a>
### [UO.StepQ](KO-UO-Topic-movement-Part-2#uo-stepq)

[이동](KO-UO-Topic-movement)

대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있고 확인될 때까지 기다릴 수 있습니다.


<a id="api-uo-stopboat"></a>
### [UO.StopBoat](KO-UO-Topic-boats#uo-stopboat)

[보트](KO-UO-Topic-boats)

보트의 이동을 중지하도록 요청합니다.

[UO.LimitMove](KO-API-UO-LimitMove) — 이동 거리 제한. UO.LimitMove는 목적지 거리를 제한합니다. 기본값은 2000이고 0은 무제한입니다. 숨겨진 4096걸음/노드 및 10000노드 제한은 없습니다. 작업은 중단 가능한 단위로 나뉩니다. GetPathArray는 moveThroughNPC 체력 기준과 moveOpenDoor를 따릅니다.
