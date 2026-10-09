# UO.LineIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.

## 정확한 구문

```text
UO.LineIndex() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택한 항목이 이미 삭제/제거되었음을 의미합니다. 이는 InJournal의 결과가 아닙니다. 인덱스에서 1를 뺄 필요가 없습니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 인덱스는 레코드의 ID를 기반으로 다시 계산됩니다. 새로운 메시지가 증가합니다. 이전에 저장된 인덱스는 영구적이지 않습니다. ID; GetFoundedText는 텍스트에 더 안전합니다.
- 기본 디렉터리:  ; 인덱스 순서는 Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633 에 적용됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.

등록된 양식:
```text
UO.LineIndex() -> Any
```

검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.

테스트된 조각 C#:
```csharp
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetFoundedTextIndex

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

인덱스는 레코드의 ID를 기반으로 다시 계산됩니다. 새로운 메시지가 증가합니다. 이전에 저장된 인덱스는 영구적이지 않습니다. ID; GetFoundedText는 텍스트에 더 안전합니다.

테스트된 조각 C#:
```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetFoundedTextIndex`.

Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택한 항목이 이미 삭제/제거되었음을 의미합니다. 이는 InJournal의 결과가 아닙니다. 인덱스에서 1를 뺄 필요가 없습니다.


## 예제

### 발견된 기록의 색인

```vb
# 발견된 기록의 색인
#
# 선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.
#
# Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택됨을 의미합니다.
# 항목이 이미 삭제/제거되었습니다. 이는 InJournal의 결과가 아닙니다. 1는 인덱스에서 뺄 필요가 없습니다.

SUB Main()
    # 인수가 없는 Getter는 현재 스크립트의 선택 항목을 읽습니다. 0 - 새 줄, -1 - 줄 없음
    # 현재 버퍼.
    # 새 메시지가 이를 대체하지 않도록 저장된 항목에서 텍스트를 가져옵니다.

    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.LineIndex()
        VAR text = UO.GetFoundedText()
        UO.Print(STR(index) + ': ' + text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 인수가 없는 Getter는 현재 스크립트의 선택 항목을 읽습니다. 0 - 새 줄, -1 - 현재 버퍼에 줄이 없습니다.
- 새 메시지가 이를 대체하지 않도록 저장된 항목에서 텍스트를 가져옵니다.

### 앞으로 읽을 내용을 확인하세요.

```vb
# 앞으로 읽을 내용을 확인하세요.
#
# 선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.
#
# Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택됨을 의미합니다.
# 항목이 이미 삭제/제거되었습니다. 이는 InJournal의 결과가 아닙니다. 1는 인덱스에서 뺄 필요가 없습니다.

SUB Main()
    # Journal(0)는 마지막 항목을 선택합니다. 검사에서 빈 로그는 제외됩니다.
    # 유효한 항목에는 빈 text가 허용됩니다.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Journal(0)는 마지막 항목을 선택합니다. 검사에서 빈 로그는 제외됩니다.
- 유효한 항목에는 빈 text가 허용됩니다.

### 대기 후 인덱스 업데이트

```vb
# 대기 후 인덱스 업데이트
#
# 선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.
#
# Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택됨을 의미합니다.
# 항목이 이미 삭제/제거되었습니다. 이는 InJournal의 결과가 아닙니다. 1는 인덱스에서 뺄 필요가 없습니다.

SUB Main()
    # 100 ms를 기다리면 새 메시지가 도착할 수 있습니다. after는 동일한 항목을 다시 찾습니다.
    # after는 제거되면 증가하거나 -1가 될 수 있습니다. GetFoundedText에는 여전히 저장된 내용이 포함되어 있습니다.
    # 텍스트.

    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.LineIndex()
        UO.Wait(100)
        VAR after = UO.LineIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 100 ms를 기다리면 새 메시지가 도착할 수 있습니다. after는 동일한 항목을 다시 찾습니다.
- after는 제거되면 증가하거나 -1가 될 수 있습니다. GetFoundedText에는 여전히 저장된 텍스트가 포함되어 있습니다.

---

[ru](API-UO-LineIndex) · [en](API-UO-LineIndex-en) · [uk](API-UO-LineIndex-uk) · [de](API-UO-LineIndex-de) · [fr](API-UO-LineIndex-fr) · [it](API-UO-LineIndex-it) · [es](API-UO-LineIndex-es) · [zh-tw](API-UO-LineIndex-zh-tw) · [ja](API-UO-LineIndex-ja) · [ko](API-UO-LineIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
