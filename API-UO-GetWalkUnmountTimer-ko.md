# UO.GetWalkUnmountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

모드: 도보 걷기. 설정된 한 걸음 간격을 밀리초로 읽습니다. 잠시 느리게 바꾸기 전에 저장하세요.

## 정확한 구문

```text
UO.GetWalkUnmountTimer() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer: 400..2000 밀리초, 기본값 400. 설정된 지연이며 Boolean, ping, FPS, serial이나 측정한 서버 응답 시간이 아닙니다. 인수는 없습니다.

## 동작

- 이 모드만 바뀌며 나머지 세 모드는 별도 타이머를 가집니다. 호출 자체는 이동, 탑승, 걷기나 달리기 선택을 수행하지 않습니다.
- 이 클라이언트의 수동 이동, 지도 경로, 스크립트가 설정을 공유합니다. 임시 변경 전 저장하고 이후 복원하세요. 여러 프로시저에서 동시에 변경하지 마세요.
- 서버 속도 모드와 비행도 이동 모드에 영향을 줍니다. 장애물, 회전, 서버 확인과 통신 지연은 실제 시간을 늘릴 수 있습니다. 누락된 프레임을 만회하려고 이동 패킷을 빠르게 몰아서 보내지 않습니다.
- 일반 클라이언트 host에서 이 상태 데이터는 manager.GetPersistentState에서 오며 같은 세계·프로필의 스크립트, 채팅, 매크로가 공유합니다. 한 스크립트의 전용 데이터가 아닙니다. 별도 프로세스나 명시적으로 독립된 InjectionRuntimeState는 다른 상태를 씁니다. 프로필 로드·정리로 상태가 바뀔 수 있으며 저장한 serial은 현재 세계에서 검증해야 합니다.

### 내부 함수: 호출부터 결과까지

모드: 도보 걷기. 설정된 한 걸음 간격을 밀리초로 읽습니다. 잠시 느리게 바꾸기 전에 저장하세요.

#### 1. ExecuteClientApiCompatibility

state.WalkUnmountTimer

해당 상태 속성을 읽으며 패킷이나 대기가 없습니다. 저장 상태를 복원할 때도 하한을 적용합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

PlayerMobile.Walk는 간격, 대기열 한도와 다음 요청 허용 시각을 검사합니다. FPS가 높아도 간격은 줄지 않습니다. 설정 자체는 이동 패킷을 보내지 않습니다.


## 예제

### 현재 간격 읽기

```vb
# 현재 간격 읽기
#
# 모드: 도보 걷기. 설정된 한 걸음 간격을 밀리초로 읽습니다. 잠시 느리게 바꾸기 전에 저장하세요.
#
# Integer: 400..2000 밀리초, 기본값 400. 설정된 지연이며 Boolean, ping, FPS, serial이나 측정한 서버 응답 시간이 아닙니다. 인수는
# 없습니다.

SUB Main()
    # 인수 없음. delayMs는 이 모드의 설정 간격만 담습니다.

    # 인수 없음. delayMs는 이 모드의 설정 간격만 담습니다.
    VAR delayMs = UO.GetWalkUnmountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**매개변수 및 실행 설명:**

- 인수 없음. delayMs는 이 모드의 설정 간격만 담습니다.

### 다섯 걸음의 지연 추정

```vb
# 다섯 걸음의 지연 추정
#
# 모드: 도보 걷기. 설정된 한 걸음 간격을 밀리초로 읽습니다. 잠시 느리게 바꾸기 전에 저장하세요.
#
# Integer: 400..2000 밀리초, 기본값 400. 설정된 지연이며 Boolean, ping, FPS, serial이나 측정한 서버 응답 시간이 아닙니다. 인수는
# 없습니다.

SUB Main()
    # steps=5는 예제의 지역 변수입니다. 곱은 설정 지연의 기여만 추정하며 도착 시간 보장이나 경로 제한 시간이 아닙니다.

    # steps=5는 예제의 지역 변수입니다. 곱은 설정 지연의 기여만 추정하며 도착 시간 보장이나 경로 제한 시간이 아닙니다.
    VAR steps = 5
    VAR delayMs = UO.GetWalkUnmountTimer()
    VAR estimateMs = steps * delayMs
    UO.Print(CStr(estimateMs))
END SUB
```

**매개변수 및 실행 설명:**

- steps=5는 예제의 지역 변수입니다. 곱은 설정 지연의 기여만 추정하며 도착 시간 보장이나 경로 제한 시간이 아닙니다.

### 표준 속도 복원

```vb
# 표준 속도 복원
#
# 모드: 도보 걷기. 설정된 한 걸음 간격을 밀리초로 읽습니다. 잠시 느리게 바꾸기 전에 저장하세요.
#
# Integer: 400..2000 밀리초, 기본값 400. 설정된 지연이며 Boolean, ping, FPS, serial이나 측정한 서버 응답 시간이 아닙니다. 인수는
# 없습니다.

SUB Main()
    # Value=400 밀리초는 이 모드를 복원합니다. 경로를 시작하거나 다른 모드를 바꾸지 않습니다.

    # Value=400 밀리초는 이 모드를 복원합니다. 경로를 시작하거나 다른 모드를 바꾸지 않습니다.
    VAR previous = UO.GetWalkUnmountTimer()
    IF previous > 400 THEN
        UO.SetWalkUnmountTimer(400)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Value=400 밀리초는 이 모드를 복원합니다. 경로를 시작하거나 다른 모드를 바꾸지 않습니다.

---

[ru](API-UO-GetWalkUnmountTimer) · [en](API-UO-GetWalkUnmountTimer-en) · [uk](API-UO-GetWalkUnmountTimer-uk) · [de](API-UO-GetWalkUnmountTimer-de) · [fr](API-UO-GetWalkUnmountTimer-fr) · [it](API-UO-GetWalkUnmountTimer-it) · [es](API-UO-GetWalkUnmountTimer-es) · [zh-tw](API-UO-GetWalkUnmountTimer-zh-tw) · [ja](API-UO-GetWalkUnmountTimer-ja) · [ko](API-UO-GetWalkUnmountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
