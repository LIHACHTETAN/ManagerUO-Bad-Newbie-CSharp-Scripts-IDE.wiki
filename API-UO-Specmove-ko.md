# UO.Specmove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

한 단계 요청을 bridge에 직접 전달합니다.

## 정확한 구문

```text
UO.Specmove(direction:Any) -> Unit
UO.Specmove(direction:Any, running:Any) -> Unit
```

## 매개변수

- `direction` — Integer; direction & 7는 0..7 N,NE,E,SE,S,SW,W,NW를 제공합니다.
- `running` — 선택적 Integer Boolean: 0/없음 - 걷기, 0이 아닌 - 달리기.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias는 bridge.Step(direction & 7, running != 0)을 호출하고 0/2/3/4/5/7 결과 전체를 버리며 공개 결과는 Unit입니다. 한 번의 걸음/회전이지 경로가 아닙니다. Step 내부의 최대 10000밀리초 대기는 유지되지만 스크립트에 확인/거부/시간 초과 코드를 주지 않습니다.
- 분기가 UO.Step의 runtime 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor를 충족하지 않습니다. bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.
- QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

ExecuteLegacyManualAlias는 bridge.Step(direction & 7, running != 0)을 호출하고 0/2/3/4/5/7 결과 전체를 버리며 공개 결과는 Unit입니다. 한 번의 걸음/회전이지 경로가 아닙니다. Step 내부의 최대 10000밀리초 대기는 유지되지만 스크립트에 확인/거부/시간 초과 코드를 주지 않습니다.

ExecuteLegacyManualAlias는 bridge.Step(direction&7,running!=0)를 호출한 다음 반환된 1/0를 삭제합니다. 이는 한 단계이지 좌표로 가는 경로가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. Step

QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

```text
0 / 2 / 3 / 4 / 5 / 7
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Step`.

#### 3. QueueStep

QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `QueueStep`.

분기가 UO.Step의 runtime 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor를 충족하지 않습니다. bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 한 단계 요청을 bridge에 직접 전달합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 한 단계 요청을 bridge에 직접 전달합니다.

    # 한 단계 요청을 bridge에 직접 전달합니다.
    UO.Specmove(0)
End Sub
```

**매개변수 및 실행 설명:**

- 한 단계 요청을 bridge에 직접 전달합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 한 단계 요청을 bridge에 직접 전달합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # ExecuteLegacyManualAlias는 bridge.Step(direction&7,running!=0)를 호출한 후 삭제합니다.
    # 1/0를 반환했습니다. 이는 한 단계이지 좌표로 가는 경로가 아닙니다.

    # ExecuteLegacyManualAlias는 bridge.Step(direction&7,running!=0)를 호출한 다음 반환된 1/0를 삭제합니다. 이는 한 단계이지 좌표로 가는 경로가 아닙니다.
    UO.Specmove(2, 1)
End Sub
```

**매개변수 및 실행 설명:**

- ExecuteLegacyManualAlias는 bridge.Step(direction&7,running!=0)를 호출한 다음 반환된 1/0를 삭제합니다. 이는 한 단계이지 좌표로 가는 경로가 아닙니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 한 단계 요청을 bridge에 직접 전달합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 지점이 runtime 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor를 충족하지 않습니다.
    # UO.Step. bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.

    # 분기가 UO.Step의 runtime 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor를 충족하지 않습니다. bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.
    Dim before = UO.GetX()
    UO.Specmove(2, 0)
    UO.Wait(500)
    UO.Print(UO.GetX() - before)
End Sub
```

**매개변수 및 실행 설명:**

- 분기가 UO.Step의 runtime 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor를 충족하지 않습니다. bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.

## 표준 이동 속도

한 걸음의 최소 간격: 도보는 걷기 400ms, 달리기 200ms이며, 탑승 상태는 걷기 200ms, 달리기 100ms입니다.

이는 클라이언트의 표준 제한이며 자동으로 감지한 서버 설정이 아닙니다. 서버의 속도 모드와 비행은 별도로 처리합니다. 스크립트 타이머는 이동을 늦출 수 있지만 이 제한보다 짧게 설정할 수 없습니다.

걸음, 경로, Follow, 마우스/키보드, 지도는 캐릭터의 이동 대기열을 공유합니다. 경로 변경, 방향 전환, 서버 위치 보정은 걸음 요청 후 남은 대기 시간을 지우지 않습니다. 프레임 지연 후 빠른 연속 전송으로 따라잡지 않습니다. 응답 대기, 장애물, 불안정한 연결 때문에 이동이 느려질 수 있습니다.

---

[ru](API-UO-Specmove) · [en](API-UO-Specmove-en) · [uk](API-UO-Specmove-uk) · [de](API-UO-Specmove-de) · [fr](API-UO-Specmove-fr) · [it](API-UO-Specmove-it) · [es](API-UO-Specmove-es) · [zh-tw](API-UO-Specmove-zh-tw) · [ja](API-UO-Specmove-ja) · [ko](API-UO-Specmove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
