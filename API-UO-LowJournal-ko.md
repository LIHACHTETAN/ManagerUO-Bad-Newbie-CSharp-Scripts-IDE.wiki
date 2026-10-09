# UO.LowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

사용 가능한 최소 로그 인덱스를 반환합니다.

## 정확한 구문

```text
UO.LowJournal() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

비어 있지 않은 저널의 경우 Integer - 0, 비어 있는 저널의 경우 -1입니다. Basic에서 인덱스 0는 최신 행이고 최대 인덱스는 가장 오래된 행입니다. 이는 일치 항목 수가 아닌 인덱스 제한입니다.

## 동작

- 새로운 메시지와 정리는 경계를 바꿉니다. 여기서 순서는 신기록부터 구기록 순으로 Journal(0) 입니다.
- 기본 디렉터리: 

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

사용 가능한 최소 로그 인덱스를 반환합니다.

등록된 양식:
```text
UO.LowJournal() -> Any
```

새로운 메시지와 정리는 경계를 바꿉니다. 여기서 순서는 신기록부터 구기록 순으로 Journal(0) 입니다.

테스트된 조각 C#:
```csharp
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. JournalEntryCount

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본 디렉터리: 

테스트된 조각 C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `JournalEntryCount`.

비어 있지 않은 저널의 경우 Integer - 0, 비어 있는 저널의 경우 -1입니다. Basic에서 인덱스 0는 최신 행이고 최대 인덱스는 가장 오래된 행입니다. 이는 일치 항목 수가 아닌 인덱스 제한입니다.


## 예제

### 항목 확인

```vb
# 항목 확인
#
# 사용 가능한 최소 로그 인덱스를 반환합니다.
#
# 비어 있지 않은 저널의 경우 Integer - 0, 비어 있는 저널의 경우 -1입니다. Basic에서 인덱스 0는 최신 행입니다.
# 최대 인덱스 - 가장 오래된 것. 이는 일치 항목 수가 아닌 인덱스 제한입니다.

SUB Main()
    # 음수 경계는 빈 버퍼를 의미합니다.
    # 버퍼가 비어 있지 않으면 Journal(0)는 새 항목을 읽습니다.

    IF UO.LowJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.Print(text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 음수 경계는 빈 버퍼를 의미합니다.
- 버퍼가 비어 있지 않으면 Journal(0)는 새 항목을 읽습니다.

### 사용 가능한 라인 수

```vb
# 사용 가능한 라인 수
#
# 사용 가능한 최소 로그 인덱스를 반환합니다.
#
# 비어 있지 않은 저널의 경우 Integer - 0, 비어 있는 저널의 경우 -1입니다. Basic에서 인덱스 0는 최신 행입니다.
# 최대 인덱스 - 가장 오래된 것. 이는 일치 항목 수가 아닌 인덱스 제한입니다.

SUB Main()
    # 저널이 비어 있으면 HighJournal=-1이므로 total=0입니다. LowJournal는 하한을 설명합니다.
    # 줄 수.
    # 이는 로컬에 저장된 총 행 수입니다. LineCount는 마지막 검색을 나타냅니다.

    VAR total = UO.HighJournal() + 1
    UO.Print('Rows: ' + STR(total))
END SUB
```

**매개변수 및 실행 설명:**

- 저널이 비어 있으면 HighJournal=-1이므로 total=0입니다. LowJournal는 행 수가 아닌 하한을 설명합니다.
- 이는 로컬에 저장된 총 행 수입니다. LineCount는 마지막 검색을 나타냅니다.

### 경계선 읽기

```vb
# 경계선 읽기
#
# 사용 가능한 최소 로그 인덱스를 반환합니다.
#
# 비어 있지 않은 저널의 경우 Integer - 0, 비어 있는 저널의 경우 -1입니다. Basic에서 인덱스 0는 최신 행입니다.
# 최대 인덱스 - 가장 오래된 것. 이는 일치 항목 수가 아닌 인덱스 제한입니다.

SUB Main()
    # index는 1을 빼지 않고 Journal로 직접 전송됩니다.
    # 색인은 들어오는 메시지에 따라 이동할 수 있습니다. 버퍼는 호출 사이에 고정되지 않습니다.

    VAR index = UO.LowJournal()
    IF index >= 0 THEN
        VAR text = UO.Journal(index)
        UO.Print(text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- index는 1을 빼지 않고 Journal로 직접 전송됩니다.
- 색인은 들어오는 메시지에 따라 이동할 수 있습니다. 버퍼는 호출 사이에 고정되지 않습니다.

---

[ru](API-UO-LowJournal) · [en](API-UO-LowJournal-en) · [uk](API-UO-LowJournal-uk) · [de](API-UO-LowJournal-de) · [fr](API-UO-LowJournal-fr) · [it](API-UO-LowJournal-it) · [es](API-UO-LowJournal-es) · [zh-tw](API-UO-LowJournal-zh-tw) · [ja](API-UO-LowJournal-ja) · [ko](API-UO-LowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
