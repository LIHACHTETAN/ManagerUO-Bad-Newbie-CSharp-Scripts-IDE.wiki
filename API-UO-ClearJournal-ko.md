# UO.ClearJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

공유 로컬 로그에서 줄을 제거합니다.

## 정확한 구문

```text
UO.ClearJournal() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 삭제된 행 수를 반환하지 않습니다. 적중 횟수 카운터와 현재 스크립트 선택이 재설정됩니다.

## 동작

- 공유 버퍼는 모든 스크립트에서 사용할 수 있습니다. 삭제된 줄은 더 이상 존재하지 않습니다. 이전에 다른 스크립트에 의해 저장된 스냅샷은 남아 있을 수 있지만 해당 인덱스는 -1가 됩니다.
- 텍스트 필터가 없으면 System를 포함하여 전체 버퍼 Classic UO가 지워집니다. 로컬 로그 파일과 서버 메시지는 삭제되지 않습니다.
- 기본 디렉터리: 

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

공유 로컬 로그에서 줄을 제거합니다. 공유 버퍼는 모든 스크립트에서 사용할 수 있습니다. 삭제된 줄은 더 이상 존재하지 않습니다. 이전에 다른 스크립트에 의해 저장된 스냅샷은 남아 있을 수 있지만 해당 인덱스는 -1가 됩니다. 텍스트 필터가 없으면 System를 포함하여 전체 버퍼 Classic UO가 지워집니다. 로컬 로그 파일과 서버 메시지는 삭제되지 않습니다. 기본 디렉터리: 

```csharp
case "clearjournal": DeleteJournal(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. DeleteJournal

`DeleteJournal` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `DeleteJournal`가 호출됩니다.

```csharp
public void DeleteJournal()
        {
            bridge.DeleteJournal();
            SelectJournalEntry(null);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `DeleteJournal`.

#### 3. DeleteJournal

`DeleteJournal` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void DeleteJournal(InjectionValue text) => DeleteJournal((string)text);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `DeleteJournal`.

#### 4. DeleteJournal

`DeleteJournal` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `DeleteJournal`가 호출됩니다.

```csharp
public void DeleteJournal(string text)
        {
            bridge.DeleteJournal(text);
            SelectJournalEntry(null);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `DeleteJournal`.

#### 5. DeleteJournal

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

#### 6. DeleteJournal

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
    UO.ClearJournal()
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
    UO.ClearJournal()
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
    UO.ClearJournal()
    VAR index = UO.LineIndex()
    UO.Print(STR(index))
END SUB
```

**매개변수 및 실행 설명:**

- 현재 스크립트 index=-1를 통해 지운 후 버퍼의 일부만 삭제된 경우에도 마찬가지입니다.
- 변수 text는 이전에 읽은 복사본을 저장하고 GetFoundedText는 이미 지워졌습니다.

---

[ru](API-UO-ClearJournal) · [en](API-UO-ClearJournal-en) · [uk](API-UO-ClearJournal-uk) · [de](API-UO-ClearJournal-de) · [fr](API-UO-ClearJournal-fr) · [it](API-UO-ClearJournal-it) · [es](API-UO-ClearJournal-es) · [zh-tw](API-UO-ClearJournal-zh-tw) · [ja](API-UO-ClearJournal-ja) · [ko](API-UO-ClearJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
