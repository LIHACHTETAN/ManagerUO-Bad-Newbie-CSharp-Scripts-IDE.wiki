# UO.LastJournalMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

최신 로컬 로그 항목의 텍스트를 읽습니다.

## 정확한 구문

```text
UO.LastJournalMessage() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

String — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 텍스트가 포함된 경우 빈 문자열입니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- Journal(0)와 동일한 방식으로 Line*의 선택 및 필드를 업데이트합니다.
- 기본 디렉터리: 

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

최신 로컬 로그 항목의 텍스트를 읽습니다.

등록된 양식:
```text
UO.LastJournalMessage() -> Any
```

검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.

테스트된 조각 C#:
```csharp
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetJournalText

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

Journal(0)와 동일한 방식으로 Line*의 선택 및 필드를 업데이트합니다.

테스트된 조각 C#:
```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetJournalText`.

String — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 텍스트가 포함된 경우 빈 문자열입니다.


## 예제

### 텍스트 읽기 및 저장

```vb
# 텍스트 읽기 및 저장
#
# 최신 로컬 로그 항목의 텍스트를 읽습니다.
#
# String — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 문자열이 포함된 경우 빈 문자열
# 텍스트.

SUB Main()
    # 논쟁이 없습니다. text는 현재 마지막 줄을 복사합니다.
    # 읽은 후 인쇄된 내용 자체가 마지막 메시지가 될 수 있습니다.

    VAR text = UO.LastJournalMessage()
    UO.Print(text)
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. text는 현재 마지막 줄을 복사합니다.
- 읽은 후 인쇄된 내용 자체가 마지막 메시지가 될 수 있습니다.

### 하위 문자열 확인

```vb
# 하위 문자열 확인
#
# 최신 로컬 로그 항목의 텍스트를 읽습니다.
#
# String — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 문자열이 포함된 경우 빈 문자열
# 텍스트.

SUB Main()
    # InStr는 1 또는 0의 위치를 반환합니다. 마지막 줄만 확인됩니다.
    # 잡지 전체를 검색하려면 InJournal를 사용하세요.

    VAR text = UO.LastJournalMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- InStr는 1 또는 0의 위치를 반환합니다. 마지막 줄만 확인됩니다.
- 잡지 전체를 검색하려면 InJournal를 사용하세요.

### 검색결과와 비교

```vb
# 검색결과와 비교
#
# 최신 로컬 로그 항목의 텍스트를 읽습니다.
#
# String — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 문자열이 포함된 경우 빈 문자열
# 텍스트.

SUB Main()
    # matched는 latest를 읽을 때까지 저장되므로 새로 선택해도 변경되지 않습니다.
    # 마지막 메시지는 발견된 메시지와 다를 수 있습니다. found > 0는 검색 성공을 의미합니다.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastJournalMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**매개변수 및 실행 설명:**

- matched는 latest를 읽을 때까지 저장되므로 새로 선택해도 변경되지 않습니다.
- 마지막 메시지는 발견된 메시지와 다를 수 있습니다. found > 0는 검색 성공을 의미합니다.

---

[ru](API-UO-LastJournalMessage) · [en](API-UO-LastJournalMessage-en) · [uk](API-UO-LastJournalMessage-uk) · [de](API-UO-LastJournalMessage-de) · [fr](API-UO-LastJournalMessage-fr) · [it](API-UO-LastJournalMessage-it) · [es](API-UO-LastJournalMessage-es) · [zh-tw](API-UO-LastJournalMessage-zh-tw) · [ja](API-UO-LastJournalMessage-ja) · [ko](API-UO-LastJournalMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
