# UO.LineTextFont

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 로그 항목의 글꼴을 반환합니다.

## 정확한 구문

```text
UO.LineTextFont() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer — 선택한 레코드의 UO font ID(클라이언트에서는 0...255) 0를 선택하지 않고. IDE 글꼴 크기가 아닌 ID 게임 글꼴입니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- Getter는 검색을 실행하지 않으며 최신 행을 선택하지 않습니다. Null/빈 값은 유효한 데이터일 수 있습니다. 검색 결과를 고려하십시오.
- 기본 디렉터리: 

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

선택한 로그 항목의 글꼴을 반환합니다.

등록된 양식:
```text
UO.LineTextFont() -> Any
```

검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.

테스트된 조각 C#:
```csharp
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

Integer — 선택한 레코드의 UO font ID(클라이언트에서는 0...255) 0를 선택하지 않고. IDE 글꼴 크기가 아닌 ID 게임 글꼴입니다.


## 예제

### 검색 후 필드 읽기

```vb
# 검색 후 필드 읽기
#
# 선택한 로그 항목의 글꼴을 반환합니다.
#
# Integer — 선택한 레코드의 UO font ID(클라이언트에서는 0...255) 0를 선택하지 않고. ID 게이밍 폰트입니다.
# 글꼴 크기 IDE가 아닙니다.

SUB Main()
    # notice는 검색된 텍스트의 예입니다. Getter는 성공한 후에만 매개변수 없이 호출됩니다.
    # 검색.
    # Integer — 선택한 레코드의 UO font ID(클라이언트에서는 0...255) 0를 선택하지 않고. ID 게이밍 폰트입니다.
    # 글꼴 크기 IDE가 아닙니다.

    IF UO.InJournal('notice') > 0 THEN
        VAR value = UO.LineTextFont()
        UO.Print('Font ID: ' + STR(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- notice는 검색된 텍스트의 예입니다. Getter는 검색에 성공한 후에만 매개변수 없이 호출됩니다.
- Integer — 선택한 레코드의 UO font ID(클라이언트에서는 0...255) 0를 선택하지 않고. IDE 글꼴 크기가 아닌 ID 게임 글꼴입니다.

### 특정 라인의 필드 읽기

```vb
# 특정 라인의 필드 읽기
#
# 선택한 로그 항목의 글꼴을 반환합니다.
#
# Integer — 선택한 레코드의 UO font ID(클라이언트에서는 0...255) 0를 선택하지 않고. ID 게이밍 폰트입니다.
# 글꼴 크기 IDE가 아닙니다.

SUB Main()
    # Journal(0)는 새 항목을 선택합니다. index 및 value는 Print보다 먼저 읽혀집니다.
    # index 검사를 사용하면 레코드가 없는지와 유효한 null 또는 빈 필드를 구별할 수 있습니다.

    VAR text = UO.Journal(0)
    VAR index = UO.LineIndex()
    VAR value = UO.LineTextFont()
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
# 선택한 로그 항목의 글꼴을 반환합니다.
#
# Integer — 선택한 레코드의 UO font ID(클라이언트에서는 0...255) 0를 선택하지 않고. ID 게이밍 폰트입니다.
# 글꼴 크기 IDE가 아닙니다.

SUB Main()
    # 첫 번째 검색에서는 success가 선택되고, 두 번째 검색에서는 선택 항목이 대체되거나 재설정됩니다. saved에는 이미 사본이 포함되어 있습니다.
    # 필수 필드입니다.
    # 저장된 VAR는 새로운 검색, 메시지 삭제 또는 수신으로 변경되지 않습니다.

    IF UO.InJournal('success') > 0 THEN
        VAR saved = UO.LineTextFont()
        VAR nextMatch = UO.InJournal('failed')
        UO.Print('Saved: ' + STR(saved))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 검색에서는 success가 선택되고, 두 번째 검색에서는 선택 항목이 대체되거나 재설정됩니다. saved에는 이미 필수 필드의 복사본이 포함되어 있습니다.
- 저장된 VAR는 새로운 검색, 메시지 삭제 또는 수신으로 변경되지 않습니다.

---

[ru](API-UO-LineTextFont) · [en](API-UO-LineTextFont-en) · [uk](API-UO-LineTextFont-uk) · [de](API-UO-LineTextFont-de) · [fr](API-UO-LineTextFont-fr) · [it](API-UO-LineTextFont-it) · [es](API-UO-LineTextFont-es) · [zh-tw](API-UO-LineTextFont-zh-tw) · [ja](API-UO-LineTextFont-ja) · [ko](API-UO-LineTextFont-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
