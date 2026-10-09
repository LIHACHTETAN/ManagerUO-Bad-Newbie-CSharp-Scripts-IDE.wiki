# UO.Date

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

컴퓨터의 로컬 날짜를 YYMMDD로 읽어 일별 작업 이름이나 날짜 변경 감지에 사용합니다.

## 정확한 구문

```text
UO.Date() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer YYMMDD: 2026-09-30 -> 260930. 구분자나 앞자리 0을 보존하지 않습니다. 소요 시간, Unix 시간 또는 TRUE/FALSE가 아닙니다.

## 동작

- 매개변수나 인수 있는 형식은 없습니다. 빈 괄호는 시간만 읽으며 대기, 타이머 생성, 게임 패킷 전송을 하지 않습니다.
- RealTimeSource.Now는 DateTime.Now, 즉 컴퓨터의 로컬 날짜/시간을 읽습니다. UTC, 샤드 시간, 게임 시계가 아닙니다. 시간대, 서머타임, 수동 변경이 영향을 주며 호출마다 별도 시점을 읽습니다.
- 연도의 마지막 두 자리만 남습니다. 2000-01-01과 2100-01-01 모두 101이므로 세기를 구분하지 못합니다. 별개의 Date와 Time 호출이 자정을 걸칠 수 있습니다.
- 지연 측정에 달력 코드를 빼지 마세요. 같은 실행의 두 Timer() 측정값을 사용하세요. 달력 시계는 뒤로 바뀔 수 있습니다.

### 내부 함수: 호출부터 결과까지

실제 내부 C# 처리 단계입니다. 예제의 보조 함수는 완전히 정의된 사용자 함수이며 추가 runtime 명령이 아닙니다.

#### 1. Date

Date는 timeSource.Now를 한 번 읽고 (Year % 100) * 10000 + Month * 100 + Day를 계산합니다.

Integer YYMMDD: 2026-09-30 -> 260930. 구분자나 앞자리 0을 보존하지 않습니다. 소요 시간, Unix 시간 또는 TRUE/FALSE가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 함수 `Date`.

RealTimeSource.Now는 DateTime.Now, 즉 컴퓨터의 로컬 날짜/시간을 읽습니다. UTC, 샤드 시간, 게임 시계가 아닙니다. 시간대, 서머타임, 수동 변경이 영향을 주며 호출마다 별도 시점을 읽습니다. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. 연도의 마지막 두 자리만 남습니다. 2000-01-01과 2100-01-01 모두 101이므로 세기를 구분하지 못합니다. 별개의 Date와 Time 호출이 자정을 걸칠 수 있습니다.


## 예제

### 일일 채집 작업 이름 지정

```vb
# 일일 채집 작업 이름 지정
#
# 컴퓨터의 로컬 날짜를 YYMMDD로 읽어 일별 작업 이름이나 날짜 변경 감지에 사용합니다.
#
# Integer YYMMDD: 2026-09-30 -> 260930. 구분자나 앞자리 0을 보존하지 않습니다. 소요 시간, Unix 시간 또는 TRUE/FALSE가
# 아닙니다.

SUB Main()
    # 인수 없는 결과를 한 번 저장합니다. sessionLabel은 harvest-260930 같은 문자열입니다. Print는 이름만 표시하며 파일을 만들거나 채집을 시작하지
    # 않습니다.

    VAR dateStamp = UO.Date()
    VAR sessionLabel = "harvest-" + CStr(dateStamp)
    UO.Print(sessionLabel)
END SUB
```

**매개변수 및 실행 설명:**

- 인수 없는 결과를 한 번 저장합니다. sessionLabel은 harvest-260930 같은 문자열입니다. Print는 이름만 표시하며 파일을 만들거나 채집을 시작하지 않습니다.

### 로컬 날짜 변경 시 작업 종료

```vb
# 로컬 날짜 변경 시 작업 종료
#
# 컴퓨터의 로컬 날짜를 YYMMDD로 읽어 일별 작업 이름이나 날짜 변경 감지에 사용합니다.
#
# Integer YYMMDD: 2026-09-30 -> 260930. 구분자나 앞자리 0을 보존하지 않습니다. 소요 시간, Unix 시간 또는 TRUE/FALSE가
# 아닙니다.

SUB Main()
    # originalDate는 시작 날짜입니다. Timer는 관찰을 60초로 제한하고 WAIT(1000)은 약 1초마다 확인합니다. 날짜가 바뀌면 Main을 끝냅니다. 자정을
    # 무한정 기다리거나 서버 날짜가 바뀌었다고 단정하지 않습니다.

    VAR originalDate = UO.Date()
    VAR started = Timer()
    WHILE Timer() - started < 60.0
        IF UO.Date() <> originalDate THEN
            UO.Print("Local date changed; end this batch")
            RETURN
        END IF
        WAIT(1000)
    WEND
    UO.Print("No date change observed within one minute")
END SUB
```

**매개변수 및 실행 설명:**

- originalDate는 시작 날짜입니다. Timer는 관찰을 60초로 제한하고 WAIT(1000)은 약 1초마다 확인합니다. 날짜가 바뀌면 Main을 끝냅니다. 자정을 무한정 기다리거나 서버 날짜가 바뀌었다고 단정하지 않습니다.

### 연도, 월, 일 추출

```vb
# 연도, 월, 일 추출
#
# 컴퓨터의 로컬 날짜를 YYMMDD로 읽어 일별 작업 이름이나 날짜 변경 감지에 사용합니다.
#
# Integer YYMMDD: 2026-09-30 -> 260930. 구분자나 앞자리 0을 보존하지 않습니다. 소요 시간, Unix 시간 또는 TRUE/FALSE가
# 아닙니다.

# manual-check: calendar-date
SUB Main()
    # MonthPart(stamp)는 완전히 제공됩니다. 내림 나눗셈과 MOD 100이 월을 추출합니다. day는 마지막 두 자리이고 shortYear는 전체 연도가
    # 아닙니다. 260930은 26, 9, 30이 됩니다.

    VAR stamp = UO.Date()
    VAR month = MonthPart(stamp)
    VAR day = stamp MOD 100
    VAR shortYear = Int(stamp / 10000)
    UO.Print(CStr(shortYear) + "/" + CStr(month) + "/" + CStr(day))
END SUB

FUNCTION MonthPart(stamp)
    RETURN Int(stamp / 100) MOD 100
END FUNCTION
```

**매개변수 및 실행 설명:**

- MonthPart(stamp)는 완전히 제공됩니다. 내림 나눗셈과 MOD 100이 월을 추출합니다. day는 마지막 두 자리이고 shortYear는 전체 연도가 아닙니다. 260930은 26, 9, 30이 됩니다.

---

[ru](API-UO-Date) · [en](API-UO-Date-en) · [uk](API-UO-Date-uk) · [de](API-UO-Date-de) · [fr](API-UO-Date-fr) · [it](API-UO-Date-it) · [es](API-UO-Date-es) · [zh-tw](API-UO-Date-zh-tw) · [ja](API-UO-Date-ja) · [ko](API-UO-Date-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
