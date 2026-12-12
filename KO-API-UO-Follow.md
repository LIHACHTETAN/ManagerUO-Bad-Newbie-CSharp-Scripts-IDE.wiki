# UO.Follow

[내부 함수의 역할과 소스 코드](KO-Runtime-Movement-Internals#follow-request)

Follow는 UO.LimitMove, moveCheckStamina, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost, moveExitOnDisconnect, moveBetweenTwoCorners와 SetBadLocation/SetBadObject 스냅샷을 적용합니다. 캐릭터 접근 거리에도 0을 지정할 수 있으며 UO.LimitMove 목적지 거리와 별개입니다.

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-c-시그니처"></a>
## C# 시그니처

```csharp
int UO.Follow();
int UO.Follow(object? target);
int UO.Follow(object? target, object? distance);
int UO.Follow(object? target, object? distance, object? running);
int UO.Follow(object? target, object? distance, object? running, object? stopConditions);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running);
int UO.Follow(object? x, object? y, object? z, object? distance, object? running, object? stopConditions);
```

로드된 캐릭터/NPC의 배경 추적 또는 X, Y, Z 지점으로의 이동을 활성화합니다. 이동 중에 클라이언트는 전송된 중지 조건을 확인합니다. 호출 직후 스크립트가 계속 실행됩니다.

<a name="uo-follow-매개변수"></a>
## 매개변수

- `target` — 문자 일련/NPC: int, 16진수/10진수 문자열, lasttarget 또는 이전에 AddObject를 통해 저장된 이름. graphic/type 또는 좌표가 아닙니다. 자신이나 사물을 따라갈 수 없습니다. 0 팔로우를 중지합니다. 인수가 없으면 Follow()도 이를 중지합니다. 광경은 나타나지 않습니다.
- `distance` — 셀 내 X/Y에 대한 허용오차: 최대 |dx| 그리고 |dy|. 문자 int 0..18의 경우 기본값은 1입니다. [UO.FollowAccuracyZ](KO-API-UO-FollowAccuracyZ)에서 Z 허용값을 설정하며 기본값은 16입니다. int 0..18 지점의 경우 인수가 필요합니다. 0에는 정확한 X/Y가 필요하며, 2에서는 두 셀 내에서 중지할 수 있습니다. Z는 정확히 일치해야 합니다. 잘못된 값은 이전 동작을 대체하지 않습니다.
- `running` - bool 호환 값: true/1 - 달리기, false/0 - 걷기; 기본값은 true입니다. 서버 속도 제한, 체력, 마비 및 장애물이 남아 있습니다. 플래그는 서버 단계의 속도를 높이지 않습니다.
- `stopConditions` — 중지 조건의 선택적 배열: 문자에 대한 네 번째 인수, 좌표에 대한 여섯 번째 인수입니다. 각 요소는 정확히 3개의 값[필드, 비교, 임계값]의 배열입니다. 필드와 비교는 문자열이고 임계값은 int/double입니다. 플래그의 경우 true/false (1/0)가 적합합니다. ANY 조건이 트리거되면 Follow(OR)이 종료됩니다. 빈 배열은 조건을 추가하지 않습니다. 요소 수는 고정된 3/5/10 항목으로 제한되지 않고 메모리에 의해 제한됩니다. 큰 목록은 덩어리로 검사됩니다. 허용되는 필드와 단위는 다음과 같습니다. 이전 Follow이 대체되기 전에 알 수 없는 필드, 연산자 또는 잘못된 배열 형식으로 인해 오류가 발생합니다.
- `x` - 5/6 인수가 있는 양식만 해당: 현재 지도, 0..65535 및 로드된 지도 경계 내부의 정수 세계 좌표입니다. 이는 창/검프 좌표나 serial가 아닙니다. 다른 카드로의 이체는 불가능합니다.
- `y` - 5/6 인수가 있는 양식만 해당: 현재 지도, 0..65535 및 로드된 지도 경계 내부의 정수 세계 좌표입니다. 이는 창/검프 좌표나 serial가 아닙니다. 다른 카드로의 이체는 불가능합니다.
- `z` — `z`에 `"all"`을 전달하면 경로 탐색이 X와 Y에서 지정한 거리 안에 있는 도달 가능한 높이를 선택합니다. 특정 높이를 지정하려면 숫자 Z를 사용하세요. `height` 허용 범위는 숫자 Z에만 적용됩니다.

<a name="uo-follow-반환값"></a>
## 반환값

int 1 (true) — 클라이언트가 다음 모드를 승인했거나 중지 요청이 완료되었습니다. int 0 (false) - 적합한 캐릭터가 로드되지 않았거나, 플레이어를 사용할 수 없거나 죽었거나, 대상이 보이지 않거나, 거리가 정확하지 않거나, 클라이언트가 팀을 지원하지 않습니다. 이는 도착 결과도 아니고 serial도 아니고 걸음 수도 아닙니다. C#에서는 if (결과 != 0) 또는 if (결과 == 1)를 사용합니다. 결과는 bool이 아닌 int 유형입니다. 유형 오류/알 수 없는 개체 이름으로 인해 스크립트 오류가 발생할 수 있습니다. 좌표의 경우 0는 유효하지 않은 X/Y/Z 또는 공차를 의미합니다. 1은 백그라운드 작업만 수락함을 의미합니다. 도착 여부와 향후 입주 여부는 아직 확인되지 않았습니다.

<a name="uo-follow-동작"></a>
## 동작

- 클라이언트당 정확히 하나의 모드 Follow(문자 또는 좌표). 호출이 성공하면 대상과 매개변수가 다시 대체됩니다. 실패한 도전은 이전 목표를 취소하지 않습니다. 캐릭터를 팔로우하려면 해당 캐릭터가 ClientViewRange 내에 로드된 모바일 목록에 이미 있어야 합니다. 좌표 지점이 뷰보다 더 멀 수도 있습니다.
- 캐릭터 근처의 거리에 도달하면 걷기가 중지되지만 모드는 켜진 상태로 유지되며 대상이 멀어지면 이동을 다시 시작합니다. 좌표점 근처에서 공차 X/Y 및 정확한 공차 Z가 충족되면 작업이 완전히 완료됩니다. 이 명령은 시작 시 경로의 보장된 연결 가능성을 보고하지 않습니다.
- `UO.Follow()` 또는 `UO.Follow(0)`을 한 번 호출하면 현재 작업이 중지됩니다. 경로를 시작할 때 장애물 정보를 수집합니다. 이미 서버로 전송된 이동 단계는 완료될 수 있습니다.
- Follow(), Follow(0), MoverStop(), 수동 마우스/화살표 이동, 새 스크립트 경로 또는 표준 클라이언트 팔로우를 사용하면 이 모드가 중지됩니다. TerminateAll/Terminate("all") 도 중지합니다. 아직 실행 중인 소유자 스크립트를 취소하면 중지됩니다 Follow.
- 지도나 캐릭터가 바뀌거나 플레이어가 사망하면 두 모드가 종료됩니다. 연결이 끊기면 스크립트가 시작한 `Follow`는 일시 중단됩니다. 같은 지도에 살아 있는 같은 캐릭터로 접속하고, 스크립트가 계속 실행되며 해당 작업이 이동 제어권을 유지하면 재개할 수 있습니다. 다시 로그인한 후 아직 로드되지 않은 대상을 ID로 약 250ms마다 최대 5초 동안 확인합니다. 대상이 로드되면 시야 범위 안에 있어야 합니다. 접속 중에 대상이 사라지면 `Follow`를 다시 호출합니다.
- 시작한 스크립트가 정상 종료되거나 취소되면 해당 `Follow`가 중지됩니다. IDE를 닫거나 스크립트를 일시 중지해도 이동이 계속될 수 있습니다. 일시 중지 전에 이동을 멈추려면 `UO.Follow(0)`을 호출합니다.
- Pathfinder는 게임 스트림의 경로를 청크로 계산합니다. 불완전한 검색은 다시 시작되지 않습니다. mobile의 경우 일반 경로 업데이트는 500 ms로 제한됩니다. 접근하지 않고 경로가 실패하거나 종료된 후 처음 세 번의 재시도 지연은 1000ms이고 그 다음은 2000, 4000이며 최대 5000ms입니다. X/Y/Z 플레이어 또는 대상이 변경되면 바운스 카운터가 재설정됩니다. 목표를 변경하면 대기 시간을 최대 500 ms까지 줄일 수 있습니다. 사용 가능한 mobile 대상의 반복 횟수에는 일반적인 제한이 없습니다. 모드는 이동하지 않고도 활성 상태를 유지할 수 있으므로 경과되도록 설정하거나 명시적으로 중지하도록 설정하세요. 경로가 완전히 실패하면 좌표 작업이 종료됩니다.
- 거리/시간 필드: 거리 — 대상까지의 현재 거리(셀) max(abs(dx),abs(dy)); 높이 — 세계 단위의 절대 차이 Z; 경과됨 - Follow이 승인된 이후 밀리초입니다. 거리 > 12는 12 셀보다 더 멀리 이동하면 정지하고, 경과된 시간은 >= 30000 - 30초 후입니다. 반복적으로 성공하면 Follow 카운트다운이 다시 시작됩니다.
- 캐릭터 상태: self.hp / self.mana / self.stam - 현재 값; self.hppercent / self.manapercent / self.stampercent - 해당 최대값의 백분율 0..100입니다. 알 수 없는 최대값(<=0)은 알 수 없는 값을 의미합니다. 즉, 가상의 0을 수신하는 대신 이 특성에 대한 조건이 트리거되지 않습니다.
- 캐릭터의 논리 필드: self.poisoned(중독됨), self.paralyzed(마비됨), self.hidden(숨김). 값 ​1/0. 조건 배열 Follow에서 연산자 "="와 값 true가 있는 "self.paralyzed" 필드에 대한 규칙은 마비되면 따라가기를 중지합니다. 이는 C# 변수 self가 아닌 규칙 필드의 문자열 이름입니다.
- 대상 필드: target.dead - 데드 mobile, target.hidden - 숨김, target.visible - 클라이언트에 표시(CheckLOS 아님), target.hp / target.hppercent - 로드됨 HP/percent. HP max를 알 수 없으면 HP 조건이 실패합니다. 서버에서는 다른 캐릭터의 상대적인 스케일 HP을 전송할 수 있으므로 hppercent가 더 편리합니다.
- 추가 대상 필드: target.notoriety - 상태 0..7 (0 알 수 없음, 1 무죄, 2 동맹, 3 회색, 4 범죄, 5 적, 6 살인자, 7 무적); target.body — 몸체의 숫자 graphic. type 옷이 아닙니다. 예를 들어 target.notoriety != 2 동맹 상태가 손실되면 추적을 중지합니다.
- 호출 시 숫자 임계값을 포함하여 조건의 복사본이 캡처됩니다. 소스 배열/변수를 변경해도 모드는 업데이트되지 않습니다. 새 어레이로 Follow를 반복합니다. 취소된 모드는 조건이 더 이상 충족되지 않으면 자동으로 재개되지 않습니다.
- 이동하는 동안과 캐릭터가 이미 대상 근처에 서 있을 때 조건을 확인합니다. 최대 64 요소의 일반 목록은 하나의 게임 프레임에서 확인되며, 다음 확인은 250 ms 이후보다 빠르지 않습니다. 더 큰 목록 - 프레임당 64 요소, 그 다음 일시 정지 250 ms. 경과된 필드는 확인/프레임 기간 동안 임계값보다 늦게 중지될 수 있습니다. 이는 정확한 타이머가 아닙니다.
- 전체 목록의 첫 번째 확인이 완료될 때까지 새로운 경로가 시작되지 않습니다. 조건이 이미 충족된 경우 Follow는 수락된 요청에 대해 1를 반환하고 첫 번째 단계 없이 업데이트를 중지합니다. 이전 이동의 단계 패킷이 이미 전송되었을 수 있습니다.
- 새로운 조건은 필수 중지 이유를 비활성화하지 않습니다: 대상/플레이어/지도 손실, 플레이어 사망, 소유자 취소, Terminate 전체 및 수동/기타 이동. 스크립트 코드는 게임 스레드에서 실행되지 않습니다. 나열된 로컬 값만 확인됩니다.
- 좌표 형태: ​​Follow(x,y,z,distance,running) 및 Follow(x,y,z,distance,running,stopConditions). 처음 5개의 인수가 필요합니다. Follow(x,y,z)는 좌표에 대한 약칭 표기법이 아닙니다. 세 가지 인수는 여전히 목표, 거리, 달리기를 의미합니다.
- 좌표 모드에서 조건의 거리는 X/Y를 따라 해당 지점까지 남은 거리를 의미하고, 높이는 해당 Z와의 절대 차이입니다. 시간이 지나면 모든 self.*가 평소대로 작동합니다. target.* 필드가 유효하지 않습니다. 포인트에 HP, 본문 또는 상태가 없습니다. 이를 전달하려고 하면 이전 모드가 대체될 때까지 스크립트 오류가 발생합니다.
- 조건은 첫 번째 경로 이전, 계산 중, 캐릭터가 이동하는 동안 확인됩니다. 조건을 트리거하면 작업이 제거되고 해당 작업에 속한 경로가 취소됩니다. 큰 목록의 빈도와 처리는 문자를 따르는 것과 동일합니다. 이미 서버로 전송된 단계가 완료될 수 있습니다.
- 좌표 작업은 해당 지점에 도달하거나 검색 및 이동이 해당 지점에 도달하지 못한 채 실패/종료되면 종료됩니다. 도달할 수 없는 지점에 대한 무한 재시도는 트리거되지 않습니다. 장애물에 대한 Pathfinder의 일반적인 내부 재계산은 유지됩니다. 완료되면 해당 위치를 떠나도 작업이 재개되지 않습니다.
- Pathfinder가 이미 마지막 단계를 보내고 경로를 완료했지만 해당 단계가 아직 실행 중/확인 대기 중인 경우 작업은 계속해서 조건을 확인합니다. 전송된 단계의 대기열 자체는 지워지지 않습니다. 이는 일반적인 서버 이동 및 확인 메커니즘을 통해 처리되어야 합니다.
- 목록은 DO ... 루프 끝 또는 FOR에서 List.Add를 통해 조합한 다음 적절한 형식의 마지막 인수로 checks.ToArray()에 한 번 전달할 수 있습니다. 반복할 때마다 Follow를 다시 호출할 필요가 없습니다. 이렇게 하면 모드가 대체되고 경과된 시간이 재설정됩니다. 행 수는 소수로 제한되지 않지만 지원되는 필드 집합은 위에 나열된 필드로 제한됩니다.
- 변경하지 않고 2000ms 후에 X/Y/Z 플레이어 mobile-Follow는 정지 대상에 대한 경로를 다시 요청할 수 있습니다. 검사는 다음 마감일이 발생할 때, 검색 외부에서, Player.Steps 및 Walker 큐가 해제된 후, 다음 단계가 허용될 때만 수행됩니다. 느린 속도로 이동하고 확인을 기다리는 데에는 비용이 들지 않습니다. 전송된 단계는 삭제되지 않습니다. 좌표 Follow는 외부 무한 반복을 시작하지 않습니다. 경로 복원은 제한된 Pathfinder에 의해 처리됩니다.
- 캐릭터나 X/Y/Z 좌표로 가는 경로에 남은 걸음이 있고 목적지에 아직 도착하지 않았다면, 클라이언트는 다음 걸음을 전송할 수 있는 시간을 잽니다. 이 상태가 2초 동안 이어지는데도 전송 대기열에 들어간 걸음이 없으면 현재 위치에서 같은 목적지까지 경로를 다시 계산합니다. 이동 간격상 다음 걸음을 보낼 수 있고 일시 정지, 재동기화, 경로 탐색, 응답을 기다리는 이동 요청, 걸음 애니메이션이 없을 때만 시간이 흐릅니다. 서버가 걸음을 거부하면 클라이언트는 이를 별도로 처리합니다.
- 일반 Pathfinder는 해당 활성 요청의 거부된 이동에만 2000 ms 동안 방향 전환 X/Y/Z에 대한 최대 8 임시 금지를 저장합니다. 회전, 알 수 없는 시퀀스, 재동기화 및 이전/외부 요청은 이러한 금지를 생성하지 않습니다. 새로운 외부 요청 및 지도/플레이어 컨텍스트 손실로 인해 해당 컨텍스트가 지워집니다. 로드된 형상 검색은 전환을 우회하려고 시도합니다. 서버의 모든 장애물을 아는 것은 아닙니다. 플레이어의 X/Y/Z를 변경하지 않고 최소 40 ms의 일시 중지를 통해 최대 8 내부 재계산이 허용됩니다. 완전한 경로가 없거나 이 예산이 소진되었습니다. 경로가 종료됩니다. 그런 다음 제출된 단계를 처리한 후 조정 작업이 완료됩니다. mobile~Follow는 지연 시간에 따라 다시 시도할 수 있습니다.
- 컨트롤러는 AutoWalking 사실이 아닌 자체 모션 요청 수를 비교합니다. 경로의 자연스러운 끝은 외부 명령으로 간주되지 않습니다. StopOwnedPath은 저장된 번호를 StopAutoWalkIfRequestGeneration로 전송합니다. 새로운 외부 요청은 기존 Follow를 종료합니다. 이를 중지해도 다른 사람의 새 경로가 취소되지는 않습니다.

<a name="uo-follow-독립-실행-c-스크립트"></a>
## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-follow-간단한-예제"></a>
### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-마지막-대상-이후-실행---직접-스크립트"></a>
### 1. 마지막 대상 이후 실행 - 직접 스크립트

**매개변수와 실행 흐름:**

- 리더 — 마지막 타겟의 serial. 장치는 도착이 아닌 정권 수락을 확인합니다. 메서드가 끝나면 대상이 중지/손실될 때까지 모드가 계속 작동합니다.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-세-칸만큼-걸어간-후-정지---스크립트-기능"></a>
### 2. 세 칸만큼 걸어간 후 정지 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait는 밀리초 단위로 측정됩니다. Follow(0)는 일반 팔로우 모드를 끕니다. 이후의 대상 이동으로 인해 더 이상 이동이 발생하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-이동-시간을-제한하고-끄도록-보장---시나리오-수업"></a>
### 3. 이동 시간을 제한하고 끄도록 보장 - 시나리오 수업

**매개변수와 실행 흐름:**

- 거리=2, 달리기=true; 500 ms에 대한 최대 20 기대치입니다. Exists는 객체의 존재를 확인하지만 경로의 도달 가능성은 확인하지 않습니다. `finally` 정상적인 종료/오류 중에 모드를 중지합니다. 긴급 소유자 취소는 클라이언트가 추가로 처리합니다.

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
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-거리-hp-또는-시간에-따라-중지---직접-스크립트"></a>
### 4. 거리, HP 또는 시간에 따라 중지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 어떤 조건에서든 중지: 대상이 12 셀보다 멀거나 HP가 40% 또는 30초를 넘지 않았습니다. 이것은 AND이 아닙니다. StopWhen는 전체가 제공되며, 포함에 포함될 수 있습니다. 하나는 도착이 아니라 수락을 의미합니다.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-미리-정의된-크기-없이-목록을-통해-조건-추가---스크립트-기능"></a>
### 5. 미리 정의된 크기 없이 목록을 통해 조건 추가 - 스크립트 기능

**매개변수와 실행 흐름:**

- 대상이 사라지거나 사망하거나 더 이상 아군이 아니거나, 지구력이 5 이상 남지 않거나, Z 차이가 16를 초과한 경우 중지합니다. false는 걷는다는 뜻입니다. ToArray는 조건 줄 목록을 전달합니다. 크기는 미리 지정되지 않습니다. 대상이 더 이상 아군이 아닌 경우 이동이 시작되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-접근할-때까지-따라갔다가-모드를-완전히-끄세요---시나리오-수업"></a>
### 6. 접근할 때까지 따라갔다가 모드를 완전히 끄세요 - 시나리오 수업

**매개변수와 실행 흐름:**

- 유지거리 1, 정지상태 <=3; 250ms마다 확인하면 성과가 지연되는 것을 확인할 수 있습니다. 15000 ms 시간 제한은 추적을 무기한으로 허용하지 않습니다. Follow를 반환하면 여전히 수락을 의미하며 세 칸에 도달하지 않습니다.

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
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-do에서-조건-수집--주기-끝-상태-5-또는-6에서-중지---직접-스크립트"></a>
### 7. DO에서 조건 수집 ... 주기 끝: 상태 5 또는 6에서 중지 - 직접 스크립트

**매개변수와 실행 흐름:**

- while은 각 상태 요소에 대해 별도의 조건을 수집합니다. 5 OR 6 상태에서 중지하고 HP <=40% OR 30000ms 후에 소유합니다. 빈 상태는 루프를 건너뛰지만 다음 두 조건은 그대로 유지됩니다. 최대 Follow까지 새 줄을 추가하세요. 이후에 List를 변경해도 이미 설치된 복사본은 변경되지 않습니다. 배경 조사를 위해 루프 본문을 반복할 필요가 없습니다.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-루프-until-끝에서-자체-표현식-및-finally에서-필수-중지---스크립트-기능"></a>
### 8. 루프 UNTIL 끝에서 자체 표현식 및 finally에서 필수 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- StopEscort(리더, startedAt)는 bool 호환 1/0을 반환합니다. 12 셀을 초과하는 대상 또는 자신의 HP <=30 또는 30초가 지났습니다. 추가 || (다른_조건); 두 가지 검사를 필수로 조합하려면 (conditionA && ConditionB)를 사용하세요. 알 수 없음 HP는 0로 읽을 수 있습니다. 그러면 예제가 시작을 거부합니다. 스크립트가 실행되는 동안 대략 250 ms마다 표현식을 확인합니다. 스크립트를 일시 중지하면 이러한 검사가 일시 중지됩니다. 마지막으로 정상적인 종료/오류 시 중지를 전달합니다. 소유자 취소는 클라이언트에 의해 추가로 추적됩니다. 대상이 사라지고 클라이언트가 이미 Follow 중지된 경우 이 루프는 시간 초과 확인 이전에 자체적으로 종료됩니다. 메서드가 끝난 후에 작업하려면 이전 예제와 같이 네 번째 인수를 사용합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-정확한-x-y-z까지-실행---시나리오-클래스"></a>
### 9. 정확한 X, Y, Z까지 실행 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 5개의 인수: X=1445, Y=1690, Z=0, 공차 X/Y=0, 실행. 반품 1는 이미 도착이 완료된 것이 아니라 수락을 의미합니다. 거기에 도달하면 작업이 완전히 꺼집니다. 수동으로 조기 중지하려면 UO.Follow(0)를 호출하세요.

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
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-hp-마비-또는-시간에-따라-정지되는-지점으로---직접-스크립트"></a>
### 10. HP, 마비 또는 시간에 따라 정지되는 지점으로 - 직접 스크립트

**매개변수와 실행 흐름:**

- HP <=40%, 마비 또는 30초 후에 클라이언트는 현재 경로를 중지합니다. 그렇지 않으면 작업은 (1445,1690)의 두 X/Y 셀 내에서 Z=0에서 종료됩니다. 길찾기 및 이동 중에도 점검이 계속됩니다. 이는 시작 전 일회성 확인이 아닙니다. target.*은 여기에 적용되지 않습니다.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-본론으로-가는데-호위-3셀-전에-끝내는-건-대본의-기능"></a>
### 11. 본론으로 가는데 호위 3셀 전에 끝내는 건 대본의 기능

**매개변수와 실행 흐름:**

- 호출에서 distance=0는 정확한 도착을 지정하지만, 조건 distance<=3는 다음 검사에서 그러한 거리를 발견할 때 작업을 더 일찍 종료합니다. false는 걷기를 의미합니다. Z>16 또는 20000 ms 차이도 작업을 중지합니다. 방향은 통행성을 보장하지 않습니다. 오프셋을 경로 지점으로 바꾸십시오.

<a name="uo-follow-표준-주행-속도"></a>
## 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-follow-명령-구현"></a>
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-follow-uofollow--uofollow"></a>
### `UO.Follow()` — `UO.Follow()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](KO-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget--uofollowany"></a>
### `UO.Follow(target)` — `UO.Follow(Any)`

**매개변수:** `target` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](KO-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance--uofollowanyany"></a>
### `UO.Follow(target, distance)` — `UO.Follow(Any,Any)`

**매개변수:** `target` (Any), `distance` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](KO-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running--uofollowanyanyany"></a>
### `UO.Follow(target, distance, running)` — `UO.Follow(Any,Any,Any)`

**매개변수:** `target` (Any), `distance` (Any), `running` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](KO-Runtime-Helpers-7#helper-7919b7b812b312c4).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(bridge is IApiFollowBridge follow

                        ? follow.Follow(count == 0 ? 0 : GetObject(values[0]),

                            count < 2 ? 1 : NumberConversions.ToInt(values[1]),

                            count < 3 || NumberConversions.ToInt(values[2]) != 0) : 0)
```

<a name="uo-follow-uofollowtarget-distance-running-stopconditions--uofollowanyanyanyany"></a>
### `UO.Follow(target, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any)`

**매개변수:** `target` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](KO-Runtime-Helpers-F#helper-ffb51c852a49da33).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](KO-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(values[0])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                {

                    FollowStopCondition[] conditions = FollowStopCondition.Parse(values[3]);

                    return new InjectionValue(bridge is IApiConditionalFollowBridge follow

                        ? follow.Follow(GetObject(values[0]), NumberConversions.ToInt(values[1]), ToBoolean(values[2]), conditions) : 0);

                }
```

<a name="uo-follow-uofollowx-y-z-distance-running--uofollowanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running)` — `UO.Follow(Any,Any,Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](KO-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](KO-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<a name="uo-follow-uofollowx-y-z-distance-running-stopconditions--uofollowanyanyanyanyanyany"></a>
### `UO.Follow(x, y, z, distance, running, stopConditions)` — `UO.Follow(Any,Any,Any,Any,Any,Any)`

**매개변수:** `x` (Any), `y` (Any), `z` (Any), `distance` (Any), `running` (Any), `stopConditions` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Follow]`](KO-Runtime-Helpers-E#helper-eca321d6e19568f7).
- [`InjectionScript.Runtime.FollowStopCondition.Parse`](KO-Runtime-Helpers-8#helper-80b4cf5425c285da): `FollowStopCondition.Parse(values[5], coordinateGoal: true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](KO-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[4])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        FollowStopCondition[] conditions = count == 6

                            ? FollowStopCondition.Parse(values[5], coordinateGoal: true) : Array.Empty<FollowStopCondition>();

                        return new InjectionValue(bridge is IApiCoordinateFollowBridge follow

                            ? follow.FollowPoint(NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]),

                                NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), ToBoolean(values[4]), conditions) : 0);

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdir"></a>

## 높이 자동 선택

`z`에 `"all"`을 전달하면 경로 탐색이 X와 Y에서 지정한 거리 안에 있는 도달 가능한 높이를 선택합니다. 특정 높이를 지정하려면 숫자 Z를 사용하세요. `height` 허용 범위는 숫자 Z에만 적용됩니다.

```csharp
var accepted = UO.Follow(1430, 1660, "all", 0, true);
```
