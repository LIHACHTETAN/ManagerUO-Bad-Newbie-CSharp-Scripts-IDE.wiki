# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.

## 정확한 구문

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## 매개변수

- `UserName` — 로그 보낸 사람의 이름. 비어 있거나 공백이 포함된 값은 무시됩니다. 가장자리 공간이 제거됩니다.

## 반환값

`Unit`. 이 명령은 성공적인 추가를 반환하지 않습니다.

## 동작

- 보낸 사람 이름 비교에서는 대소문자를 구분하지 않습니다. 일치하는 이름의 메시지는 로컬 로그 필터에 의해 숨겨집니다. 이는 서버의 플레이어를 차단하는 것이 아닙니다. `UO.ClearChatUserIgnore()`는 전체 로컬 이름 목록을 지웁니다. 필터를 지워도 이미 표시에서 제외된 기록은 복원되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다. 이 단계에서는 `AddChatUserIgnore`가 호출됩니다. 보낸 사람 이름 비교에서는 대소문자를 구분하지 않습니다. 일치하는 이름의 메시지는 로컬 로그 필터에 의해 숨겨집니다. 이는 서버의 플레이어를 차단하는 것이 아닙니다. `UO.ClearChatUserIgnore()`는 전체 로컬 이름 목록을 지웁니다. 필터를 지워도 이미 표시에서 제외된 기록은 복원되지 않습니다.

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

`AddChatUserIgnore` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

`AddYokoIgnoredUser` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; 기능 `AddYokoIgnoredUser`.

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

외부 명령 결과: `Unit`. 이 명령은 성공적인 추가를 반환하지 않습니다.


## 예제

### 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다.

```vb
# 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다.
#
# 로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.
#
# `Unit`. 이 명령은 성공적인 추가를 반환하지 않습니다.

SUB Main()
    # 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다.

    # 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다.
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**매개변수 및 실행 설명:**

- 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다.

### 문자열 변수를 통해 이름을 전달합니다.

```vb
# 문자열 변수를 통해 이름을 전달합니다.
#
# 로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.
#
# `Unit`. 이 명령은 성공적인 추가를 반환하지 않습니다.

SUB Main()
    # 문자열 변수를 통해 이름을 전달합니다.

    # 문자열 변수를 통해 이름을 전달합니다.
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**매개변수 및 실행 설명:**

- 문자열 변수를 통해 이름을 전달합니다.

### 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다.

```vb
# 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다.
#
# 로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.
#
# `Unit`. 이 명령은 성공적인 추가를 반환하지 않습니다.

SUB Main()
    # 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다.

    # 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다.
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**매개변수 및 실행 설명:**

- 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다.

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
