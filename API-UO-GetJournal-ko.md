# UO.GetJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대해 이 항목을 선택합니다.

## 정확한 구문

```text
UO.GetJournal(index:Integer) -> String
```

## 매개변수

- `index` — 필수 Integer는 현재 인덱스입니다. 0는 최신 행을 의미하고 1는 이전 행을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 템플릿의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.
- `StringIndex` — 필수 Integer는 현재 인덱스입니다. 0는 최신 행을 의미하고 1는 이전 행을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 템플릿의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

## 반환값

String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존 행에 빈 텍스트가 있을 수도 있습니다. LineIndex >= 0를 읽은 후 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 직접 읽기는 ID 대안을 재설정합니다. GetFoundedTextID/FoundedParamId 후 0를 제공합니다. Journal 자체는 LineCount를 다시 계산하지 않습니다.
- 기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetJournalText

현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대해 이 항목을 선택합니다. 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다. 직접 읽기는 ID 대안을 재설정합니다. GetFoundedTextID/FoundedParamId는 0를 제공합니다. Journal 자체는 LineCount를 다시 계산하지 않습니다. 기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetJournalText`.

외부 명령의 결과: String - 행의 텍스트 또는 인덱스가 올바르지 않은 경우 빈 행/빈 로그. 기존 행에 빈 텍스트가 있을 수도 있습니다. LineIndex >= 0를 읽은 후 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.


## 예제

### 마지막 줄과 그 저자

```vb
# 마지막 줄과 그 저자
#
# 현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대해 이 항목을 선택합니다.
#
# String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존 행에 빈 텍스트가 있을 수도 있습니다. LineIndex >= 0를
# 읽은 후 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.

SUB Main()
    # 0는 최신 라인입니다. 먼저 텍스트와 저자를 읽은 다음 결과를 표시합니다.
    # Print는 메시지를 추가할 수 있습니다. 저장된 text/author는 이전에 선택한 항목을 참조합니다.

    # 0는 최신 라인입니다. 먼저 텍스트와 저자를 읽은 다음 결과를 표시합니다.
    VAR text = UO.GetJournal(0)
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
# String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존 행에 빈 텍스트가 있을 수도 있습니다. LineIndex >= 0를
# 읽은 후 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.

SUB Main()
    # 1는 이전 항목이고, HighJournal는 사용 가능한 최대 인덱스입니다.
    # 통화 간에 로그가 변경될 수 있습니다. 이미 찾은 행 데이터의 경우 GetFoundedText를 사용합니다.

    # 1는 이전 항목이고, HighJournal는 사용 가능한 최대 인덱스입니다.
    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.GetJournal(1)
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
# String - 줄의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 줄입니다. 기존 행에 빈 텍스트가 있을 수도 있습니다. LineIndex >= 0를
# 읽은 후 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.

SUB Main()
    # LineIndex=-1는 선택한 항목이 누락/삭제되었음을 의미합니다. Len(text)=0 자체는 이것을 의미하지 않습니다.
    # 진단 출력이 로그에 추가될 때까지 테스트 결과를 저장합니다.

    # LineIndex=-1는 선택한 항목이 누락/삭제되었음을 의미합니다. Len(text)=0 자체는 이것을 의미하지 않습니다.
    VAR text = UO.GetJournal(0)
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

[ru](API-UO-GetJournal) · [en](API-UO-GetJournal-en) · [uk](API-UO-GetJournal-uk) · [de](API-UO-GetJournal-de) · [fr](API-UO-GetJournal-fr) · [it](API-UO-GetJournal-it) · [es](API-UO-GetJournal-es) · [zh-tw](API-UO-GetJournal-zh-tw) · [ja](API-UO-GetJournal-ja) · [ko](API-UO-GetJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
