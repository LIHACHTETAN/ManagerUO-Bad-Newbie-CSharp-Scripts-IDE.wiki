# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

모든 텍스트 필터 JournalManager를 제거합니다.

## 정확한 구문

```text
UO.ClearJournalIgnore() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 필터를 제거해도 기록이 삭제되거나 AddChatUserIgnore 이름 필터가 취소되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

모든 JournalManager 텍스트 필터를 제거합니다. 이 단계에서는 `ClearJournalIgnore`가 호출됩니다. 필터를 제거해도 기록이 삭제되거나 AddChatUserIgnore 이름 필터가 취소되지 않습니다.

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

`ClearJournalIgnore` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

`ClearYokoIgnoredText` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 기능 `ClearYokoIgnoredText`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 상태 지우기

```vb
# 상태 지우기
#
# 모든 텍스트 필터 JournalManager를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 모든 텍스트 필터 JournalManager를 제거합니다.

    # 모든 텍스트 필터 JournalManager를 제거합니다.
    UO.ClearJournalIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- 모든 텍스트 필터 JournalManager를 제거합니다.

### 설정 후 지우기

```vb
# 설정 후 지우기
#
# 모든 텍스트 필터 JournalManager를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # You see 텍스트가 다시 표시되도록 허용합니다.

    # You see 텍스트가 다시 표시되도록 허용합니다.
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- You see 텍스트가 다시 표시되도록 허용합니다.

### 재청소

```vb
# 재청소
#
# 모든 텍스트 필터 JournalManager를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
