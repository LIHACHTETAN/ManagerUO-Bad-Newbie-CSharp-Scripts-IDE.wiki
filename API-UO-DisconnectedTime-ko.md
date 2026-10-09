# UO.DisconnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막 게임 연결 끊김의 날짜와 시간을 반환합니다. 끊김 진단 및 종료된 연결의 지속 시간 추정에 사용하며 로그인 시도 횟수가 아닙니다.

## 정확한 구문

```text
UO.DisconnectedTime() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Decimal: 1899-12-30 이후의 일수와 하루의 소수 부분입니다. 끊김 뒤에는 클라이언트가 이를 감지한 시각, 첫 끊김 전에는 세션 소유자가 생성된 시각입니다. 오프라인 표시나 밀리초가 아닙니다.

## 동작

- 인수가 없습니다. 같은 세션 소유자의 모든 스크립트가 이력을 공유합니다. 늦은 실행, 일시 정지, IDE 닫기로 바뀌지 않습니다. 새 소유 프로세스는 새 이력을 시작합니다. 모든 연결의 목록은 아닙니다.
- 세계에 진입하지 못한 로그인 실패는 성공한 연결이 아닙니다. 반복된 오프라인 조회로 끊김 시각은 바뀌지 않습니다. 현재 상태는 0 아닌 날짜 대신 UO.Connected()로 확인합니다.
- 컴퓨터의 로컬 시계를 사용합니다. 차이에 86400을 곱하면 달력 기준 초가 되지만 시계나 시간대 변경으로 왜곡될 수 있습니다. 제한 시간에는 단조 증가 Timer()를 사용합니다. 여러 호출은 원자적 스냅샷이 아니며 시각은 고유 연결 ID도 아닙니다.
- WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을 켜지 않습니다.

### 내부 함수: 호출부터 결과까지

실제 내부 C# 단계입니다. 사용자 함수는 예제에 완전하게 정의되어 있습니다.

#### 1. EnterWorld

EnterWorld는 진입을 기록하고 Update는 통신 손실을 감지합니다. Clear는 세계를 비우기 전에 종료를 기록하며 이력은 유지합니다.

인수가 없습니다. 같은 세션 소유자의 모든 스크립트가 이력을 공유합니다. 늦은 실행, 일시 정지, IDE 닫기로 바뀌지 않습니다. 새 소유 프로세스는 새 이력을 시작합니다. 모든 연결의 목록은 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Network/PacketHandlers.cs`; 함수 `EnterWorld`.

#### 2. Update

EnterWorld는 진입을 기록하고 Update는 통신 손실을 감지합니다. Clear는 세계를 비우기 전에 종료를 기록하며 이력은 유지합니다.

인수가 없습니다. 같은 세션 소유자의 모든 스크립트가 이력을 공유합니다. 늦은 실행, 일시 정지, IDE 닫기로 바뀌지 않습니다. 새 소유 프로세스는 새 이력을 시작합니다. 모든 연결의 목록은 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/World.cs`; 함수 `Update`.

#### 3. Clear

EnterWorld는 진입을 기록하고 Update는 통신 손실을 감지합니다. Clear는 세계를 비우기 전에 종료를 기록하며 이력은 유지합니다.

세계에 진입하지 못한 로그인 실패는 성공한 연결이 아닙니다. 반복된 오프라인 조회로 끊김 시각은 바뀌지 않습니다. 현재 상태는 0 아닌 날짜 대신 UO.Connected()로 확인합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/World.cs`; 함수 `Clear`.

#### 4. Observe

Observe는 온라인/오프라인 전환에서만 날짜를 바꿉니다. 생성자는 초기 끊김 시각을 설정하고 진입 시각은 비워 둡니다.

세계에 진입하지 못한 로그인 실패는 성공한 연결이 아닙니다. 반복된 오프라인 조회로 끊김 시각은 바뀌지 않습니다. 현재 상태는 0 아닌 날짜 대신 UO.Connected()로 확인합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/SessionConnectionHistory.cs`; 함수 `Observe`.

#### 5. GetConnectionTimes

브리지가 세션 스레드에서 두 날짜를 읽습니다. Runtime은 복원한 스크립트의 오래된 상태 대신 이력을 사용하고 DateTime을 ToOADate로 변환합니다.

인수가 없습니다. 같은 세션 소유자의 모든 스크립트가 이력을 공유합니다. 늦은 실행, 일시 정지, IDE 닫기로 바뀌지 않습니다. 새 소유 프로세스는 새 이력을 시작합니다. 모든 연결의 목록은 아닙니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `GetConnectionTimes`.

#### 6. UpdateConnectionState

브리지가 세션 스레드에서 두 날짜를 읽습니다. Runtime은 복원한 스크립트의 오래된 상태 대신 이력을 사용하고 DateTime을 ToOADate로 변환합니다.

Decimal: 1899-12-30 이후의 일수와 하루의 소수 부분입니다. 끊김 뒤에는 클라이언트가 이를 감지한 시각, 첫 끊김 전에는 세션 소유자가 생성된 시각입니다. 오프라인 표시나 밀리초가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `UpdateConnectionState`.

컴퓨터의 로컬 시계를 사용합니다. 차이에 86400을 곱하면 달력 기준 초가 되지만 시계나 시간대 변경으로 왜곡될 수 있습니다. 제한 시간에는 단조 증가 Timer()를 사용합니다. 여러 호출은 원자적 스냅샷이 아니며 시각은 고유 연결 ID도 아닙니다.


## 예제

### 종료된 연결 시간 추정

```vb
# 종료된 연결 시간 추정
#
# 마지막 게임 연결 끊김의 날짜와 시간을 반환합니다. 끊김 진단 및 종료된 연결의 지속 시간 추정에 사용하며 로그인 시도 횟수가 아닙니다.
#
# Decimal: 1899-12-30 이후의 일수와 하루의 소수 부분입니다. 끊김 뒤에는 클라이언트가 이를 감지한 시각, 첫 끊김 전에는 세션 소유자가 생성된 시각입니다.
# 오프라인 표시나 밀리초가 아닙니다.

SUB Main()
    # CompletedConnectionSeconds()는 초를 반환하고 종료된 연결이 없거나 조회 사이에 진입이 바뀌면 -1입니다. 86400은 하루의 초입니다. 마지막
    # 진입/끊김 쌍만 사용하며 이력을 합산하지 않습니다.
    # WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을
    # 켜지 않습니다.

    Dim seconds = CompletedConnectionSeconds()
    If seconds >= 0 Then
        UO.AddToSystemJournal("Completed connection seconds: " + CStr(seconds))
    End If
END SUB

Function CompletedConnectionSeconds()
    Dim login = UO.ConnectedTime()
    Dim loss = UO.DisconnectedTime()
    If login = 0 OrElse loss < login OrElse UO.Connected() Then
        Return -1
    End If
    If UO.ConnectedTime() <> login Then
        Return -1
    End If
    Return (loss - login) * 86400.0
End Function
```

**매개변수 및 실행 설명:**

- CompletedConnectionSeconds()는 초를 반환하고 종료된 연결이 없거나 조회 사이에 진입이 바뀌면 -1입니다. 86400은 하루의 초입니다. 마지막 진입/끊김 쌍만 사용하며 이력을 합산하지 않습니다.
- WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을 켜지 않습니다.

### 잠시 오프라인 대기 후 로그인 요청

```vb
# 잠시 오프라인 대기 후 로그인 요청
#
# 마지막 게임 연결 끊김의 날짜와 시간을 반환합니다. 끊김 진단 및 종료된 연결의 지속 시간 추정에 사용하며 로그인 시도 횟수가 아닙니다.
#
# Decimal: 1899-12-30 이후의 일수와 하루의 소수 부분입니다. 끊김 뒤에는 클라이언트가 이를 감지한 시각, 첫 끊김 전에는 세션 소유자가 생성된 시각입니다.
# 오프라인 표시나 밀리초가 아닙니다.

SUB Main()
    # 자동 일시 정지가 켜져 있으면 제어 스크립트가 즉시 종료됩니다. 오프라인 실행을 위해 미리 꺼야 합니다. WAIT(1000) 뒤 오프라인과 동일한 끊김 시각을
    # 재확인합니다. Connect는 성공 보장이나 재접속 설정의 대체가 아닙니다.
    # WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을
    # 켜지 않습니다.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If UO.Connected() Then
        Return
    End If
    Dim loss = UO.DisconnectedTime()
    WAIT(1000)
    If Not UO.Connected() AndAlso UO.DisconnectedTime() = loss Then
        UO.Connect()
    End If
END SUB
```

**매개변수 및 실행 설명:**

- 자동 일시 정지가 켜져 있으면 제어 스크립트가 즉시 종료됩니다. 오프라인 실행을 위해 미리 꺼야 합니다. WAIT(1000) 뒤 오프라인과 동일한 끊김 시각을 재확인합니다. Connect는 성공 보장이나 재접속 설정의 대체가 아닙니다.
- WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을 켜지 않습니다.

### 조회 사이의 끊김 감지

```vb
# 조회 사이의 끊김 감지
#
# 마지막 게임 연결 끊김의 날짜와 시간을 반환합니다. 끊김 진단 및 종료된 연결의 지속 시간 추정에 사용하며 로그인 시도 횟수가 아닙니다.
#
# Decimal: 1899-12-30 이후의 일수와 하루의 소수 부분입니다. 끊김 뒤에는 클라이언트가 이를 감지한 시각, 첫 끊김 전에는 세션 소유자가 생성된 시각입니다.
# 오프라인 표시나 밀리초가 아닙니다.

SUB Main()
    # previousLoss와 비교하면 재접속 후에도 끊김을 감지합니다. 30초 관찰은 스크립트가 실행 가능한 상태에서 진행하며 WAIT(250)이 스레드를 양보합니다. 여러
    # 끊김이 하나의 알림이 될 수 있습니다.
    # WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을
    # 켜지 않습니다.

    Dim previousLoss = UO.DisconnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.DisconnectedTime() <> previousLoss Then
            UO.AddToSystemJournal("A connection loss occurred; check the session")
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**매개변수 및 실행 설명:**

- previousLoss와 비교하면 재접속 후에도 끊김을 감지합니다. 30초 관찰은 스크립트가 실행 가능한 상태에서 진행하며 WAIT(250)이 스레드를 양보합니다. 여러 끊김이 하나의 알림이 될 수 있습니다.
- WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을 켜지 않습니다.

---

[ru](API-UO-DisconnectedTime) · [en](API-UO-DisconnectedTime-en) · [uk](API-UO-DisconnectedTime-uk) · [de](API-UO-DisconnectedTime-de) · [fr](API-UO-DisconnectedTime-fr) · [it](API-UO-DisconnectedTime-it) · [es](API-UO-DisconnectedTime-es) · [zh-tw](API-UO-DisconnectedTime-zh-tw) · [ja](API-UO-DisconnectedTime-ja) · [ko](API-UO-DisconnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
