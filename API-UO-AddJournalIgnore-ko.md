# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

게임 로그 항목 ClassicUO에 대한 로컬 텍스트 필터를 추가합니다.

## 정확한 구문

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## 매개변수

- `Str` — 로그 항목의 텍스트 내에서 검색할 비어 있지 않은 텍스트 조각입니다.

## 반환값

`Unit`. 이 명령은 일치 항목 수를 반환하지 않습니다.

## 동작

- 텍스트가 가장자리에서 잘립니다. 빈 줄이 추가되지 않습니다. 레코드를 확인할 때 하위 문자열 검색은 대소문자를 구분하지 않고 수행됩니다. 일치하는 항목은 클라이언트 로그에 로컬로 숨겨집니다. 서버가 필터를 받지 못합니다. `UO.ClearJournalIgnore()`는 추가된 모든 텍스트 필터를 지웁니다. 이미 표시된 항목은 지워도 복원되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

ClassicUO 게임 로그 항목에 대한 로컬 텍스트 필터를 추가합니다. 이 단계에서는 `AddJournalIgnore`가 호출됩니다. 텍스트가 가장자리에서 잘립니다. 빈 줄이 추가되지 않습니다. 레코드를 확인할 때 하위 문자열 검색은 대소문자를 구분하지 않고 수행됩니다. 일치하는 항목은 클라이언트 로그에 로컬로 숨겨집니다. 서버가 필터를 받지 못합니다. `UO.ClearJournalIgnore()`는 추가된 모든 텍스트 필터를 지웁니다. 이미 표시된 항목은 지워도 복원되지 않습니다.

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

`AddJournalIgnore` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

`AddYokoIgnoredText` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 기능 `AddYokoIgnoredText`.

#### 4. ShouldDisplay

`ShouldDisplay` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 기능 `ShouldDisplay`.

외부 명령 결과: `Unit`. 이 명령은 일치 항목 수를 반환하지 않습니다.


## 예제

### 이 문구가 포함된 새 게시물을 숨깁니다.

```vb
# 이 문구가 포함된 새 게시물을 숨깁니다.
#
# 게임 로그 항목 ClassicUO에 대한 로컬 텍스트 필터를 추가합니다.
#
# `Unit`. 이 명령은 일치 항목 수를 반환하지 않습니다.

SUB Main()
    # 이 문구가 포함된 새 게시물을 숨깁니다.

    # 이 문구가 포함된 새 게시물을 숨깁니다.
    UO.AddJournalIgnore('You see')
END SUB
```

**매개변수 및 실행 설명:**

- 이 문구가 포함된 새 게시물을 숨깁니다.

### 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다.

```vb
# 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다.
#
# 게임 로그 항목 ClassicUO에 대한 로컬 텍스트 필터를 추가합니다.
#
# `Unit`. 이 명령은 일치 항목 수를 반환하지 않습니다.

SUB Main()
    # 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다.

    # 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다.
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**매개변수 및 실행 설명:**

- 필터는 대소문자를 구분하지 않는 하위 문자열을 검색합니다.

### 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다.

```vb
# 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다.
#
# 게임 로그 항목 ClassicUO에 대한 로컬 텍스트 필터를 추가합니다.
#
# `Unit`. 이 명령은 일치 항목 수를 반환하지 않습니다.

SUB Main()
    # 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다.

    # 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다.
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**매개변수 및 실행 설명:**

- 여러 통화를 하면 독립적인 텍스트 필터가 추가됩니다.

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
