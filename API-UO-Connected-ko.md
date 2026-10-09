# UO.Connected

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 세션이 게임 세계에 진입했고 게임 연결이 열려 있는지 확인합니다. 캐릭터 동작 전이나 로그인 대기에 사용합니다.

## 정확한 구문

```text
UO.Connected() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer. 플레이어, 로드된 맵, 활성 게임 소켓이 모두 있어야 1이며 아니면 0입니다. 열린 창, 캐릭터 목록, 로그인 중 TCP만으로는 부족합니다. Integer Boolean: 1 = TRUE, 0 = FALSE입니다. 숫자 또는 따옴표 없는 논리 상수와 비교할 수 있습니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 인수가 없습니다. serial, type, 이름, IP를 전달하지 않습니다. UO.Online(), UO.Connected(), UO.IsOnline()은 같은 조건을 확인합니다. 다른 프로필이 아닌 이 세션 소유자의 상태입니다.
- 로컬 상태만 읽습니다. ping, 연결, 스크립트 재개, 인터넷 확인을 하지 않습니다. 읽은 뒤 연결이 바뀔 수 있으며 1이 다음 동작의 성공을 보장하지 않습니다.
- WAIT는 밀리초를 받습니다. 끊김 자동 일시 정지와 수동 정지는 예제 실행을 지연시키며 재개 후에야 시간을 확인합니다. 이 조회 명령은 정지를 해제하거나 자동 재접속을 켜지 않습니다.

### 내부 함수: 호출부터 결과까지

실제 C# 내부 단계입니다. ReadState는 예제에 완전하게 정의된 보조 함수이며 숨겨진 내장 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

`UO.Connected()` → `bridge.IsOnline()`.

인수가 없습니다. serial, type, 이름, IP를 전달하지 않습니다. UO.Online(), UO.Connected(), UO.IsOnline()은 같은 조건을 확인합니다. 다른 프로필이 아닌 이 세션 소유자의 상태입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `ExecuteClientApiCompatibility`.

#### 2. IsOnline

IsOnline은 세션 스레드에서 World.InGame && NetClient.Socket.IsConnected를 평가합니다. World.InGame에는 Player와 Map이 필요합니다. 결과는 1 또는 0입니다.

Invoke는 게임 스레드에서 읽습니다. 작업 스레드는 관리자의 처리를 기다리며 스크립트 취소가 대기를 중단합니다. 추가 지연이나 네트워크 요청은 없습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `IsOnline`.

로컬 상태만 읽습니다. ping, 연결, 스크립트 재개, 인터넷 확인을 하지 않습니다. 읽은 뒤 연결이 바뀔 수 있으며 1이 다음 동작의 성공을 보장하지 않습니다.


## 예제

### 오프라인에서 기술 사용 금지

```vb
# 오프라인에서 기술 사용 금지
#
# 현재 세션이 게임 세계에 진입했고 게임 연결이 열려 있는지 확인합니다. 캐릭터 동작 전이나 로그인 대기에 사용합니다.
#
# Integer. 플레이어, 로드된 맵, 활성 게임 소켓이 모두 있어야 1이며 아니면 0입니다. 열린 창, 캐릭터 목록, 로그인 중 TCP만으로는 부족합니다.
# Integer Boolean: 1 = TRUE, 0 = FALSE입니다. 숫자 또는 따옴표 없는 논리 상수와 비교할 수 있습니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # FALSE는 0입니다. RETURN은 UseSkill 전에 Main을 끝냅니다. Hiding은 UseSkill의 유일한 인수인 기술 이름입니다. 1이면 사용만 요청하며
    # 성공은 캐릭터와 서버에 달려 있습니다.
    # 로컬 상태만 읽습니다. ping, 연결, 스크립트 재개, 인터넷 확인을 하지 않습니다. 읽은 뒤 연결이 바뀔 수 있으며 1이 다음 동작의 성공을 보장하지 않습니다.

    If UO.Connected() = FALSE Then
        Return
    End If
    UO.UseSkill("Hiding")
END SUB
```

**매개변수 및 실행 설명:**

- FALSE는 0입니다. RETURN은 UseSkill 전에 Main을 끝냅니다. Hiding은 UseSkill의 유일한 인수인 기술 이름입니다. 1이면 사용만 요청하며 성공은 캐릭터와 서버에 달려 있습니다.
- 로컬 상태만 읽습니다. ping, 연결, 스크립트 재개, 인터넷 확인을 하지 않습니다. 읽은 뒤 연결이 바뀔 수 있으며 1이 다음 동작의 성공을 보장하지 않습니다.

### 오프라인이면 연결 요청

```vb
# 오프라인이면 연결 요청
#
# 현재 세션이 게임 세계에 진입했고 게임 연결이 열려 있는지 확인합니다. 캐릭터 동작 전이나 로그인 대기에 사용합니다.
#
# Integer. 플레이어, 로드된 맵, 활성 게임 소켓이 모두 있어야 1이며 아니면 0입니다. 열린 창, 캐릭터 목록, 로그인 중 TCP만으로는 부족합니다.
# Integer Boolean: 1 = TRUE, 0 = FALSE입니다. 숫자 또는 따옴표 없는 논리 상수와 비교할 수 있습니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # 0과의 비교는 연결 상태이며 자동 재접속 설정이 아닙니다. 인수 없는 Connect는 저장 설정을 사용하고 진입 완료를 기다리지 않습니다. 로그인 중 반복 요청은 새
    # 세션을 만들면 안 됩니다.
    # 로컬 상태만 읽습니다. ping, 연결, 스크립트 재개, 인터넷 확인을 하지 않습니다. 읽은 뒤 연결이 바뀔 수 있으며 1이 다음 동작의 성공을 보장하지 않습니다.

    If UO.Connected() = 0 Then
        UO.Connect()
    End If
END SUB
```

**매개변수 및 실행 설명:**

- 0과의 비교는 연결 상태이며 자동 재접속 설정이 아닙니다. 인수 없는 Connect는 저장 설정을 사용하고 진입 완료를 기다리지 않습니다. 로그인 중 반복 요청은 새 세션을 만들면 안 됩니다.
- 로컬 상태만 읽습니다. ping, 연결, 스크립트 재개, 인터넷 확인을 하지 않습니다. 읽은 뒤 연결이 바뀔 수 있으며 1이 다음 동작의 성공을 보장하지 않습니다.

### 제한 시간을 두고 세계 대기

```vb
# 제한 시간을 두고 세계 대기
#
# 현재 세션이 게임 세계에 진입했고 게임 연결이 열려 있는지 확인합니다. 캐릭터 동작 전이나 로그인 대기에 사용합니다.
#
# Integer. 플레이어, 로드된 맵, 활성 게임 소켓이 모두 있어야 1이며 아니면 0입니다. 열린 창, 캐릭터 목록, 로그인 중 TCP만으로는 부족합니다.
# Integer Boolean: 1 = TRUE, 0 = FALSE입니다. 숫자 또는 따옴표 없는 논리 상수와 비교할 수 있습니다.
#
# 논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF
# result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에
# 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

SUB Main()
    # WaitForWorld(timeoutMs)는 완전히 정의된 사용자 함수입니다. 5000은 예산(밀리초), WAIT(50)은 확인 간격입니다. 음수는 FALSE, 0은
    # 이미 준비된 세계만 허용합니다. Timer는 초이므로 1000을 곱합니다. 자동 일시 정지를 미리 꺼야 하며 켜져 있으면 Main이 종료됩니다. 함수는 Connect를
    # 부르지 않으며 시간 만료로 진행 중 로그인을 취소하지 않습니다.
    # 로컬 상태만 읽습니다. ping, 연결, 스크립트 재개, 인터넷 확인을 하지 않습니다. 읽은 뒤 연결이 바뀔 수 있으며 1이 다음 동작의 성공을 보장하지 않습니다.

    If UO.GetPauseScriptOnDisconnectStatus() Then
        Return
    End If
    If WaitForWorld(5000) Then
        UO.UseSkill("Hiding")
    End If
END SUB

Function WaitForWorld(timeoutMs) As Boolean
    If timeoutMs < 0 Then
        Return FALSE
    End If
    Dim started = Timer()
    While Not UO.Connected()
        If (Timer() - started) * 1000.0 >= timeoutMs Then
            Return FALSE
        End If
        WAIT(50)
    Wend
    Return TRUE
End Function
```

**매개변수 및 실행 설명:**

- WaitForWorld(timeoutMs)는 완전히 정의된 사용자 함수입니다. 5000은 예산(밀리초), WAIT(50)은 확인 간격입니다. 음수는 FALSE, 0은 이미 준비된 세계만 허용합니다. Timer는 초이므로 1000을 곱합니다. 자동 일시 정지를 미리 꺼야 하며 켜져 있으면 Main이 종료됩니다. 함수는 Connect를 부르지 않으며 시간 만료로 진행 중 로그인을 취소하지 않습니다.
- 로컬 상태만 읽습니다. ping, 연결, 스크립트 재개, 인터넷 확인을 하지 않습니다. 읽은 뒤 연결이 바뀔 수 있으며 1이 다음 동작의 성공을 보장하지 않습니다.

---

[ru](API-UO-Connected) · [en](API-UO-Connected-en) · [uk](API-UO-Connected-uk) · [de](API-UO-Connected-de) · [fr](API-UO-Connected-fr) · [it](API-UO-Connected-it) · [es](API-UO-Connected-es) · [zh-tw](API-UO-Connected-zh-tw) · [ja](API-UO-Connected-ja) · [ko](API-UO-Connected-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
