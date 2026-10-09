# UO.Step

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.

## 정확한 구문

```text
UO.Step(Direction:Any, Running:Any) -> Any
```

## 매개변수

- `Direction` — 방향 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. 구현에서는 비트 단위 &7;를 적용합니다. 명확성을 위해 0..7를 사용하세요.
- `Running` — TRUE/1 - 실행 요청, FALSE/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.

## 반환값

Integer: 7 - 단계가 확인되거나 회전만 수행됩니다. 5 - 서버가 단계를 거부했습니다. 4 — 확인 시간이 초과되었습니다(최대 10000 ms). 3 - 클라이언트에 의해 차단된 단계입니다. 2 - 대기열이 가득 찼습니다. 0 - 일반적인 고장, 종료 또는 내구성 부족. 이는 true/false가 아닙니다. 예를 들어 0이 아닌 코드 5는 실패를 의미합니다.

## 동작

- 한 팀은 먼저 캐릭터를 회전할 수 있습니다. 이것이 반드시 다음 사각형으로 이동한다는 의미는 아닙니다.
- moveCheckStamina, moveExitOnDisconnect 및 moveOpenDoor가 고려됩니다. 서버 금지와 로컬 금지는 다릅니다.
- 결과 및 WAIT를 분석하지 않고 루프에서 명령을 반복하지 마십시오. 모션 큐와 서버 속도가 제한됩니다.
- QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.

등록된 양식:
```text
UO.Step(Direction:Any, Running:Any) -> Any
```

한 팀은 먼저 캐릭터를 회전할 수 있습니다. 이것이 반드시 다음 사각형으로 이동한다는 의미는 아닙니다.

테스트된 조각 C#:
```csharp
case "step":
                    if (state.MoveExitOnDisconnect != 0 && bridge.IsOnline() == 0)
                        return new InjectionValue(0);
                    if (state.MoveCheckStamina > 0 && bridge.Stamina < state.MoveCheckStamina)
                        return new InjectionValue(0);
                    if (state.MoveOpenDoor != 0)
                        bridge.OpenDoor();
                    return new InjectionValue(bridge.Step(Arg(0) & 7, Arg(1) != 0));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. IsOnline

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

moveCheckStamina, moveExitOnDisconnect 및 moveOpenDoor가 고려됩니다. 서버 금지와 로컬 금지는 다릅니다.

테스트된 조각 C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `IsOnline`.

#### 3. OpenDoor

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

결과 및 WAIT를 분석하지 않고 루프에서 명령을 반복하지 마십시오. 모션 큐와 서버 속도가 제한됩니다.

테스트된 조각 C#:
```csharp
public void OpenDoor() => Invoke(GameActions.OpenDoor);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `OpenDoor`.

#### 4. Step

QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

```text
0 / 2 / 3 / 4 / 5 / 7
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Step`.

#### 5. QueueStep

QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `QueueStep`.

Integer: 7 - 단계가 확인되거나 회전만 수행됩니다. 5 - 서버가 단계를 거부했습니다. 4 — 확인 시간이 초과되었습니다(최대 10000 ms). 3 - 클라이언트에 의해 차단된 단계입니다. 2 - 대기열이 가득 찼습니다. 0 - 일반적인 고장, 종료 또는 내구성 부족. 이는 true/false가 아닙니다. 예를 들어 0이 아닌 코드 5는 실패를 의미합니다.


## 예제

### 동쪽으로 스텝

```vb
# 동쪽으로 스텝
#
# 단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.
#
# Integer: 7 - 단계가 확인되거나 회전만 수행됩니다. 5 - 서버가 단계를 거부했습니다. 4 —
# 확인 시간이 초과되었습니다(최대 10000 ms). 3 - 클라이언트에 의해 차단된 단계입니다. 2-큐
# 과밀; 0 - 일반적인 고장, 종료 또는 내구성 부족. 이것은 true/false가 아닙니다.
# 예를 들어, 0이 아닌 코드 5는 실패를 의미합니다.

SUB Main()
    # Direction=2 - E, Running=FALSE - 단계.
    # 정확한 코드 7가 확인됩니다. 움직임을 확인하려면 X/Y 전후를 비교하십시오.

    VAR result = UO.Step(2, FALSE)
    IF result == 7 THEN
        UO.Print('Step accepted or turn completed')
    ELSE
        UO.Print('Movement status: ' + STR(result))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Direction=2 - E, Running=FALSE - 단계.
- 정확한 코드 7가 확인됩니다. 움직임을 확인하려면 X/Y 전후를 비교하십시오.

### 회전과 번역 구별

```vb
# 회전과 번역 구별
#
# 단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.
#
# Integer: 7 - 단계가 확인되거나 회전만 수행됩니다. 5 - 서버가 단계를 거부했습니다. 4 —
# 확인 시간이 초과되었습니다(최대 10000 ms). 3 - 클라이언트에 의해 차단된 단계입니다. 2-큐
# 과밀; 0 - 일반적인 고장, 종료 또는 내구성 부족. 이것은 true/false가 아닙니다.
# 예를 들어, 0이 아닌 코드 5는 실패를 의미합니다.

SUB Main()
    # Direction=0 - N. 통화 전후에 좌표를 읽습니다.
    # 회전이나 실패시 일정한 위치가 가능하므로 result가 별도로 필요합니다.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR result = UO.Step(0, FALSE)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Position unchanged; status=' + STR(result))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Direction=0 - N. 통화 전후에 좌표를 읽습니다.
- 회전이나 실패시 일정한 위치가 가능하므로 result가 별도로 필요합니다.

### 실행 시 서버 장애 처리

```vb
# 실행 시 서버 장애 처리
#
# 단일 단계/회전을 요청하고 단계가 전송된 경우 서버 확인을 기다립니다.
#
# Integer: 7 - 단계가 확인되거나 회전만 수행됩니다. 5 - 서버가 단계를 거부했습니다. 4 —
# 확인 시간이 초과되었습니다(최대 10000 ms). 3 - 클라이언트에 의해 차단된 단계입니다. 2-큐
# 과밀; 0 - 일반적인 고장, 종료 또는 내구성 부족. 이것은 true/false가 아닙니다.
# 예를 들어, 0이 아닌 코드 5는 실패를 의미합니다.

SUB Main()
    # Direction=4 — S, Running=TRUE.
    # 코드 5 - 서버 오류. WAIT=250 ms는 스크립트 일시 중지를 지정하고 다음이 보장되지 않습니다.
    # 그 시도는 성공할 것이다.

    VAR result = UO.Step(4, TRUE)
    IF result == 5 THEN
        UO.Print('Server denied the step')
        WAIT(250)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Direction=4 — S, Running=TRUE.
- 코드 5 - 서버 오류. WAIT=250 ms는 스크립트를 일시 중지하고 다음 시도의 성공을 보장하지 않습니다.

## 표준 이동 속도

한 걸음의 최소 간격: 도보는 걷기 400ms, 달리기 200ms이며, 탑승 상태는 걷기 200ms, 달리기 100ms입니다.

이는 클라이언트의 표준 제한이며 자동으로 감지한 서버 설정이 아닙니다. 서버의 속도 모드와 비행은 별도로 처리합니다. 스크립트 타이머는 이동을 늦출 수 있지만 이 제한보다 짧게 설정할 수 없습니다.

걸음, 경로, Follow, 마우스/키보드, 지도는 캐릭터의 이동 대기열을 공유합니다. 경로 변경, 방향 전환, 서버 위치 보정은 걸음 요청 후 남은 대기 시간을 지우지 않습니다. 프레임 지연 후 빠른 연속 전송으로 따라잡지 않습니다. 응답 대기, 장애물, 불안정한 연결 때문에 이동이 느려질 수 있습니다.

---

[ru](API-UO-Step) · [en](API-UO-Step-en) · [uk](API-UO-Step-uk) · [de](API-UO-Step-de) · [fr](API-UO-Step-fr) · [it](API-UO-Step-it) · [es](API-UO-Step-es) · [zh-tw](API-UO-Step-zh-tw) · [ja](API-UO-Step-ja) · [ko](API-UO-Step-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
