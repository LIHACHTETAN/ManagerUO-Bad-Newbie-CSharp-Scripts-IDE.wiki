# UO.SetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

모드: 도보 걷기. 느리게 이동하거나 표준 속도로 복구하기 위해 간격을 설정합니다. 표준 이동 속도를 넘겨 가속할 수 없습니다.

## 정확한 구문

```text
UO.SetWalkUnmountTimer(Value:Any) -> Unit
```

## 매개변수

- `Value` — 필수 정수 밀리초, 400..2000. 0과 음수를 포함한 하한 미만 값은 400이 되고, 2000보다 큰 값은 2000이 됩니다.

## 반환값

Unit: 반환값 없음. 별도 문장으로 호출하세요. 적용값은 UO.GetWalkUnmountTimer()로 읽습니다. 설정은 이동 한 걸음의 확인 응답이 아닙니다.

## 동작

- 이 모드만 바뀌며 나머지 세 모드는 별도 타이머를 가집니다. 호출 자체는 이동, 탑승, 걷기나 달리기 선택을 수행하지 않습니다.
- 이 클라이언트의 수동 이동, 지도 경로, 스크립트가 설정을 공유합니다. 임시 변경 전 저장하고 이후 복원하세요. 여러 프로시저에서 동시에 변경하지 마세요.
- 서버 속도 모드와 비행도 이동 모드에 영향을 줍니다. 장애물, 회전, 서버 확인과 통신 지연은 실제 시간을 늘릴 수 있습니다. 누락된 프레임을 만회하려고 이동 패킷을 빠르게 몰아서 보내지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 함수: 호출부터 결과까지

모드: 도보 걷기. 느리게 이동하거나 표준 속도로 복구하기 위해 간격을 설정합니다. 표준 이동 속도를 넘겨 가속할 수 없습니다.

#### 1. ExecuteClientApiCompatibility

Value → ClampMoveTimer

Value를 Integer로 변환하고 범위를 제한합니다. SetMovementTimers는 네 간격을 게임 스레드로 전달하고 ConfigureYokoMovementTimers가 범위를 다시 검사합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. SetMovementTimers

RunMount, RunUnmount, WalkMount, WalkUnmount

Value를 Integer로 변환하고 범위를 제한합니다. SetMovementTimers는 네 간격을 게임 스레드로 전달하고 ConfigureYokoMovementTimers가 범위를 다시 검사합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `SetMovementTimers`.

#### 3. ConfigureYokoMovementTimers

100 / 200 / 200 / 400 .. 2000 ms

Value를 Integer로 변환하고 범위를 제한합니다. SetMovementTimers는 네 간격을 게임 스레드로 전달하고 ConfigureYokoMovementTimers가 범위를 다시 검사합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Data/MovementSpeed.cs`; 함수 `ConfigureYokoMovementTimers`.

#### 4. Walk

LastStepRequestTime

PlayerMobile.Walk는 간격, 대기열 한도와 다음 요청 허용 시각을 검사합니다. FPS가 높아도 간격은 줄지 않습니다. 설정 자체는 이동 패킷을 보내지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/GameObjects/PlayerMobile.cs`; 함수 `Walk`.

PlayerMobile.Walk는 간격, 대기열 한도와 다음 요청 허용 시각을 검사합니다. FPS가 높아도 간격은 줄지 않습니다. 설정 자체는 이동 패킷을 보내지 않습니다.


## 예제

### 표준 속도 복원

```vb
# 표준 속도 복원
#
# 모드: 도보 걷기. 느리게 이동하거나 표준 속도로 복구하기 위해 간격을 설정합니다. 표준 이동 속도를 넘겨 가속할 수 없습니다.
#
# Unit: 반환값 없음. 별도 문장으로 호출하세요. 적용값은 UO.GetWalkUnmountTimer()로 읽습니다. 설정은 이동 한 걸음의 확인 응답이 아닙니다.

SUB Main()
    # Value=400 밀리초는 이 모드를 복원합니다. 경로를 시작하거나 다른 모드를 바꾸지 않습니다.

    # Value=400 밀리초는 이 모드를 복원합니다. 경로를 시작하거나 다른 모드를 바꾸지 않습니다.
    UO.SetWalkUnmountTimer(400)
END SUB
```

**매개변수 및 실행 설명:**

- Value=400 밀리초는 이 모드를 복원합니다. 경로를 시작하거나 다른 모드를 바꾸지 않습니다.

### 이동 요청을 잠시 느리게 하기

```vb
# 이동 요청을 잠시 느리게 하기
#
# 모드: 도보 걷기. 느리게 이동하거나 표준 속도로 복구하기 위해 간격을 설정합니다. 표준 이동 속도를 넘겨 가속할 수 없습니다.
#
# Unit: 반환값 없음. 별도 문장으로 호출하세요. 적용값은 UO.GetWalkUnmountTimer()로 읽습니다. 설정은 이동 한 걸음의 확인 응답이 아닙니다.

SUB Main()
    # Value=500는 100밀리초를 더합니다. Direction=2는 동쪽, Running=FALSE입니다. 막히지 않은 방향을 선택하고 탑승 모드는 먼저 탑승하세요.
    # Step의 7은 확인된 요청이나 회전만을 뜻할 수 있으므로 Boolean도, 다른 칸으로 이동했다는 증거도 아닙니다. FINALLY는 정상 완료나 오류 처리 후 이전
    # 간격을 복원합니다.

    # 이동 요청을 잠시 느리게 하기
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(500)
        # Direction=2, Running=FALSE; 7: confirmed / turn only.
        VAR result = UO.Step(2, FALSE)
        IF result <> 7 THEN
            UO.Print(CStr(result))
        END IF
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- Value=500는 100밀리초를 더합니다. Direction=2는 동쪽, Running=FALSE입니다. 막히지 않은 방향을 선택하고 탑승 모드는 먼저 탑승하세요. Step의 7은 확인된 요청이나 회전만을 뜻할 수 있으므로 Boolean도, 다른 칸으로 이동했다는 증거도 아닙니다. FINALLY는 정상 완료나 오류 처리 후 이전 간격을 복원합니다.

### 하한 확인

```vb
# 하한 확인
#
# 모드: 도보 걷기. 느리게 이동하거나 표준 속도로 복구하기 위해 간격을 설정합니다. 표준 이동 속도를 넘겨 가속할 수 없습니다.
#
# Unit: 반환값 없음. 별도 문장으로 호출하세요. 적용값은 UO.GetWalkUnmountTimer()로 읽습니다. 설정은 이동 한 걸음의 확인 응답이 아닙니다.

SUB Main()
    # Value=1은 400으로 제한됩니다. 이 예제는 이동 요청을 보내지 않고 원래 설정을 복원합니다.

    # 하한 확인
    VAR previous = UO.GetWalkUnmountTimer()
    TRY
        UO.SetWalkUnmountTimer(1)
        VAR applied = UO.GetWalkUnmountTimer()
        UO.Print(CStr(applied))
    FINALLY
        UO.SetWalkUnmountTimer(previous)
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- Value=1은 400으로 제한됩니다. 이 예제는 이동 요청을 보내지 않고 원래 설정을 복원합니다.

---

[ru](API-UO-SetWalkUnmountTimer) · [en](API-UO-SetWalkUnmountTimer-en) · [uk](API-UO-SetWalkUnmountTimer-uk) · [de](API-UO-SetWalkUnmountTimer-de) · [fr](API-UO-SetWalkUnmountTimer-fr) · [it](API-UO-SetWalkUnmountTimer-it) · [es](API-UO-SetWalkUnmountTimer-es) · [zh-tw](API-UO-SetWalkUnmountTimer-zh-tw) · [ja](API-UO-SetWalkUnmountTimer-ja) · [ko](API-UO-SetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
