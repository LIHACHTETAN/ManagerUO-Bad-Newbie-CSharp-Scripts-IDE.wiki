[Українська](UO-Topic-movement-Part-2) · [Русский](RU-UO-Topic-movement-Part-2) · [English](EN-UO-Topic-movement-Part-2) · [Deutsch](DE-UO-Topic-movement-Part-2) · [Français](FR-UO-Topic-movement-Part-2) · [Italiano](IT-UO-Topic-movement-Part-2) · [Español](ES-UO-Topic-movement-Part-2) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2) · [日本語](JA-UO-Topic-movement-Part-2) · [한국어](KO-UO-Topic-movement-Part-2)

# 움직임 — 2

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## 참조 구성

[1](KO-UO-Topic-movement) · [2](KO-UO-Topic-movement-Part-2)

## 전체 명령 참조

---

<a name="uo-newmovexy"></a>
## UO.NewMoveXY

[Українська](UO-Topic-movement-Part-2#uo-newmovexy) · [Русский](RU-UO-Topic-movement-Part-2#uo-newmovexy) · [English](EN-UO-Topic-movement-Part-2#uo-newmovexy) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-newmovexy) · [Français](FR-UO-Topic-movement-Part-2#uo-newmovexy) · [Italiano](IT-UO-Topic-movement-Part-2#uo-newmovexy) · [Español](ES-UO-Topic-movement-Part-2#uo-newmovexy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-newmovexy) · [日本語](JA-UO-Topic-movement-Part-2#uo-newmovexy) · [한국어](KO-UO-Topic-movement-Part-2#uo-newmovexy)

<a name="uo-newmovexy-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors);
int UO.NewMoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors, object? stopOnStuck);
```

캐릭터를 X/Y로 이동시킨 후 종료를 기다리며 목표 달성 여부를 확인합니다. 추가 제한 사항 및 콜백을 지원합니다.

<a name="uo-newmovexy-매개변수"></a>
### 매개변수

- `xdst` — 목적지의 세계 좌표 X, 0..65535. 이것은 serial도 아니고 검프 내부의 위치도 아닙니다.
- `ydst` — 목적지의 세계 Y 좌표, 0..65535.
- `optimized` - true - 앞으로의 경로를 검색하고 확인하는 일반 모드입니다. false - 감소된 경험적 방법과 가장 가까운 단계 확인. false는 장애물 회피를 비활성화하지 않습니다.
- `accuracy` — 셀의 X 및 Y에 대한 공차: 두 편차가 모두 그 안에 맞아야 합니다. 값은 0..20 범위로 제한됩니다. 0에는 정확한 X/Y가 필요합니다.
- `running` - true/1 - 실행 요청, false/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.
- `timeout` — 선택적 대기 제한(밀리초). 누락된 인수 0 및 음수 값은 이 추가 제한이 없음을 나타냅니다.
- `maxSteps` — 네트워크 패킷이 아닌 관찰된 위치 변경의 선택적 제한입니다. 0/negative/absent - 이 제한은 없습니다. 폴링 사이에는 여러 단계가 있을 수 있으므로 이는 정확한 셀 카운터가 아닙니다.
- `maxDistance` — 대상까지의 초기 거리 max(abs(dx),abs(dy))에 대한 선택적 제한입니다. 0/absence는 이를 비활성화합니다. 이는 탐색 중에 허용되는 편차가 아니며 발견된 경로의 길이도 아닙니다.
- `accuracyZ` — 높이 허용 오차: abs(실제 Z - 필수 Z), 0..255로 제한됩니다. 0에는 정확한 고도가 필요합니다. 255는 실질적으로 Z 제한을 비활성화합니다. NewMoveXY의 경우 대상 Z는 소환 시 캐릭터의 Z와 동일합니다. 기본 공차는 255입니다.
- `avoidMobiles` — 선택적 플래그: true는 고려되는 문자 통과를 금지합니다. false는 시도를 허용합니다. 인수가 없으면 moveThroughNPC가 사용됩니다. 서버가 여전히 액세스를 거부할 수 있습니다.
- `openDoors` — 도중에 문을 여는 데 사용되는 선택적 플래그입니다. 인수가 없으면 moveOpenDoor가 사용됩니다. true에서는 잠긴 문에 접근할 수 없습니다.
- `stopOnStuck` - true는 0로 이동을 완료합니다. 약 1000ms X/Y/Z를 계획한 후 변경되지 않은 경우입니다. 활성 검색 및 재계산 부분은 이 타이머를 재설정합니다. 별도의 시간 초과는 계속 작동합니다. 기본값은 false입니다.

<a name="uo-newmovexy-반환값"></a>
### 반환값

int 1 - 확인이 끝나면 캐릭터는 주어진 허용 오차 X/Y/Z(챌린지 전에 이미 거기에 있었을 때 포함) 내에 있습니다. int 0 - 잘못된 좌표, 발사 실패, 도달하지 못한 지점 또는 트리거된 정지 조건. 걸음 수나 serial가 아닙니다. 긴급취소의 경우 정상적으로 복귀하지 않고 절차를 중단합니다 0.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-newmovexy-동작"></a>
### 동작

- 완전한 A* 경로는 클라이언트 업데이트 사이의 짧은 부분에서 첫 번째 단계 전에 구축됩니다. Optimized=true이면 경로의 다음 4 셀이 확인됩니다. false이 가장 가까운 단계일 때. 이는 전체 경로의 거리가 아닌 이미 계산된 경로를 확인하는 것이며 마우스를 움직일 때 우회 슬라이더를 확인하는 것이 아닙니다.
- 서버 장애 DenyWalk 또는 새로운 장애물로 인해 단계 대기열을 완료한 후 현재 위치에서 재계산을 요청합니다. 반복 횟수와 재계산 빈도는 제한되어 있습니다. 어떤 경로도 0로 이동을 끝낼 수 없습니다.
- 경로는 경로를 시작한 절차에 속합니다. 비상 정지는 나머지 자동 경로를 취소합니다. 다른 달리기나 사용자가 이미 경로를 교체한 경우 이전 소유자를 취소해도 새 경로에는 영향을 미치지 않습니다. 이미 전송된 단계는 회수되지 않습니다.
- SetBadLocation 및 SetBadObject는 경로가 시작될 때 현재 런타임 금지 사항의 스냅샷으로 사용됩니다. 내부 재계산 중에 저장됩니다. 목록을 변경하거나 지우면 이미 진행 중인 경로를 덮어쓰는 것이 아니라 다음 경로에 영향을 줍니다.
- 요청을 수락한 후 호출은 스크립트 스레드에서 기다립니다. 초기 검색 및 재계산은 게임 스트림에서 청크로 수행됩니다. 최대 32 노드 확장과 청크당 약 1ms의 소프트 예산입니다. 하나의 복잡한 셀 확인이나 카드 판독이 이 예산을 초과할 수 있습니다. 부분 사이에 클라이언트는 계속 업데이트됩니다. 총 검색 제한은 10000 노드로 유지됩니다.
- 시간 초과는 요청이 수락된 후에 계산되며 검색 및 재계산의 후속 부분을 포함합니다. stopOnStuck는 실행 중인 검색을 문자가 멈춘 것으로 간주하지 않습니다. 계획이 완료된 후에는 위치 변경이 다시 고려되지 않습니다. 마지막 1/0는 경로의 준비 상태뿐만 아니라 실제 좌표를 확인합니다.
- 결과는 클라이언트의 로컬 위치를 고려합니다. 후속 서버 수정은 여전히 ​​가능합니다. 다양한 루틴에서 경쟁적인 이동 명령을 실행하면 캐릭터의 전체 경로가 변경됩니다.
- moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost 및 moveBetweenTwoCorners 설정은 성능에 영향을 미칩니다. 명시적 avoidMobiles/openDoors는 이 호출에 해당하는 값을 재정의합니다.
- 결과 0는 정확한 원인을 나타내지 않습니다. 좌표, 연결, 체력, 로그를 확인하세요. UO.Wait 및 시도 횟수 제한 없이 끝없이 동작을 반복하지 마세요.
- 메인 브리지는 요청 번호, 플레이어/패스파인더/맵 인스턴스 및 지도 인덱스를 기록합니다. 새로운 요청, 상황 변경 또는 최종 거부는 0; 좌표와 마지막 콜백을 읽은 후 확인이 반복됩니다. Timeout, maxSteps 및 callback=0는 저장된 요청만 중지하며 새로운 외부 경로는 중지하지 않습니다. 임시 차단됨은 복구가 활성화되어 있는 동안 소유권을 잃지 않고 대기가 계속됩니다. IApiMovementOwnershipBridge가 없는 외부 레거시 브리지의 경우 이전 호환 메커니즘이 유지됩니다.
- 일반 Pathfinder는 해당 활성 요청의 거부된 이동에만 2000 ms 동안 방향 전환 X/Y/Z에 대한 최대 8 임시 금지를 저장합니다. 회전, 알 수 없는 시퀀스, 재동기화 및 이전/외부 요청은 이러한 금지를 생성하지 않습니다. 새로운 외부 요청 및 지도/플레이어 컨텍스트 손실로 인해 해당 컨텍스트가 지워집니다. 로드된 형상 검색은 전환을 우회하려고 시도합니다. 서버의 모든 장애물을 아는 것은 아닙니다. 플레이어의 X/Y/Z를 변경하지 않고 최소 40 ms의 일시 중지를 통해 최대 8 내부 재계산이 허용됩니다. 완전한 경로가 없거나 이 예산이 소진되었습니다. 경로가 종료됩니다. 그런 다음 제출된 단계를 처리한 후 조정 작업이 완료됩니다. mobile~Follow는 지연 시간에 따라 다시 시도할 수 있습니다.

C#의 단계 콜백은 RegisterStepCallback(name, Func<int,int,int,bool>) 또는 Func<int,int,int,int>를 통해 명시적으로 등록됩니다. x/y/z 좌표는 int로 전송됩니다. false/0는 경로를 중지하고, true/0이 아닌 숫자는 계속됩니다. 등록은 현재 실행에서 유효하며 함께 해제됩니다.

<a name="uo-newmovexy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-newmovexy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.NewMoveXY((UO.GetX() + 3), UO.GetY(), true, 0, false);
UO.Print("NewMoveXY: " + Convert.ToString(result));
```

<a name="uo-newmovexy-1-다음-지점에-도달하여-결과-확인---직접-스크립트"></a>
#### 1. 다음 지점에 도달하여 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y — 월드 타겟; 최적화=true, 정확도=0는 정밀한 X/Y, 달리기=false는 걷기를 지정합니다.
- ok - int 1 또는 0, 통과된 셀 수가 아닙니다. 현재 지도에서 대상을 사용할 수 있어야 합니다.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-newmovexy-2-시간-및-거리-제한을-두고-달리기---스크립트-기능"></a>
#### 2. 시간 및 거리 제한을 두고 달리기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1445/1690 - 골의 예; 정확성=1 근처에 주차가 가능합니다. 달리기=true. StepCallback=0 콜백을 비활성화합니다.
- 시간 초과=5000ms; maxSteps=100 움직임이 관찰되었습니다. maxDistance=30는 원점에서 확인됩니다.
- AccuracyZ=255에는 바닥이 필요하지 않습니다. avoidMobiles=true, openDoors=true, stopOnStuck=true에는 이러한 조건이 포함됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

<a name="uo-newmovexy-3-콜백의-내구성-테스트---스크립트-클래스"></a>
#### 3. 콜백의 내구성 테스트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- StepCallback="AfterStep"은 세 개의 좌표를 받습니다. RegisterStepCallback 등록은 이름을 bool 위임과 연결합니다. Stamina <= 10이면 false를 반환하고 이동을 멈춥니다. true는 경로를 계속합니다.
- timeout=5000 ms는 대기 시간을 제한합니다. 콜백은 변경 사항이 감지된 후에 호출되며 모든 네트워크 단계에서 보장되지는 않습니다. 그 안에서 오래 기다리거나 새로운 경로를 선택하지 마십시오.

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
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

<a name="uo-newmovexy-4-gotopoint-완전한-도우미-함수-코드-및-메인---직접-스크립트"></a>
#### 4. GoToPoint: 완전한 도우미 함수 코드 및 메인 - 직접 스크립트

**매개변수와 실행 흐름:**

- GoToPoint는 이 예제에만 사용되는 도우미 함수입니다. 4개의 매개변수 x/y/accuracy/running은 함수 선언 위에 설명되어 있습니다. 함수의 전체 본문은 동일한 복사 블록에 있습니다.
- Main은 대상을 평가하고 GoToPoint를 호출합니다. optimized=true, callback=0, timeout=8000 및 maxSteps=100를 추가하고 NewMoveXY를 한 번 호출하고 반환된 int를 Main으로 다시 전달합니다.
- NewMoveXY는 내장된 클라이언트 명령입니다. A* 검색, 개통성 확인 및 서버 단계 처리는 이 스크립트의 추가 숨겨진 프로시저가 아닌 클라이언트에서 구현됩니다.
- 이 예에서는 콜백이 비활성화되었습니다. 다른 예시에서 콜백 이름을 지정하거나 추가 스크립트 함수를 호출하는 경우 해당 정의도 전체적으로 제공되어야 합니다.
- C#에서 (도달 != 0)인지 확인하세요. 0 수치 결과는 실패를 나타냅니다. int과 bool를 직접 비교하는 것은 허용되지 않습니다. 긴급 취소는 실행을 중단하며 false를 반환할 필요가 없습니다.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-newmovexy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running--uonewmovexyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running)` — `UO.NewMoveXY(Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback--uonewmovexyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout--uonewmovexyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps--uonewmovexyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance--uonewmovexyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz--uonewmovexyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles--uonewmovexyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles-opendoors--uonewmovexyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles, openDoors)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<a name="uo-newmovexy-uonewmovexyxdst-ydst-optimized-accuracy-running-stepcallback-timeout-maxsteps-maxdistance-accuracyz-avoidmobiles-opendoors-stoponstuck--uonewmovexyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.NewMoveXY(xdst, ydst, optimized, accuracy, running, stepCallback, timeout, maxSteps, maxDistance, accuracyZ, avoidMobiles, openDoors, stopOnStuck)` — `UO.NewMoveXY(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any), `stepCallback` (Any), `timeout` (Any), `maxSteps` (Any), `maxDistance` (Any), `accuracyZ` (Any), `avoidMobiles` (Any), `openDoors` (Any), `stopOnStuck` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [NewMoveXY]`](KO-Runtime-Helpers-D#helper-dccedb2ab265720d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactNewMoveXY`](KO-Runtime-Helpers-A#helper-a4e473d71697583a): `CompactNewMoveXY(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactNewMoveXY(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-opendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement-Part-2#uo-opendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-opendoor) · [English](EN-UO-Topic-movement-Part-2#uo-opendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-opendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-opendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-opendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-opendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-opendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-opendoor)

<a name="uo-opendoor-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.OpenDoor();
```

캐릭터에게 문을 열어달라고 요청합니다.

<a name="uo-opendoor-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-opendoor-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-opendoor-동작"></a>
### 동작

- OpenDoor는 Invoke를 통해 GameActions.OpenDoor를 호출합니다. 직렬 도어는 허용되지 않습니다. 검색 및 발견 규칙은 GameActions/server에 속합니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="uo-opendoor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-opendoor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터에게 문을 열어달라고 요청합니다.

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- OpenDoor는 Invoke를 통해 GameActions.OpenDoor를 호출합니다. 직렬 도어는 허용되지 않습니다. 검색 및 발견 규칙은 GameActions/server에 속합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opendoor-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-opendoor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-opendoor-uoopendoor--uoopendoor"></a>
#### `UO.OpenDoor()` — `UO.OpenDoor()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-C#helper-c0d3da23d94e3998).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](KO-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "opendoor": bridge.OpenDoor(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-pmove"></a>
## UO.PMove

[Українська](UO-Topic-movement-Part-2#uo-pmove) · [Русский](RU-UO-Topic-movement-Part-2#uo-pmove) · [English](EN-UO-Topic-movement-Part-2#uo-pmove) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-pmove) · [Français](FR-UO-Topic-movement-Part-2#uo-pmove) · [Italiano](IT-UO-Topic-movement-Part-2#uo-pmove) · [Español](ES-UO-Topic-movement-Part-2#uo-pmove) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-pmove) · [日本語](JA-UO-Topic-movement-Part-2#uo-pmove) · [한국어](KO-UO-Topic-movement-Part-2#uo-pmove)

<a name="uo-pmove-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.PMove(object? targetX, object? targetY);
void UO.PMove(object? x, object? y, object? z);
```

30초 제한으로 별도의 주요 단계를 통해 X/Y로 이동 명령이 호환됩니다.

<a name="uo-pmove-매개변수"></a>
### 매개변수

- `targetX` — 대상 세계 X.
- `x` — 대상 세계 X.
- `targetY` — 대상 세계 Y.
- `y` — 대상 세계 Y.
- `z` — 세 번째 호환 인수가 허용되지만 무시됩니다. 높이를 조절하려면 MoveXYZ를 사용하세요.

<a name="uo-pmove-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

<a name="uo-pmove-동작"></a>
### 동작

- 이는 우회에 대한 전체 검색 없이 시도 사이에 75ms의 일시 중지를 통해 대상을 향한 간단한 이동입니다. 장애물이 있는 새로운 시나리오의 경우 NewMoveXY를 사용하세요.
- 30초 내에 정확한 X/Y에 도달하지 못하면 메시지가 표시됩니다. 결과 void에서는 성공할 수 없습니다. 좌표를 비교해보세요.
- MoveOff는 이 명령의 주요 단계를 비활성화하고, MoveOn는 다시 활성화합니다. PMove 동작이 꺼진 상태에서도 여전히 한계까지 기다릴 수 있습니다.

<a name="uo-pmove-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-pmove-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.PMove");
UO.PMove((UO.GetX() + 1), UO.GetY());
```

<a name="uo-pmove-1-다음-셀-전달---직접-스크립트"></a>
#### 1. 다음 셀 전달 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y는 목적지를 지정합니다. MoveOn는 주요 단계를 활성화합니다.
- PMove는 숫자를 반환하지 않습니다. 위치를 별도로 읽습니다.

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

<a name="uo-pmove-2-좌표별-결과-확인---스크립트-기능"></a>
#### 2. 좌표별 결과 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1445/1690를 접근 가능한 지점으로 바꾸세요.
- 검사는 두 좌표를 모두 비교합니다. UO.PMove(...)인 경우에는 장치가 적합하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-pmove-3-세-번째-인수와-호환되는-형식은-스크립트-클래스입니다"></a>
#### 3. 세 번째 인수와 호환되는 형식은 스크립트 클래스입니다.

**매개변수와 실행 흐름:**

- X/Y는 현재와 동일하므로 갈 필요가 없습니다.
- z=20는 무시되어 최상층으로 올라가지 않습니다. 이를 위해서는 실제 계단 지점이 있는 MoveXYZ가 필요합니다.

<a name="uo-pmove-표준-주행-속도"></a>
### 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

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
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-pmove-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-pmove-uopmovetargetx-targety--uopmoveintegerinteger"></a>
#### `UO.PMove(targetX, targetY)` — `UO.PMove(Integer,Integer)`

**매개변수:** `targetX` (Integer), `targetY` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.PMove`](KO-Runtime-Helpers-B#helper-b8fb8f0fb20060e6).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](KO-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](KO-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetDirection`](KO-Runtime-Helpers-0#helper-04f42cc1669b6a15): `GetDirection(currentX, currentY, targetX, targetY)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetKey`](KO-Runtime-Helpers-F#helper-fbbd6498d44d9eb1): `GetKey(direction)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MakeStepByKey`](KO-Runtime-Helpers-1#helper-16b67e3d709cd26b): `bridge.MakeStepByKey(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](KO-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(75)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("PMove stopped: destination was not reached in 30 seconds.")`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void PMove(int targetX, int targetY)

        {

            var currentX = GetX();

            var currentY = GetY();

            var timeout = timeSource.Now.AddSeconds(30);



            while ((targetX != currentX || targetY != currentY) && timeSource.Now < timeout)

            {

                var direction = GetDirection(currentX, currentY, targetX, targetY);

                var key = GetKey(direction);



                bridge.MakeStepByKey(key);

                bridge.Wait(75);



                currentX = GetX();

                currentY = GetY();

            }



            if (targetX != currentX || targetY != currentY)

                SystemMessage("PMove stopped: destination was not reached in 30 seconds.");

        }
```

<a name="uo-pmove-uopmovex-y-z--uopmoveintegerintegerinteger"></a>
#### `UO.PMove(x, y, z)` — `UO.PMove(Integer,Integer,Integer)`

**매개변수:** `x` (Integer), `y` (Integer), `z` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.PMove`](KO-Runtime-Helpers-1#helper-1c25310a89145870).
- [`InjectionScript.Runtime.InjectionApiUO.PMove`](KO-Runtime-Helpers-B#helper-b8fb8f0fb20060e6): `PMove(x, y)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void PMove(int x, int y, int z) => PMove(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predicteddirection"></a>
## UO.PredictedDirection

[Українська](UO-Topic-movement-Part-2#uo-predicteddirection) · [Русский](RU-UO-Topic-movement-Part-2#uo-predicteddirection) · [English](EN-UO-Topic-movement-Part-2#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predicteddirection) · [Français](FR-UO-Topic-movement-Part-2#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predicteddirection) · [Español](ES-UO-Topic-movement-Part-2#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predicteddirection) · [日本語](JA-UO-Topic-movement-Part-2#uo-predicteddirection) · [한국어](KO-UO-Topic-movement-Part-2#uo-predicteddirection)

<a name="uo-predicteddirection-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.PredictedDirection();
```

캐릭터가 이미 대기 중인 단계 이후에 예상되는 방향을 읽습니다.

<a name="uo-predicteddirection-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-predicteddirection-반환값"></a>
### 반환값

int 방향 0..7, 실행 비트 없음. 0 - 북쪽 또는 문자가 없습니다.

<a name="uo-predicteddirection-동작"></a>
### 동작

- 구문에 표시된 함수만 인수가 없는 UO입니다. 목표, serial, type, 목표, 거리 또는 시간 제한 매개변수가 없습니다. bool, ID이 아닌 숫자 또는 타일 표기: 1는 목표 달성을 의미하지 않습니다.
- GetEndPosition는 이미 마지막으로 추가된 모바일의 X/Y/Z/방향을 읽습니다.Step. 대기열이 비어 있으면 캐릭터의 현재 위치/방향을 읽습니다. 이는 O(1) 읽기입니다. 단계가 검색되지 않고, 모션과 패킷이 전송되지 않고, 경로가 계산되지 않고, 명령이 성취를 기다리지 않습니다.
- 세계 방향: 0 북쪽, 1 북동쪽, 2 동쪽, 3 남동쪽, 4 남쪽, 5 남서쪽, 6 서쪽, 7 북서쪽. 화면은 아이소메트릭입니다. Direction.Mask는 실행 플래그를 제거합니다. 속도가 돌아오지 않습니다.
- 이는 확정된 도착이 아닌 현지 예보입니다. 새로운/완료된 단계, 서버 오류, 대기열 삭제 또는 순간 이동으로 인해 변경될 수 있습니다. 개별 구성요소 호출은 원자적이지 않습니다. X 일치는 Y/Z 일치 또는 서버 확인을 증명하지 않습니다.
- Invoke는 게임 스레드에서 읽기를 수행합니다. 작업자 스레드는 관리자가 요청을 처리하기를 기다리고 있습니다. 스크립트를 취소하면 대기가 중단됩니다. 일시중지 및 추가 네트워크 요청은 추가되지 않습니다.
- IPredictedMovementBridge가 없는 IApiBridge의 외부 구현은 현재 좌표/방향의 대체 판독값을 유지합니다. 클래식 UO은 대기열 인식 인터페이스를 구현합니다.

<a name="uo-predicteddirection-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-predicteddirection-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1-하나의-구성요소-읽기---직접-스크립트"></a>
#### 1. 하나의 구성요소 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 예측은 인수 없이 호출 하나를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2-예측-변화-관찰---스크립트-기능"></a>
#### 2. 예측 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(100)는 100ms 동안 예제를 일시 중지합니다. 전후는 중간 움직임과도 일치할 수 있습니다. 이 판독값은 움직임을 시작하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predicteddirection-3-완전한-비교-기능---스크립트-클래스"></a>
#### 3. 완전한 비교 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예상 - 기본 명령에 대한 인수가 아닌 좌표/높이/방향의 예입니다. PredictionEquals는 UO.Self()를 확인하고 값을 한 번 읽고 같으면 1(조건 충족)을 반환하고, 그렇지 않으면 0(조건 충족되지 않음)을 반환합니다. 전체 기능 코드는 Main 아래에 표시됩니다. 하나의 구성요소가 일치한다고 해서 도착을 의미하는 것은 아닙니다.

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predicteddirection-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-predicteddirection-uopredicteddirection--uopredicteddirection"></a>
#### `UO.PredictedDirection()` — `UO.PredictedDirection()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-770d91d53b0686e0).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](KO-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(3)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "predicteddirection": return new InjectionValue(ReadPredictedCoordinate(3));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement-Part-2#uo-predictedx) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedx) · [English](EN-UO-Topic-movement-Part-2#uo-predictedx) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedx) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedx) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedx) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedx) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedx) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedx)

<a name="uo-predictedx-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.PredictedX();
```

캐릭터가 이미 대기 중인 단계 이후에 예측된 X 좌표를 읽습니다.

<a name="uo-predictedx-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-predictedx-반환값"></a>
### 반환값

맵 셀의 int X. 0 - 유효한 좌표 또는 문자가 없습니다.

<a name="uo-predictedx-동작"></a>
### 동작

- 구문에 표시된 함수만 인수가 없는 UO입니다. 목표, serial, type, 목표, 거리 또는 시간 제한 매개변수가 없습니다. bool, ID이 아닌 숫자 또는 타일 표기: 1는 목표 달성을 의미하지 않습니다.
- GetEndPosition는 이미 마지막으로 추가된 모바일의 X/Y/Z/방향을 읽습니다.Step. 대기열이 비어 있으면 캐릭터의 현재 위치/방향을 읽습니다. 이는 O(1) 읽기입니다. 단계가 검색되지 않고, 모션과 패킷이 전송되지 않고, 경로가 계산되지 않고, 명령이 성취를 기다리지 않습니다.
- X 및 Y는 컨테이너 검프 픽셀이 아닌 세계/지도 좌표입니다. Z - 층수가 아닌 높이입니다. 전체 경로의 배열이나 최종 대상이 아닌 단일 구성 요소가 반환됩니다.
- 이는 확정된 도착이 아닌 현지 예보입니다. 새로운/완료된 단계, 서버 오류, 대기열 삭제 또는 순간 이동으로 인해 변경될 수 있습니다. 개별 구성요소 호출은 원자적이지 않습니다. X 일치는 Y/Z 일치 또는 서버 확인을 증명하지 않습니다.
- Invoke는 게임 스레드에서 읽기를 수행합니다. 작업자 스레드는 관리자가 요청을 처리하기를 기다리고 있습니다. 스크립트를 취소하면 대기가 중단됩니다. 일시중지 및 추가 네트워크 요청은 추가되지 않습니다.
- IPredictedMovementBridge가 없는 IApiBridge의 외부 구현은 현재 좌표/방향의 대체 판독값을 유지합니다. 클래식 UO은 대기열 인식 인터페이스를 구현합니다.

<a name="uo-predictedx-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-predictedx-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1-하나의-구성요소-읽기---직접-스크립트"></a>
#### 1. 하나의 구성요소 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 예측은 인수 없이 호출 하나를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2-예측-변화-관찰---스크립트-기능"></a>
#### 2. 예측 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(100)는 100ms 동안 예제를 일시 중지합니다. 전후는 중간 움직임과도 일치할 수 있습니다. 이 판독값은 움직임을 시작하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedx-3-완전한-비교-기능---스크립트-클래스"></a>
#### 3. 완전한 비교 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예상 - 기본 명령에 대한 인수가 아닌 좌표/높이/방향의 예입니다. PredictionEquals는 UO.Self()를 확인하고 값을 한 번 읽고 같으면 1(조건 충족)을 반환하고, 그렇지 않으면 0(조건 충족되지 않음)을 반환합니다. 전체 기능 코드는 Main 아래에 표시됩니다. 하나의 구성요소가 일치한다고 해서 도착을 의미하는 것은 아닙니다.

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
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedx-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-predictedx-uopredictedx--uopredictedx"></a>
#### `UO.PredictedX()` — `UO.PredictedX()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-cdc90c06e994f906).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](KO-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "predictedx": return new InjectionValue(ReadPredictedCoordinate(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement-Part-2#uo-predictedy) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedy) · [English](EN-UO-Topic-movement-Part-2#uo-predictedy) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedy) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedy) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedy) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedy) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedy) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedy)

<a name="uo-predictedy-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.PredictedY();
```

캐릭터가 이미 대기 중인 단계 이후에 예측된 Y 좌표를 읽습니다.

<a name="uo-predictedy-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-predictedy-반환값"></a>
### 반환값

맵 셀의 int Y. 0 - 유효한 좌표 또는 문자가 없습니다.

<a name="uo-predictedy-동작"></a>
### 동작

- 구문에 표시된 함수만 인수가 없는 UO입니다. 목표, serial, type, 목표, 거리 또는 시간 제한 매개변수가 없습니다. bool, ID이 아닌 숫자 또는 타일 표기: 1는 목표 달성을 의미하지 않습니다.
- GetEndPosition는 이미 마지막으로 추가된 모바일의 X/Y/Z/방향을 읽습니다.Step. 대기열이 비어 있으면 캐릭터의 현재 위치/방향을 읽습니다. 이는 O(1) 읽기입니다. 단계가 검색되지 않고, 모션과 패킷이 전송되지 않고, 경로가 계산되지 않고, 명령이 성취를 기다리지 않습니다.
- X 및 Y는 컨테이너 검프 픽셀이 아닌 세계/지도 좌표입니다. Z - 층수가 아닌 높이입니다. 전체 경로의 배열이나 최종 대상이 아닌 단일 구성 요소가 반환됩니다.
- 이는 확정된 도착이 아닌 현지 예보입니다. 새로운/완료된 단계, 서버 오류, 대기열 삭제 또는 순간 이동으로 인해 변경될 수 있습니다. 개별 구성요소 호출은 원자적이지 않습니다. X 일치는 Y/Z 일치 또는 서버 확인을 증명하지 않습니다.
- Invoke는 게임 스레드에서 읽기를 수행합니다. 작업자 스레드는 관리자가 요청을 처리하기를 기다리고 있습니다. 스크립트를 취소하면 대기가 중단됩니다. 일시중지 및 추가 네트워크 요청은 추가되지 않습니다.
- IPredictedMovementBridge가 없는 IApiBridge의 외부 구현은 현재 좌표/방향의 대체 판독값을 유지합니다. 클래식 UO은 대기열 인식 인터페이스를 구현합니다.

<a name="uo-predictedy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-predictedy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1-하나의-구성요소-읽기---직접-스크립트"></a>
#### 1. 하나의 구성요소 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 예측은 인수 없이 호출 하나를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2-예측-변화-관찰---스크립트-기능"></a>
#### 2. 예측 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(100)는 100ms 동안 예제를 일시 중지합니다. 전후는 중간 움직임과도 일치할 수 있습니다. 이 판독값은 움직임을 시작하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedy-3-완전한-비교-기능---스크립트-클래스"></a>
#### 3. 완전한 비교 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예상 - 기본 명령에 대한 인수가 아닌 좌표/높이/방향의 예입니다. PredictionEquals는 UO.Self()를 확인하고 값을 한 번 읽고 같으면 1(조건 충족)을 반환하고, 그렇지 않으면 0(조건 충족되지 않음)을 반환합니다. 전체 기능 코드는 Main 아래에 표시됩니다. 하나의 구성요소가 일치한다고 해서 도착을 의미하는 것은 아닙니다.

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
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-predictedy-uopredictedy--uopredictedy"></a>
#### `UO.PredictedY()` — `UO.PredictedY()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-66a58ac13d344457).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](KO-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "predictedy": return new InjectionValue(ReadPredictedCoordinate(1));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-predictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement-Part-2#uo-predictedz) · [Русский](RU-UO-Topic-movement-Part-2#uo-predictedz) · [English](EN-UO-Topic-movement-Part-2#uo-predictedz) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-predictedz) · [Français](FR-UO-Topic-movement-Part-2#uo-predictedz) · [Italiano](IT-UO-Topic-movement-Part-2#uo-predictedz) · [Español](ES-UO-Topic-movement-Part-2#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-predictedz) · [日本語](JA-UO-Topic-movement-Part-2#uo-predictedz) · [한국어](KO-UO-Topic-movement-Part-2#uo-predictedz)

<a name="uo-predictedz-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.PredictedZ();
```

캐릭터가 이미 대기열에 넣은 단계 이후에 예측된 Z 높이를 읽습니다.

<a name="uo-predictedz-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-predictedz-반환값"></a>
### 반환값

int Z, 기호 높이 -128..127; 음수 값이 유지됩니다. 0 - 허용되는 키 또는 문자 없음.

<a name="uo-predictedz-동작"></a>
### 동작

- 구문에 표시된 함수만 인수가 없는 UO입니다. 목표, serial, type, 목표, 거리 또는 시간 제한 매개변수가 없습니다. bool, ID이 아닌 숫자 또는 타일 표기: 1는 목표 달성을 의미하지 않습니다.
- GetEndPosition는 이미 마지막으로 추가된 모바일의 X/Y/Z/방향을 읽습니다.Step. 대기열이 비어 있으면 캐릭터의 현재 위치/방향을 읽습니다. 이는 O(1) 읽기입니다. 단계가 검색되지 않고, 모션과 패킷이 전송되지 않고, 경로가 계산되지 않고, 명령이 성취를 기다리지 않습니다.
- X 및 Y는 컨테이너 검프 픽셀이 아닌 세계/지도 좌표입니다. Z - 층수가 아닌 높이입니다. 전체 경로의 배열이나 최종 대상이 아닌 단일 구성 요소가 반환됩니다.
- 이는 확정된 도착이 아닌 현지 예보입니다. 새로운/완료된 단계, 서버 오류, 대기열 삭제 또는 순간 이동으로 인해 변경될 수 있습니다. 개별 구성요소 호출은 원자적이지 않습니다. X 일치는 Y/Z 일치 또는 서버 확인을 증명하지 않습니다.
- Invoke는 게임 스레드에서 읽기를 수행합니다. 작업자 스레드는 관리자가 요청을 처리하기를 기다리고 있습니다. 스크립트를 취소하면 대기가 중단됩니다. 일시중지 및 추가 네트워크 요청은 추가되지 않습니다.
- IPredictedMovementBridge가 없는 IApiBridge의 외부 구현은 현재 좌표/방향의 대체 판독값을 유지합니다. 클래식 UO은 대기열 인식 인터페이스를 구현합니다.

<a name="uo-predictedz-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-predictedz-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1-하나의-구성요소-읽기---직접-스크립트"></a>
#### 1. 하나의 구성요소 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 예측은 인수 없이 호출 하나를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2-예측-변화-관찰---스크립트-기능"></a>
#### 2. 예측 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(100)는 100ms 동안 예제를 일시 중지합니다. 전후는 중간 움직임과도 일치할 수 있습니다. 이 판독값은 움직임을 시작하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedz-3-완전한-비교-기능---스크립트-클래스"></a>
#### 3. 완전한 비교 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예상 - 기본 명령에 대한 인수가 아닌 좌표/높이/방향의 예입니다. PredictionEquals는 UO.Self()를 확인하고 값을 한 번 읽고 같으면 1(조건 충족)을 반환하고, 그렇지 않으면 0(조건 충족되지 않음)을 반환합니다. 전체 기능 코드는 Main 아래에 표시됩니다. 하나의 구성요소가 일치한다고 해서 도착을 의미하는 것은 아닙니다.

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-predictedz-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-predictedz-uopredictedz--uopredictedz"></a>
#### `UO.PredictedZ()` — `UO.PredictedZ()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-02edaf3c1614fe51).
- [`InjectionScript.Runtime.InjectionApiUO.ReadPredictedCoordinate`](KO-Runtime-Helpers-0#helper-02c64c37bac8c5c8): `ReadPredictedCoordinate(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "predictedz": return new InjectionValue(ReadPredictedCoordinate(2));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="uo-setrunmounttimer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetRunMountTimer(object? value);
```

말을 타고 달리는 걸음 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

<a name="uo-setrunmounttimer-매개변수"></a>
### 매개변수

- `value` — 필수 정수 밀리초입니다. 범위 100..2000; 0 및 음수 값을 포함한 작은 값은 100로 올라가고, 큰 값은 2000로 감소합니다.

<a name="uo-setrunmounttimer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetRunMountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

<a name="uo-setrunmounttimer-동작"></a>
### 동작

- 설정은 라이딩 모드에 적용됩니다. 표준 및 최소 허용 값은 100 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-setrunmounttimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setrunmounttimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-1-표준-템포-복원---직접-스크립트"></a>
#### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=100 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
#### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=200은 표준 간격에 100ms를 추가합니다. 변경 사항은 승마에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=true을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrunmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
#### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 100과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrunmounttimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setrunmounttimer-uosetrunmounttimervalue--uosetrunmounttimerany"></a>
#### `UO.SetRunMountTimer(value)` — `UO.SetRunMountTimer(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9c3305da89b5f235).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 100)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setrunmounttimer":

                    state.RunMountTimer = ClampMoveTimer(Arg(0), 100);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="uo-setrununmounttimer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetRunUnmountTimer(object? value);
```

걷는 보폭 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

<a name="uo-setrununmounttimer-매개변수"></a>
### 매개변수

- `value` — 필수 정수 밀리초입니다. 범위 200..2000; 0 및 음수 값을 포함한 작은 값은 200로 올라가고, 큰 값은 2000로 감소합니다.

<a name="uo-setrununmounttimer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetRunUnmountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

<a name="uo-setrununmounttimer-동작"></a>
### 동작

- 설정은 걷기 모드에 적용됩니다. 표준 및 최소 허용 값은 200 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-setrununmounttimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setrununmounttimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-1-표준-템포-복원---직접-스크립트"></a>
#### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=200 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
#### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=300은 표준 간격에 100ms를 추가합니다. 변경 사항은 도보로 달리는 경우에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=true을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrununmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
#### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 200과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrununmounttimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setrununmounttimer-uosetrununmounttimervalue--uosetrununmounttimerany"></a>
#### `UO.SetRunUnmountTimer(value)` — `UO.SetRunUnmountTimer(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f7bbd8d82fe16e41).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setrununmounttimer":

                    state.RunUnmountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

<a name="uo-setwalkmounttimer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetWalkMountTimer(object? value);
```

말을 타고 걷기 위한 걸음 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

<a name="uo-setwalkmounttimer-매개변수"></a>
### 매개변수

- `value` — 필수 정수 밀리초입니다. 범위 200..2000; 0 및 음수 값을 포함한 작은 값은 200로 올라가고, 큰 값은 2000로 감소합니다.

<a name="uo-setwalkmounttimer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetWalkMountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

<a name="uo-setwalkmounttimer-동작"></a>
### 동작

- 설정은 라이딩 모드에 적용됩니다. 표준 및 최소 허용 값은 200 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-setwalkmounttimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setwalkmounttimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-1-표준-템포-복원---직접-스크립트"></a>
#### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=200 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
#### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=300은 표준 간격에 100ms를 추가합니다. 변경 사항은 승마에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=false을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
#### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 200과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkmounttimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setwalkmounttimer-uosetwalkmounttimervalue--uosetwalkmounttimerany"></a>
#### `UO.SetWalkMountTimer(value)` — `UO.SetWalkMountTimer(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a0626f26deffd451).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 200)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setwalkmounttimer":

                    state.WalkMountTimer = ClampMoveTimer(Arg(0), 200);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

<a name="uo-setwalkunmounttimer-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetWalkUnmountTimer(object? value);
```

걷는 단계 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

<a name="uo-setwalkunmounttimer-매개변수"></a>
### 매개변수

- `value` — 필수 정수 밀리초입니다. 범위 400..2000; 0 및 음수 값을 포함한 작은 값은 400로 올라가고, 큰 값은 2000로 감소합니다.

<a name="uo-setwalkunmounttimer-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetWalkUnmountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

<a name="uo-setwalkunmounttimer-동작"></a>
### 동작

- 설정은 걷기 모드에 적용됩니다. 표준 및 최소 허용 값은 400 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-setwalkunmounttimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setwalkunmounttimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-1-표준-템포-복원---직접-스크립트"></a>
#### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=400 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-2-하나의-모션-요청을-일시적으로-느리게---스크립트-기능"></a>
#### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=500은 표준 간격에 100ms를 추가합니다. 변경 사항은 걷기에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=false을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkunmounttimer-3-너무-낮은-값에-대한-보호-확인---스크립트-클래스"></a>
#### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 400과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setwalkunmounttimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setwalkunmounttimer-uosetwalkunmounttimervalue--uosetwalkunmounttimerany"></a>
#### `UO.SetWalkUnmountTimer(value)` — `UO.SetWalkUnmountTimer(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-B#helper-b560dc2de798ee58).
- [`InjectionScript.Runtime.InjectionApiUO.ClampMoveTimer`](KO-Runtime-Helpers-C#helper-c37e2908ba1bbb7a): `ClampMoveTimer(Arg(0), 400)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMovementTimers`](KO-Runtime-Helpers-5#helper-5ff537eb0063d9d2): `bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setwalkunmounttimer":

                    state.WalkUnmountTimer = ClampMoveTimer(Arg(0), 400);

                    bridge.SetMovementTimers(state.RunMountTimer, state.RunUnmountTimer, state.WalkMountTimer, state.WalkUnmountTimer);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-step"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="uo-step-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.Step(object? direction, object? running);
```

단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.

<a name="uo-step-매개변수"></a>
### 매개변수

- `direction` — 방향 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. 구현에서는 비트별 &7; 명확성을 위해 0..7를 사용하세요.
- `running` - true/1 - 실행 요청, false/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.

<a name="uo-step-반환값"></a>
### 반환값

int: 7 — 단계가 확인되거나 회전만 수행됩니다. 5 — 서버가 단계를 거부했습니다. 4 — 확인 시간이 초과되었습니다(최대 10000ms). 3 — 클라이언트에 의해 차단된 단계; 2 — 대기열이 꽉 찼습니다. 0 - 일반적인 고장, 종료 또는 불충분한 내구성. true/false가 아닙니다. 예를 들어 0이 아닌 코드 5는 실패를 의미합니다.

<a name="uo-step-동작"></a>
### 동작

- 한 팀은 먼저 캐릭터를 회전할 수 있습니다. 이것이 반드시 다음 사각형으로 이동한다는 의미는 아닙니다.
- moveCheckStamina, moveExitOnDisconnect 및 moveOpenDoor가 고려됩니다. 서버 금지와 로컬 금지는 다릅니다.
- 결과를 분석하지 않고 루프에서 명령을 반복하지 마십시오. UO.Wait: 모션 큐와 서버 속도가 제한됩니다.
- 게임 스트림의 QueueStep는 플레이어, 연결, 방향, 대기열, 템포 및 로컬 트래픽을 확인합니다. Player.Walk 이전에는 각 호출이 해당 시퀀스와 Walker의 확인/거부 세대를 별도로 기록합니다. 그런 다음 이 스냅샷과 함께 Result를 반환합니다. Step 및 보류 중 StepControlled 다음 요청의 공통 필드가 아닌 이 저장된 쌍만 확인합니다. 교체 플레이어/워커는 일반적인 거부로 대기를 종료합니다. 다른 일반 명령을 확인한다고 해서 이 단계가 확인되는 것은 아닙니다. 움직임이 없는 회전은 별도의 경우로 유지됩니다.

<a name="uo-step-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-step-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-step-1-step-east---직접-스크립트"></a>
#### 1. Step East - 직접 스크립트

**매개변수와 실행 흐름:**

- Direction=2 — E, 달리기=false — 걸음.
- 정확한 코드 7가 확인됩니다. 움직임을 확인하려면 X/Y 전후를 비교해 보세요.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-2-회전과-번역-구별---스크립트-기능"></a>
#### 2. 회전과 번역 구별 - 스크립트 기능

**매개변수와 실행 흐름:**

- Direction=0 — N. 호출 전후에 좌표를 읽습니다.
- 회전이나 ​​실패 시 위치가 변경되지 않을 수 있으므로 결과가 별도로 필요합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-3-실행-시-서버-오류-처리---스크립트-클래스"></a>
#### 3. 실행 시 서버 오류 처리 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Direction=4 — S, Running=true.
- 코드 5—서버 오류. UO.Wait=250 ms는 스크립트의 일시 중지를 지정하며 다음 시도의 성공을 보장하지 않습니다.

<a name="uo-step-표준-주행-속도"></a>
### 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-step-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-step-uostepdirection-running--uostepanyany"></a>
#### `UO.Step(direction, running)` — `UO.Step(Any,Any)`

**매개변수:** `direction` (Any), `running` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-89f6b9c79991faa6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](KO-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenDoor`](KO-Runtime-Helpers-D#helper-ddf8ee58689cc375): `bridge.OpenDoor()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Step`](KO-Runtime-Helpers-C#helper-c70034395d6b6275): `bridge.Step(Arg(0) & 7, Arg(1) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Stamina`](KO-Runtime-Helpers-E#helper-eb1c328eaa78d880): `bridge.Stamina`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "step":

                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)

                        return new InjectionValue(0);

                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)

                        return new InjectionValue(0);

                    if (state.MoveOpenDoor != 0)

                        bridge.OpenDoor();

                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="uo-stepq-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.StepQ(object? direction, object? run);
int UO.StepQ(object? direction, object? run, object? timeout);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue);
int UO.StepQ(object? direction, object? run, object? timeout, object? queue, object? waitForAck);
```

대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있고 확인될 때까지 기다릴 수 있습니다.

<a name="uo-stepq-매개변수"></a>
### 매개변수

- `direction` — 방향 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. 구현에서는 비트별 &7; 명확성을 위해 0..7를 사용하세요.
- `run` - true/1 - 실행 요청, false/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.
- `timeout` — 선택적 대기열 대기 시간(밀리초)입니다. 0/negative는 출시를 기다리지 않습니다. waitForAck=true 및 timeout=0인 경우 10000ms 전에 확인이 예상됩니다. 값이 양수인 경우 확인 대기는 동일한 기간의 별도 기간을 받습니다.
- `queue` — 선택적 플래그, 기본값은 true입니다. false는 단계를 요청할 때 forcePacket를 전송합니다. 서버 제한을 ​​무시하거나 누적된 대기열을 지우지 않습니다.
- `waitForAck` - false/absent - 문의 결과를 즉시 반환합니다. true — 전송된 단계에 대해 확인/거절을 기다립니다.

<a name="uo-stepq-반환값"></a>
### 반환값

int waitForAck 없음: 0..255 — 유효한 0를 포함하여 전송된 요청의 순서; 256 - 회전만 가능; -2 — 클라이언트의 장애물; -1 - 일반 오류/전체 대기열/종료/지속성. waitForAck=true 사용: 7 - 확인, 5 - 서버 오류, 4 - 시간 초과; -1/-2/256는 이전 의미를 유지합니다. 기다리지 않고 양식에 나오는 숫자 7는 확인이 아닌 순서입니다. 특정 숫자 코드를 확인하세요. C#의 int에 대한 if(결과)가 유효하지 않습니다.

<a name="uo-stepq-동작"></a>
### 동작

- 한 팀은 먼저 캐릭터를 회전할 수 있습니다. 이것이 반드시 다음 사각형으로 이동한다는 의미는 아닙니다.
- moveCheckStamina, moveExitOnDisconnect 및 moveOpenDoor가 고려됩니다. 서버 금지와 로컬 금지는 다릅니다.
- 결과를 분석하지 않고 루프에서 명령을 반복하지 마십시오. UO.Wait: 모션 큐와 서버 속도가 제한됩니다.
- 기다리지 않고 명령은 위치 변경을 확인하지 않습니다. LastStepQUsedDoor는 단계의 결과가 아니라 문을 열려고 시도했음을 나타냅니다.
- 게임 스트림의 QueueStep는 플레이어, 연결, 방향, 대기열, 템포 및 로컬 트래픽을 확인합니다. Player.Walk 이전에는 각 호출이 해당 시퀀스와 Walker의 확인/거부 세대를 별도로 기록합니다. 그런 다음 이 스냅샷과 함께 Result를 반환합니다. Step 및 보류 중 StepControlled 다음 요청의 공통 필드가 아닌 이 저장된 쌍만 확인합니다. 교체 플레이어/워커는 일반적인 거부로 대기를 종료합니다. 다른 일반 명령을 확인한다고 해서 이 단계가 확인되는 것은 아닙니다. 움직임이 없는 회전은 별도의 경우로 유지됩니다.

<a name="uo-stepq-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-stepq-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="uo-stepq-1-기다리지-않고-시퀀스-가져오기---직접-스크립트"></a>
#### 1. 기다리지 않고 시퀀스 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 방향=2 — E, 실행=false. 두 개의 인수는 확인을 기다리지 않고 정상적인 설정을 의미합니다.
- 시퀀스=0는 유효한 스테이징 성공입니다. 시퀀스=256는 회전을 의미합니다.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-2-확인-대기---스크립트-기능"></a>
#### 2. 확인 대기 - 스크립트 기능

**매개변수와 실행 흐름:**

- direction=4 — S, run=true, timeout=1500 ms. 대기열=true, waitForAck=true.
- 좌석을 기다린 후 확인하는 데 최대 2개의 1500ms 간격이 걸릴 수 있습니다. 256 회전에 대한 별도의 고려가 필요합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-3-로컬-월-별도-처리---스크립트-클래스"></a>
#### 3. 로컬 월 별도 처리 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 방향=6 — W, 실행=false; timeout=0는 줄을 서서 기다리지 않습니다. queue=false 요청 forcePacket, waitForAck=false.
- ForcePacket는 벽을 통과할 수 있는 권한을 부여하지 않습니다. -2의 경우 동일한 셀로 다시 보내는 대신 다른 경로를 계산합니다.

<a name="uo-stepq-표준-주행-속도"></a>
### 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stepq-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-stepq-uostepqdirection-run--uostepqanyany"></a>
#### `UO.StepQ(direction, run)` — `UO.StepQ(Any,Any)`

**매개변수:** `direction` (Any), `run` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](KO-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](KO-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout--uostepqanyanyany"></a>
#### `UO.StepQ(direction, run, timeout)` — `UO.StepQ(Any,Any,Any)`

**매개변수:** `direction` (Any), `run` (Any), `timeout` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](KO-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](KO-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue--uostepqanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue)` — `UO.StepQ(Any,Any,Any,Any)`

**매개변수:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](KO-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](KO-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<a name="uo-stepq-uostepqdirection-run-timeout-queue-waitforack--uostepqanyanyanyanyany"></a>
#### `UO.StepQ(direction, run, timeout, queue, waitForAck)` — `UO.StepQ(Any,Any,Any,Any,Any)`

**매개변수:** `direction` (Any), `run` (Any), `timeout` (Any), `queue` (Any), `waitForAck` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [StepQ]`](KO-Runtime-Helpers-5#helper-549cdc104f16c78d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactStepQ`](KO-Runtime-Helpers-3#helper-333d17afc18c5d7b): `CompactStepQ(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactStepQ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

<a name="uo-movebetweentwocorners-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? value);
```

두 개의 측면 사각형이 차단된 대각선 해상도입니다.

<a name="uo-movebetweentwocorners-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 0 금지, 0이 아닌 값은 1가 됩니다. 서버는 클라이언트 구성에 관계없이 이러한 전달을 거부할 수 있습니다.

<a name="uo-movebetweentwocorners-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="uo-movebetweentwocorners-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-movebetweentwocorners-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-movebetweentwocorners-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movebetweentwocorners-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="uo-movebetweentwocorners-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=0. 0 금지, 0이 아닌 값은 1가 됩니다. 서버는 클라이언트 구성에 관계없이 이러한 전달을 거부할 수 있습니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movebetweentwocorners-3-스크립트의-한-섹션에-적용---스크립트-클래스"></a>
#### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movebetweentwocorners-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-movebetweentwocorners-uomovebetweentwocorners--uomovebetweentwocorners"></a>
#### `UO.moveBetweenTwoCorners()` — `UO.moveBetweenTwoCorners()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<a name="uo-movebetweentwocorners-uomovebetweentwocornersvalue--uomovebetweentwocornersany"></a>
#### `UO.moveBetweenTwoCorners(value)` — `UO.moveBetweenTwoCorners(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-95999ac8bffaeeb1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movebetweentwocorners":

                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movecheckstamina"></a>
## UO.moveCheckStamina

[Українська](UO-Topic-movement-Part-2#uo-movecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

<a name="uo-movecheckstamina-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? value);
```

이동 명령을 위한 최소 체력.

<a name="uo-movecheckstamina-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 정수 >=0; 부정은 0가 됩니다. 0은 임계값 확인을 끕니다.

<a name="uo-movecheckstamina-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="uo-movecheckstamina-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 기본값은 1입니다. 0 값은 이 로컬 검사를 비활성화합니다. 양수는 최소 지구력을 설정합니다. 임계값 이하에서는 체력이 회복될 때까지 기다리지 않고 발사를 거부하거나 움직임을 멈춥니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-movecheckstamina-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-movecheckstamina-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveCheckStamina();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movecheckstamina-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveCheckStamina();
UO.Print(Convert.ToString(value));
```

<a name="uo-movecheckstamina-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=15. 정수 >=0; 부정은 0가 됩니다. 0은 임계값 확인을 끕니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveCheckStamina(15);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movecheckstamina-3-스크립트의-한-섹션에-적용---스크립트-클래스"></a>
#### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movecheckstamina-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-movecheckstamina-uomovecheckstamina--uomovecheckstamina"></a>
#### `UO.moveCheckStamina()` — `UO.moveCheckStamina()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9e5cc5730719b100).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

<a name="uo-movecheckstamina-uomovecheckstaminavalue--uomovecheckstaminaany"></a>
#### `UO.moveCheckStamina(value)` — `UO.moveCheckStamina(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9e5cc5730719b100).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveexitondisconnect"></a>
## UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

<a name="uo-moveexitondisconnect-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? value);
```

연결이 끊어지면 이동을 중지/거부합니다.

<a name="uo-moveexitondisconnect-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 0가 꺼지고 0이 아닌 값은 1가 됩니다. 인증을 비활성화하면 연결 없이는 서버에서 이동할 수 없습니다.

<a name="uo-moveexitondisconnect-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="uo-moveexitondisconnect-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-moveexitondisconnect-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-moveexitondisconnect-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=1. 0가 꺼지고 0이 아닌 값은 1가 됩니다. 인증을 비활성화하면 연결 없이는 서버에서 이동할 수 없습니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-3-스크립트의-한-섹션에-적용---스크립트-클래스"></a>
#### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveExitOnDisconnect();
        UO.moveExitOnDisconnect(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveExitOnDisconnect(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveexitondisconnect-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-moveexitondisconnect-uomoveexitondisconnect--uomoveexitondisconnect"></a>
#### `UO.moveExitOnDisconnect()` — `UO.moveExitOnDisconnect()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-019826e0e763b75a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<a name="uo-moveexitondisconnect-uomoveexitondisconnectvalue--uomoveexitondisconnectany"></a>
#### `UO.moveExitOnDisconnect(value)` — `UO.moveExitOnDisconnect(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-019826e0e763b75a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveexitondisconnect": if (arguments.Length > 0) state.MoveExitOnDisconnect = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveExitOnDisconnect);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveheuristicmult"></a>
## UO.moveHeuristicMult

[Українська](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

<a name="uo-moveheuristicmult-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? value);
```

패스파인더 경험적 승수(%)입니다.

<a name="uo-moveheuristicmult-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 정수 >=0는 보존됩니다. 적어도 1를 검색하기 전에. 100 값은 일반적인 추정치에 해당합니다. >100는 최소 비용 보장 없이 더 빠른 검색을 선호할 수 있습니다. Optimized=false인 경우 1가 사용됩니다.

<a name="uo-moveheuristicmult-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="uo-moveheuristicmult-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-moveheuristicmult-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-moveheuristicmult-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveheuristicmult-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveheuristicmult-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=100. 정수 >=0는 보존됩니다. 적어도 1를 검색하기 전에. 100 값은 일반적인 추정치에 해당합니다. >100는 최소 비용 보장 없이 더 빠른 검색을 선호할 수 있습니다. Optimized=false인 경우 1가 사용됩니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveheuristicmult-3-스크립트의-한-섹션에-적용---스크립트-클래스"></a>
#### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveHeuristicMult();
        UO.moveHeuristicMult(100);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveHeuristicMult(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveheuristicmult-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-moveheuristicmult-uomoveheuristicmult--uomoveheuristicmult"></a>
#### `UO.moveHeuristicMult()` — `UO.moveHeuristicMult()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<a name="uo-moveheuristicmult-uomoveheuristicmultvalue--uomoveheuristicmultany"></a>
#### `UO.moveHeuristicMult(value)` — `UO.moveHeuristicMult(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9c7bfc3f94bf2071).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uo-moveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [English](EN-UO-Topic-movement-Part-2#uo-moveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

<a name="uo-moveopendoor-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? value);
```

이동 방향으로 문을 열려고 시도합니다.

<a name="uo-moveopendoor-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 0가 꺼지고 0이 아닌 값은 1가 됩니다. NewMoveXY/MoveXYZ의 명시적인 openDoors는 호출 기간 동안 이 플래그를 대체합니다.

<a name="uo-moveopendoor-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="uo-moveopendoor-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 기본값은 0입니다. 1에서 도어 셀은 A* 동안 통과 가능한 것으로 간주됩니다. 특정 인접한 문을 열려고 하는 시도는 계단 이전에 이루어집니다. 알려진 문 객체가 없으면 OpenDoor 쿼리가 사용됩니다.
- 이 플래그는 문 자체를 닫지 않습니다. 캐릭터가 연 문을 닫는 것은 별도의 클라이언트 설정입니다. 문이 잠기거나 서버가 금지되면 경로가 방해를 받을 수 있습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-moveopendoor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-moveopendoor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveopendoor-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveopendoor-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=1. 0가 꺼지고 0이 아닌 값은 1가 됩니다. NewMoveXY/MoveXYZ의 명시적인 openDoors는 통화 기간 동안 이 플래그를 대체합니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveopendoor-3-스크립트의-한-섹션에-적용---스크립트-클래스"></a>
#### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveopendoor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-moveopendoor-uomoveopendoor--uomoveopendoor"></a>
#### `UO.moveOpenDoor()` — `UO.moveOpenDoor()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<a name="uo-moveopendoor-uomoveopendoorvalue--uomoveopendoorany"></a>
#### `UO.moveOpenDoor(value)` — `UO.moveOpenDoor(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-02921e12b30a84e0).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uo-movethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

<a name="uo-movethroughcorner-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? value);
```

한쪽 셀이 차단된 셀 사이의 대각선 해상도입니다.

<a name="uo-movethroughcorner-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 0 금지, 0이 아닌 값은 1가 됩니다. 양쪽 사각형이 막히면 moveBetweenTwoCorners가 적용됩니다.

<a name="uo-movethroughcorner-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="uo-movethroughcorner-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-movethroughcorner-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-movethroughcorner-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughcorner-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughcorner-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=0. 0 금지, 0이 아닌 값은 1가 됩니다. 양쪽 사각형이 막히면 moveBetweenTwoCorners가 적용됩니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughcorner-3-스크립트의-한-섹션에-적용---스크립트-클래스"></a>
#### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveThroughCorner();
        UO.moveThroughCorner(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughCorner(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movethroughcorner-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-movethroughcorner-uomovethroughcorner--uomovethroughcorner"></a>
#### `UO.moveThroughCorner()` — `UO.moveThroughCorner()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-178059224763d02d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<a name="uo-movethroughcorner-uomovethroughcornervalue--uomovethroughcornerany"></a>
#### `UO.moveThroughCorner(value)` — `UO.moveThroughCorner(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-178059224763d02d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uo-movethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

<a name="uo-movethroughnpc-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? value);
```

문자 통과 시도를 허용합니다.

<a name="uo-movethroughnpc-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 정수 >=0, 음수는 0가 됩니다. 긍정적인 경우 시도가 허용됩니다. 명시적인 avoidMobiles는 단일 호출에 대한 역방향 제약 조건을 지정합니다.

<a name="uo-movethroughnpc-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="uo-movethroughnpc-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 기본값은 1000입니다. 0 값은 로드된 캐릭터를 장애물로 저장합니다. >0 값은 통과 시도를 허용합니다. 이는 지구력 임계값이 아닙니다. 1 및 1000 값에는 동일한 체제가 포함됩니다. 서버 접근 금지 조치는 여전히 유효합니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-movethroughnpc-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-movethroughnpc-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughnpc-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughnpc-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=0. 정수 >=0, 음수는 0가 됩니다. 긍정적인 경우 시도가 허용됩니다. 명시적인 avoidMobiles는 단일 호출에 대한 역방향 제약 조건을 지정합니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughnpc-3-스크립트의-한-섹션에-적용---스크립트-클래스"></a>
#### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movethroughnpc-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-movethroughnpc-uomovethroughnpc--uomovethroughnpc"></a>
#### `UO.moveThroughNPC()` — `UO.moveThroughNPC()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f9b0c8595e148d08).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<a name="uo-movethroughnpc-uomovethroughnpcvalue--uomovethroughnpcany"></a>
#### `UO.moveThroughNPC(value)` — `UO.moveThroughNPC(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f9b0c8595e148d08).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uo-moveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveturncost) · [English](EN-UO-Topic-movement-Part-2#uo-moveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveturncost) · [Français](FR-UO-Topic-movement-Part-2#uo-moveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveturncost) · [Español](ES-UO-Topic-movement-Part-2#uo-moveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveturncost)

<a name="uo-moveturncost-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? value);
```

경로를 찾을 때 방향을 바꾸는 데 추가 비용이 듭니다.

<a name="uo-moveturncost-매개변수"></a>
### 매개변수

- `value` — 선택적인 새 값입니다. 정수 >=0, 음수는 0가 됩니다. 이것은 밀리초가 아닌 경로의 가중치입니다. 직선 단계의 비용은 10, 대각선 단계의 비용은 14이며 이는 턴당 추가입니다.

<a name="uo-moveturncost-반환값"></a>
### 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

<a name="uo-moveturncost-동작"></a>
### 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-moveturncost-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-moveturncost-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveturncost-1-읽기-설정---직접-스크립트"></a>
#### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveturncost-2-명시적-값-설정---스크립트-기능"></a>
#### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=14. 정수 >=0, 음수는 0가 됩니다. 이것은 밀리초가 아닌 경로의 가중치입니다. 직선 단계의 비용은 10, 대각선 단계의 비용은 14이며 이는 턴당 추가입니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveturncost-3-스크립트의-한-섹션에-적용---스크립트-클래스"></a>
#### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveturncost-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-moveturncost-uomoveturncost--uomoveturncost"></a>
#### `UO.moveTurnCost()` — `UO.moveTurnCost()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-0e870fcf2f8238aa).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<a name="uo-moveturncost-uomoveturncostvalue--uomoveturncostany"></a>
#### `UO.moveTurnCost(value)` — `UO.moveTurnCost(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-0e870fcf2f8238aa).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
