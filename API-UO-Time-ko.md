# UO.Time

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

컴퓨터의 로컬 시각을 HHMMSS로 읽습니다. 시간대 선택용이며 소요 시간 측정용이 아닙니다.

## 정확한 구문

```text
UO.Time() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer HHMMSS, 0..235959이며 유효한 분/초 필드를 가집니다. 07:29:35 -> 72935, 자정 -> 0입니다. 0은 유효한 시각이지 오류나 FALSE 플래그가 아닙니다.

## 동작

- 매개변수나 인수 있는 형식은 없습니다. 빈 괄호는 시간만 읽으며 대기, 타이머 생성, 게임 패킷 전송을 하지 않습니다.
- RealTimeSource.Now는 DateTime.Now, 즉 컴퓨터의 로컬 날짜/시간을 읽습니다. UTC, 샤드 시간, 게임 시계가 아닙니다. 시간대, 서머타임, 수동 변경이 영향을 주며 호출마다 별도 시점을 읽습니다.
- 앞자리 0이나 밀리초가 없습니다. 13:00:00에서 12:59:59를 숫자로 빼면 4041이지만 실제로는 1초입니다. 자정에는 0으로 돌아갑니다.
- 지연 측정에 달력 코드를 빼지 마세요. 같은 실행의 두 Timer() 측정값을 사용하세요. 달력 시계는 뒤로 바뀔 수 있습니다.

### 내부 함수: 호출부터 결과까지

실제 내부 C# 처리 단계입니다. 예제의 보조 함수는 완전히 정의된 사용자 함수이며 추가 runtime 명령이 아닙니다.

#### 1. Time

Time은 timeSource.Now를 한 번 읽고 Hour * 10000 + Minute * 100 + Second를 계산합니다.

Integer HHMMSS, 0..235959이며 유효한 분/초 필드를 가집니다. 07:29:35 -> 72935, 자정 -> 0입니다. 0은 유효한 시각이지 오류나 FALSE 플래그가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `Time`.

RealTimeSource.Now는 DateTime.Now, 즉 컴퓨터의 로컬 날짜/시간을 읽습니다. UTC, 샤드 시간, 게임 시계가 아닙니다. 시간대, 서머타임, 수동 변경이 영향을 주며 호출마다 별도 시점을 읽습니다. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 앞자리 0이나 밀리초가 없습니다. 13:00:00에서 12:59:59를 숫자로 빼면 4041이지만 실제로는 1초입니다. 자정에는 0으로 돌아갑니다.


## 예제

### 시, 분, 초를 따로 표시

```vb
# 시, 분, 초를 따로 표시
#
# 컴퓨터의 로컬 시각을 HHMMSS로 읽습니다. 시간대 선택용이며 소요 시간 측정용이 아닙니다.
#
# Integer HHMMSS, 0..235959이며 유효한 분/초 필드를 가집니다. 07:29:35 -> 72935, 자정 -> 0입니다. 0은 유효한 시각이지 오류나
# FALSE 플래그가 아닙니다.

SUB Main()
    # stamp는 한 번 읽습니다. Int(stamp/10000)은 시, Int(stamp/100) MOD 100은 분, MOD 100은 초입니다. 이 단순한 표시는 앞자리
    # 0을 채우지 않습니다.

    VAR stamp = UO.Time()
    VAR hour = Int(stamp / 10000)
    VAR minute = Int(stamp / 100) MOD 100
    VAR second = stamp MOD 100
    UO.Print(CStr(hour) + ":" + CStr(minute) + ":" + CStr(second))
END SUB
```

**매개변수 및 실행 설명:**

- stamp는 한 번 읽습니다. Int(stamp/10000)은 시, Int(stamp/100) MOD 100은 분, MOD 100은 초입니다. 이 단순한 표시는 앞자리 0을 채우지 않습니다.

### 저녁 시간에만 작업 허용

```vb
# 저녁 시간에만 작업 허용
#
# 컴퓨터의 로컬 시각을 HHMMSS로 읽습니다. 시간대 선택용이며 소요 시간 측정용이 아닙니다.
#
# Integer HHMMSS, 0..235959이며 유효한 분/초 필드를 가집니다. 07:29:35 -> 72935, 자정 -> 0입니다. 0은 유효한 시각이지 오류나
# FALSE 플래그가 아닙니다.

SUB Main()
    # 180000은 18:00:00 포함, 220000은 22:00:00 제외입니다. 한 번 읽어 Main의 계속 여부를 결정할 뿐 일정을 등록하거나 자동 실행하지 않습니다.

    VAR stamp = UO.Time()
    IF stamp >= 180000 AND stamp < 220000 THEN
        UO.Print("Evening batch permitted by local schedule")
    ELSE
        UO.Print("Outside the local schedule")
        RETURN
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 180000은 18:00:00 포함, 220000은 22:00:00 제외입니다. 한 번 읽어 Main의 계속 여부를 결정할 뿐 일정을 등록하거나 자동 실행하지 않습니다.

### 자정을 지나는 시간 구간 처리

```vb
# 자정을 지나는 시간 구간 처리
#
# 컴퓨터의 로컬 시각을 HHMMSS로 읽습니다. 시간대 선택용이며 소요 시간 측정용이 아닙니다.
#
# Integer HHMMSS, 0..235959이며 유효한 분/초 필드를 가집니다. 07:29:35 -> 72935, 자정 -> 0입니다. 0은 유효한 시각이지 오류나
# FALSE 플래그가 아닙니다.

# manual-check: calendar-window
SUB Main()
    # ClockInWindow(stamp,first,last)는 유효한 HHMMSS를 받습니다. 230000..20000은 23:00 포함부터 02:00 제외까지이며 OR가
    # 자정을 처리합니다. 같은 경계는 빈 구간입니다. 조용한 시간에는 Main을 끝내며 보조 함수 전체가 포함되어 있습니다.

    IF ClockInWindow(UO.Time(), 230000, 20000) THEN
        UO.Print("Local quiet period; do not start a new batch")
        RETURN
    END IF
    UO.Print("Outside the local quiet period")
END SUB

FUNCTION ClockInWindow(stamp, first, last)
    IF first = last THEN
        RETURN FALSE
    END IF
    IF first < last THEN
        RETURN stamp >= first AND stamp < last
    END IF
    RETURN stamp >= first OR stamp < last
END FUNCTION
```

**매개변수 및 실행 설명:**

- ClockInWindow(stamp,first,last)는 유효한 HHMMSS를 받습니다. 230000..20000은 23:00 포함부터 02:00 제외까지이며 OR가 자정을 처리합니다. 같은 경계는 빈 구간입니다. 조용한 시간에는 Main을 끝내며 보조 함수 전체가 포함되어 있습니다.

---

[ru](API-UO-Time) · [en](API-UO-Time-en) · [uk](API-UO-Time-uk) · [de](API-UO-Time-de) · [fr](API-UO-Time-fr) · [it](API-UO-Time-it) · [es](API-UO-Time-es) · [zh-tw](API-UO-Time-zh-tw) · [ja](API-UO-Time-ja) · [ko](API-UO-Time-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
