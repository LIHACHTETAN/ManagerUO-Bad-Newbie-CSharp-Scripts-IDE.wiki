# Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

runtime의 경과 초를 소수 부분까지 읽어 소요 시간 측정과 대기 제한에 사용합니다.

## 정확한 구문

```text
Timer() -> Decimal
```

## 매개변수

매개변수가 없습니다.

## 반환값

Decimal 초. 399ms는 약 0.399입니다. Integer, Boolean, 날짜 또는 자정부터의 초가 아닙니다.

## 동작

- 매개변수나 인수 있는 형식은 없습니다. 빈 괄호는 시간만 읽으며 대기, 타이머 생성, 게임 패킷 전송을 하지 않습니다.
- 시작점은 이 runtime 인스턴스에 속합니다. 새로 시작한 프로시저는 새 시계를 받을 수 있습니다. 다른 실행의 값을 비교하거나 절대 날짜로 저장하지 마세요. WAIT와 스크립트 일시 정지 중에도 실제 시간은 흐릅니다.
- UO.Timer(): 0.1초, Now(): 밀리초, Timer(): Decimal 초입니다. 두 측정 모두 같은 함수를 쓰세요. 같은 이름의 Visual Basic 함수와 의미가 다릅니다.
- Int32 포화 상한이 없습니다. 정밀도는 단조 스톱워치와 부동소수점 표현에 따라 달라지며 스케줄러 정밀도를 보장하지 않습니다.
- 자체 지연을 측정할 뿐 서버 스킬/주문 재사용 대기시간이나 성공 확인이 아닙니다. 이동이나 스크립트에 대한 서버 제한을 우회하지 않습니다.

### 내부 함수: 호출부터 결과까지

실제 내부 C# 처리 단계입니다. 예제의 보조 함수는 완전히 정의된 사용자 함수이며 추가 runtime 명령이 아닙니다.

#### 1. Register

Register가 Timer를 timeSource.SinceStart.TotalSeconds에 연결하고 Decimal을 반환합니다.

Decimal 초. 399ms는 약 0.399입니다. Integer, Boolean, 날짜 또는 자정부터의 초가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `Register`.

RealTimeSource 생성자가 Stopwatch를 시작합니다. get_SinceStart는 컴퓨터 달력 시계 변경과 무관한 단조 경과 시간을 반환합니다. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 시작점은 이 runtime 인스턴스에 속합니다. 새로 시작한 프로시저는 새 시계를 받을 수 있습니다. 다른 실행의 값을 비교하거나 절대 날짜로 저장하지 마세요. WAIT와 스크립트 일시 정지 중에도 실제 시간은 흐릅니다.


## 예제

### 작업 소요 시간 측정

```vb
# 작업 소요 시간 측정
#
# runtime의 경과 초를 소수 부분까지 읽어 소요 시간 측정과 대기 제한에 사용합니다.
#
# Decimal 초. 399ms는 약 0.399입니다. Integer, Boolean, 날짜 또는 자정부터의 초가 아닙니다.

SUB Main()
    # WAIT(250)은 250ms를 요청하지만 실제 지연은 더 길 수 있습니다. 두 측정값 차이를 1.0으로 나누면 초입니다. UO.Timer의 해상도는 100ms입니다.

    VAR started = Timer()
    WAIT(250)
    VAR elapsed = Timer() - started
    VAR seconds = elapsed / 1.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**매개변수 및 실행 설명:**

- WAIT(250)은 250ms를 요청하지만 실제 지연은 더 길 수 있습니다. 두 측정값 차이를 1.0으로 나누면 초입니다. UO.Timer의 해상도는 100ms입니다.

### 이미 요청한 타깃 커서를 최대 약 3초 기다리기

```vb
# 이미 요청한 타깃 커서를 최대 약 3초 기다리기
#
# runtime의 경과 초를 소수 부분까지 읽어 소요 시간 측정과 대기 제한에 사용합니다.
#
# Decimal 초. 399ms는 약 0.399입니다. Integer, Boolean, 날짜 또는 자정부터의 초가 아닙니다.

SUB Main()
    # 제한 3.0은 이 함수의 단위입니다. WAIT(50)이 검사 사이 실행을 양보합니다. UO.Targeting은 커서를 확인하며 예제는 주문이나 타깃 선택을 하지
    # 않습니다. 커서가 나타나지 않아도 루프는 끝납니다.
    # 폴링과 스케줄러 때문에 기한을 넘길 수 있습니다. 마지막에 커서 상태를 다시 읽습니다.

    VAR started = Timer()
    WHILE Timer() - started < 3.0 AND NOT UO.Targeting()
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

- 제한 3.0은 이 함수의 단위입니다. WAIT(50)이 검사 사이 실행을 양보합니다. UO.Targeting은 커서를 확인하며 예제는 주문이나 타깃 선택을 하지 않습니다. 커서가 나타나지 않아도 루프는 끝납니다.
- 폴링과 스케줄러 때문에 기한을 넘길 수 있습니다. 마지막에 커서 상태를 다시 읽습니다.

### 재사용 가능한 시도 간격

```vb
# 재사용 가능한 시도 간격
#
# runtime의 경과 초를 소수 부분까지 읽어 소요 시간 측정과 대기 제한에 사용합니다.
#
# Decimal 초. 399ms는 약 0.399입니다. Integer, Boolean, 날짜 또는 자정부터의 초가 아닙니다.

# manual-check: clock-interval decimal
SUB Main()
    # IntervalPassed(started,current,interval)은 Main 아래에 완전히 정의되어 있습니다. interval=0.5은 0.5초입니다. 음수
    # 간격, 역행하는 시간, Integer 상한은 FALSE이며 간격 경계는 포함합니다.
    # 자체 지연을 측정할 뿐 서버 스킬/주문 재사용 대기시간이나 성공 확인이 아닙니다. 이동이나 스크립트에 대한 서버 제한을 우회하지 않습니다.

    VAR started = Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, Timer(), 0.5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**매개변수 및 실행 설명:**

- IntervalPassed(started,current,interval)은 Main 아래에 완전히 정의되어 있습니다. interval=0.5은 0.5초입니다. 음수 간격, 역행하는 시간, Integer 상한은 FALSE이며 간격 경계는 포함합니다.
- 자체 지연을 측정할 뿐 서버 스킬/주문 재사용 대기시간이나 성공 확인이 아닙니다. 이동이나 스크립트에 대한 서버 제한을 우회하지 않습니다.

---

[ru](API-Timer) · [en](API-Timer-en) · [uk](API-Timer-uk) · [de](API-Timer-de) · [fr](API-Timer-fr) · [it](API-Timer-it) · [es](API-Timer-es) · [zh-tw](API-Timer-zh-tw) · [ja](API-Timer-ja) · [ko](API-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
