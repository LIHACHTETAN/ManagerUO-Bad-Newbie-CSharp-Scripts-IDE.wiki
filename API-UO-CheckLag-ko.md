# UO.CheckLag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

제한 시간 안에 새 게임 서버 응답이 오는지 확인합니다. 네트워크 지연 후 스크립트를 계속할지 판단하는 용도입니다.

## 정확한 구문

```text
UO.CheckLag() -> Integer
UO.CheckLag(timeout:Any, retries:Any) -> Integer
UO.CheckLag(timeoutMS:Any) -> Any
```

## 매개변수

- `timeout` — timeout / timeoutMS: 시도당 대기 밀리초를 Integer로 변환하며 최솟값은 0입니다. 0에서도 요청을 보낼 수 있지만 기다리지 않으며 무한 대기가 아닙니다.
- `timeoutMS` — timeout / timeoutMS: 시도당 대기 밀리초를 Integer로 변환하며 최솟값은 0입니다. 0에서도 요청을 보낼 수 있지만 기다리지 않으며 무한 대기가 아닙니다.
- `retries` — retries는 추가 재시도가 아니라 총 시도 횟수입니다. Integer, 최솟값 1. (250, 3)은 각 250밀리초로 최대 세 번이며 첫 성공에서 끝납니다.

## 반환값

Integer Boolean: 1 = TRUE는 새 응답, 0 = FALSE는 요청 불가 또는 시간 초과입니다. 인수 하나의 Any 형식도 실제로 이 Integer를 반환하며 지연값이나 시도 횟수가 아닙니다.

## 동작

- CheckLag(): 한 번, 최대 10000밀리초. CheckLag(timeoutMS): 지정 시간으로 한 번. CheckLag(timeout, retries): 성공하거나 총 횟수를 소진할 때까지 반복합니다.
- 대기는 호출 스크립트를 지연할 뿐 게임 동작 성공을 확인하지 않습니다. 재연결이나 네트워크 설정 변경은 없습니다. 서버가 echo를 무시할 수 있어 실패만으로 단절을 증명하지 못합니다. 시간은 스케줄링에도 영향을 받습니다. 매 프레임 호출하지 마세요. 스크립트를 멈추면 대기도 중단됩니다.
- [UO.GetPing](API-UO-GetPing-ko) · [UO.CheckLag](API-UO-CheckLag-ko) · [UO.IsOnline](API-UO-IsOnline-ko)

### 내부 함수: 호출부터 결과까지

제한 시간 안에 새 게임 서버 응답이 오는지 확인합니다. 네트워크 지연 후 스크립트를 계속할지 판단하는 용도입니다.

#### 1. CheckLag

timeout, retries

CheckLag(): 한 번, 최대 10000밀리초. CheckLag(timeoutMS): 지정 시간으로 한 번. CheckLag(timeout, retries): 성공하거나 총 횟수를 소진할 때까지 반복합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `CheckLag`.

#### 2. TryProbeServerPing

timeoutMs

TryProbeServerPing은 게임 스레드에서 월드와 연결을 검사하고 SendPingProbe로 토큰을 보냅니다. 최대 10밀리초의 Wait로 해당 토큰의 응답 세대 변경을 기다립니다. PingReceived가 ServerPing을 갱신하며 시간 초과 때 이전 성공값으로 대체하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `TryProbeServerPing`.

#### 3. PingReceived

idx

TryProbeServerPing은 게임 스레드에서 월드와 연결을 검사하고 SendPingProbe로 토큰을 보냅니다. 최대 10밀리초의 Wait로 해당 토큰의 응답 세대 변경을 기다립니다. PingReceived가 ServerPing을 갱신하며 시간 초과 때 이전 성공값으로 대체하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Network/NetStatistics.cs`; 함수 `PingReceived`.

대기는 호출 스크립트를 지연할 뿐 게임 동작 성공을 확인하지 않습니다. 재연결이나 네트워크 설정 변경은 없습니다. 서버가 echo를 무시할 수 있어 실패만으로 단절을 증명하지 못합니다. 시간은 스케줄링에도 영향을 받습니다. 매 프레임 호출하지 마세요. 스크립트를 멈추면 대기도 중단됩니다.


## 예제

### CheckLag — 1

```vb
# CheckLag — 1
#
# 제한 시간 안에 새 게임 서버 응답이 오는지 확인합니다. 네트워크 지연 후 스크립트를 계속할지 판단하는 용도입니다.
#
# Integer Boolean: 1 = TRUE는 새 응답, 0 = FALSE는 요청 불가 또는 시간 초과입니다. 인수 하나의 Any 형식도 실제로 이 Integer를
# 반환하며 지연값이나 시도 횟수가 아닙니다.

SUB Main()
    # 인수가 없으면 최대 10초 기다립니다. TRUE는 새 echo입니다. Hiding은 별도 요청이며 게임 규칙으로 거부될 수 있습니다.

    IF UO.CheckLag() = TRUE THEN
        UO.UseSkill("Hiding")
    ELSE
        UO.Print("No fresh server response")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없으면 최대 10초 기다립니다. TRUE는 새 echo입니다. Hiding은 별도 요청이며 게임 규칙으로 거부될 수 있습니다.

### CheckLag — 2

```vb
# CheckLag — 2
#
# 제한 시간 안에 새 게임 서버 응답이 오는지 확인합니다. 네트워크 지연 후 스크립트를 계속할지 판단하는 용도입니다.
#
# Integer Boolean: 1 = TRUE는 새 응답, 0 = FALSE는 요청 불가 또는 시간 초과입니다. 인수 하나의 Any 형식도 실제로 이 Integer를
# 반환하며 지연값이나 시도 횟수가 아닙니다.

SUB Main()
    # 250은 시도당 대기, 3은 총 횟수입니다. 성공하면 재시도를 끝내고 0이면 다음 동작을 하지 않습니다. 250밀리초 측정값이나 추가 세 번이 아닙니다.

    VAR responsive = UO.CheckLag(250, 3)
    IF responsive = 0 THEN
        UO.Print("No response after the allowed attempts")
        RETURN
    END IF
    UO.Print("Fresh response received; the script can continue")
END SUB
```

**매개변수 및 실행 설명:**

- 250은 시도당 대기, 3은 총 횟수입니다. 성공하면 재시도를 끝내고 0이면 다음 동작을 하지 않습니다. 250밀리초 측정값이나 추가 세 번이 아닙니다.

### CheckLag — 3

```vb
# CheckLag — 3
#
# 제한 시간 안에 새 게임 서버 응답이 오는지 확인합니다. 네트워크 지연 후 스크립트를 계속할지 판단하는 용도입니다.
#
# Integer Boolean: 1 = TRUE는 새 응답, 0 = FALSE는 요청 불가 또는 시간 초과입니다. 인수 하나의 Any 형식도 실제로 이 Integer를
# 반환하며 지연값이나 시도 횟수가 아닙니다.

SUB Main()
    # CanContinue(timeoutMs, attempts)는 UO.IsOnline 후 새 응답을 확인합니다. 이 조건식에서 FALSE = 0입니다. 500밀리초와 두
    # 번은 별도 인수이며 자동 재연결은 없습니다.

    IF NOT CanContinue(500, 2) THEN
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB

FUNCTION CanContinue(timeoutMs, attempts)
    IF UO.IsOnline() = FALSE THEN
        RETURN FALSE
    END IF
    RETURN UO.CheckLag(timeoutMs, attempts) = TRUE
END FUNCTION
```

**매개변수 및 실행 설명:**

- CanContinue(timeoutMs, attempts)는 UO.IsOnline 후 새 응답을 확인합니다. 이 조건식에서 FALSE = 0입니다. 500밀리초와 두 번은 별도 인수이며 자동 재연결은 없습니다.

---

[ru](API-UO-CheckLag) · [en](API-UO-CheckLag-en) · [uk](API-UO-CheckLag-uk) · [de](API-UO-CheckLag-de) · [fr](API-UO-CheckLag-fr) · [it](API-UO-CheckLag-it) · [es](API-UO-CheckLag-es) · [zh-tw](API-UO-CheckLag-zh-tw) · [ja](API-UO-CheckLag-ja) · [ko](API-UO-CheckLag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
