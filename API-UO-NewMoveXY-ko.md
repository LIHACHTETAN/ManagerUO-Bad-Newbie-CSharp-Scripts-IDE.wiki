# UO.NewMoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터를 X/Y로 이동시키고, 종료를 기다리며 목표 달성을 확인합니다. 추가 제한 사항 및 callback를 지원합니다.

## 정확한 구문

```text
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any) -> Integer
UO.NewMoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any, StepCallback:Any, timeout:Any, maxSteps:Any, maxDistance:Any, AccuracyZ:Any, avoidMobiles:Any, openDoors:Any, stopOnStuck:Any) -> Integer
```

## 매개변수

- `Xdst` — 대상 세계 좌표 X, 0..65535. 이것은 serial도 아니고 검프 내부의 위치도 아닙니다.
- `x` — 대상 세계 좌표 X, 0..65535. 이것은 serial도 아니고 검프 내부의 위치도 아닙니다.
- `Ydst` — 대상 세계 좌표 Y, 0..65535.
- `y` — 대상 세계 좌표 Y, 0..65535.
- `Optimized` — TRUE - 앞으로의 경로를 검색하고 확인하는 일반 모드입니다. FALSE - 감소된 휴리스틱 및 가장 가까운 단계 검사. FALSE는 장애물 회피를 비활성화하지 않습니다.
- `Accuracy` — 셀의 X 및 Y에 대한 공차: 두 편차가 모두 그 안에 맞아야 합니다. 값은 0..20 범위로 제한됩니다. 0에는 정확한 X/Y가 필요합니다.
- `Running` — TRUE/1 - 실행 요청, FALSE/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.
- `StepCallback` — 선택적 SUB/함수 이름(문자열). 위치 변경이 감지된 후 실제 x, y, z를 3개의 Integer로 수신합니다. 즉시 연산을 수행할 수 있습니다. 0 또는 빈 문자열은 통화 연결을 끊습니다. Unit 또는 0이 아닌 숫자 결과가 계속 이동합니다. 0가 중지됩니다. 이름 대신 0이 아닌 다른 숫자는 오류입니다.
- `timeout` — 선택적 시간 초과 제한(밀리초). 누락된 인수 0와 음수 값은 이 추가 제한이 없음을 나타냅니다.
- `maxSteps` — 네트워크 패킷이 아닌 관찰된 위치 변경에 대한 선택적 제한입니다. 0/음성/부재 - 이 제한이 없습니다. 폴링 사이에는 여러 단계가 있을 수 있으므로 이는 정확한 셀 카운터가 아닙니다.
- `maxDistance` — 대상까지의 초기 거리 max(abs(dx),abs(dy))에 대한 선택적 제한입니다. 0/absence는 이를 비활성화합니다. 이는 탐색 중에 허용되는 편차가 아니며 발견된 경로의 길이도 아닙니다.
- `AccuracyZ` — 높이 공차: abs(실제 Z - 필수 Z), 0..255로 제한됩니다. 0에는 정확한 고도가 필요합니다. 255는 본질적으로 Z 제한을 비활성화합니다. NewMoveXY의 경우 대상 Z는 소환 시 캐릭터의 Z와 동일합니다. 기본 공차는 255입니다.
- `avoidMobiles` — 선택적 플래그: TRUE는 계산된 문자를 통과하는 것을 금지합니다. FALSE는 시도를 허용합니다. 인수가 없으면 moveThroughNPC가 사용됩니다. 서버가 여전히 액세스를 거부할 수 있습니다.
- `openDoors` — 도중에 문을 여는 데 사용되는 선택적 플래그입니다. 인수가 없으면 moveOpenDoor가 사용됩니다. TRUE는 잠긴 문에 대한 접근을 제공하지 않습니다.
- `stopOnStuck` — TRUE는 약 1000 ms X/Y/Z를 계획한 후 변경되지 않은 경우 0로 이동을 종료합니다. 활성 검색 및 재계산 부분은 이 타이머를 재설정합니다. 별도의 timeout는 계속 작동합니다. 기본 FALSE.

## 반환값

Integer 1 - 확인이 끝나면 캐릭터는 챌린지 전에 이미 그곳에 있었을 때를 포함하여 주어진 허용 오차 X/Y/Z 내에 있습니다. Integer 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점 또는 트리거된 정지 조건. 이것은 단계 수나 serial가 아닙니다. 긴급 취소의 경우 0를 정상적으로 반환하는 대신 절차가 중단됩니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 전체 경로 A*는 클라이언트 업데이트 사이의 짧은 부분에서 첫 번째 단계 전에 구축됩니다. Optimized=TRUE이면 경로의 다음 4 셀이 확인됩니다. FALSE에서 - 가장 가까운 단계. 이는 전체 경로의 거리가 아니라 마우스를 움직일 때 우회 슬라이더가 아닌 이미 계산된 경로를 확인하는 것입니다.
- DenyWalk 서버 오류 또는 새로운 장애물로 인해 단계 대기열을 완료한 후 현재 위치에서 재계산을 요청합니다. 반복 횟수와 재계산 빈도는 제한되어 있습니다. 경로가 부족하면 0로 이동이 종료될 수 있습니다.
- 경로는 경로를 시작한 절차에 속합니다. 비상 정지는 나머지 자동 경로를 취소합니다. 다른 달리기나 사용자가 이미 경로를 교체한 경우 이전 소유자를 취소해도 새 경로에는 영향을 미치지 않습니다. 이미 전송된 단계는 회수되지 않습니다.
- SetBadLocation 및 SetBadObject는 경로 시작 시 현재 runtime의 금지 사항에 대한 스냅샷으로 적용됩니다. 내부 재계산 중에 저장됩니다. 목록을 변경하거나 지우면 이미 진행 중인 경로를 덮어쓰는 것이 아니라 다음 경로에 영향을 줍니다.
- 요청을 수락한 후 호출은 스크립트 스레드에서 기다립니다. 초기 검색 및 재계산은 게임 스트림에서 부분적으로 수행됩니다. 즉, 최대 32 노드 확장과 부분당 약 1ms의 소프트 예산입니다. 하나의 복잡한 셀 확인이나 카드 판독이 이 예산을 초과할 수 있습니다. 부분 사이에 클라이언트는 계속 업데이트됩니다. 전체 검색 제한은 10000 노드로 유지됩니다.
- timeout는 요청이 수락된 후에 계산되며 검색 및 재계산의 후속 부분을 포함합니다. stopOnStuck는 작업 중인 검색을 정지된 문자로 간주하지 않습니다. 계획이 완료된 후에는 위치 변경이 다시 고려되지 않습니다. 최종 1/0는 경로 준비 상태뿐만 아니라 실제 좌표를 확인합니다.
- 결과는 클라이언트의 로컬 위치를 고려합니다. 후속 서버 수정은 여전히 ​​가능합니다. 다양한 루틴에서 경쟁적인 이동 명령을 실행하면 캐릭터의 전체 경로가 변경됩니다.
- moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost 및 moveBetweenTwoCorners 설정은 성능에 영향을 미칩니다. 명시적 avoidMobiles/openDoors는 이 호출에 대한 해당 값을 재정의합니다.
- 0 결과는 정확한 원인을 나타내지 않습니다. 좌표, 연결, 체력, 로그를 확인하세요. WAIT 및 시도 횟수 제한 없이 끝없이 동작을 반복하지 마십시오.
- 실제 bridge는 요청 번호, 플레이어/Pathfinder/맵 인스턴스와 맵 인덱스를 저장합니다. 새 요청, 문맥 변경 또는 최종 실패는 0을 반환하며 좌표 읽기와 마지막 callback 후에도 검사합니다. Timeout, maxSteps, callback=0은 저장한 요청만 중지하고 새 다른 경로를 취소하지 않습니다. 복구 중인 일시적 Blocked는 소유를 유지하고 기다립니다. IApiMovementOwnershipBridge가 없는 외부 legacy bridge는 호환 방식을 유지합니다.
- 공유 Pathfinder는 활성 요청의 이동 걸음이 거부된 경우에만 방향이 있는 X/Y/Z 간선 제외를 최대 8개, 2000밀리초 동안 저장합니다. 회전, 알 수 없는 sequence, 재동기화, 이전 또는 다른 요청은 이 정보를 만들지 않습니다. 새 외부 요청이나 맵/플레이어 문맥 무효화가 정보를 지웁니다. 불러온 지형에서 우회를 찾지만 서버의 모든 장애물을 아는 것은 아닙니다. 플레이어 X/Y/Z 진행이 없으면 내부 재계산은 최대 8번이며 간격은 최소 40밀리초입니다. 완전한 경로가 없거나 한도를 소진하면 경로가 끝나고 전송한 걸음 처리 후 좌표 작업도 끝납니다. mobile Follow는 대기 후 재시도할 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래는 실제 클라이언트 체인입니다. 이는 추가 BASIC 명령이 아닌 내부 C# 기능에 대한 설명입니다. GoToPoint 및 AfterStep를 포함한 예제 트리거 함수는 예제 섹션에서 전체적으로 선언됩니다.

#### 1. CompactNewMoveXY

5..13 위치 인수를 구문 분석합니다. 현재 위치에서 대상 Z를 가져와 callback 이름을 확인합니다. 누락된 제한은 0, accuracyZ 기본값 255입니다.

준비된 값을 MoveToCanonical로 전송합니다. 이는 내부 C# 방법입니다. 그 이름은 UO 명령으로 호출될 수 없습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactNewMoveXY`.

#### 2. MoveToCanonical

MoveTo 수락 후 MoveToCanonical이 LastMovementRequestId를 읽습니다. IsMovementRequestCurrent는 번호/저장 문맥을 확인하며 복구 중과 Completed는 유효하고 최종 Blocked/Cancelled/Invalidated는 무효입니다. StopMovementRequest는 StopAutoWalkIfRequestGeneration 전에 번호/문맥을 검사합니다. 이미 도착한 목표는 새 요청을 만들지 않습니다.

실제 bridge는 요청 번호, 플레이어/Pathfinder/맵 인스턴스와 맵 인덱스를 저장합니다. 새 요청, 문맥 변경 또는 최종 실패는 0을 반환하며 좌표 읽기와 마지막 callback 후에도 검사합니다. Timeout, maxSteps, callback=0은 저장한 요청만 중지하고 새 다른 경로를 취소하지 않습니다. 복구 중인 일시적 Blocked는 소유를 유지하고 기다립니다. IApiMovementOwnershipBridge가 없는 외부 legacy bridge는 호환 방식을 유지합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MoveToCanonical`.

#### 3. MoveTo

Invoke를 통해 스크립트 스레드에서 게임 스레드로 매개변수를 전달합니다. 스냅샷 SetBadLocation/SetBadObject를 생성하고 Pathfinder.WalkTo를 호출하며 소유자 취소를 위한 경로 생성을 기억합니다.

WalkTo가 경로를 수락하면 1를 반환하고, 그렇지 않으면 0를 반환합니다. 이는 중간 결과입니다. 팀 자체는 여전히 완료를 기다리고 목표를 확인하고 있습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `MoveTo`.

#### 4. WalkTo

목표, 허용오차, 걷기/달리기, 문/모퉁이/캐릭터 규칙, 비용 및 금지 사항을 허용합니다. 캐릭터 상실, 마비, 체력 부족을 거부합니다. 이전 경로를 중지하고, 검색을 지우고, 시작을 선택하고, 매개변수를 저장합니다.

스크립트, 인터페이스, 팔로어 및 서버 요청의 호출에는 incremental가 포함됩니다. BeginPathSearch는 검색을 준비하고 AdvancePathSearch는 첫 번째 부분을 수행합니다. true는 승인된 보류 중인 검색을 나타낼 수 있습니다. 이동은 전체 이동 후에만 시작됩니다. 이전 동기 모드 C#은 기본 PluginHost와의 호환성을 위해 유지됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `WalkTo`.

#### 5. ResetSearchNodes

논쟁이 없습니다. 사용된 노드, 열림/닫힘 상태 인덱스, 우선순위 큐, 여유 슬롯 및 경로 길이를 재설정합니다.

반환 값이 없습니다. 이미 할당된 노드 객체는 재사용됩니다. 이렇게 하면 메모리 재할당이 줄어들지만 처리량은 변경되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ResetSearchNodes`.

#### 6. SetSearchStart

논쟁이 없습니다. GetEndPosition를 가져옵니다 - 이미 대기열에 있는 단계 이후의 위치와 현재 방향입니다.

시작 X/Y/Z/방향 및 지도를 저장합니다. ProcessAutoWalk를 다시 계산할 때 먼저 대기열이 비어 있을 때까지 기다립니다. 시작 위치나 지도가 부분 간에 변경되면 현재 지점부터 검색이 다시 시작됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `SetSearchStart`.

#### 7. FindPath

maxNodes를 허용합니다. 동기식 호환 래퍼: 완료될 때까지 BeginPathSearch를 호출한 다음 AdvancePathSearch를 호출합니다. 기본 클라이언트 호출은 ProcessAutoWalk를 통해 청크를 사용하며 이 래퍼를 호출하지 않습니다.

true - 전체 경로가 구축됩니다. false - 제한 내에서 경로를 찾을 수 없습니다. 이 C# 모드는 한 번의 호출로 전체 검색을 수행할 수 있으며 기존 기본 플러그인 계약을 위해 저장됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindPath`.

#### 8. BeginPathSearch

일반 maxNodes를 허용합니다. 결과 플래그를 지우고 X/Y/Z/방향으로 시작 노드를 생성하고 점수를 설정하고 현재 검색 위치를 저장합니다.

반환 값이 없습니다. 상태는 pending가 됩니다. 시작이 이미 X/Y/Z 허용 오차 내에 있는 경우 즉시 1점 경로와 성공 상태를 저장합니다. 여기에서는 모션 패킷이 전송되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `BeginPathSearch`.

#### 9. AdvancePathSearch

인수 없음: 저장된 검색을 계속합니다. OpenNodes/FindCheapestNode를 통해 노드의 최대 32를 확장합니다. 약 1 ms 후에 확장 사이를 반환하고 다음 업데이트를 위해 대기열, 상위 및 현재 노드를 남겨둡니다.

대상을 검색할 때 시작을 포함하여 Parent를 따라 전체 경로를 복원하고 성공을 표시합니다. 대기열 또는 총 한도가 소진되면 실패로 표시됩니다. 완료될 때까지 pending를 그대로 둡니다. 시간 예산은 유연합니다. 현재의 확장 및 형상 판독이 먼저 끝납니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AdvancePathSearch`.

#### 10. OpenNodes

현재 PathNode를 승인합니다. CanWalk를 통해 8방향을 시도합니다. 확인이 요청된 방향 대신 방향을 변경하는 경우 해당 이웃은 추가되지 않습니다.

유효한 이웃의 경우 AddNodeToList를 호출합니다. true는 하나 이상의 추가가 오버플로를 보고하지 않았음을 의미합니다. 이는 최종 목표를 달성했다는 신호가 아닙니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `OpenNodes`.

#### 11. CanWalk

링크를 통해 방향과 X/Y/Z를 수락합니다. GetNewXY는 인접한 셀을 선택합니다. CalculateNewZ는 높이와 물체를 확인한 다음 대각선 각도 규칙을 고려합니다.

bool 개방성을 반환하고 방향/좌표를 변경할 수 있습니다. 따라서 OpenNodes 및 ValidatePathLookahead는 true뿐만 아니라 필요한 방향 및 지점과의 일치도 확인합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CanWalk`.

#### 12. GetNewXY

참조로 숫자 방향 X 및 Y를 허용합니다. 방향 테이블에 따라 한 셀씩 오프셋을 추가합니다.

X/Y를 변경합니다. 서버에 아무 것도 보내지 않으며 높이나 장애물을 확인하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetNewXY`.

#### 13. CalculateNewZ

참조 및 방향으로 대상 X/Y, 소스 Z를 허용합니다. 적용된 셀 금지 및 캐릭터 모드(일반, 데드/GM, 비행 또는 해마)를 고려합니다. CalculateMinMaxZ는 리프트 경계를 계산하고, CreateItemList는 표면과 장애물을 수집합니다.

허용 가능한 간격과 표면을 확인하고, 성공하면 적절한 Z를 쓰고 true를 반환합니다. false는 로컬 패스가 허용되지 않음을 의미합니다. 서버에 추가 규칙이 있을 수 있습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateNewZ`.

#### 14. CalculateMinMaxZ

참조 높이 경계, 좌표/높이, 방향 및 모션 모드를 가져옵니다. 초기 셀과 표면, 브릿지를 기반으로 단차의 하한과 상한 경계를 명확하게 합니다.

계산된 상한을 반환하고 minZ/maxZ 인수를 업데이트합니다. 소스 기하학이 없으면 0를 반환합니다. 이는 층수나 기성 모션 명령이 아닌 보조 형상 계산입니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CalculateMinMaxZ`.

#### 15. CreateItemList

재사용 가능한 목록 PathObject, 셀 및 이동 모드를 가져옵니다. 높이와 통로, 표면, 다리 및 대각선 플래그가 있는 지상, 정적 및 로드된 항목/캐릭터를 수집합니다.

false — 소스 셀이 맵에서 얻어지지 않았습니다. true - 수집이 완료되면 목록의 내용을 별도로 확인합니다. 필터는 캐릭터 플래그, tiledata, 통로 설정 및 문 개구부에 따라 달라집니다. 이 함수는 알려지지 않은 서버 세계 전체를 로드하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `CreateItemList`.

#### 16. NodeKey

X/Y/Z 및 방향을 수신합니다. 사전 및 세트에 대한 상태 키를 생성합니다.

회전 가격이 0이 아니면 방향을 켭니다. 그렇지 않은 경우 키의 방향은 0입니다. 이렇게 하면 향후 회전 페널티가 다른 동일한 좌표가 실수로 결합되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NodeKey`.

#### 17. MovementCost

상위 노드, 새 단계 방향 및 가장자리 유형을 가져옵니다. 스크립트의 경우 직접 스텝은 10이고 대각선 스텝은 14입니다. 방향이 변경된 경우 moveTurnCost를 추가하며 WalkTo 내부로 제한되어 100000에 추가됩니다.

한쪽 가장자리의 비용을 반환합니다. 이는 밀리초나 이미 수행한 단계 수, 실행 속도가 아닌 내부 중량 단위입니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `MovementCost`.

#### 18. GetGoalDistCost

후보점을 구합니다. dx=max(0,abs(goalX-X)-accuracy), dy=max(0,abs(goalY-Y)-accuracy). 정수 나누기 및 상한이 있는 스크립트 h=(10*max(dx,dy)+4*min(dx,dy))*multiplier/100의 경우.

Optimized=TRUE이면 moveHeuristicMult가 사용됩니다(기본값 93, 최소 1). FALSE에는 1가 사용됩니다. 이 휴리스틱에 키를 추가하는 것이 아니라 대상 선택 시 통과 가능성을 확인합니다. 값이 100보다 높으면 더 이상 최적의 비용이 보장되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `GetGoalDistCost`.

#### 19. AddNodeToList

목록 유형, 방향, X/Y/Z, 상위 및 가장자리 유형을 가져옵니다. 닫힌 상태는 다시 추가되지 않습니다. 개방형 상태의 경우 더 낮은 비용의 g가 남습니다. 새로운 슬롯의 경우 슬롯을 할당하거나 재사용합니다. 닫히면 안정적인 닫힌 노드로 데이터를 전송합니다.

Parent 및 f=g+h를 저장하고 대기열에 우선 순위를 추가합니다. 공간이 충분하지 않으면 인덱스 -1를 반환합니다. 사전/세트는 10000 셀에 대한 선형 검색을 대체합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `AddNodeToList`.

#### 20. FindCheapestNode

슬롯의 가치가 떨어지거나 재사용된 후 오래된 항목을 건너뛰고 대기열에서 최소 우선순위를 검색합니다. 현재 상태 인덱스를 확인합니다.

노드를 닫습니다. 이제는 달성된 목표를 표시합니다. 닫힌 노드 또는 -1의 인덱스를 반환합니다. 최적의 경로를 선택하기 위해서는 이웃 사이에서 목표물을 찾는 것만으로는 충분하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `FindCheapestNode`.

#### 21. ValidatePathLookahead

경로 인덱스와 예측 위치 X/Y/Z를 허용합니다. Optimized=TRUE에서 다음 셀 중 최대 4, FALSE에서 1개를 확인하여 순차적으로 CanWalk를 호출합니다.

true - 확인된 모든 방향과 X/Y/Z가 계획과 일치했습니다. false - 재계산이 필요합니다. 이는 전체 대상의 범위를 제한하는 것이 아니라 이미 구축된 경로의 일부를 테스트하는 것입니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ValidatePathLookahead`.

#### 22. NotifyWalkDenied

대기열을 비우기 전에 저장한 StepInfo를 받습니다. 현재 요청이며 플레이어/맵이 같은 거부된 이동 걸음만 방향 있는 XYZ 간선을 최대 8개 목록에 2000밀리초 동안 저장합니다. AutoWalking이면 _replanRequested를 설정하며 탐색과 걸음 전송은 나중에 수행합니다.

```csharp
if (AutoWalking)
    _replanRequested = true;
```

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `NotifyWalkDenied`.

#### 23. RebuildPathFromCurrentPosition

플레이어가 없거나 X/Y/Z 진행 없이 8번 시도하면 거부합니다. 목표/규칙을 유지하고 탐색과 시작점을 갱신하며 카운터를 증가시키고 다음 재계산을 최소 40밀리초 늦춥니다. true는 분할 탐색 수락이지 완성 경로가 아니며 false는 재구성 거부 또는 동기 탐색 실패입니다.

true는 분할 탐색 수락이지 완성 경로가 아니며 false는 재구성 거부 또는 동기 탐색 실패입니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `RebuildPathFromCurrentPosition`.

#### 24. ProcessAutoWalk

캐릭터 존재 여부, 연결/체력, 시작 관련성, 맵 관련성을 확인합니다. 다시 계산할 때 대기열의 끝과 cooldown를 기다립니다. 불완전한 검색의 한 부분을 수행합니다. 경로가 준비될 때까지 단계가 전송되지 않습니다. 그런 다음 Walker 제한을 준수하고 인덱스를 GetEndPosition에 정렬하고 ValidatePathLookahead를 호출합니다.

openDoors가 TryOpenDoor를 통해 옆집을 열려고 하면 Player.Walk가 실행됩니다. 로컬 단계 실패로 인해 재계산이 요청됩니다. 이 절차는 업데이트 중에 클라이언트에 의해 호출됩니다. 패킷 전송의 끝없는 루프를 시작하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `ProcessAutoWalk`.

#### 25. InvokeStepCallback

스크립트 함수의 문자열 이름과 주목된 X/Y/Z를 가져옵니다. 3개의 Integer와 함께 runtime.CallSubrutineValues를 소환합니다. 좌표는 숫자 유형을 유지하므로 x-startX 및 높이 비교는 문자열 변환 없이 작동합니다.

Unit 또는 0이 아닌 숫자 결과는 계속됨을 의미합니다. 0 - 중지하세요. Callback는 변경 사항이 발견된 후에 호출되며 모든 네트워크 패킷 이후에 호출된다는 보장은 없습니다. AfterStep의 전체 코드는 예제 명령에 나와 있습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `InvokeStepCallback`.

#### 26. StopAutoWalk

자동 경로 및 불완전 검색을 중지하고, 생성을 변경하고, 매개변수, 금지 사항 및 재계산 플래그를 삭제합니다. 이후 업데이트에서는 취소된 검색을 재개할 수 없습니다.

이미 서버에 전송된 단계를 호출하지 않습니다. 따라서 요청을 중지한다고 해서 해당 위치가 즉시 롤백되는 것은 아닙니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 27. StopAutoWalkIfGeneration

저장된 경로 생성 번호를 가져옵니다.

세대가 일치하는 경우에만 경로를 중지합니다. 이전 스크립트를 취소해도 다른 소유자의 새 경로는 취소되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 28. IsMovementRequestCurrent

MoveTo 수락 후 MoveToCanonical이 LastMovementRequestId를 읽습니다. IsMovementRequestCurrent는 번호/저장 문맥을 확인하며 복구 중과 Completed는 유효하고 최종 Blocked/Cancelled/Invalidated는 무효입니다. StopMovementRequest는 StopAutoWalkIfRequestGeneration 전에 번호/문맥을 검사합니다. 이미 도착한 목표는 새 요청을 만들지 않습니다.

실제 bridge는 요청 번호, 플레이어/Pathfinder/맵 인스턴스와 맵 인덱스를 저장합니다. 새 요청, 문맥 변경 또는 최종 실패는 0을 반환하며 좌표 읽기와 마지막 callback 후에도 검사합니다. Timeout, maxSteps, callback=0은 저장한 요청만 중지하고 새 다른 경로를 취소하지 않습니다. 복구 중인 일시적 Blocked는 소유를 유지하고 기다립니다. IApiMovementOwnershipBridge가 없는 외부 legacy bridge는 호환 방식을 유지합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 29. StopMovementRequest

MoveTo 수락 후 MoveToCanonical이 LastMovementRequestId를 읽습니다. IsMovementRequestCurrent는 번호/저장 문맥을 확인하며 복구 중과 Completed는 유효하고 최종 Blocked/Cancelled/Invalidated는 무효입니다. StopMovementRequest는 StopAutoWalkIfRequestGeneration 전에 번호/문맥을 검사합니다. 이미 도착한 목표는 새 요청을 만들지 않습니다.

실제 bridge는 요청 번호, 플레이어/Pathfinder/맵 인스턴스와 맵 인덱스를 저장합니다. 새 요청, 문맥 변경 또는 최종 실패는 0을 반환하며 좌표 읽기와 마지막 callback 후에도 검사합니다. Timeout, maxSteps, callback=0은 저장한 요청만 중지하고 새 다른 경로를 취소하지 않습니다. 복구 중인 일시적 Blocked는 소유를 유지하고 기다립니다. IApiMovementOwnershipBridge가 없는 외부 legacy bridge는 호환 방식을 유지합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

여기서 최적화는 우선 순위 큐, 상태 인덱스, 노드 재사용, 근처 셀 확인 및 제한된 재계산과 같은 구체적인 의미를 갖습니다. 서버에서 허용하는 속도는 증가하지 않습니다. 수동 마우스 이동을 위한 순회 슬라이더는 다른 메커니즘입니다. Optimized 및 moveHeuristicMult는 이러한 슬라이더를 대체하지 않습니다.


## 예제

### 다음 지점으로 이동하여 결과를 확인하세요.

```vb
# 다음 지점으로 이동하여 결과를 확인하세요.
#
# 캐릭터를 X/Y로 이동시키고, 종료를 기다리며 목표 달성을 확인합니다. 지원하다
# 추가 제한 사항 및 callback.
#
# Integer 1 - 검사가 끝나면 문자가 지정된 공차 X/Y/Z 내에 있습니다.
# 통화 전에 이미 거기에 있었어요. Integer 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점
# 또는 트리거된 중지 조건. 이것은 단계 수나 serial가 아닙니다. 긴급 취소 시
# 0를 정상적으로 반환하는 대신 프로시저가 중단됩니다.

SUB Main()
    # x/y - 세계 목표; Optimized=TRUE, Accuracy=0에는 정확한 X/Y, Running=FALSE 세트가 필요합니다.
    # 걷기.
    # ok - Integer 1 또는 0이며, 전달된 셀 수가 아닙니다. 대상은 현재 사용 가능해야 합니다.
    # 지도.

    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    VAR ok = UO.NewMoveXY(x, y, TRUE, 0, FALSE)
    IF ok THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- x/y - 세계 목표; Optimized=TRUE, Accuracy=0에는 정확한 X/Y, Running=FALSE 걷기 세트가 필요합니다.
- ok - Integer 1 또는 0이며, 전달된 셀 수가 아닙니다. 현재 지도에서 대상을 사용할 수 있어야 합니다.

### 시간과 거리 제한을 두고 달리기

```vb
# 시간과 거리 제한을 두고 달리기
#
# 캐릭터를 X/Y로 이동시키고, 종료를 기다리며 목표 달성을 확인합니다. 지원하다
# 추가 제한 사항 및 callback.
#
# Integer 1 - 검사가 끝나면 문자가 지정된 공차 X/Y/Z 내에 있습니다.
# 통화 전에 이미 거기에 있었어요. Integer 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점
# 또는 트리거된 중지 조건. 이것은 단계 수나 serial가 아닙니다. 긴급 취소 시
# 0를 정상적으로 반환하는 대신 프로시저가 중단됩니다.

SUB Main()
    # 1445/1690는 타겟의 예입니다. Accuracy=1는 근처에 정차할 수 있습니다. Running=TRUE. StepCallback=0
    # callback를 비활성화합니다.
    # timeout=5000 ms; maxSteps=100는 움직임을 관찰했습니다. maxDistance=30는 원본에서 확인됩니다.
    # 포인트.
    # AccuracyZ=255에는 바닥이 필요하지 않습니다. avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE 포함
    # 이러한 조건.

    VAR ok = UO.NewMoveXY(1445, 1690, TRUE, 1, TRUE, 0, 5000, 100, 30, 255, TRUE, TRUE, TRUE)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**매개변수 및 실행 설명:**

- 1445/1690는 타겟의 예입니다. Accuracy=1는 ​​근처에 정차할 수 있습니다. Running=TRUE. StepCallback=0는 callback를 비활성화합니다.
- timeout=5000 ms; maxSteps=100는 움직임을 관찰했습니다. maxDistance=30는 시작점부터 확인됩니다.
- AccuracyZ=255에는 바닥이 필요하지 않습니다. avoidMobiles=TRUE, openDoors=TRUE, stopOnStuck=TRUE에는 이러한 조건이 포함됩니다.

### callback에서 체력을 테스트해보세요

```vb
# callback에서 체력을 테스트해보세요
#
# 캐릭터를 X/Y로 이동시키고, 종료를 기다리며 목표 달성을 확인합니다. 지원하다
# 추가 제한 사항 및 callback.
#
# Integer 1 - 검사가 끝나면 문자가 지정된 공차 X/Y/Z 내에 있습니다.
# 통화 전에 이미 거기에 있었어요. Integer 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점
# 또는 트리거된 중지 조건. 이것은 단계 수나 serial가 아닙니다. 긴급 취소 시
# 0를 정상적으로 반환하는 대신 프로시저가 중단됩니다.

SUB AfterStep(x, y, z)
    UO.Print('Position: ' + STR(x) + ',' + STR(y) + ',' + STR(z))
    RETURN UO.Stamina > 10
END SUB

SUB Main()
    # StepCallback="AfterStep"는 세 개의 좌표를 받습니다. RETURN 0 Stamina<=10에서 정차
    # 운동; 0이 아닌 값이 계속됩니다.
    # timeout=5000 ms는 대기 시간을 제한합니다. Callback는 변경 사항이 발견된 후에 호출됩니다.
    # 모든 네트워크 단계에 대해 보장됩니다. 그 안에서 오래 기다리거나 새로운 경로를 선택하지 마십시오.

    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 'AfterStep', 5000)
    UO.Print('Move result: ' + STR(ok))
END SUB
```

**매개변수 및 실행 설명:**

- StepCallback="AfterStep"는 세 개의 좌표를 받습니다. Stamina<=10의 RETURN 0가 움직임을 멈춥니다. 0이 아닌 값이 계속됩니다.
- timeout=5000 ms는 대기 시간을 제한합니다. Callback는 변경 사항이 발견된 후에 호출되며 모든 네트워크 단계에서 보장되지는 않습니다. 그 안에서 오래 기다리거나 새로운 경로를 선택하지 마십시오.

### GoToPoint: 완전한 도우미 기능 코드 및 Main

```vb
# 이 스크립트에서는 GoToPoint가 선언되었습니다. 이것은 내장 명령 UO가 아닙니다.
# 전체 예제를 .sc에 복사하세요. 함수와 Main가 함께 필요합니다.
# 콜 체인: Main -> GoToPoint -> 내장 UO.NewMoveXY.
# 이 예에는 다른 숨겨진 기능이나 Include 파일이 없습니다.

# x, y: 대상의 세계 좌표, 0..65535.
# accuracy: 세포의 X/Y에 따른 내성; NewMoveXY는 이를 0..20로 제한합니다.
# running: TRUE - 달리기, FALSE - 걷기.
# 반환: 1 = TRUE - 허용 범위 내 목표; 0 = FALSE - 목표가 달성되지 않았습니다.
FUNCTION GoToPoint(x, y, accuracy, running)
    # 1. 추가 매개변수 NewMoveXY를 준비합니다.
    VAR optimized = TRUE
    # callback=0: 단계 후에 사용자 함수가 호출되지 않습니다.
    VAR callback = 0
    # timeout — 8000 경로를 수락한 후 ms 기다립니다.
    VAR timeout = 8000
    # 관찰된 위치 변화의 한계는 정확한 셀 카운터가 아닙니다.
    VAR maxSteps = 100

    # 2. 내장된 명령은 경로를 구축하고 실행합니다.
    # 장애물이 있으면 현재 위치에서 다시 계산할 수 있습니다.
    # 이 호출은 결과를 기다리고 있습니다. 전체 A*는 여기에서 다시 작성되지 않습니다.
    VAR reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps)

    # 3. 수신된 1/0를 반복적인 이동 없이 Main로 다시 전송합니다.
    RETURN reached
END FUNCTION

SUB Main()
    # 훈련 목표: 현재 지도에서 동쪽으로 3개 셀.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY()
    # accuracy=0에는 정확한 X/Y, TRUE 요청이 실행되어야 합니다.
    VAR reached = GoToPoint(x, y, 0, TRUE)

    # = TRUE는 = 1와 동일합니다. 부정의 경우 = FALSE 또는 = 0입니다.
    IF reached = TRUE THEN
        UO.Print('Destination reached')
    ELSE
        UO.Print('Destination not reached')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- GoToPoint는 이 예제에서만 사용되는 도우미 함수입니다. 4개의 매개변수 x/y/accuracy/running는 FUNCTION 위에 설명되어 있습니다. 함수의 전체 본문은 동일한 복사 블록에 있습니다.
- Main는 목표를 계산하고 GoToPoint를 호출합니다. optimized=TRUE, callback=0, timeout=8000 및 maxSteps=100를 추가하고 NewMoveXY를 한 번 호출한 후 반환된 Integer를 Main에 다시 전달합니다.
- NewMoveXY는 내장 클라이언트 명령입니다. A*에 대한 검색, 개통성 확인 및 서버 단계 처리는 이 스크립트의 추가 숨겨진 프로시저가 아닌 클라이언트에서 구현됩니다.
- 이 예에서는 callback가 비활성화되었습니다. 다른 예에서 callback라는 이름을 지정하거나 추가 스크립트 함수를 호출하는 경우 해당 정의도 전체적으로 제공되어야 합니다.
- IF reached = TRUE 및 IF reached = 1 성공 여부를 동일하게 확인합니다. FALSE 및 0 - 부정적인 결과. Abort는 실행을 중단하고 FALSE를 반환할 필요가 없습니다.

### 입장료 및 비용 계산 방법: 전체 교육 스크립트

```vb
# manual-check: movement-cost
# 이는 두 번째 A*가 아닌 고객의 공식을 기반으로 한 훈련 계산입니다.
# 아래 기능은 캐릭터를 이동하거나 지도를 확인하는 기능이 아닙니다.
# 내장된 NewMoveXY 내의 개별 작업을 설명합니다.

# MoveToCanonical에서 공차를 확인합니다.
# x/y/z — 관찰 지점; goalX/goalY/goalZ - 대상.
# accuracy: 0..20, accuracyZ: 0..255; 여기에서는 이미 준비되어 있습니다.
# 반환: 세 가지 제한 사항이 모두 충족되는 경우에만 1=TRUE입니다.
FUNCTION DestinationReached(x, y, z, goalX, goalY, goalZ, accuracy, accuracyZ)
    RETURN ABS(goalX-x) <= accuracy AND ABS(goalY-y) <= accuracy AND ABS(goalZ-z) <= accuracyZ
END FUNCTION

# 스크립트된 움직임을 위한 공식 Pathfinder.GetGoalDistCost.
# multiplier: 최소 1; Optimized=TRUE는 moveHeuristicMult를 취하고,
# 기본 93. Optimized=FALSE는 여기서 1를 전송합니다.
# 환불은 단계 수가 아닌 남은 비용의 전체 추정치입니다.
FUNCTION GoalEstimate(x, y, goalX, goalY, accuracy, multiplier)
    VAR dx = ABS(goalX-x)-accuracy
    VAR dy = ABS(goalY-y)-accuracy
    IF dx < 0 THEN
        dx = 0
    END IF
    IF dy < 0 THEN
        dy = 0
    END IF
    VAR larger = dx
    VAR smaller = dy
    IF dy > dx THEN
        larger = dy
        smaller = dx
    END IF
    # 직선 단계: 10; 대각선: 14이므로 4가 추가됩니다.
    # 10.0 및 4.0는 32 비트 정수의 곱셈이 오버플로되는 것을 방지합니다.
    VAR estimate = (10.0*larger + 4.0*smaller)*multiplier/100.0
    # 클라이언트 내부와 마찬가지로 위에서 평가에 대한 제한 사항이 동일합니다.
    # Decimal를 FIX로 제한: FIX는 Integer를 반환하고 오버플로를 확인합니다.
    IF estimate > 1073741823 THEN
        RETURN 1073741823
    END IF
    # 제약 조건 이후 FIX는 소수 부분을 안전하게 삭제합니다.
    RETURN FIX(estimate)
END FUNCTION

# 경로의 한쪽 가장자리에 대한 공식 Pathfinder.MovementCost.
# 방향: 0..7; diagonal: TRUE/FALSE; turnCost: 0..100000.
# 반품 - 갈비뼈 비용. 달리기는 이 공식의 속도를 높이지 않습니다.
FUNCTION EdgeCost(previousDirection, nextDirection, diagonal, turnCost)
    VAR cost = 10
    IF diagonal THEN
        cost = 14
    END IF
    IF previousDirection <> nextDirection THEN
        cost = cost + turnCost
    END IF
    RETURN cost
END FUNCTION

SUB Main()
    # (10,10) -> (15,13), accuracy=1: dx=4, dy=2.
    # h = FIX((10*4+4*2)*93/100) = 44.
    VAR estimate = GoalEstimate(10, 10, 15, 13, 1, 93)
    # 회전 0->1, 대각선 및 페널티 10: 14+10=24.
    VAR edge = EdgeCost(0, 1, TRUE, 10)
    # 목표 공차(15,13,20)의 셀(14,12,20).
    VAR reached = DestinationReached(14, 12, 20, 15, 13, 20, 1, 0)
    UO.Print('Estimate=44: ' + STR(estimate))
    UO.Print('Edge cost=24: ' + STR(edge))
    UO.Print('Reached=1: ' + STR(reached))
END SUB
```

**매개변수 및 실행 설명:**

- 전체 예제는 독립적입니다. DestinationReached, GoalEstimate, EdgeCost 및 Main는 하나의 블록에 선언됩니다. ABS/FIX/STR 및 UO.Print는 ​​runtime에 등록된 기능입니다.
- DestinationReached는 8개의 매개변수를 수신하고 정확한 공차 검사를 보여줍니다. X/Y와 다른 Z의 일치는 높이 편차가 accuracyZ를 초과하는 경우 TRUE를 제공하지 않습니다.
- GoalEstimate는 X/Y 후보, X/Y 목표, 준비된 공차 및 승수를 받습니다. 이미 허용된 공차를 제거하고 Decimal에서 비용 추정을 계산하고 이를 1073741823로 제한한 다음 FIX를 통해 분수를 삭제합니다. 순서가 중요합니다. 제한 이전의 FIX는 ​​Integer 오버플로 오류를 일으킬 수 있습니다. 이는 전체 경로 계산이 아닌 h 휴리스틱입니다. 여기에는 실제 장애물이 없습니다.
- EdgeCost는 두 방향, 즉 대각선 기호와 준비된 회전 가격을 받습니다. 방향을 바꾸면 페널티가 추가됩니다. 클라이언트에서 후보의 총 비용은 f = g + h이며, 여기서 g는 통과된 가장자리의 합입니다.
- Main는 조건부 숫자를 사용하므로 경로 및 서버 개체 없이 예제를 연구할 수 있습니다. 출력에는 44, 24 및 1가 표시되어야 합니다. 아무것도 열거나 이동 명령을 보내지 않습니다.
- 단순화는 분명히 세 가지 공식으로 제한됩니다. 카드 읽기, A* 대기열, 서버 확인 또는 재계산이 없습니다. 실제 내부 기능은 동작 섹션에서 논의됩니다. NewMoveXY를 통해 경로 자체를 완료하십시오.

## 표준 이동 속도

한 걸음의 최소 간격: 도보는 걷기 400ms, 달리기 200ms이며, 탑승 상태는 걷기 200ms, 달리기 100ms입니다.

이는 클라이언트의 표준 제한이며 자동으로 감지한 서버 설정이 아닙니다. 서버의 속도 모드와 비행은 별도로 처리합니다. 스크립트 타이머는 이동을 늦출 수 있지만 이 제한보다 짧게 설정할 수 없습니다.

걸음, 경로, Follow, 마우스/키보드, 지도는 캐릭터의 이동 대기열을 공유합니다. 경로 변경, 방향 전환, 서버 위치 보정은 걸음 요청 후 남은 대기 시간을 지우지 않습니다. 프레임 지연 후 빠른 연속 전송으로 따라잡지 않습니다. 응답 대기, 장애물, 불안정한 연결 때문에 이동이 느려질 수 있습니다.

---

[ru](API-UO-NewMoveXY) · [en](API-UO-NewMoveXY-en) · [uk](API-UO-NewMoveXY-uk) · [de](API-UO-NewMoveXY-de) · [fr](API-UO-NewMoveXY-fr) · [it](API-UO-NewMoveXY-it) · [es](API-UO-NewMoveXY-es) · [zh-tw](API-UO-NewMoveXY-zh-tw) · [ja](API-UO-NewMoveXY-ja) · [ko](API-UO-NewMoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
