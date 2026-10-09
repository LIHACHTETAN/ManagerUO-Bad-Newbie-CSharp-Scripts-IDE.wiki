# UO.ConnectedTime

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막으로 게임 세계에 정상 진입한 날짜와 시간을 반환합니다. 대기 또는 스크립트 일시 정지 뒤에 연결이 바뀌었는지 확인하고 작업을 이어 갈 때 사용합니다.

## 정확한 구문

```text
UO.ConnectedTime() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Decimal: 1899-12-30 이후의 일수이며 소수 부분은 시각입니다(OLE Automation date). 0은 이 세션 소유 프로세스가 아직 세계에 진입한 적 없다는 뜻입니다. 연결이 끊겨도 마지막 진입 시각은 유지됩니다. Boolean이나 경과 초가 아닙니다.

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

Decimal: 1899-12-30 이후의 일수이며 소수 부분은 시각입니다(OLE Automation date). 0은 이 세션 소유 프로세스가 아직 세계에 진입한 적 없다는 뜻입니다. 연결이 끊겨도 마지막 진입 시각은 유지됩니다. Boolean이나 경과 초가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `UpdateConnectionState`.

컴퓨터의 로컬 시계를 사용합니다. 차이에 86400을 곱하면 달력 기준 초가 되지만 시계나 시간대 변경으로 왜곡될 수 있습니다. 제한 시간에는 단조 증가 Timer()를 사용합니다. 여러 호출은 원자적 스냅샷이 아니며 시각은 고유 연결 ID도 아닙니다.


## 예제

### 첫 로그인 요청

```vb
# 첫 로그인 요청
#
# 마지막으로 게임 세계에 정상 진입한 날짜와 시간을 반환합니다. 대기 또는 스크립트 일시 정지 뒤에 연결이 바뀌었는지 확인하고 작업을 이어 갈 때 사용합니다.
#
# Decimal: 1899-12-30 이후의 일수이며 소수 부분은 시각입니다(OLE Automation date). 0은 이 세션 소유 프로세스가 아직 세계에 진입한 적
# 없다는 뜻입니다. 연결이 끊겨도 마지막 진입 시각은 유지됩니다. Boolean이나 경과 초가 아닙니다.

SUB Main()
    # 0은 이 프로세스에 진입 이력이 없음을 확인합니다. Connect는 저장된 프로필로 로그인만 요청합니다. 이미 종료된 연결의 복원은 의도적으로 하지 않습니다.
    # WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을
    # 켜지 않습니다.

    If UO.ConnectedTime() = 0 Then
        UO.Connect()
    End If
END SUB
```

**매개변수 및 실행 설명:**

- 0은 이 프로세스에 진입 이력이 없음을 확인합니다. Connect는 저장된 프로필로 로그인만 요청합니다. 이미 종료된 연결의 복원은 의도적으로 하지 않습니다.
- WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을 켜지 않습니다.

### 새 로그인 뒤 대기 중인 대상 취소

```vb
# 새 로그인 뒤 대기 중인 대상 취소
#
# 마지막으로 게임 세계에 정상 진입한 날짜와 시간을 반환합니다. 대기 또는 스크립트 일시 정지 뒤에 연결이 바뀌었는지 확인하고 작업을 이어 갈 때 사용합니다.
#
# Decimal: 1899-12-30 이후의 일수이며 소수 부분은 시각입니다(OLE Automation date). 0은 이 세션 소유 프로세스가 아직 세계에 진입한 적
# 없다는 뜻입니다. 연결이 끊겨도 마지막 진입 시각은 유지됩니다. Boolean이나 경과 초가 아닙니다.

SUB Main()
    # 30.0은 Timer 관찰 예산(초), 250은 WAIT 간격(밀리초)입니다. 진입 시각이 바뀌면 CancelWaitTarget으로 오래된 대기 대상을 지웁니다. 새
    # 진입이 없으면 취소하지 않고 끝납니다.
    # WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을
    # 켜지 않습니다.

    Dim login = UO.ConnectedTime()
    Dim started = Timer()
    While Timer() - started < 30.0
        If UO.Connected() AndAlso UO.ConnectedTime() <> login Then
            UO.CancelWaitTarget()
            Return
        End If
        WAIT(250)
    Wend
END SUB
```

**매개변수 및 실행 설명:**

- 30.0은 Timer 관찰 예산(초), 250은 WAIT 간격(밀리초)입니다. 진입 시각이 바뀌면 CancelWaitTarget으로 오래된 대기 대상을 지웁니다. 새 진입이 없으면 취소하지 않고 끝납니다.
- WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을 켜지 않습니다.

### 계속하기 전 연결 확인

```vb
# 계속하기 전 연결 확인
#
# 마지막으로 게임 세계에 정상 진입한 날짜와 시간을 반환합니다. 대기 또는 스크립트 일시 정지 뒤에 연결이 바뀌었는지 확인하고 작업을 이어 갈 때 사용합니다.
#
# Decimal: 1899-12-30 이후의 일수이며 소수 부분은 시각입니다(OLE Automation date). 0은 이 세션 소유 프로세스가 아직 세계에 진입한 적
# 없다는 뜻입니다. 연결이 끊겨도 마지막 진입 시각은 유지됩니다. Boolean이나 경과 초가 아닙니다.

SUB Main()
    # SameConnection(login)은 Boolean을 반환합니다. 시각을 저장하고 500밀리초 대기한 뒤 오프라인 또는 새 진입이면 계속하지 않습니다. 재확인이며
    # 미래의 서버 가용성을 보장하지 않습니다.
    # WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을
    # 켜지 않습니다.

    Dim login = UO.ConnectedTime()
    WAIT(500)
    If Not SameConnection(login) Then
        Return
    End If
    UO.AddToSystemJournal("Same connection; continue this batch")
END SUB

Function SameConnection(login) As Boolean
    Return login <> 0 AndAlso UO.Connected() AndAlso UO.ConnectedTime() = login
End Function
```

**매개변수 및 실행 설명:**

- SameConnection(login)은 Boolean을 반환합니다. 시각을 저장하고 500밀리초 대기한 뒤 오프라인 또는 새 진입이면 계속하지 않습니다. 재확인이며 미래의 서버 가용성을 보장하지 않습니다.
- WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을 켜지 않습니다.

---

[ru](API-UO-ConnectedTime) · [en](API-UO-ConnectedTime-en) · [uk](API-UO-ConnectedTime-uk) · [de](API-UO-ConnectedTime-de) · [fr](API-UO-ConnectedTime-fr) · [it](API-UO-ConnectedTime-it) · [es](API-UO-ConnectedTime-es) · [zh-tw](API-UO-ConnectedTime-zh-tw) · [ja](API-UO-ConnectedTime-ja) · [ko](API-UO-ConnectedTime-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
