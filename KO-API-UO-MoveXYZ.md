# UO.MoveXYZ

[내부 함수의 역할과 소스 코드](KO-Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-c-시그니처"></a>
## C# 시그니처

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

별도의 수평 및 수직 허용 오차가 있는 세계의 한 지점으로 캐릭터를 이동합니다.

<a name="uo-movexyz-매개변수"></a>
## 매개변수

- `x` — 필수 int: 현재 지도에서 목적지의 세계 X 좌표 0..65535. 검프 좌표가 아닙니다.
- `y` - 필수 int: 현재 지도에서 Y 목적지 0..65535의 세계 좌표입니다.
- `z` - 필수 int: 목표 세계 고도 -128..127. 이는 층수가 아닌 표면 높이입니다.
- `accuracyXY` - 필수 int. 셀의 X 및 Y에 대한 허용오차: 두 편차가 모두 그 안에 맞아야 합니다. 값은 0..20 범위로 제한됩니다. 0에는 정확한 X/Y가 필요합니다.
- `accuracyZ` - 필수 int. 높이 허용 오차: 절대(실제 Z - 필수 Z), 0..255로 제한됩니다. 0에는 정확한 고도가 필요합니다. 255은 Z의 제한을 실질적으로 비활성화합니다.
- `running` — 필수 부울 플래그입니다. true/1 — 실행 요청, false/0 — 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.
- `timeout` — 선택적 대기 제한(밀리초). 누락된 인수 0 및 음수 값은 이 추가 제한이 없음을 나타냅니다. 카운트다운은 경로 실행이 승인된 후 시작됩니다. 이는 경로 준비와 함께 전체 통화 시간에 대한 엄격한 제한이 아닙니다.
- `maxSteps` — 네트워크 패킷이 아닌 관찰된 위치 변경의 선택적 제한입니다. 0/negative/absent - 이 제한은 없습니다. 폴링 사이에는 여러 단계가 있을 수 있으므로 이는 정확한 셀 카운터가 아닙니다.
- `avoidMobiles` — 선택적 플래그: true는 고려되는 문자 통과를 금지합니다. false는 시도를 허용합니다. 인수가 없으면 moveThroughNPC가 사용됩니다. 서버가 여전히 액세스를 거부할 수 있습니다.
- `openDoors` — 도중에 문을 여는 데 사용되는 선택적 플래그입니다. 인수가 없으면 moveOpenDoor가 사용됩니다. true에서는 잠긴 문에 접근할 수 없습니다.

<a name="uo-movexyz-반환값"></a>
## 반환값

int 1 - 확인이 끝나면 캐릭터는 주어진 허용 오차 X/Y/Z(챌린지 전에 이미 거기에 있었을 때 포함) 내에 있습니다. int 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점 또는 트리거된 정지 조건. 걸음 수나 serial가 아닙니다. 긴급취소의 경우 정상적으로 복귀하지 않고 절차를 중단합니다 0.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-movexyz-동작"></a>
## 동작

- 작동 방식, 1 단계: 좌표, 구성된 연결 및 내구성 조건을 확인합니다. 캐릭터가 이미 accuracyXY 및 accuracyZ 내에 있으면 새로운 경로 없이 즉시 1를 반환합니다.
- 2 단계: 표면 높이, 장애물 및 선택한 통과 조건을 고려하여 현재 지도에 경로를 구축합니다. 최적화 모드는 여기 명령 내에서 활성화됩니다. 이러한 매개변수를 MoveXYZ에 전달할 필요는 없습니다.
- 3 단계: 경로를 따라 걷기 또는 달리기를 시작하고 현재 절차의 결과를 기다립니다. 호출이 완료된 후 실행되는 다음 줄입니다. 클라이언트 인터페이스는 계속 작동합니다.
- 4단계: 단계가 실패하거나 새로운 장애물이 발생하면 클라이언트는 현재 위치에서 경로를 다시 계산할 수 있습니다. 시도는 제한되어 있습니다. 시간 초과가 발생하거나 목표를 넘어 관찰 가능한 움직임의 한계에 도달하면 0로 움직임이 중지됩니다.
- 5 단계: 이동 종료 후 클라이언트의 실제 X/Y/Z를 목표와 비교합니다. abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY 및 abs(Z-z)<=accuracyZ가 모두 필요합니다. 예를 들어, 공차 1 및 2 X=1278..1280가 있는 1279/540/20 목적에 적합합니다. Y=539..541, Z=18..22.
- 최소 형식에는 6개의 인수(UO.MoveXYZ(1279,540,20,1,2,true))가 포함됩니다. 추가 인수는 순서 시간 초과 maxSteps, avoidMobiles, openDoors 오른쪽에 추가됩니다. openDoors를 지정하려면 이전 위치도 전달되어야 합니다. 쉼표 사이의 공백은 지원되지 않습니다.
- 경로는 경로를 시작한 절차에 속합니다. 비상 정지는 나머지 자동 경로를 취소합니다. 다른 달리기나 사용자가 이미 경로를 교체한 경우 이전 소유자를 취소해도 새 경로에는 영향을 미치지 않습니다. 이미 전송된 단계는 회수되지 않습니다.
- SetBadLocation 및 SetBadObject는 경로가 시작될 때 현재 런타임 금지 사항의 스냅샷으로 사용됩니다. 내부 재계산 중에 저장됩니다. 목록을 변경하거나 지우면 이미 진행 중인 경로를 덮어쓰는 것이 아니라 다음 경로에 영향을 줍니다.
- UO.LimitMove는 목적지 거리를 제한합니다. 기본값은 2000이고 0은 무제한입니다. 숨겨진 4096걸음/노드 및 10000노드 제한은 없습니다. 작업은 중단 가능한 단위로 나뉩니다. GetPathArray는 moveThroughNPC 체력 기준과 moveOpenDoor를 따릅니다.
- 시간 초과는 요청이 수락된 후에 계산되며 검색 및 재계산의 후속 부분을 포함합니다. 마지막 1/0는 경로의 준비 상태뿐만 아니라 실제 좌표를 확인합니다.
- 결과는 클라이언트의 로컬 위치를 고려합니다. 후속 서버 수정은 여전히 ​​가능합니다. 다양한 루틴에서 경쟁적인 이동 명령을 실행하면 캐릭터의 전체 경로가 변경됩니다.
- moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost 및 moveBetweenTwoCorners 설정은 성능에 영향을 미칩니다. 명시적 avoidMobiles/openDoors는 이 호출에 해당하는 값을 재정의합니다.
- 결과 0는 정확한 원인을 나타내지 않습니다. 좌표, 연결, 체력, 로그를 확인하세요. UO.Wait 및 시도 횟수 제한 없이 끝없이 동작을 반복하지 마세요.
- 메인 브리지는 요청 번호, 플레이어/패스파인더/맵 인스턴스 및 지도 인덱스를 기록합니다. 새로운 요청, 상황 변경 또는 최종 거부는 0; 좌표를 읽은 후 확인이 반복됩니다. Timeout 및 maxSteps는 저장된 요청만 중지하며 새로운 외부 경로는 중지하지 않습니다. 임시 차단됨은 복구가 활성화되어 있는 동안 소유권을 잃지 않고 대기가 계속됩니다. IApiMovementOwnershipBridge가 없는 외부 레거시 브리지의 경우 이전 호환 메커니즘이 유지됩니다.
- 지정된 지점으로 가는 경로에 남은 걸음이 있고 목적지에 아직 도착하지 않았다면, 클라이언트는 다음 걸음을 전송할 수 있는 시간을 잽니다. 이 상태가 2초 동안 이어지는데도 전송 대기열에 들어간 걸음이 없으면 현재 위치에서 같은 목적지까지 경로를 다시 계산합니다. 이동 간격상 다음 걸음을 보낼 수 있고 일시 정지, 재동기화, 경로 탐색, 응답을 기다리는 이동 요청, 걸음 애니메이션이 없을 때만 시간이 흐릅니다. 전송한 걸음의 승인이나 거부는 실제 서버 응답을 받은 뒤에만 확정됩니다. 설정한 `timeout`, `maxSteps` 한도 또는 수동 중지로 명령이 먼저 끝날 수 있습니다.
- 일반 Pathfinder는 해당 활성 요청의 거부된 이동에만 2000 ms 동안 방향 전환 X/Y/Z에 대한 최대 8 임시 금지를 저장합니다. 회전, 알 수 없는 시퀀스, 재동기화 및 이전/외부 요청은 이러한 금지를 생성하지 않습니다. 새로운 외부 요청 및 지도/플레이어 컨텍스트 손실로 인해 해당 컨텍스트가 지워집니다. 로드된 형상 검색은 전환을 우회하려고 시도합니다. 서버의 모든 장애물을 아는 것은 아닙니다. 플레이어의 X/Y/Z를 변경하지 않고 최소 40 ms의 일시 중지를 통해 최대 8 내부 재계산이 허용됩니다. 완전한 경로가 없거나 이 예산이 소진되었습니다. 경로가 종료됩니다. 그런 다음 제출된 단계를 처리한 후 조정 작업이 완료됩니다. mobile~Follow는 지연 시간에 따라 다시 시도할 수 있습니다.

<a name="uo-movexyz-독립-실행-c-스크립트"></a>
## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-movexyz-간단한-예제"></a>
### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-같은-높이의-이웃-셀---직접-스크립트"></a>
### 1. 같은 높이의 이웃 셀 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y/z는 목표 지점입니다. accuracyXY=0 및 accuracyZ=0에는 정확한 위치가 필요합니다.
- running=false - 걷기. 인접한 표면의 높이가 다른 경우 결과는 0가 될 수 있습니다.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-필요한-높이의-지점에-접근하고-결과-확인---스크립트-기능"></a>
### 2. 필요한 높이의 지점에 접근하고 결과 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 준비사항: 캐릭터가 게임에 있어야 하며, 현재 지도에 해당 지점이 존재해야 합니다. 1279/540/20는 훈련 좌표입니다. 표면의 실제 높이를 포함하여 사용 가능한 지점으로 대체합니다.
- 1. destinationX=1279는 첫 번째 인수인 대상의 X 세계 좌표입니다.
- 2. destinationY=540는 두 번째 인수인 대상의 Y 세계 좌표입니다.
- 3. destinationZ=20 — 세 번째 인수, 높이. 팀은 통로나 계단을 찾아야 합니다. 20 값 자체는 바닥으로 전달되지 않습니다.
- 4. accuracyXY=1를 사용하면 각 수평 좌표를 따라 하나의 셀 내에서 완료할 수 있습니다. 대각선으로 인접한 셀도 적합합니다.
- 5. accuracyZ=2는 18에서 22까지의 높이를 허용합니다. 다른 층의 X/Y 매치만으로는 성공할 수 없습니다.
- 6. running=true 요청이 실행 중입니다. 걷기의 경우 true를 false로 바꿉니다.
- 7. timeout=8000는 경로가 시작된 후 대기 시간을 8초로 제한합니다. 이 시간 이후에도 이동이 계속 진행되는 동안 명령은 이동을 중지하고 0를 반환합니다.
- 8. maxSteps=100는 관찰된 위치 변경 횟수를 제한합니다. 이것은 통과한 정확한 사각형 수는 아닙니다. 설문 조사 사이에 여러 단계가 발생할 수 있습니다.
- 9. avoidMobiles=true 경로 계산 시 고려된 문자를 통과하는 것을 금지합니다.
- 10. openDoors=true 을 사용하면 도중에 문을 열 수 있습니다. 이 플래그는 잠긴 문이나 서버 제한을 ​​우회하지 않습니다.
- 도달하면 통화가 끝난 후 int 1 또는 0를 수신합니다. 도달하면 == 1 성공 분기를 실행합니다. else는 명령을 끝없이 반복하지 않고 목표 달성 실패를 처리합니다.
- 마지막 줄은 확인을 위해 현재 X/Y/Z를 인쇄합니다. 프로시저가 중단되면 이 출력을 포함하여 더 이상 행이 실행되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-제한과-문-열림-금지-실행---시나리오-수업"></a>
### 3. 제한과 문 열림 금지 실행 - 시나리오 수업

**매개변수와 실행 흐름:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- 시간 초과=5000, 관찰된 움직임의 maxSteps=60, avoidMobiles=true 및 openDoors=false.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-스크립트-내부에-주석이-포함된-기성-함수---직접-스크립트"></a>
### 4. 스크립트 내부에 주석이 포함된 기성 함수 - 직접 스크립트

**매개변수와 실행 흐름:**

- #이 있는 줄은 C# 주석으로, 복사하는 동안 저장되며 실행되지 않습니다. 이 예에는 GoToPoint 함수와 실행 가능한 프로시저 Main이라는 두 가지 필수 부분이 모두 포함되어 있습니다.
- 6개의 매개변수 GoToPoint는 모두 수정 없이 MoveXYZ로 전달됩니다. 함수 내에 4개의 추가 매개변수가 지정됩니다: 8000 ms, 100 관찰된 위치 변경, 문자 순회 및 문 열림.
- 목적에 따라 공차가 있는 1279/540/20 1/2 X=1278..1280, Y=539..541, Z=18..22이 적합합니다. 18..22를 넘어서는 다른 고도에 있는 지점은 도달한 것으로 간주되지 않습니다.
- 이는 실제 명령을 둘러싼 래퍼이며 스크립트에서 경로 찾기의 두 번째 구현이 아닙니다. 추가 GetPathArray를 호출하지 않으며 끝없는 재시도를 유발하지 않습니다. 달성되지 않은 경우 호출 프로시저는 0을 수신하고 추가 작업을 선택합니다.

<a name="uo-movexyz-표준-주행-속도"></a>
## 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-명령-구현"></a>
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](KO-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](KO-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](KO-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](KO-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](KO-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
