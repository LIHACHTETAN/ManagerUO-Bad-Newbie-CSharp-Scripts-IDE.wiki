# UO.MoveXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

5개의 필수 매개변수를 사용하여 캐릭터를 X/Y로 이동하고 결과를 기다립니다.

## 정확한 구문

```text
UO.MoveXY(Xdst:Any, Ydst:Any, Optimized:Any, Accuracy:Any, Running:Any) -> Any
```

## 매개변수

- `Xdst` — 대상 세계 좌표 X, 0..65535. 이것은 serial도 아니고 검프 내부의 위치도 아닙니다.
- `x` — 대상 세계 좌표 X, 0..65535. 이것은 serial도 아니고 검프 내부의 위치도 아닙니다.
- `Ydst` — 대상 세계 좌표 Y, 0..65535.
- `y` — 대상 세계 좌표 Y, 0..65535.
- `Optimized` — TRUE - 앞으로의 경로를 검색하고 확인하는 일반 모드입니다. FALSE - 감소된 휴리스틱 및 가장 가까운 단계 검사. FALSE는 장애물 회피를 비활성화하지 않습니다.
- `Accuracy` — 셀의 X 및 Y에 대한 공차: 두 편차가 모두 그 안에 맞아야 합니다. 값은 0..20 범위로 제한됩니다. 0에는 정확한 X/Y가 필요합니다.
- `Running` — TRUE/1 - 실행 요청, FALSE/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.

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
- 호출 시 목표 Z가 취해지며 허용 오차는 Z=255입니다. 추가 제한 사항이 있는 경우 NewMoveXY를 사용하세요. 높이를 선택하려면 - MoveXYZ.
- 실제 bridge는 요청 번호, 플레이어/Pathfinder/맵 인스턴스와 맵 인덱스를 저장합니다. 새 요청, 문맥 변경 또는 최종 실패는 0을 반환하며 좌표 읽기와 마지막 callback 후에도 검사합니다. Timeout, maxSteps, callback=0은 저장한 요청만 중지하고 새 다른 경로를 취소하지 않습니다. 복구 중인 일시적 Blocked는 소유를 유지하고 기다립니다. IApiMovementOwnershipBridge가 없는 외부 legacy bridge는 호환 방식을 유지합니다.
- 공유 Pathfinder는 활성 요청의 이동 걸음이 거부된 경우에만 방향이 있는 X/Y/Z 간선 제외를 최대 8개, 2000밀리초 동안 저장합니다. 회전, 알 수 없는 sequence, 재동기화, 이전 또는 다른 요청은 이 정보를 만들지 않습니다. 새 외부 요청이나 맵/플레이어 문맥 무효화가 정보를 지웁니다. 불러온 지형에서 우회를 찾지만 서버의 모든 장애물을 아는 것은 아닙니다. 플레이어 X/Y/Z 진행이 없으면 내부 재계산은 최대 8번이며 간격은 최소 40밀리초입니다. 완전한 경로가 없거나 한도를 소진하면 경로가 끝나고 전송한 걸음 처리 후 좌표 작업도 끝납니다. mobile Follow는 대기 후 재시도할 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래는 실제 클라이언트 체인입니다. 이는 추가 BASIC 명령이 아닌 내부 C# 기능에 대한 설명입니다. GoToPoint 및 AfterStep를 포함한 예제 트리거 함수는 예제 섹션에서 전체적으로 선언됩니다.

#### 1. ExecuteClientApiCompatibility

MoveXY 분기는 5개의 인수 X/Y/Optimized/Accuracy/Running를 구문 분석합니다. 로컬 함수 MoveTo는 현재 Z 및 accuracyZ=255를 사용하여 MoveToCanonical로 연결합니다.

준비된 값을 MoveToCanonical로 전송합니다. 이는 내부 C# 방법입니다. 그 이름은 UO 명령으로 호출될 수 없습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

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

#### 25. StopAutoWalk

자동 경로 및 불완전 검색을 중지하고, 생성을 변경하고, 매개변수, 금지 사항 및 재계산 플래그를 삭제합니다. 이후 업데이트에서는 취소된 검색을 재개할 수 없습니다.

이미 서버에 전송된 단계를 호출하지 않습니다. 따라서 요청을 중지한다고 해서 해당 위치가 즉시 롤백되는 것은 아닙니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalk`.

#### 26. StopAutoWalkIfGeneration

저장된 경로 생성 번호를 가져옵니다.

세대가 일치하는 경우에만 경로를 중지합니다. 이전 스크립트를 취소해도 다른 소유자의 새 경로는 취소되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Pathfinder.cs`; функция `StopAutoWalkIfGeneration`.

#### 27. IsMovementRequestCurrent

MoveTo 수락 후 MoveToCanonical이 LastMovementRequestId를 읽습니다. IsMovementRequestCurrent는 번호/저장 문맥을 확인하며 복구 중과 Completed는 유효하고 최종 Blocked/Cancelled/Invalidated는 무효입니다. StopMovementRequest는 StopAutoWalkIfRequestGeneration 전에 번호/문맥을 검사합니다. 이미 도착한 목표는 새 요청을 만들지 않습니다.

실제 bridge는 요청 번호, 플레이어/Pathfinder/맵 인스턴스와 맵 인덱스를 저장합니다. 새 요청, 문맥 변경 또는 최종 실패는 0을 반환하며 좌표 읽기와 마지막 callback 후에도 검사합니다. Timeout, maxSteps, callback=0은 저장한 요청만 중지하고 새 다른 경로를 취소하지 않습니다. 복구 중인 일시적 Blocked는 소유를 유지하고 기다립니다. IApiMovementOwnershipBridge가 없는 외부 legacy bridge는 호환 방식을 유지합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `IsMovementRequestCurrent`.

#### 28. StopMovementRequest

MoveTo 수락 후 MoveToCanonical이 LastMovementRequestId를 읽습니다. IsMovementRequestCurrent는 번호/저장 문맥을 확인하며 복구 중과 Completed는 유효하고 최종 Blocked/Cancelled/Invalidated는 무효입니다. StopMovementRequest는 StopAutoWalkIfRequestGeneration 전에 번호/문맥을 검사합니다. 이미 도착한 목표는 새 요청을 만들지 않습니다.

실제 bridge는 요청 번호, 플레이어/Pathfinder/맵 인스턴스와 맵 인덱스를 저장합니다. 새 요청, 문맥 변경 또는 최종 실패는 0을 반환하며 좌표 읽기와 마지막 callback 후에도 검사합니다. Timeout, maxSteps, callback=0은 저장한 요청만 중지하고 새 다른 경로를 취소하지 않습니다. 복구 중인 일시적 Blocked는 소유를 유지하고 기다립니다. IApiMovementOwnershipBridge가 없는 외부 legacy bridge는 호환 방식을 유지합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `StopMovementRequest`.

여기서 최적화는 우선 순위 큐, 상태 인덱스, 노드 재사용, 근처 셀 확인 및 제한된 재계산과 같은 구체적인 의미를 갖습니다. 서버에서 허용하는 속도는 증가하지 않습니다. 수동 마우스 이동을 위한 순회 슬라이더는 다른 메커니즘입니다. Optimized 및 moveHeuristicMult는 이러한 슬라이더를 대체하지 않습니다.


## 예제

### 도보의 정확한 지점

```vb
# 도보의 정확한 지점
#
# 5개의 필수 매개변수를 사용하여 캐릭터를 X/Y로 이동하고 결과를 기다립니다.
#
# Integer 1 - 검사가 끝나면 문자가 지정된 공차 X/Y/Z 내에 있습니다.
# 통화 전에 이미 거기에 있었어요. Integer 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점
# 또는 트리거된 중지 조건. 이것은 단계 수나 serial가 아닙니다. 긴급 취소 시
# 0를 정상적으로 반환하는 대신 프로시저가 중단됩니다.

SUB Main()
    # Xdst - 동쪽에 두 개의 셀; Ydst는 변경되지 않습니다.
    # Optimized=TRUE, Accuracy=0, Running=FALSE. 호출이 완료되면 결과를 반환합니다.

    VAR ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE)
    UO.Print(STR(ok))
END SUB
```

**매개변수 및 실행 설명:**

- Xdst - 동쪽에 두 개의 셀; Ydst는 변경되지 않습니다.
- Optimized=TRUE, Accuracy=0, Running=FALSE. 호출이 완료되면 결과를 반환합니다.

### 물체에 접근

```vb
# 물체에 접근
#
# 5개의 필수 매개변수를 사용하여 캐릭터를 X/Y로 이동하고 결과를 기다립니다.
#
# Integer 1 - 검사가 끝나면 문자가 지정된 공차 X/Y/Z 내에 있습니다.
# 통화 전에 이미 거기에 있었어요. Integer 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점
# 또는 트리거된 중지 조건. 이것은 단계 수나 serial가 아닙니다. 긴급 취소 시
# 0를 정상적으로 반환하는 대신 프로시저가 중단됩니다.

SUB Main()
    # Xdst/Ydst는 선택한 개체에서 읽혀집니다. 그것은 내부의 대상이 아니라 세상의 대상이어야 합니다.
    # 컨테이너.
    # Accuracy=1를 사용하면 근처에 서 있을 수 있습니다. Running=TRUE. Heights는 이 도전에만 국한되지 않습니다.

    IF UO.Exists('lasttarget') THEN
        VAR ok = UO.MoveXY(UO.GetX('lasttarget'), UO.GetY('lasttarget'), TRUE, 1, TRUE)
        UO.Print('Approach result: ' + STR(ok))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Xdst/Ydst는 선택한 개체에서 읽혀집니다. 그것은 컨테이너 내부의 객체가 아니라 세상의 객체여야 합니다.
- Accuracy=1를 사용하면 근처에 서 있을 수 있습니다. Running=TRUE. Heights는 이 도전에만 국한되지 않습니다.

### 임시로 최소 지구력 설정

```vb
# 임시로 최소 지구력 설정
#
# 5개의 필수 매개변수를 사용하여 캐릭터를 X/Y로 이동하고 결과를 기다립니다.
#
# Integer 1 - 검사가 끝나면 문자가 지정된 공차 X/Y/Z 내에 있습니다.
# 통화 전에 이미 거기에 있었어요. Integer 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점
# 또는 트리거된 중지 조건. 이것은 단계 수나 serial가 아닙니다. 긴급 취소 시
# 0를 정상적으로 반환하는 대신 프로시저가 중단됩니다.

SUB Main()
    # 대상 1445/1690를 자신의 것으로 교체하십시오. 지구력 임계값은 6번째 설정이 아닌 별도의 설정으로 설정됩니다.
    # 매개변수 MoveXY.
    # 정상적인 복귀 후에는 원래 값이 복원됩니다. 긴급 중단의 경우
    # 추가 행은 실행되지 않습니다.

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.MoveXY(1445, 1690, TRUE, 0, FALSE)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**매개변수 및 실행 설명:**

- 대상 1445/1690를 자신의 것으로 교체하십시오. 내구성 임계값은 6번째 파라미터 MoveXY가 아닌 별도의 설정으로 설정됩니다.
- 정상적인 복귀 후에는 원래 값이 복원됩니다. 중단이 발생하면 더 이상 행이 실행되지 않습니다.

## 표준 이동 속도

한 걸음의 최소 간격: 도보는 걷기 400ms, 달리기 200ms이며, 탑승 상태는 걷기 200ms, 달리기 100ms입니다.

이는 클라이언트의 표준 제한이며 자동으로 감지한 서버 설정이 아닙니다. 서버의 속도 모드와 비행은 별도로 처리합니다. 스크립트 타이머는 이동을 늦출 수 있지만 이 제한보다 짧게 설정할 수 없습니다.

걸음, 경로, Follow, 마우스/키보드, 지도는 캐릭터의 이동 대기열을 공유합니다. 경로 변경, 방향 전환, 서버 위치 보정은 걸음 요청 후 남은 대기 시간을 지우지 않습니다. 프레임 지연 후 빠른 연속 전송으로 따라잡지 않습니다. 응답 대기, 장애물, 불안정한 연결 때문에 이동이 느려질 수 있습니다.

---

[ru](API-UO-MoveXY) · [en](API-UO-MoveXY-en) · [uk](API-UO-MoveXY-uk) · [de](API-UO-MoveXY-de) · [fr](API-UO-MoveXY-fr) · [it](API-UO-MoveXY-it) · [es](API-UO-MoveXY-es) · [zh-tw](API-UO-MoveXY-zh-tw) · [ja](API-UO-MoveXY-ja) · [ko](API-UO-MoveXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
