# UO.PMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

30 초 제한이 있는 별도의 주요 단계를 통해 X/Y로 호환되는 이동 명령입니다.

## 정확한 구문

```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

## 매개변수

- `targetX` — 대상 세계 X.
- `x` — 대상 세계 X.
- `targetY` — 대상 세계 Y.
- `y` — 대상 세계 Y.
- `z` — 세 번째 호환 인수는 허용되지만 무시됩니다. 높이 제어에는 MoveXYZ를 사용하십시오.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.

## 동작

- 이는 우회에 대한 전체 검색 없이 시도 사이에 75 ms 일시 중지를 사용하여 대상을 향한 간단한 이동입니다. 장애물이 있는 새로운 시나리오의 경우 NewMoveXY를 사용하세요.
- 30 초 내에 정확한 X/Y에 도달하지 못하면 메시지가 표시됩니다. 성공은 Unit 결과에서 파생될 수 없습니다. 좌표를 비교해보세요.
- MoveOff는 이 명령의 주요 단계를 비활성화하고 MoveOn는 이를 다시 활성화합니다. 무브먼트가 꺼진 PMove는 여전히 한계까지 기다릴 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. PMove

30 초 제한이 있는 별도의 주요 단계를 통해 X/Y로 호환되는 이동 명령입니다.

등록된 양식:
```text
UO.PMove(targetX:Integer, targetY:Integer) -> Unit
UO.PMove(x:Integer, y:Integer, z:Integer) -> Unit
```

이는 우회에 대한 본격적인 검색 없이 시도 사이에 75 ms의 일시 중지를 사용하여 대상을 향한 간단한 이동입니다. 장애물이 있는 새로운 시나리오의 경우 NewMoveXY를 사용하세요.

테스트된 조각 C#:
```csharp
public void PMove(int x, int y, int z) => PMove(x, y);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `PMove`.

#### 2. PMove

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

30 초 내에 정확한 X/Y에 도달하지 못하면 메시지가 표시됩니다. 성공은 Unit 결과에서 파생될 수 없습니다. 좌표를 비교해보세요.

테스트된 조각 C#:
```csharp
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

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `PMove`.

#### 3. MakeStepByKey

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

MoveOff는 이 명령의 주요 단계를 비활성화하고 MoveOn는 이를 다시 활성화합니다. 무브먼트가 꺼진 PMove는 여전히 한계까지 기다릴 수 있습니다.

테스트된 조각 C#:
```csharp
public void MakeStepByKey(int key)
        {
            if (!State.MoveEnabled)
            {
                return;
            }

            Direction? direction = key switch
            {
                33 => (Direction)0,
                39 => (Direction)1,
                34 => (Direction)2,
                40 => (Direction)3,
                35 => (Direction)4,
                37 => (Direction)5,
                36 => (Direction)6,
                38 => (Direction)7,
                >= 0 and <= 7 => (Direction)key,
                _ => null
            };
            if (direction.HasValue)
            {
                Invoke(() =>
                {
                    _manager.StopFollowing();
                    _world.Player?.Walk(direction.Value, false);
                });
            }
        }
        private const int STEP_QUEUE_GENERAL_ERROR = -1;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MakeStepByKey`.

#### 4. Wait

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

MoveOff는 이 명령의 주요 단계를 비활성화하고 MoveOn는 이를 다시 활성화합니다. 무브먼트가 꺼진 PMove는 여전히 한계까지 기다릴 수 있습니다.

테스트된 조각 C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Wait`.

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 단계 수도 아닙니다.


## 예제

### 다음 광장을 통과하세요

```vb
# 다음 광장을 통과하세요
#
# 30 초 제한이 있는 별도의 주요 단계를 통해 X/Y로 호환되는 이동 명령입니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # x/y는 목적지를 설정합니다. MoveOn는 키보드 단계를 활성화합니다.
    # PMove는 숫자를 반환하지 않습니다. 위치는 별도로 읽혀집니다.

    VAR x = UO.GetX() + 1
    VAR y = UO.GetY()
    UO.MoveOn()
    UO.PMove(x, y)
    UO.Print('X=' + STR(UO.GetX()))
END SUB
```

**매개변수 및 실행 설명:**

- x/y는 목적지를 설정합니다. MoveOn는 키보드 단계를 활성화합니다.
- PMove는 숫자를 반환하지 않습니다. 위치는 별도로 읽혀집니다.

### 좌표로 결과 확인

```vb
# 좌표로 결과 확인
#
# 30 초 제한이 있는 별도의 주요 단계를 통해 X/Y로 호환되는 이동 명령입니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # 1445/1690를 액세스할 수 있는 지점으로 바꾸세요.
    # 검사는 두 좌표를 모두 비교합니다. Unit는 IF UO.PMove(...)에 맞지 않습니다.

    VAR x = 1445
    VAR y = 1690
    UO.PMove(x, y)
    IF UO.GetX() == x AND UO.GetY() == y THEN
        UO.Print('Exact XY reached')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1445/1690를 액세스할 수 있는 지점으로 바꾸세요.
- 검사는 두 좌표를 모두 비교합니다. Unit는 IF UO.PMove(...)에 맞지 않습니다.

### 세 번째 인수와 호환되는 형식

```vb
# 세 번째 인수와 호환되는 형식
#
# 30 초 제한이 있는 별도의 주요 단계를 통해 X/Y로 호환되는 이동 명령입니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. 이것은 true/false도 아니고 숫자도 아닙니다.
# 단계.

SUB Main()
    # X/Y는 현재의 것과 일치하므로 갈 필요가 없습니다.
    # z=20는 무시되고 최상층으로 올라가지 않습니다. 이를 위해서는 실제 포인트가 있는 MoveXYZ가 필요합니다.
    # 계단.

    UO.PMove(UO.GetX(), UO.GetY(), 20)
    UO.Print('Actual Z=' + STR(UO.GetZ()))
END SUB
```

**매개변수 및 실행 설명:**

- X/Y는 현재의 것과 일치하므로 갈 필요가 없습니다.
- z=20는 무시되고 최상층으로 올라가지 않습니다. 이를 위해서는 실제 래더 포인트가 있는 MoveXYZ가 필요합니다.

## 표준 이동 속도

한 걸음의 최소 간격: 도보는 걷기 400ms, 달리기 200ms이며, 탑승 상태는 걷기 200ms, 달리기 100ms입니다.

이는 클라이언트의 표준 제한이며 자동으로 감지한 서버 설정이 아닙니다. 서버의 속도 모드와 비행은 별도로 처리합니다. 스크립트 타이머는 이동을 늦출 수 있지만 이 제한보다 짧게 설정할 수 없습니다.

걸음, 경로, Follow, 마우스/키보드, 지도는 캐릭터의 이동 대기열을 공유합니다. 경로 변경, 방향 전환, 서버 위치 보정은 걸음 요청 후 남은 대기 시간을 지우지 않습니다. 프레임 지연 후 빠른 연속 전송으로 따라잡지 않습니다. 응답 대기, 장애물, 불안정한 연결 때문에 이동이 느려질 수 있습니다.

---

[ru](API-UO-PMove) · [en](API-UO-PMove-en) · [uk](API-UO-PMove-uk) · [de](API-UO-PMove-de) · [fr](API-UO-PMove-fr) · [it](API-UO-PMove-it) · [es](API-UO-PMove-es) · [zh-tw](API-UO-PMove-zh-tw) · [ja](API-UO-PMove-ja) · [ko](API-UO-PMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
