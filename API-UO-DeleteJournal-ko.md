# UO.DeleteJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

공유 로컬 로그에서 줄을 제거합니다.

## 정확한 구문

```text
UO.DeleteJournal() -> Unit
UO.DeleteJournal(text:Any) -> Unit
```

## 매개변수

- `text` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: success|failed). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요. DeleteJournal에만 해당하는 선택 사항: 전송 시 일치하는 문자열이 대소문자를 구분하지 않고 삭제됩니다. 인수가 없으면 전체 버퍼가 삭제됩니다.

## 반환값

Unit - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.

## 동작

- 공유 버퍼는 모든 스크립트에서 사용할 수 있습니다. 삭제된 줄은 더 이상 존재하지 않습니다. 이전에 다른 스크립트에 의해 저장된 스냅샷은 남아 있을 수 있지만 해당 인덱스는 -1가 됩니다.
- 텍스트 필터가 없으면 System를 포함하여 전체 버퍼 Classic UO가 지워집니다. 로컬 로그 파일과 서버 메시지는 삭제되지 않습니다.
- 기본 디렉터리: 

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. DeleteJournal

공유 로컬 로그에서 줄을 제거합니다. 이 단계에서는 `DeleteJournal`가 호출됩니다. 공유 버퍼는 모든 스크립트에서 사용할 수 있습니다. 삭제된 줄은 더 이상 존재하지 않습니다. 이전에 다른 스크립트에 의해 저장된 스냅샷은 남아 있을 수 있지만 해당 인덱스는 -1가 됩니다. 텍스트 필터가 없으면 System를 포함하여 전체 버퍼 Classic UO가 지워집니다. 로컬 로그 파일과 서버 메시지는 삭제되지 않습니다. 기본 디렉터리: 

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `DeleteJournal`.

#### 2. DeleteJournal

`DeleteJournal` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `DeleteJournal`.

#### 3. DeleteJournal

`DeleteJournal` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `DeleteJournal`가 호출됩니다.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `DeleteJournal`.

#### 4. DeleteJournal

`DeleteJournal` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void DeleteJournal() => Invoke(() =>
        {
            JournalManager.Entries.Clear();
            _journalLine = 0;
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `DeleteJournal`.

#### 5. DeleteJournal

`DeleteJournal` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void DeleteJournal(string text) => Invoke(() =>
        {
            string[] patterns = SplitPatterns(text);
            for (int i = JournalManager.Entries.Count - 1; i >= 0; --i)
            {
                if (Matches(JournalManager.Entries[i].Text, patterns))
                {
                    JournalManager.Entries.RemoveAt(i);
                }
            }
            _journalLine = Math.Min(_journalLine, JournalManager.Entries.Count);
            _journalMatchCount = 0;
            _lastJournalMatch = null;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `DeleteJournal`.

외부 명령의 결과: Unit - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.


## 예제

### 선택한 로그 영역 지우기

```vb
# 선택한 로그 영역 지우기
#
# 공유 로컬 로그에서 줄을 제거합니다.
#
# Unit - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.

SUB Main()
    # 논쟁이 없습니다. 공유 버퍼의 모든 라인이 삭제됩니다.
    # 마지막 검색 카운터는 0가 됩니다. Print는 삭제 후 새 행을 추가할 수 있습니다.

    # 논쟁이 없습니다. 공유 버퍼의 모든 라인이 삭제됩니다.
    UO.DeleteJournal()
    VAR count = UO.LineCount()
    UO.Print('Search matches after clear: ' + STR(count))
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. 공유 버퍼의 모든 라인이 삭제됩니다.
- 마지막 검색 카운터는 0가 됩니다. Print는 삭제 후 새 행을 추가할 수 있습니다.

### 기다리기 전에 클리어

```vb
# 기다리기 전에 클리어
#
# 공유 로컬 로그에서 줄을 제거합니다.
#
# Unit - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.

SUB Main()
    # 타임스탬프가 저장되기 전에 지워집니다. 1000 - 밀리초 단위로 대기가 제한됩니다.
    # 일반적으로 타임스탬프는 오래된 메시지를 제외하는 데 충분합니다. 정리는 다른 스크립트에도 영향을 미칩니다.

    # 타임스탬프가 저장되기 전에 지워집니다. 1000 - 밀리초 단위로 대기가 제한됩니다.
    UO.DeleteJournal()
    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'notice', 1000)
    UO.Print(STR(found))
END SUB
```

**매개변수 및 실행 설명:**

- 타임스탬프가 저장되기 전에 지워집니다. 1000 - 밀리초 단위로 대기가 제한됩니다.
- 일반적으로 타임스탬프는 오래된 메시지를 제외하는 데 충분합니다. 정리는 다른 스크립트에도 영향을 미칩니다.

### 선택한 항목 재설정 확인

```vb
# 선택한 항목 재설정 확인
#
# 공유 로컬 로그에서 줄을 제거합니다.
#
# Unit - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.

SUB Main()
    # 현재 스크립트 index=-1를 통해 지운 후 버퍼의 일부만 삭제된 경우에도 마찬가지입니다.
    # 변수 text는 이전에 읽은 복사본을 저장하고 GetFoundedText는 이미 지워졌습니다.

    # 현재 스크립트 index=-1를 통해 지운 후 버퍼의 일부만 삭제된 경우에도 마찬가지입니다.
    VAR text = UO.Journal(0)
    UO.DeleteJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**매개변수 및 실행 설명:**

- 현재 스크립트 index=-1를 통해 지운 후 버퍼의 일부만 삭제된 경우에도 마찬가지입니다.
- 변수 text는 이전에 읽은 복사본을 저장하고 GetFoundedText는 이미 지워졌습니다.

### 일치하는 텍스트만 제거

```vb
# 일치하는 텍스트만 제거
#
# 공유 로컬 로그에서 줄을 제거합니다.
#
# Unit - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.

SUB Main()
    # text에는 두 개의 하위 문자열이 포함되어 있습니다. 그 중 어떤 줄이라도 대소문자를 고려하지 않고 삭제됩니다. 나머지 메시지는 남아 있습니다.
    # 삭제 후 적합한 새 메시지가 없는 경우 found=0입니다. 이 구현의 빈 패턴은 모든 문자열과 일치합니다.

    # text에는 두 개의 하위 문자열이 포함되어 있습니다. 그 중 어떤 줄이라도 대소문자를 고려하지 않고 삭제됩니다. 나머지 메시지는 남아 있습니다.
    UO.DeleteJournal('notice|warning')
    VAR found = UO.InJournal('notice|warning', -1)
    UO.Print(STR(found))
END SUB
```

**매개변수 및 실행 설명:**

- text에는 두 개의 하위 문자열이 포함되어 있습니다. 그 중 어떤 줄이라도 대소문자를 고려하지 않고 삭제됩니다. 나머지 메시지는 남아 있습니다.
- 삭제 후 적합한 새 메시지가 없는 경우 found=0입니다. 이 구현의 빈 패턴은 모든 문자열과 일치합니다.

---

[ru](API-UO-DeleteJournal) · [en](API-UO-DeleteJournal-en) · [uk](API-UO-DeleteJournal-uk) · [de](API-UO-DeleteJournal-de) · [fr](API-UO-DeleteJournal-fr) · [it](API-UO-DeleteJournal-it) · [es](API-UO-DeleteJournal-es) · [zh-tw](API-UO-DeleteJournal-zh-tw) · [ja](API-UO-DeleteJournal-ja) · [ko](API-UO-DeleteJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
