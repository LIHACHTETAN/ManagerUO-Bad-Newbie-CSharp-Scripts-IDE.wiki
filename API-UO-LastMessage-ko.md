# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

최신 로컬 로그 항목의 텍스트를 읽습니다.

## 정확한 구문

```text
UO.LastMessage() -> String
```

## 매개변수

매개변수가 없습니다.

## 반환값

String — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 텍스트가 포함된 경우 빈 문자열입니다.

## 동작

- 이 getter는 새 항목을 읽지만 이전 선택 GetFoundedText/Line*를 유지합니다. 마지막 항목을 선택하려면 LastJournalMessage 또는 Journal(0)를 사용합니다.
- 기본 디렉터리: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. LastMessage

최신 로컬 로그 항목의 텍스트를 읽습니다.

등록된 양식:
```text
UO.LastMessage() -> String
```

이 getter는 새 항목을 읽지만 이전 선택 GetFoundedText/Line*를 유지합니다. 마지막 항목을 선택하려면 LastJournalMessage 또는 Journal(0)를 사용합니다.

테스트된 조각 C#:
```csharp
public string LastMessage() => bridge.LastMessage();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `LastMessage`.

#### 2. LastMessage

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본 디렉터리: https://forum.yoko.com.ua/viewtopic.php?p=27633.

테스트된 조각 C#:
```csharp
public string LastMessage() => GetJournalText(0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `LastMessage`.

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

    VAR text = UO.LastMessage()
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

    VAR text = UO.LastMessage()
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
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**매개변수 및 실행 설명:**

- matched는 latest를 읽을 때까지 저장되므로 새로 선택해도 변경되지 않습니다.
- 마지막 메시지는 발견된 메시지와 다를 수 있습니다. found > 0는 검색 성공을 의미합니다.

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
