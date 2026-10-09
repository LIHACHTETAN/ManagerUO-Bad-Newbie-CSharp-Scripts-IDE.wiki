# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

자체 Gargoyle 비행 전환 요청: 지상에서 비행으로, 비행에서 지상으로. 이는 액션이며, UO.Flying()는 상태만 확인합니다. 이 명령은 특정 모드가 필요한 경로 이전에 유용합니다.

## 정확한 구문

```text
UO.ToggleFly() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 이는 TRUE/FALSE 또는 서버 확인이 아닙니다. 서버 응답 처리 후 UO.Flying()를 이용하여 실제 결과를 확인한다.

## 동작

- 유일한 형식은 ID, 좌표 및 매개변수 TRUE/FALSE가 없는 UO.ToggleFly()입니다. 귀하의 성격과 관련이 있습니다. 다른 mobile의 항공편은 변경할 수 없습니다.
- 0x0032 하위 명령을 사용하여 0xBF 요청을 보냅니다. 호출 자체는 인종, 프로토콜 버전, 서버 권한 또는 현재 모드를 확인하지 않습니다. 비행 지원이 가능한 서버에서 자신만의 Gargoyle로 선택하세요.
- 서버에 오류가 발생할 수 있으며 상태 업데이트는 나중에 제공됩니다. 대기 루프에서 ToggleFly를 호출하지 마십시오. 다시 호출하면 이전 스위치가 취소될 수 있습니다. 하나의 요청을 보내고 시간 초과될 때까지 Flying를 읽습니다.
- Z의 높이와 비행 표시는 다른 데이터입니다. UO.Flying()는 Integer 1/TRUE 또는 0/FALSE를 반환합니다. FALSE는 문자가 없거나 이전 프로토콜인 경우에도 가능합니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

togglefly 지점은 bridge.ToggleFly를 호출합니다.

모드 확인을 기다리지 않고 즉시 Unit를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

Invoke를 통해 게임 스트림으로 전송됩니다.

새 플래그 Flying를 로컬로 할당하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

0xBF / 0x0032 패키지를 생성합니다.

수락 및 새로운 상태는 서버에 의해 결정됩니다. API는 승인을 반환하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

아래 EnsureFlight는 완전한 기능 BASIC입니다. 초기 모드를 확인하고 하나의 명령을 보내고 제한된 시간 동안 상태를 기다립니다.


## 예제

### 필요한 경우 비행을 활성화하고 결과를 확인하세요.

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**매개변수 및 실행 설명:**

- 이 예는 비행 지원 서버의 Gargoyle를 위한 것입니다. EnsureFlight(timeoutMs)는 비행이 관찰되면 1/TRUE를 반환하고, 그렇지 않으면 0/FALSE를 반환합니다. 2000 — 밀리초 단위의 대기 제한; 50 ms마다 확인합니다. 이미 비행 중이라면 ToggleFly가 호출되지 않습니다. 최대 1개의 요청이 전송되면 응답 상태가 확인됩니다. 스크립트 일시 중지/스케줄러 지연으로 인해 실시간이 늘어날 수 있습니다.

### 비행 중에만 탑승 요청

```vb
SUB Main()
    # 비행이 이미 꺼졌거나 캐릭터가 누락된 경우에는 모드를 변경하지 않습니다.
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 40가 50 ms를 기다릴 때까지 단 하나의 요청만 발생합니다. Connected 확인은 종료가 성공적인 착륙으로 받아들여지는 것을 방지합니다. 스크립트를 일시 중지하면 실제 시간이 늘어날 수 있습니다.

### 단축키에 대한 수동 전환 명령

```vb
SUB Main()
    # Conscious toggle: 상태가 반대 방향으로 변경됩니다.
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 하나의 스위치 요청에 대해 키에 Main를 할당합니다. EnsureFlight가 아닙니다. 비행 요청 착륙 중에 다시 누르세요. 키 반복 또는 두 개의 병렬 스크립트는 여러 요청을 보낼 수 있습니다. 여기에는 리미터가 설치되어 있지 않습니다.

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
