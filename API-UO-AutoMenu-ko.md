# UO.AutoMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

영구 menu hook 등록: 적절한 서명이 있는 서버 메뉴가 나타나면 클라이언트가 적절한 항목을 선택합니다. 호출은 메뉴를 열지 않으며 동기적으로 기다리지 않습니다.

## 정확한 구문

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```

## 매개변수

- `prompt` — 서버 메뉴 제목의 하위 문자열입니다.
- `choice` — 메뉴 항목 서명의 하위 문자열입니다.

## 반환값

`Unit`. 호출은 hook만 기록하며 메뉴를 찾았는지 또는 항목이 성공적으로 선택되었는지 여부는 보고하지 않습니다.

## 동작

- 클라이언트가 업데이트될 때마다 hook는 제목에 `prompt`가 포함된 아직 닫히지 않은 서버 메뉴를 찾습니다. 서명에 `choice`가 포함된 항목이 발견되면 클라이언트는 해당 항목을 선택합니다. Hook는 선택 후에도 등록된 상태로 유지되므로 이후 일치하는 메뉴에서 작동합니다. `UO.CancelMenu()`를 통해 hooks를 제거할 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

영구 menu hook 등록: 적절한 서명이 있는 서버 메뉴가 나타나면 클라이언트가 적절한 항목을 선택합니다. 호출은 메뉴를 열지 않으며 동기적으로 기다리지 않습니다. 이 단계에서는 `AddMenuHook`가 호출됩니다. 클라이언트가 업데이트될 때마다 hook는 제목에 `prompt`가 포함된 아직 닫히지 않은 서버 메뉴를 찾습니다. 서명에 `choice`가 포함된 항목이 발견되면 클라이언트는 해당 항목을 선택합니다. Hook는 ​​선택 후에도 등록된 상태로 유지되므로 이후의 적합한 메뉴에서 작동합니다. `UO.CancelMenu()`를 통해 hooks를 제거할 수 있습니다.

```csharp
case "automenu":
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
                    break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

`AddMenuHook` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `AddMenuHook`가 호출됩니다.

```csharp
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `AddMenuHook`.

외부 명령 결과: `Unit`. 호출은 hook만 기록하며 메뉴를 찾았는지 또는 항목이 성공적으로 선택되었는지 여부는 보고하지 않습니다.


## 예제

### 제목이 "Choose material"인 메뉴를 기다렸다가 "Copper"라는 텍스트가 있는 항목을 선택합니다.

```vb
# 제목이 "Choose material"인 메뉴를 기다렸다가 "Copper"라는 텍스트가 있는 항목을 선택합니다.
#
# 영구 menu hook 등록: 적절한 서명이 있는 서버 메뉴가 나타나면 클라이언트가 적절한 항목을 선택합니다. 호출은 메뉴를 열지 않으며 동기적으로 기다리지 않습니다.
#
# `Unit`. 호출은 hook만 기록하며 메뉴를 찾았는지 또는 항목이 성공적으로 선택되었는지 여부는 보고하지 않습니다.

SUB Main()
    # 제목이 "Choose material"인 메뉴를 기다렸다가 "Copper"라는 텍스트가 있는 항목을 선택합니다.

    # 제목이 "Choose material"인 메뉴를 기다렸다가 "Copper"라는 텍스트가 있는 항목을 선택합니다.
    UO.AutoMenu('Choose material', 'Copper')
END SUB
```

**매개변수 및 실행 설명:**

- 제목이 "Choose material"인 메뉴를 기다렸다가 "Copper"라는 텍스트가 있는 항목을 선택합니다.

### 하위 문자열은 대소문자를 구분하지 않고 비교됩니다. hook는 후속 일치 메뉴에도 적용됩니다.

```vb
# 하위 문자열은 대소문자를 구분하지 않고 비교됩니다. hook는 후속 일치 메뉴에도 적용됩니다.
#
# 영구 menu hook 등록: 적절한 서명이 있는 서버 메뉴가 나타나면 클라이언트가 적절한 항목을 선택합니다. 호출은 메뉴를 열지 않으며 동기적으로 기다리지 않습니다.
#
# `Unit`. 호출은 hook만 기록하며 메뉴를 찾았는지 또는 항목이 성공적으로 선택되었는지 여부는 보고하지 않습니다.

SUB Main()
    # 하위 문자열은 대소문자를 구분하지 않고 비교됩니다. hook는 후속 일치 메뉴에도 적용됩니다.

    # 하위 문자열은 대소문자를 구분하지 않고 비교됩니다. hook는 후속 일치 메뉴에도 적용됩니다.
    VAR menuCaption = 'choose color'
    VAR itemCaption = 'blue'
    UO.AutoMenu(menuCaption, itemCaption)
END SUB
```

**매개변수 및 실행 설명:**

- 하위 문자열은 대소문자를 구분하지 않고 비교됩니다. hook는 후속 일치 메뉴에도 적용됩니다.

### 이 작업 기간 동안 hook를 등록한 다음 이 클라이언트의 모든 hooks를 삭제합니다.

```vb
# 이 작업 기간 동안 hook를 등록한 다음 이 클라이언트의 모든 hooks를 삭제합니다.
#
# 영구 menu hook 등록: 적절한 서명이 있는 서버 메뉴가 나타나면 클라이언트가 적절한 항목을 선택합니다. 호출은 메뉴를 열지 않으며 동기적으로 기다리지 않습니다.
#
# `Unit`. 호출은 hook만 기록하며 메뉴를 찾았는지 또는 항목이 성공적으로 선택되었는지 여부는 보고하지 않습니다.

SUB Main()
    # 이 작업 기간 동안 hook를 등록한 다음 이 클라이언트의 모든 hooks를 삭제합니다.
    # 메뉴가 나타나기 전에 다른 스크립트 작업을 수행할 수 있습니다.

    # 이 작업 기간 동안 hook를 등록한 다음 이 클라이언트의 모든 hooks를 삭제합니다.
    UO.AutoMenu('Choose material', 'Iron')
    # 메뉴가 나타나기 전에 다른 스크립트 작업을 수행할 수 있습니다.
    UO.CancelMenu()
END SUB
```

**매개변수 및 실행 설명:**

- 이 작업 기간 동안 hook를 등록한 다음 이 클라이언트의 모든 hooks를 삭제합니다.
- 메뉴가 나타나기 전에 다른 스크립트 작업을 수행할 수 있습니다.

---

[ru](API-UO-AutoMenu) · [en](API-UO-AutoMenu-en) · [uk](API-UO-AutoMenu-uk) · [de](API-UO-AutoMenu-de) · [fr](API-UO-AutoMenu-fr) · [it](API-UO-AutoMenu-it) · [es](API-UO-AutoMenu-es) · [zh-tw](API-UO-AutoMenu-zh-tw) · [ja](API-UO-AutoMenu-ja) · [ko](API-UO-AutoMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
