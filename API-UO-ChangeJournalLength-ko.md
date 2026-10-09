# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

유지되는 클라이언트 로그 기록 제한을 변경합니다.

## 정확한 구문

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## 매개변수

- `newLength` — Integer로 변환할 레코드 수입니다. Runtime는 아래에서 1로 제한됩니다. JournalManager는 Constants.MAX_JOURNAL_HISTORY_COUNT 이상으로 제한됩니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- state.JournalLength를 저장한 다음 SetJournalLength를 호출합니다. JournalManager는 가장 오래된 항목을 새로운 제한까지 삭제하여 기존 기록을 줄입니다. 필터링된 항목과 로그 표시는 별도의 메커니즘입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

유지되는 클라이언트 로그 기록 제한을 변경합니다. 이 단계에서는 `SetJournalLength`가 호출됩니다. `JournalLength`의 상태를 읽거나 변경합니다. state.JournalLength를 저장한 다음 SetJournalLength를 호출합니다. JournalManager는 가장 오래된 항목을 새로운 제한까지 삭제하여 기존 기록을 줄입니다. 필터링된 항목과 로그 표시는 별도의 메커니즘입니다.

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

`SetJournalLength` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `SetJournalLength`가 호출됩니다.

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetJournalLength`.

#### 3. SetYokoHistoryLimit

`SetYokoHistoryLimit` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 기능 `SetYokoHistoryLimit`.

#### 4. SetJournalLength

`SetJournalLength` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; 기능 `SetJournalLength`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 100 레코드의 기록

```vb
# 100 레코드의 기록
#
# 유지되는 클라이언트 로그 기록 제한을 변경합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 새로운 제한은 저장되는 레코드 수를 제한합니다.

    # 새로운 제한은 저장되는 레코드 수를 제한합니다.
    UO.ChangeJournalLength(100)
END SUB
```

**매개변수 및 실행 설명:**

- 새로운 제한은 저장되는 레코드 수를 제한합니다.

### 최소한의 역사

```vb
# 최소한의 역사
#
# 유지되는 클라이언트 로그 기록 제한을 변경합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 제한이 줄어들면 오래된 항목이 삭제됩니다.

    # 제한이 줄어들면 오래된 항목이 삭제됩니다.
    UO.ChangeJournalLength(1)
END SUB
```

**매개변수 및 실행 설명:**

- 제한이 줄어들면 오래된 항목이 삭제됩니다.

### 제로 입력

```vb
# 제로 입력
#
# 유지되는 클라이언트 로그 기록 제한을 변경합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 로그를 지우는 대신 0이 1로 정규화됩니다.

    # 로그를 지우는 대신 0이 1로 정규화됩니다.
    UO.ChangeJournalLength(0)
END SUB
```

**매개변수 및 실행 설명:**

- 로그를 지우는 대신 0이 1로 정규화됩니다.

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
