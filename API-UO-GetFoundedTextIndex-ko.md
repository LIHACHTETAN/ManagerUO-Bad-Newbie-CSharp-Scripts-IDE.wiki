# UO.GetFoundedTextIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.

## 정확한 구문

```text
UO.GetFoundedTextIndex() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택한 항목이 이미 삭제/제거되었음을 의미합니다. 이는 InJournal의 결과가 아닙니다. 인덱스에서 1를 뺄 필요가 없습니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 인덱스는 레코드의 ID를 기반으로 다시 계산됩니다. 새로운 메시지가 증가합니다. 이전에 저장된 인덱스는 영구적이지 않습니다. ID; GetFoundedText는 텍스트에 더 안전합니다.
- 기본 디렉터리:  ; 인덱스 순서는 Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633 에 적용됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetFoundedTextIndex

선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다. 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다. 인덱스는 레코드의 ID를 기반으로 다시 계산됩니다. 새로운 메시지가 증가합니다. 이전에 저장된 색인은 영구적인 ID가 아닙니다. GetFoundedText는 텍스트에 더 안전합니다. 기본 디렉터리:  ; 인덱스 순서는 Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633에 적용됩니다.

```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetFoundedTextIndex`.

외부 명령의 결과: Integer - 0의 현재 인덱스(최신 행). -1는 선택의 여지가 없거나 선택한 항목이 이미 삭제/제거되었음을 의미합니다. 이는 InJournal의 결과가 아닙니다. 인덱스에서 1를 뺄 필요가 없습니다.


## 예제

### 발견된 기록의 색인

```vb
# 발견된 기록의 색인
#
# 선택한 항목이 로그에 아직 저장되어 있는 경우 해당 항목의 현재 색인을 반환합니다.
#
# Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택한 항목이 이미 삭제/제거되었음을 의미합니다. 이는 InJournal의 결과가
# 아닙니다. 인덱스에서 1를 뺄 필요가 없습니다.

SUB Main()
    # 인수가 없는 Getter는 현재 스크립트의 선택 항목을 읽습니다. 0 - 새 줄, -1 - 현재 버퍼에 줄이 없습니다.
    # 새 메시지가 이를 대체하지 않도록 저장된 항목에서 텍스트를 가져옵니다.

    # 인수가 없는 Getter는 현재 스크립트의 선택 항목을 읽습니다. 0 - 새 줄, -1 - 현재 버퍼에 줄이 없습니다.
    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.GetFoundedTextIndex()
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
# Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택한 항목이 이미 삭제/제거되었음을 의미합니다. 이는 InJournal의 결과가
# 아닙니다. 인덱스에서 1를 뺄 필요가 없습니다.

SUB Main()
    # Journal(0)는 마지막 항목을 선택합니다. 검사에서 빈 로그는 제외됩니다.
    # 유효한 항목에는 빈 text가 허용됩니다.

    # Journal(0)는 마지막 항목을 선택합니다. 검사에서 빈 로그는 제외됩니다.
    VAR text = UO.Journal(0)
    IF UO.GetFoundedTextIndex() >= 0 THEN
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
# Integer는 0(최신 행)의 현재 인덱스입니다. -1는 선택의 여지가 없거나 선택한 항목이 이미 삭제/제거되었음을 의미합니다. 이는 InJournal의 결과가
# 아닙니다. 인덱스에서 1를 뺄 필요가 없습니다.

SUB Main()
    # 100 ms를 기다리면 새 메시지가 도착할 수 있습니다. after는 동일한 항목을 다시 찾습니다.
    # after는 제거되면 증가하거나 -1가 될 수 있습니다. GetFoundedText에는 여전히 저장된 텍스트가 포함되어 있습니다.

    # 100 ms를 기다리면 새 메시지가 도착할 수 있습니다. after는 동일한 항목을 다시 찾습니다.
    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.GetFoundedTextIndex()
        UO.Wait(100)
        VAR after = UO.GetFoundedTextIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 100 ms를 기다리면 새 메시지가 도착할 수 있습니다. after는 동일한 항목을 다시 찾습니다.
- after는 제거되면 증가하거나 -1가 될 수 있습니다. GetFoundedText에는 여전히 저장된 텍스트가 포함되어 있습니다.

---

[ru](API-UO-GetFoundedTextIndex) · [en](API-UO-GetFoundedTextIndex-en) · [uk](API-UO-GetFoundedTextIndex-uk) · [de](API-UO-GetFoundedTextIndex-de) · [fr](API-UO-GetFoundedTextIndex-fr) · [it](API-UO-GetFoundedTextIndex-it) · [es](API-UO-GetFoundedTextIndex-es) · [zh-tw](API-UO-GetFoundedTextIndex-zh-tw) · [ja](API-UO-GetFoundedTextIndex-ja) · [ko](API-UO-GetFoundedTextIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
