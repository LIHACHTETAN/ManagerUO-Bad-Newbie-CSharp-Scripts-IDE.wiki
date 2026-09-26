# UO.Wait

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 스크립트를 지정한 밀리초 동안 대기시킵니다. 반복 상태 확인 사이에 넣어 쉬지 않고 도는 반복문을 방지합니다.

## 정확한 구문

```text
UO.Wait(WaitTimeMS:Any) -> Unit
```

## 매개변수

- `WaitTimeMS` — 정수 밀리초입니다. 1000은 1초이며 0..2147483647을 사용하세요. 걸음 수, 초 또는 서버 확인 제한 시간이 아닙니다.

## 반환값

Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 지연이 끝났다고 아이템 이동, 주문 완료, 접속 성공이 확인되는 것은 아닙니다. 상태를 별도로 확인하세요.

## 동작

- 현재 프로시저가 기다리는 동안 게임과 다른 스크립트는 계속 실행됩니다. 스크립트 취소는 취소 토큰으로 대기를 중단합니다. 시스템 스케줄링과 처리기 때문에 실제 시간이 늘 수 있으며 정확한 프레임 간격은 보장하지 않습니다. 비동기 작업에는 Basic의 Delay와 Await도 사용할 수 있습니다.
- UO.Wait는 양수 시간을 최대 25밀리초 단위로 나누고 그 사이에 UO 이벤트를 확인합니다. 내장 wait와 sleep은 같은 Basic 함수로 기존 엔진 타이머와 callback을 처리하지만 이전 UO 이벤트를 직접 전달하지 않습니다. UO.SetEvent를 쓰는 스크립트에서는 완전히 같은 명령이 아닙니다.
- 0은 실제 지연을 만들지 않으므로 빠른 반복문의 간격 조절에 적합하지 않습니다. 음수는 무한 대기를 뜻하지 않습니다. UO.Wait는 0으로 바꾸고 wait/sleep은 활성 callback이 있을 때 음수를 거부할 수 있으며, 없으면 클라이언트에서 기다리지 않습니다. 음수가 아닌 값만 사용하세요.
- [Basic.WaitUntil](API-Basic-WaitUntil) · [Basic.Timers](API-Basic-Timers) · [Delay](API-Delay)

### 내부 함수: 호출부터 결과까지

현재 스크립트를 지정한 밀리초 동안 대기시킵니다. 반복 상태 확인 사이에 넣어 쉬지 않고 도는 반복문을 방지합니다.

#### 1. WaitWithEvents

정수 밀리초입니다. 1000은 1초이며 0..2147483647을 사용하세요. 걸음 수, 초 또는 서버 확인 제한 시간이 아닙니다.

UO.Wait는 양수 시간을 최대 25밀리초 단위로 나누고 그 사이에 UO 이벤트를 확인합니다. 내장 wait와 sleep은 같은 Basic 함수로 기존 엔진 타이머와 callback을 처리하지만 이전 UO 이벤트를 직접 전달하지 않습니다. UO.SetEvent를 쓰는 스크립트에서는 완전히 같은 명령이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `WaitWithEvents`.

#### 2. Wait

정수 밀리초입니다. 1000은 1초이며 0..2147483647을 사용하세요. 걸음 수, 초 또는 서버 확인 제한 시간이 아닙니다.

UO.Wait는 양수 시간을 최대 25밀리초 단위로 나누고 그 사이에 UO 이벤트를 확인합니다. 내장 wait와 sleep은 같은 Basic 함수로 기존 엔진 타이머와 callback을 처리하지만 이전 UO 이벤트를 직접 전달하지 않습니다. UO.SetEvent를 쓰는 스크립트에서는 완전히 같은 명령이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `Wait`.

#### 3. WaitWithTimers

현재 프로시저가 기다리는 동안 게임과 다른 스크립트는 계속 실행됩니다. 스크립트 취소는 취소 토큰으로 대기를 중단합니다. 시스템 스케줄링과 처리기 때문에 실제 시간이 늘 수 있으며 정확한 프레임 간격은 보장하지 않습니다. 비동기 작업에는 Basic의 Delay와 Await도 사용할 수 있습니다.

0은 실제 지연을 만들지 않으므로 빠른 반복문의 간격 조절에 적합하지 않습니다. 음수는 무한 대기를 뜻하지 않습니다. UO.Wait는 0으로 바꾸고 wait/sleep은 활성 callback이 있을 때 음수를 거부할 수 있으며, 없으면 클라이언트에서 기다리지 않습니다. 음수가 아닌 값만 사용하세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/Interpreter.Timers.cs`; 함수 `WaitWithTimers`.

#### 4. Wait

정수 밀리초입니다. 1000은 1초이며 0..2147483647을 사용하세요. 걸음 수, 초 또는 서버 확인 제한 시간이 아닙니다.

현재 프로시저가 기다리는 동안 게임과 다른 스크립트는 계속 실행됩니다. 스크립트 취소는 취소 토큰으로 대기를 중단합니다. 시스템 스케줄링과 처리기 때문에 실제 시간이 늘 수 있으며 정확한 프레임 간격은 보장하지 않습니다. 비동기 작업에는 Basic의 Delay와 Await도 사용할 수 있습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 함수 `Wait`.




## 예제

### UO.Wait — 1

```vb
# UO.Wait — 1
#
# 현재 스크립트를 지정한 밀리초 동안 대기시킵니다. 반복 상태 확인 사이에 넣어 쉬지 않고 도는 반복문을 방지합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 지연이 끝났다고 아이템 이동, 주문 완료, 접속 성공이 확인되는 것은 아닙니다. 상태를 별도로 확인하세요.

SUB Main()
    # 250은 0.25초입니다. 다음 명령은 대기 뒤 실행됩니다. Delay complete는 예제 문자열이지 반환값이 아닙니다.

    UO.Wait(250)
    UO.Print("Delay complete")
END SUB
```

**매개변수 및 실행 설명:**

- 250은 0.25초입니다. 다음 명령은 대기 뒤 실행됩니다. Delay complete는 예제 문자열이지 반환값이 아닙니다.

### UO.Wait — 2

```vb
# UO.Wait — 2
#
# 현재 스크립트를 지정한 밀리초 동안 대기시킵니다. 반복 상태 확인 사이에 넣어 쉬지 않고 도는 반복문을 방지합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 지연이 끝났다고 아이템 이동, 주문 완료, 접속 성공이 확인되는 것은 아닙니다. 상태를 별도로 확인하세요.

SUB Main()
    # WaitForOnline은 여기서 완전히 정의됩니다. 20은 250밀리초 대기를 최대 20회 허용합니다. 각 대기 전과 마지막 대기 후 연결을 확인합니다. 보조 함수는
    # Connected(1/0)를 반환하지만 대기 명령은 값을 반환하거나 연결하지 않습니다.

    RETURN WaitForOnline(20)
END SUB

SUB WaitForOnline(checks)
    WHILE checks > 0
        IF UO.Connected() THEN
            RETURN 1
        END IF
        UO.Wait(250)
        checks = checks - 1
    WEND
    RETURN UO.Connected()
END SUB
```

**매개변수 및 실행 설명:**

- WaitForOnline은 여기서 완전히 정의됩니다. 20은 250밀리초 대기를 최대 20회 허용합니다. 각 대기 전과 마지막 대기 후 연결을 확인합니다. 보조 함수는 Connected(1/0)를 반환하지만 대기 명령은 값을 반환하거나 연결하지 않습니다.

### UO.Wait — 3

```vb
# UO.Wait — 3
#
# 현재 스크립트를 지정한 밀리초 동안 대기시킵니다. 반복 상태 확인 사이에 넣어 쉬지 않고 도는 반복문을 방지합니다.
#
# Unit: 반환값이 없습니다. 별도 줄에서 호출하세요. 지연이 끝났다고 아이템 이동, 주문 완료, 접속 성공이 확인되는 것은 아닙니다. 상태를 별도로 확인하세요.

SUB Main()
    # 반복문은 무게를 정확히 세 번 읽고 사이에 500밀리초 대기를 두 번 합니다. 마지막 대기는 없습니다. 첫 읽기와 무게 변경 때만 출력합니다. previous는 비교용
    # 값이며 게임 무게를 설정하지 않습니다.

    VAR previous = -1
    VAR checks = 0
    WHILE checks < 3
        VAR weight = UO.Weight()
        IF weight <> previous THEN
            UO.Print("Weight: " + CStr(weight))
            previous = weight
        END IF
        checks = checks + 1
        IF checks < 3 THEN
            UO.Wait(500)
        END IF
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- 반복문은 무게를 정확히 세 번 읽고 사이에 500밀리초 대기를 두 번 합니다. 마지막 대기는 없습니다. 첫 읽기와 무게 변경 때만 출력합니다. previous는 비교용 값이며 게임 무게를 설정하지 않습니다.

[Русский](API-UO-Wait) · [English](API-UO-Wait-en) · [Українська](API-UO-Wait-uk) · [Deutsch](API-UO-Wait-de) · [Français](API-UO-Wait-fr) · [Italiano](API-UO-Wait-it) · [Español](API-UO-Wait-es) · [繁體中文](API-UO-Wait-zh-tw) · [日本語](API-UO-Wait-ja) · [한국어](API-UO-Wait-ko)
