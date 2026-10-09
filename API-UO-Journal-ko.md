# UO.Journal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대해 이 항목을 선택합니다.

## 정확한 구문

```text
UO.Journal(StringIndex:Any) -> Any
UO.Journal(index:Integer) -> String
```

## 매개변수

- `index` — 필수 Integer는 현재 인덱스입니다. 0는 최신 행을 의미하고 1는 이전 행을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 템플릿의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.
- `StringIndex` — 필수 Integer는 현재 인덱스입니다. 0는 최신 행을 의미하고 1는 이전 행을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 템플릿의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

## 반환값

String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존 행에 빈 텍스트가 있을 수도 있습니다. LineIndex >= 0를 읽은 후 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 직접 읽기는 ID 대안을 재설정합니다. GetFoundedTextID/FoundedParamId 후 0를 제공합니다. Journal 자체는 LineCount를 다시 계산하지 않습니다.
- 기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. GetJournalText

현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대해 이 항목을 선택합니다.

등록된 양식:
```text
UO.Journal(index:Integer) -> String
UO.Journal(StringIndex:Any) -> Any
```

검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.

테스트된 조각 C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetJournalText`.

#### 2. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

직접 읽기는 ID 대안을 재설정합니다. 0를 제공한 후 GetFoundedTextID/FoundedParamId. Journal 자체는 LineCount를 다시 계산하지 않습니다.

테스트된 조각 C#:
```csharp
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존 행에 빈 텍스트가 있을 수도 있습니다. LineIndex >= 0를 읽은 후 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.


## 예제

### 마지막 줄과 그 저자

```vb
# 마지막 줄과 그 저자
#
# 현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대해 이 항목을 선택합니다.
#
# String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존
# 줄의 경우 텍스트가 비어 있을 수도 있습니다. LineIndex >= 0를 읽은 후 항목이 다음과 같았음을 확인합니다.
# 선택되었습니다. 줄 수는 아닙니다.

SUB Main()
    # 0는 최신 라인입니다. 먼저 텍스트와 저자를 읽은 다음 결과를 표시합니다.
    # Print는 메시지를 추가할 수 있습니다. 저장된 text/author는 이전에 선택한 항목을 참조합니다.

    VAR text = UO.Journal(0)
    VAR author = UO.LineName()
    UO.Print(author + ': ' + text)
END SUB
```

**매개변수 및 실행 설명:**

- 0는 최신 라인입니다. 먼저 텍스트와 저자를 읽은 다음 결과를 표시합니다.
- Print는 메시지를 추가할 수 있습니다. 저장된 text/author는 이전에 선택한 항목을 참조합니다.

### 이전 줄이 있는 경우

```vb
# 이전 줄이 있는 경우
#
# 현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대해 이 항목을 선택합니다.
#
# String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존
# 줄의 경우 텍스트가 비어 있을 수도 있습니다. LineIndex >= 0를 읽은 후 항목이 다음과 같았음을 확인합니다.
# 선택되었습니다. 줄 수는 아닙니다.

SUB Main()
    # 1는 이전 항목이고, HighJournal는 사용 가능한 최대 인덱스입니다.
    # 통화 간에 로그가 변경될 수 있습니다. 이미 찾은 행 데이터 사용의 경우
    # GetFoundedText.

    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.Journal(1)
        UO.Print(text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1는 이전 항목이고, HighJournal는 사용 가능한 최대 인덱스입니다.
- 통화 간에 로그가 변경될 수 있습니다. 이미 찾은 행 데이터의 경우 GetFoundedText를 사용합니다.

### 빈 텍스트와 줄이 없는 것을 구별

```vb
# 빈 텍스트와 줄이 없는 것을 구별
#
# 현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대해 이 항목을 선택합니다.
#
# String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존
# 줄의 경우 텍스트가 비어 있을 수도 있습니다. LineIndex >= 0를 읽은 후 항목이 다음과 같았음을 확인합니다.
# 선택되었습니다. 줄 수는 아닙니다.

SUB Main()
    # LineIndex=-1는 선택한 항목이 누락/삭제되었음을 의미합니다. Len(text)=0 자체는 이 작업을 수행하지 않습니다.
    # 의미합니다.
    # 진단 출력이 로그에 추가될 때까지 테스트 결과를 저장합니다.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    IF index < 0 THEN
        UO.Print('No record')
    ELSE
        UO.Print('Text length: ' + STR(Len(text)))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- LineIndex=-1는 선택한 항목이 누락/삭제되었음을 의미합니다. Len(text)=0 자체는 이것을 의미하지 않습니다.
- 진단 출력이 로그에 추가될 때까지 테스트 결과를 저장합니다.

---

[ru](API-UO-Journal) · [en](API-UO-Journal-en) · [uk](API-UO-Journal-uk) · [de](API-UO-Journal-de) · [fr](API-UO-Journal-fr) · [it](API-UO-Journal-it) · [es](API-UO-Journal-es) · [zh-tw](API-UO-Journal-zh-tw) · [ja](API-UO-Journal-ja) · [ko](API-UO-Journal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
