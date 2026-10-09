# UO.JournalTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 timestamp 필드를 읽습니다.

## 정확한 구문

```text
UO.JournalTimer(index:Integer) -> Integer
```

## 매개변수

- `index` — 필수 Integer는 현재 인덱스입니다. 0는 최신 행을 의미하고 1는 이전 행을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 템플릿의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

## 반환값

Integer - Now()와 호환되는 runtime 시작부터 밀리초 단위의 레코드 레이블입니다. runtime를 시작하기 전 녹화를 위한 0; 잘못된 인덱스/시간의 경우 -1입니다. 이것은 녹음된 시간이나 10분의 1초 UO.Timer()가 아닙니다.

## 동작

- 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일관된 텍스트 및 필드의 경우 먼저 Journal(index), 그 다음 GetFoundedText/Line*입니다. Null 값은 실제 데이터일 수 있습니다.
- 제품군 Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . 밀리초 표시는 이 runtime의 Now()에 대한 적응입니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. JournalTimer

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 timestamp 필드를 읽습니다.

등록된 양식:
```text
UO.JournalTimer(index:Integer) -> Integer
```

각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일관된 텍스트 및 필드의 경우 먼저 Journal(index), 그 다음 GetFoundedText/Line*입니다. Null 값은 실제 데이터일 수 있습니다.

테스트된 조각 C#:
```csharp
public int JournalTimer(int index) => JournalEntryTime(index);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `JournalTimer`.

Integer - Now()와 호환되는 runtime 시작부터 밀리초 단위의 레코드 레이블입니다. runtime를 시작하기 전 녹화를 위한 0; 잘못된 인덱스/시간의 경우 -1입니다. 이것은 녹음된 시간이나 10분의 1초 UO.Timer()가 아닙니다.


## 예제

### 새 입력 필드

```vb
# 새 입력 필드
#
# 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 timestamp 필드를 읽습니다.
#
# Integer - Now()와 호환되는 runtime 시작부터 밀리초 단위의 레코드 레이블입니다. 최대 녹음용 0
# runtime를 시작합니다. 잘못된 인덱스/시간의 경우 -1입니다. 이건 녹음시대도 아니고 10분의 1초도 아닌데
# UO.Timer().

SUB Main()
    # 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
    # Integer - Now()와 호환되는 runtime 시작부터 밀리초 단위의 레코드 레이블입니다. 최대 녹음용 0
    # runtime를 시작합니다. 잘못된 인덱스/시간의 경우 -1입니다. 이건 녹음시대도 아니고 10분의 1초도 아닌데
    # UO.Timer().

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalTimer(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
- Integer - Now()와 호환되는 runtime 시작부터 밀리초 단위의 레코드 레이블입니다. runtime를 시작하기 전 녹화를 위한 0; 잘못된 인덱스/시간의 경우 -1입니다. 이것은 녹음된 시간이나 10분의 1초 UO.Timer()가 아닙니다.

### 이전 게시물 필드

```vb
# 이전 게시물 필드
#
# 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 timestamp 필드를 읽습니다.
#
# Integer - Now()와 호환되는 runtime 시작부터 밀리초 단위의 레코드 레이블입니다. 최대 녹음용 0
# runtime를 시작합니다. 잘못된 인덱스/시간의 경우 -1입니다. 이건 녹음시대도 아니고 10분의 1초도 아닌데
# UO.Timer().

SUB Main()
    # 1는 serial=1가 아닌 이전 줄입니다.
    # 검색으로 선택한 항목 GetFoundedText/Line*는 변경되지 않습니다.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalTimer(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1는 serial=1가 아닌 이전 줄입니다.
- 검색으로 선택한 항목 GetFoundedText/Line*는 변경되지 않습니다.

### 다음 작업 전에 값 저장

```vb
# 다음 작업 전에 값 저장
#
# 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 timestamp 필드를 읽습니다.
#
# Integer - Now()와 호환되는 runtime 시작부터 밀리초 단위의 레코드 레이블입니다. 최대 녹음용 0
# runtime를 시작합니다. 잘못된 인덱스/시간의 경우 -1입니다. 이건 녹음시대도 아니고 10분의 1초도 아닌데
# UO.Timer().

SUB Main()
    # value는 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
    # 현재 행 0를 다시 읽으려면 명령을 다시 호출하십시오. 이미 다른 사람일 수도 있어요
    # 기록.

    VAR value = UO.JournalTimer(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- value는 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
- 현재 행 0를 다시 읽으려면 명령을 다시 호출하십시오. 이것은 이미 다른 항목일 수 있습니다.

---

[ru](API-UO-JournalTimer) · [en](API-UO-JournalTimer-en) · [uk](API-UO-JournalTimer-uk) · [de](API-UO-JournalTimer-de) · [fr](API-UO-JournalTimer-fr) · [it](API-UO-JournalTimer-it) · [es](API-UO-JournalTimer-es) · [zh-tw](API-UO-JournalTimer-zh-tw) · [ja](API-UO-JournalTimer-ja) · [ko](API-UO-JournalTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
