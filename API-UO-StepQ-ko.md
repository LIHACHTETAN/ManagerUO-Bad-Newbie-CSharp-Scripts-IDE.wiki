# UO.StepQ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있고 확인될 때까지 기다릴 수 있습니다.

## 정확한 구문

```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

## 매개변수

- `direction` — 방향 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. 구현에서는 비트 단위 &7;를 적용합니다. 명확성을 위해 0..7를 사용하세요.
- `run` — TRUE/1 - 실행 요청, FALSE/0 - 단계. 서버 동작 지연이 지속됩니다. 속도 승수가 아닙니다.
- `timeout` — 선택적 대기열 대기 시간(밀리초)입니다. 0/negative는 출시를 기다리지 않습니다. waitForAck=TRUE 및 timeout=0를 사용하면 10000 ms 전에 확인이 예상됩니다. 값이 양수인 경우 확인 대기는 동일한 기간의 별도 기간을 받습니다.
- `queue` — 선택적 플래그, 기본값은 TRUE입니다. FALSE는 단계를 요청할 때 forcePacket를 보냅니다. 서버 제한을 ​​무시하거나 누적된 대기열을 지우지 않습니다.
- `waitForAck` — FALSE/absence - 문의 결과를 즉시 반환합니다. TRUE — 전송된 단계에 대한 확인/거절을 기다립니다.

## 반환값

waitForAck가 없는 Integer: 0..255 - 유효한 0를 포함하여 전송된 요청의 sequence; 256 - 회전만 가능; -2 - 클라이언트의 장애물입니다. -1 - 일반 오류/전체 대기열/종료/지속성. waitForAck=TRUE인 경우: 7 - 확인, 5 - 서버 오류, 4 - 시간 초과; -1/-2/256는 이전 의미를 유지합니다. 기다리지 않고 양식에 나온 숫자 7는 확인이 아닌 sequence입니다. IF result를 확인하는 것만으로는 충분하지 않습니다.

## 동작

- 한 팀은 먼저 캐릭터를 회전할 수 있습니다. 이것이 반드시 다음 사각형으로 이동한다는 의미는 아닙니다.
- moveCheckStamina, moveExitOnDisconnect 및 moveOpenDoor가 고려됩니다. 서버 금지와 로컬 금지는 다릅니다.
- 결과 및 WAIT를 분석하지 않고 루프에서 명령을 반복하지 마십시오. 모션 큐와 서버 속도가 제한됩니다.
- 기다리지 않고 명령은 위치 변경을 확인하지 않습니다. LastStepQUsedDoor는 계단의 결과가 아닌 문을 열려고 시도하는 모습을 보여줍니다.
- QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Register

대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있고 확인될 때까지 기다릴 수 있습니다.

등록된 양식:
```text
UO.StepQ(direction:Any, run:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any) -> Integer
UO.StepQ(direction:Any, run:Any, timeout:Any, queue:Any, waitForAck:Any) -> Integer
```

한 팀은 먼저 캐릭터를 회전할 수 있습니다. 이것이 반드시 다음 사각형으로 이동한다는 의미는 아닙니다.

테스트된 조각 C#:
```csharp
                string[] names = { "direction", "run", "timeout", "queue", "waitForAck" };
                metadata.Add(new NativeSubrutineDefinition("UO.StepQ", capturedArity,
                    values => new InjectionValue(CompactStepQ(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactStepQ", names, capturedArity,
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 2. QueueStep

QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

```text
(Result, ConfirmGeneration, DenyGeneration, Walker)
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `QueueStep`.

#### 3. StepControlled

QueueStep는 게임 스레드에서 플레이어, 연결, 방향, 대기열, 걸음 간격과 로컬 통과 여부를 검사합니다. 각 호출은 Player.Walk 전에 자기 sequence의 Confirm/Deny 세대와 Walker를 저장하고 이후 이 스냅샷과 Result를 반환합니다. Step과 기다리는 StepControlled는 다른 요청이 덮어쓴 공용 필드 대신 이 저장값을 비교하며 플레이어/Walker 교체 시 일반 실패로 기다림을 끝냅니다. 다른 명령의 응답은 이 걸음을 확인하지 않습니다. 이동 없는 회전은 별도 경우입니다.

```text
sequence: 0..255; turn: 256; error: -1/-2; waitForAck: 7/5/4
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `StepControlled`.

waitForAck가 없는 Integer: 0..255 - 유효한 0를 포함하여 전송된 요청의 sequence; 256 - 회전만 가능; -2 - 클라이언트의 장애물입니다. -1 - 일반 오류/전체 대기열/종료/지속성. waitForAck=TRUE인 경우: 7 - 확인, 5 - 서버 오류, 4 - 시간 초과; -1/-2/256는 이전 의미를 유지합니다. 기다리지 않고 양식에 나온 숫자 7는 확인이 아닌 sequence입니다. IF result를 확인하는 것만으로는 충분하지 않습니다.


## 예제

### 기다리지 않고 sequence를 받으세요

```vb
# 기다리지 않고 sequence를 받으세요
#
# 대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있을 때까지 기다릴 수 있으며
# 확인.
#
# waitForAck가 없는 Integer: 0..255 - 유효한 0를 포함하여 전송된 요청의 sequence; 256 —
# 회전만 하세요; -2 - 클라이언트의 장애물입니다. -1 - 일반 실패/완료
# 대기열/컷/지구력. waitForAck=TRUE인 경우: 7 - 확인, 5 - 서버 오류, 4 -
# 타임아웃; -1/-2/256는 이전 의미를 유지합니다. 기다리지 않고 형태로 나온 숫자 7는 sequence가 아닌
# 확인. IF result를 확인하는 것만으로는 충분하지 않습니다.

SUB Main()
    # direction=2 - E, run=FALSE. 두 개의 인수는 기다리지 않고 정상적인 설정을 의미합니다.
    # 확인.
    # sequence=0는 허용 가능한 스테이징 성공입니다. sequence=256는 회전을 의미합니다.

    VAR sequence = UO.StepQ(2, FALSE)
    IF sequence >= 0 AND sequence <= 255 THEN
        UO.Print('Queued sequence: ' + STR(sequence))
    ELSE
        UO.Print('Queue status: ' + STR(sequence))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- direction=2 - E, run=FALSE. 두 개의 인수는 확인을 기다리지 않고 정상적인 설정을 의미합니다.
- sequence=0는 허용 가능한 스테이징 성공입니다. sequence=256는 회전을 의미합니다.

### 확인을 기다리세요

```vb
# 확인을 기다리세요
#
# 대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있을 때까지 기다릴 수 있으며
# 확인.
#
# waitForAck가 없는 Integer: 0..255 - 유효한 0를 포함하여 전송된 요청의 sequence; 256 —
# 회전만 하세요; -2 - 클라이언트의 장애물입니다. -1 - 일반 실패/완료
# 대기열/컷/지구력. waitForAck=TRUE인 경우: 7 - 확인, 5 - 서버 오류, 4 -
# 타임아웃; -1/-2/256는 이전 의미를 유지합니다. 기다리지 않고 형태로 나온 숫자 7는 sequence가 아닌
# 확인. IF result를 확인하는 것만으로는 충분하지 않습니다.

SUB Main()
    # direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
    # 좌석을 기다린 후 확인하는 데 최대 2개의 1500 ms 간격이 걸릴 수 있습니다. 256에는 다음이 필요합니다.
    # 회전에 대한 별도의 계산.

    VAR status = UO.StepQ(4, TRUE, 1500, TRUE, TRUE)
    IF status == 7 THEN
        UO.Print('Server confirmed')
    ELSE
        UO.Print('Step status: ' + STR(status))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- direction=4 - S, run=TRUE, timeout=1500 ms. queue=TRUE, waitForAck=TRUE.
- 좌석을 기다린 후 확인하는 데 최대 2개의 1500 ms 간격이 걸릴 수 있습니다. 256에는 회전에 대한 별도의 고려가 필요합니다.

### 국부벽을 별도로 처리

```vb
# 국부벽을 별도로 처리
#
# 대기열의 한 단계를 요청합니다. 추가 양식은 대기열이 비어 있을 때까지 기다릴 수 있으며
# 확인.
#
# waitForAck가 없는 Integer: 0..255 - 유효한 0를 포함하여 전송된 요청의 sequence; 256 —
# 회전만 하세요; -2 - 클라이언트의 장애물입니다. -1 - 일반 실패/완료
# 대기열/컷/지구력. waitForAck=TRUE인 경우: 7 - 확인, 5 - 서버 오류, 4 -
# 타임아웃; -1/-2/256는 이전 의미를 유지합니다. 기다리지 않고 형태로 나온 숫자 7는 sequence가 아닌
# 확인. IF result를 확인하는 것만으로는 충분하지 않습니다.

SUB Main()
    # direction=6 - W, run=FALSE; timeout=0는 줄을 서서 기다리지 않습니다. queue=FALSE는 forcePacket를 요청하고,
    # waitForAck=FALSE.
    # ForcePacket는 벽을 통과할 수 있는 권한을 부여하지 않습니다. -2의 경우 대신 다른 경로를 계산하세요.
    # 동일한 셀로 다시 전송합니다.

    VAR status = UO.StepQ(6, FALSE, 0, FALSE, FALSE)
    IF status == -2 THEN
        UO.Print('Local obstacle; calculate another route')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- direction=6 - W, run=FALSE; timeout=0는 줄을 서서 기다리지 않습니다. queue=FALSE는 forcePacket, waitForAck=FALSE를 요청합니다.
- ForcePacket는 벽을 통과할 수 있는 권한을 부여하지 않습니다. -2를 사용하면 동일한 광장으로 다시 보내는 대신 다른 경로를 계산할 수 있습니다.

## 표준 이동 속도

한 걸음의 최소 간격: 도보는 걷기 400ms, 달리기 200ms이며, 탑승 상태는 걷기 200ms, 달리기 100ms입니다.

이는 클라이언트의 표준 제한이며 자동으로 감지한 서버 설정이 아닙니다. 서버의 속도 모드와 비행은 별도로 처리합니다. 스크립트 타이머는 이동을 늦출 수 있지만 이 제한보다 짧게 설정할 수 없습니다.

걸음, 경로, Follow, 마우스/키보드, 지도는 캐릭터의 이동 대기열을 공유합니다. 경로 변경, 방향 전환, 서버 위치 보정은 걸음 요청 후 남은 대기 시간을 지우지 않습니다. 프레임 지연 후 빠른 연속 전송으로 따라잡지 않습니다. 응답 대기, 장애물, 불안정한 연결 때문에 이동이 느려질 수 있습니다.

---

[ru](API-UO-StepQ) · [en](API-UO-StepQ-en) · [uk](API-UO-StepQ-uk) · [de](API-UO-StepQ-de) · [fr](API-UO-StepQ-fr) · [it](API-UO-StepQ-it) · [es](API-UO-StepQ-es) · [zh-tw](API-UO-StepQ-zh-tw) · [ja](API-UO-StepQ-ja) · [ko](API-UO-StepQ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
