# UO.SetJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

줄의 텍스트를 변경합니다. 별도의 단일 인수 형식은 검색의 하한을 지정합니다.

## 정확한 구문

```text
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
```

## 매개변수

- `index` — (index,text) 형식의 경우 현재 인덱스는 0에서 가져온 것입니다. 여기서 0는 새 행입니다. (index) 형식의 경우: 인덱스 Journal가 아닌 내부 버퍼의 시작 부분에서 건너뛸 이전 행의 수입니다. 0는 제한을 제거합니다. 음수 단일 인수 범위는 0로 제한됩니다.
- `StringIndex` — 호환 가능한 두 인수 등록에서 이름 index: 0의 현재 인덱스 Journal.
- `text` — 빈 줄을 포함하여 기존 줄에 대한 새 텍스트입니다. 텍스트 대체 양식에 필요합니다.
- `Text` — 호환 등록 시 text와 동일한 값입니다.

## 반환값

Unit - 반환 값이 없습니다. 인덱스가 유효하지 않은 경우 두 인수 형식은 아무 것도 변경하지 않습니다. 단일 인수 형식은 텍스트를 변경하지 않습니다.

## 동작

- 교체는 로컬이며 서버로 아무 것도 전송되지 않습니다. 작성자/시간 필드는 유지됩니다. 이미 선택된 텍스트 스냅샷은 Journal 또는 검색이 반복될 때까지 동일하게 유지됩니다.
- 단일 인수 경계는 더 이상 사용되지 않는 확장입니다. 현재 버퍼의 이전 행 수입니다. 기록이 축출/삭제되면 그 의미가 달라집니다. 작업 간의 안정적인 경계를 위해서는 Now()와 함께 InJournalBetweenTimes를 사용하세요.
- 2인수 형식의 기본 참조:  .

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. SetJournalLine

줄의 텍스트를 변경합니다. 별도의 단일 인수 형식은 검색의 하한을 지정합니다.

등록된 양식:
```text
UO.SetJournalLine(index:Integer) -> Unit
UO.SetJournalLine(index:Integer, text:String) -> Unit
UO.SetJournalLine(StringIndex:Any, Text:Any) -> Unit
```

교체는 로컬이며 서버로 아무 것도 전송되지 않습니다. 작성자/시간 필드는 유지됩니다. 이미 선택된 텍스트 스냅샷은 Journal 또는 검색이 반복될 때까지 동일하게 유지됩니다.

테스트된 조각 C#:
```csharp
public void SetJournalLine(int index) => bridge.SetJournalLine(index);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetJournalLine`.

#### 2. SetJournalLine

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

단일 인수 경계는 더 이상 사용되지 않는 확장입니다. 현재 버퍼의 이전 행 수입니다. 기록이 축출/삭제되면 그 의미가 달라집니다. 작업 간의 안정적인 경계를 위해 Now()와 함께 InJournalBetweenTimes를 사용하세요.

테스트된 조각 C#:
```csharp
public void SetJournalLine(int index, string text) => bridge.SetJournalLine(index, text);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `SetJournalLine`.

#### 3. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

2인수 형식의 기본 참조:  .

테스트된 조각 C#:
```csharp
case "setjournalline":
                    if (arguments.Length > 1) bridge.SetJournalLine(Arg(0), Text(1));
                    else bridge.SetJournalLine(Arg(0));
                    return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 4. SetJournalLine

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

2인수 형식의 기본 참조:  .

테스트된 조각 C#:
```csharp
public void SetJournalLine(int index) => _journalLine = Math.Max(0, index);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetJournalLine`.

#### 5. SetJournalLine

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

2인수 형식의 기본 참조:  .

테스트된 조각 C#:
```csharp
public void SetJournalLine(int index, string text) => Invoke(() =>
        {
            JournalEntry entry = GetJournalEntryUnsafe(index);
            if (entry != null)
            {
                entry.Text = text ?? string.Empty;
            }
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetJournalLine`.

Unit - 반환 값이 없습니다. 인덱스가 유효하지 않은 경우 두 인수 형식은 아무 것도 변경하지 않습니다. 단일 인수 형식은 텍스트를 변경하지 않습니다.


## 예제

### 마지막 줄 표시

```vb
# 마지막 줄 표시
#
# 줄의 텍스트를 변경합니다. 별도의 단일 인수 형식은 검색의 하한을 지정합니다.
#
# Unit - 반환 값이 없습니다. 인덱스가 유효하지 않은 경우 두 인수 형식은 아무 작업도 수행하지 않습니다.
# 변화. 단일 인수 형식은 텍스트를 변경하지 않습니다.

SUB Main()
    # 0 - 새로운 줄; 두 번째 인수는 새로운 전체 텍스트입니다.
    # 그러면 로컬 버퍼가 변경됩니다. 읽고 쓰는 사이에 새로운 메시지가 도착할 수 있습니다. 색인 없음
    # 상수 ID입니다.

    IF UO.HighJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.SetJournalLine(0, '[read] ' + text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0 - 새로운 줄; 두 번째 인수는 새로운 전체 텍스트입니다.
- 그러면 로컬 버퍼가 변경됩니다. 읽고 쓰는 사이에 새로운 메시지가 도착할 수 있습니다. 인덱스가 상수 ID가 아닙니다.

### 텍스트를 빈 문자열로 바꾸기

```vb
# 텍스트를 빈 문자열로 바꾸기
#
# 줄의 텍스트를 변경합니다. 별도의 단일 인수 형식은 검색의 하한을 지정합니다.
#
# Unit - 반환 값이 없습니다. 인덱스가 유효하지 않은 경우 두 인수 형식은 아무 작업도 수행하지 않습니다.
# 변화. 단일 인수 형식은 텍스트를 변경하지 않습니다.

SUB Main()
    # 빈 줄은 텍스트를 대체하지만 항목이나 작성자를 제거하지는 않습니다.
    # 잘못된 인덱스는 건너뜁니다. exists는 text=""인 경우에도 TRUE가 될 수 있습니다.

    UO.SetJournalLine(0, '')
    VAR text = UO.Journal(0)
    VAR exists = UO.LineIndex() >= 0
    UO.Print(STR(exists))
END SUB
```

**매개변수 및 실행 설명:**

- 빈 줄은 텍스트를 대체하지만 항목이나 작성자를 제거하지는 않습니다.
- 잘못된 인덱스는 건너뜁니다. exists는 text=""인 경우에도 TRUE가 될 수 있습니다.

### 검색 제한 제거

```vb
# 검색 제한 제거
#
# 줄의 텍스트를 변경합니다. 별도의 단일 인수 형식은 검색의 하한을 지정합니다.
#
# Unit - 반환 값이 없습니다. 인덱스가 유효하지 않은 경우 두 인수 형식은 아무 작업도 수행하지 않습니다.
# 변화. 단일 인수 형식은 텍스트를 변경하지 않습니다.

SUB Main()
    # 한 가지 인수 0는 이전 줄을 건너뛰지 말라는 의미입니다. 이것은 또 다른 형태의 명령이다.
    # 제한 없이 검색하고 대소문자를 구분하지 않습니다. 이 양식으로 대체되는 텍스트는 없습니다.

    UO.SetJournalLine(0)
    VAR found = UO.InJournal('notice', -1)
    UO.Print(STR(found))
END SUB
```

**매개변수 및 실행 설명:**

- 한 가지 인수 0는 이전 줄을 건너뛰지 말라는 의미입니다. 이것은 또 다른 형태의 명령이다.
- 제한 없이 검색하고 대소문자를 구분하지 않습니다. 이 양식으로 대체되는 텍스트는 없습니다.

---

[ru](API-UO-SetJournalLine) · [en](API-UO-SetJournalLine-en) · [uk](API-UO-SetJournalLine-uk) · [de](API-UO-SetJournalLine-de) · [fr](API-UO-SetJournalLine-fr) · [it](API-UO-SetJournalLine-it) · [es](API-UO-SetJournalLine-es) · [zh-tw](API-UO-SetJournalLine-zh-tw) · [ja](API-UO-SetJournalLine-ja) · [ko](API-UO-SetJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
