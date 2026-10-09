# UO.GetFoundedTextTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 로그 항목의 밀리초 타임스탬프를 반환합니다.

## 정확한 구문

```text
UO.GetFoundedTextTimer() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer — Now()와 호환되는 runtime 시작 부분부터 밀리초 단위로 순간을 기록합니다. 시작 전 항목에는 0가 제공됩니다. 0도 선택의 여지가 없습니다. 잘못된 달력 표시는 -1를 제공합니다. 이것은 지나간 시간도 아니고 10분의 1초 UO.Timer()도 아닙니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- Getter는 검색을 실행하지 않으며 최신 행을 선택하지 않습니다. Null/빈 값은 유효한 데이터일 수 있습니다. 검색 결과를 고려하십시오.
- 기본 디렉터리: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetFoundedTextTimer

선택한 로그 항목의 밀리초 타임스탬프를 반환합니다. 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다. Getter는 검색을 실행하지 않으며 최신 행을 선택하지 않습니다. Null/빈 값은 유효한 데이터일 수 있습니다. 검색 결과를 고려하십시오. 기본 디렉터리: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextTimer() => selectedJournalEntry != null ? JournalEntryTime(selectedJournalEntry.Timestamp) : 0;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetFoundedTextTimer`.

외부 명령의 결과: Integer - Now()와 호환되는 runtime 시작 부분부터 밀리초 단위로 순간을 기록합니다. 시작 전 항목에는 0가 제공됩니다. 0도 선택의 여지가 없습니다. 잘못된 달력 표시는 -1를 제공합니다. 이것은 지나간 시간도 아니고 10분의 1초 UO.Timer()도 아닙니다.


## 예제

### 검색 후 필드 읽기

```vb
# 검색 후 필드 읽기
#
# 선택한 로그 항목의 밀리초 타임스탬프를 반환합니다.
#
# Integer — Now()와 호환되는 runtime 시작 부분부터 밀리초 단위로 순간을 기록합니다. 시작 전 항목에는 0가 제공됩니다. 0도 선택의 여지가 없습니다.
# 잘못된 달력 표시는 -1를 제공합니다. 이것은 지나간 시간도 아니고 10분의 1초 UO.Timer()도 아닙니다.

SUB Main()
    # notice는 검색된 텍스트의 예입니다. Getter는 검색에 성공한 후에만 매개변수 없이 호출됩니다.
    # Integer — Now()와 호환되는 runtime 시작 부분부터 밀리초 단위로 순간을 기록합니다. 시작 전 항목에는 0가 제공됩니다. 0도 선택의 여지가 없습니다.
    # 잘못된 달력 표시는 -1를 제공합니다. 이것은 지나간 시간도 아니고 10분의 1초 UO.Timer()도 아닙니다.

    # notice는 검색된 텍스트의 예입니다. Getter는 검색에 성공한 후에만 매개변수 없이 호출됩니다.
    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.GetFoundedTextTimer()
        UO.Print('Timestamp ms: ' + STR(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- notice는 검색된 텍스트의 예입니다. Getter는 검색에 성공한 후에만 매개변수 없이 호출됩니다.
- Integer — Now()와 호환되는 runtime 시작 부분부터 밀리초 단위로 순간을 기록합니다. 시작 전 항목에는 0가 제공됩니다. 0도 선택의 여지가 없습니다. 잘못된 달력 표시는 -1를 제공합니다. 이것은 지나간 시간도 아니고 10분의 1초 UO.Timer()도 아닙니다.

### 특정 라인의 필드 읽기

```vb
# 특정 라인의 필드 읽기
#
# 선택한 로그 항목의 밀리초 타임스탬프를 반환합니다.
#
# Integer — Now()와 호환되는 runtime 시작 부분부터 밀리초 단위로 순간을 기록합니다. 시작 전 항목에는 0가 제공됩니다. 0도 선택의 여지가 없습니다.
# 잘못된 달력 표시는 -1를 제공합니다. 이것은 지나간 시간도 아니고 10분의 1초 UO.Timer()도 아닙니다.

SUB Main()
    # Journal(0)는 새 항목을 선택합니다. index 및 value는 Print보다 먼저 읽혀집니다.
    # index 검사를 사용하면 레코드가 없는지와 유효한 null 또는 빈 필드를 구별할 수 있습니다.

    # Journal(0)는 새 항목을 선택합니다. index 및 value는 Print보다 먼저 읽혀집니다.
    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.GetFoundedTextTimer()
    IF index >= 0 THEN
        UO.Print(STR(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Journal(0)는 새 항목을 선택합니다. index 및 value는 Print보다 먼저 읽혀집니다.
- index 검사를 사용하면 레코드가 없는지와 유효한 null 또는 빈 필드를 구별할 수 있습니다.

### 다음 검색 전에 필드 저장

```vb
# 다음 검색 전에 필드 저장
#
# 선택한 로그 항목의 밀리초 타임스탬프를 반환합니다.
#
# Integer — Now()와 호환되는 runtime 시작 부분부터 밀리초 단위로 순간을 기록합니다. 시작 전 항목에는 0가 제공됩니다. 0도 선택의 여지가 없습니다.
# 잘못된 달력 표시는 -1를 제공합니다. 이것은 지나간 시간도 아니고 10분의 1초 UO.Timer()도 아닙니다.

SUB Main()
    # 첫 번째 검색에서는 success가 선택되고, 두 번째 검색에서는 선택 항목이 대체되거나 재설정됩니다. saved에는 이미 필수 필드의 복사본이 포함되어 있습니다.
    # 저장된 VAR는 새로운 검색, 메시지 삭제 또는 수신으로 변경되지 않습니다.

    # 첫 번째 검색에서는 success가 선택되고, 두 번째 검색에서는 선택 항목이 대체되거나 재설정됩니다. saved에는 이미 필수 필드의 복사본이 포함되어 있습니다.
    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.GetFoundedTextTimer()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 검색에서는 success가 선택되고, 두 번째 검색에서는 선택 항목이 대체되거나 재설정됩니다. saved에는 이미 필수 필드의 복사본이 포함되어 있습니다.
- 저장된 VAR는 새로운 검색, 메시지 삭제 또는 수신으로 변경되지 않습니다.

---

[ru](API-UO-GetFoundedTextTimer) · [en](API-UO-GetFoundedTextTimer-en) · [uk](API-UO-GetFoundedTextTimer-uk) · [de](API-UO-GetFoundedTextTimer-de) · [fr](API-UO-GetFoundedTextTimer-fr) · [it](API-UO-GetFoundedTextTimer-it) · [es](API-UO-GetFoundedTextTimer-es) · [zh-tw](API-UO-GetFoundedTextTimer-zh-tw) · [ja](API-UO-GetFoundedTextTimer-ja) · [ko](API-UO-GetFoundedTextTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
