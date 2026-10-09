# UO.GetPing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

게임 서버 응답 지연을 읽습니다. 인수가 없으면 마지막 측정값, 제한 시간을 주면 새 응답을 요청합니다.

## 정확한 구문

```text
UO.GetPing() -> Integer
UO.GetPing(timeout:Any) -> Integer
```

## 매개변수

- `timeout` — timeout / timeoutMS: 시도당 대기 밀리초를 Integer로 변환하며 최솟값은 0입니다. 0에서도 요청을 보낼 수 있지만 기다리지 않으며 무한 대기가 아닙니다.

## 반환값

Integer 밀리초입니다. >= 0은 측정값이며 0밀리초도 유효합니다. -1은 이용 불가이며 시간 지정 시 요청 불가 또는 응답 시간 초과입니다. Boolean이 아니므로 0은 실패, -1은 성공이라는 뜻이 아닙니다.

## 동작

- GetPing()은 전송하지 않고 최신 ServerPing을 즉시 읽습니다. 오래된 값은 현재 정상 연결의 증거가 아닙니다. 서버 echo이며 표시기의 평활값/TCP 대체값이나 ICMP Ping(host)가 아닙니다. GetPing(timeout)은 새 응답을 기다린 뒤 최신 서버 측정값을 읽습니다.
- 대기는 호출 스크립트를 지연할 뿐 게임 동작 성공을 확인하지 않습니다. 재연결이나 네트워크 설정 변경은 없습니다. 서버가 echo를 무시할 수 있어 실패만으로 단절을 증명하지 못합니다. 시간은 스케줄링에도 영향을 받습니다. 매 프레임 호출하지 마세요. 스크립트를 멈추면 대기도 중단됩니다.
- [UO.GetPing](API-UO-GetPing-ko) · [UO.CheckLag](API-UO-CheckLag-ko) · [UO.IsOnline](API-UO-IsOnline-ko)

### 내부 함수: 호출부터 결과까지

게임 서버 응답 지연을 읽습니다. 인수가 없으면 마지막 측정값, 제한 시간을 주면 새 응답을 요청합니다.

#### 1. GetPing

timeout

GetPing()은 전송하지 않고 최신 ServerPing을 즉시 읽습니다. 오래된 값은 현재 정상 연결의 증거가 아닙니다. 서버 echo이며 표시기의 평활값/TCP 대체값이나 ICMP Ping(host)가 아닙니다. GetPing(timeout)은 새 응답을 기다린 뒤 최신 서버 측정값을 읽습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `GetPing`.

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

### GetPing — 1

```vb
# GetPing — 1
#
# 게임 서버 응답 지연을 읽습니다. 인수가 없으면 마지막 측정값, 제한 시간을 주면 새 응답을 요청합니다.
#
# Integer 밀리초입니다. >= 0은 측정값이며 0밀리초도 유효합니다. -1은 이용 불가이며 시간 지정 시 요청 불가 또는 응답 시간 초과입니다. Boolean이
# 아니므로 0은 실패, -1은 성공이라는 뜻이 아닙니다.

SUB Main()
    # 추가 통신 없이 캐시를 읽습니다. 250밀리초 기준으로 스크립트를 50 또는 200밀리초 대기시키며 알 수 없는 값은 따로 처리합니다. 예시 값이며 공통 서버 제한이
    # 아닙니다.

    VAR pingMs = UO.GetPing()
    IF pingMs < 0 THEN
        UO.Print("No server latency sample")
        RETURN
    END IF
    VAR delayMs = 50
    IF pingMs > 250 THEN
        delayMs = 200
    END IF
    WAIT(delayMs)
END SUB
```

**매개변수 및 실행 설명:**

- 추가 통신 없이 캐시를 읽습니다. 250밀리초 기준으로 스크립트를 50 또는 200밀리초 대기시키며 알 수 없는 값은 따로 처리합니다. 예시 값이며 공통 서버 제한이 아닙니다.

### GetPing — 2

```vb
# GetPing — 2
#
# 게임 서버 응답 지연을 읽습니다. 인수가 없으면 마지막 측정값, 제한 시간을 주면 새 응답을 요청합니다.
#
# Integer 밀리초입니다. >= 0은 측정값이며 0밀리초도 유효합니다. -1은 이용 불가이며 시간 지정 시 요청 불가 또는 응답 시간 초과입니다. Boolean이
# 아니므로 0은 실패, -1은 성공이라는 뜻이 아닙니다.

SUB Main()
    # 1000은 새 응답을 기다릴 밀리초입니다. -1이면 절차를 끝냅니다. 측정 성공 뒤 Hiding을 별도로 요청하지만 echo가 기술 성공을 뜻하지는 않습니다.

    VAR pingMs = UO.GetPing(1000)
    IF pingMs = -1 THEN
        UO.Print("No fresh server response")
        RETURN
    END IF
    UO.UseSkill("Hiding")
END SUB
```

**매개변수 및 실행 설명:**

- 1000은 새 응답을 기다릴 밀리초입니다. -1이면 절차를 끝냅니다. 측정 성공 뒤 Hiding을 별도로 요청하지만 echo가 기술 성공을 뜻하지는 않습니다.

### GetPing — 3

```vb
# GetPing — 3
#
# 게임 서버 응답 지연을 읽습니다. 인수가 없으면 마지막 측정값, 제한 시간을 주면 새 응답을 요청합니다.
#
# Integer 밀리초입니다. >= 0은 측정값이며 0밀리초도 유효합니다. -1은 이용 불가이며 시간 지정 시 요청 불가 또는 응답 시간 초과입니다. Boolean이
# 아니므로 0은 실패, -1은 성공이라는 뜻이 아닙니다.

SUB Main()
    # MeanPing(samples, timeoutMs) 전체 코드입니다. 각 500밀리초로 세 번 시도하며 실패값은 평균에서 빼고 성공이 없으면 -1을 반환합니다.
    # samples는 1–10, WAIT(100)으로 요청 간격을 둡니다.

    VAR meanMs = MeanPing(3, 500)
    IF meanMs < 0 THEN
        UO.Print("No successful samples")
    ELSE
        UO.Print("Measured mean, ms: " + CStr(meanMs))
    END IF
END SUB

FUNCTION MeanPing(samples, timeoutMs)
    IF samples < 1 OR samples > 10 THEN
        RETURN -1
    END IF
    VAR total = 0
    VAR count = 0
    FOR VAR i = 1 TO samples
        VAR current = UO.GetPing(timeoutMs)
        IF current >= 0 THEN
            total = total + current
            count = count + 1
        END IF
        WAIT(100)
    NEXT
    IF count = 0 THEN
        RETURN -1
    END IF
    RETURN total / count
END FUNCTION
```

**매개변수 및 실행 설명:**

- MeanPing(samples, timeoutMs) 전체 코드입니다. 각 500밀리초로 세 번 시도하며 실패값은 평균에서 빼고 성공이 없으면 -1을 반환합니다. samples는 1–10, WAIT(100)으로 요청 간격을 둡니다.

---

[ru](API-UO-GetPing) · [en](API-UO-GetPing-en) · [uk](API-UO-GetPing-uk) · [de](API-UO-GetPing-de) · [fr](API-UO-GetPing-fr) · [it](API-UO-GetPing-it) · [es](API-UO-GetPing-es) · [zh-tw](API-UO-GetPing-zh-tw) · [ja](API-UO-GetPing-ja) · [ko](API-UO-GetPing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
