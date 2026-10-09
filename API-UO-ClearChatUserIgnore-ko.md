# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.

## 정확한 구문

```text
UO.ClearChatUserIgnore() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 필터를 제거해도 기록 항목이 삭제되거나 AddJournalIgnore 텍스트 필터가 취소되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

대소문자를 구분하는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다. 이 단계에서는 `ClearChatUserIgnore`가 호출됩니다. 필터를 제거해도 기록 항목이 삭제되거나 AddJournalIgnore 텍스트 필터가 취소되지 않습니다.

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

`ClearChatUserIgnore` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

`ClearYokoIgnoredUsers` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 기능 `ClearYokoIgnoredUsers`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 상태 지우기

```vb
# 상태 지우기
#
# 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.

    # 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.
    UO.ClearChatUserIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.

### 설정 후 지우기

```vb
# 설정 후 지우기
#
# 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # Vendor를 대신하여 메시지가 다시 표시되도록 허용합니다.

    # Vendor를 대신하여 메시지가 다시 표시되도록 허용합니다.
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- Vendor를 대신하여 메시지가 다시 표시되도록 허용합니다.

### 재청소

```vb
# 재청소
#
# 대소문자를 구분하지 않는 모든 보낸 사람 이름 필터 JournalManager를 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**매개변수 및 실행 설명:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
