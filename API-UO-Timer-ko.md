# UO.Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

runtime의 경과 시간을 0.1초 단위로 읽어 자체 지연이나 동작 시각 표시에 사용합니다.

## 정확한 구문

```text
UO.Timer() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 0..2147483647. 한 단위는 100ms이며 399ms는 3입니다. 시간 측정값이지 Boolean이나 남은 재사용 대기시간이 아닙니다.

## 동작

- 매개변수나 인수 있는 형식은 없습니다. 빈 괄호는 시간만 읽으며 대기, 타이머 생성, 게임 패킷 전송을 하지 않습니다.
- 시작점은 이 runtime 인스턴스에 속합니다. 새로 시작한 프로시저는 새 시계를 받을 수 있습니다. 다른 실행의 값을 비교하거나 절대 날짜로 저장하지 마세요. WAIT와 스크립트 일시 정지 중에도 실제 시간은 흐릅니다.
- UO.Timer(): 0.1초, Now(): 밀리초, Timer(): Decimal 초입니다. 두 측정 모두 같은 함수를 쓰세요. 같은 이름의 Visual Basic 함수와 의미가 다릅니다.
- 0.1초 미만 부분을 버립니다. 약 2485.5일 후 2147483647에서 멈추며 넘쳐서 순환하지 않습니다.
- 자체 지연을 측정할 뿐 서버 스킬/주문 재사용 대기시간이나 성공 확인이 아닙니다. 이동이나 스크립트에 대한 서버 제한을 우회하지 않습니다.

### 내부 함수: 호출부터 결과까지

실제 내부 C# 처리 단계입니다. 예제의 보조 함수는 완전히 정의된 사용자 함수이며 추가 runtime 명령이 아닙니다.

#### 1. Timer

floor(max(0, min(2147483647, 경과 밀리초 / 100))).

Integer 0..2147483647. 한 단위는 100ms이며 399ms는 3입니다. 시간 측정값이지 Boolean이나 남은 재사용 대기시간이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `Timer`.

RealTimeSource 생성자가 Stopwatch를 시작합니다. get_SinceStart는 컴퓨터 달력 시계 변경과 무관한 단조 경과 시간을 반환합니다. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 시작점은 이 runtime 인스턴스에 속합니다. 새로 시작한 프로시저는 새 시계를 받을 수 있습니다. 다른 실행의 값을 비교하거나 절대 날짜로 저장하지 마세요. WAIT와 스크립트 일시 정지 중에도 실제 시간은 흐릅니다.


## 예제

### 작업 소요 시간 측정

```vb
# 작업 소요 시간 측정
#
# runtime의 경과 시간을 0.1초 단위로 읽어 자체 지연이나 동작 시각 표시에 사용합니다.
#
# Integer 0..2147483647. 한 단위는 100ms이며 399ms는 3입니다. 시간 측정값이지 Boolean이나 남은 재사용 대기시간이 아닙니다.

SUB Main()
    # WAIT(250)은 250ms를 요청하지만 실제 지연은 더 길 수 있습니다. 두 측정값 차이를 10.0으로 나누면 초입니다. UO.Timer의 해상도는 100ms입니다.

    VAR started = UO.Timer()
    WAIT(250)
    VAR elapsed = UO.Timer() - started
    VAR seconds = elapsed / 10.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**매개변수 및 실행 설명:**

- WAIT(250)은 250ms를 요청하지만 실제 지연은 더 길 수 있습니다. 두 측정값 차이를 10.0으로 나누면 초입니다. UO.Timer의 해상도는 100ms입니다.

### 이미 요청한 타깃 커서를 최대 약 3초 기다리기

```vb
# 이미 요청한 타깃 커서를 최대 약 3초 기다리기
#
# runtime의 경과 시간을 0.1초 단위로 읽어 자체 지연이나 동작 시각 표시에 사용합니다.
#
# Integer 0..2147483647. 한 단위는 100ms이며 399ms는 3입니다. 시간 측정값이지 Boolean이나 남은 재사용 대기시간이 아닙니다.

SUB Main()
    # 제한 30은 이 함수의 단위입니다. WAIT(50)이 검사 사이 실행을 양보합니다. UO.Targeting은 커서를 확인하며 예제는 주문이나 타깃 선택을 하지 않습니다.
    # 커서가 나타나지 않아도 루프는 끝납니다.
    # 추가 포화 검사는 Integer 시계가 상한에 도달해도 대기를 종료합니다. 마지막 커서 상태는 다시 읽으며 조회 사이에 바뀔 수 있습니다.

    VAR started = UO.Timer()
    WHILE UO.Timer() - started < 30 AND NOT UO.Targeting()
        IF UO.Timer() >= 2147483647 THEN
            EXIT WHILE
        END IF
        WAIT(50)
    WEND
    IF UO.Targeting() THEN
        UO.Print("Target cursor available")
    ELSE
        UO.Print("Target wait ended")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 제한 30은 이 함수의 단위입니다. WAIT(50)이 검사 사이 실행을 양보합니다. UO.Targeting은 커서를 확인하며 예제는 주문이나 타깃 선택을 하지 않습니다. 커서가 나타나지 않아도 루프는 끝납니다.
- 추가 포화 검사는 Integer 시계가 상한에 도달해도 대기를 종료합니다. 마지막 커서 상태는 다시 읽으며 조회 사이에 바뀔 수 있습니다.

### 재사용 가능한 시도 간격

```vb
# 재사용 가능한 시도 간격
#
# runtime의 경과 시간을 0.1초 단위로 읽어 자체 지연이나 동작 시각 표시에 사용합니다.
#
# Integer 0..2147483647. 한 단위는 100ms이며 399ms는 3입니다. 시간 측정값이지 Boolean이나 남은 재사용 대기시간이 아닙니다.

# manual-check: clock-interval integer
SUB Main()
    # IntervalPassed(started,current,interval)은 Main 아래에 완전히 정의되어 있습니다. interval=5은 0.5초입니다. 음수 간격,
    # 역행하는 시간, Integer 상한은 FALSE이며 간격 경계는 포함합니다.
    # 자체 지연을 측정할 뿐 서버 스킬/주문 재사용 대기시간이나 성공 확인이 아닙니다. 이동이나 스크립트에 대한 서버 제한을 우회하지 않습니다.

    VAR started = UO.Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, UO.Timer(), 5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    IF current >= 2147483647 THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**매개변수 및 실행 설명:**

- IntervalPassed(started,current,interval)은 Main 아래에 완전히 정의되어 있습니다. interval=5은 0.5초입니다. 음수 간격, 역행하는 시간, Integer 상한은 FALSE이며 간격 경계는 포함합니다.
- 자체 지연을 측정할 뿐 서버 스킬/주문 재사용 대기시간이나 성공 확인이 아닙니다. 이동이나 스크립트에 대한 서버 제한을 우회하지 않습니다.

---

[ru](API-UO-Timer) · [en](API-UO-Timer-en) · [uk](API-UO-Timer-uk) · [de](API-UO-Timer-de) · [fr](API-UO-Timer-fr) · [it](API-UO-Timer-it) · [es](API-UO-Timer-es) · [zh-tw](API-UO-Timer-zh-tw) · [ja](API-UO-Timer-ja) · [ko](API-UO-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
