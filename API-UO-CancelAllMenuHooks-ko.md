# UO.CancelAllMenuHooks

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

등록된 자동 hooks 이전 클라이언트 서버 메뉴를 모두 제거합니다.

## 정확한 구문

```text
UO.CancelAllMenuHooks() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- ClearMenuHooks 관리자를 호출합니다. AutoMenu 및 WaitMenu를 포함한 일회성 및 영구 선택 규칙을 제거합니다. 이 명령은 이미 열려 있는 메뉴를 닫지 않습니다. 이를 위해 CloseMenu가 사용됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

등록된 모든 자동 hooks 이전 클라이언트 서버 메뉴를 제거합니다. 이 단계에서는 `ClearMenuHooks`가 호출됩니다. ClearMenuHooks 관리자를 호출합니다. AutoMenu 및 WaitMenu를 포함한 일회성 및 영구 선택 규칙을 제거합니다. 이 명령은 이미 열려 있는 메뉴를 닫지 않습니다. 이를 위해 CloseMenu가 사용됩니다.

```csharp
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClearMenuHooks

`ClearMenuHooks` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClearMenuHooks`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 모든 hooks 제거

```vb
# 모든 hooks 제거
#
# 등록된 자동 hooks 이전 클라이언트 서버 메뉴를 모두 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 삭제는 전체 클라이언트 세트 menu hooks에 적용됩니다.

    # 삭제는 전체 클라이언트 세트 menu hooks에 적용됩니다.
    UO.CancelAllMenuHooks()
END SUB
```

**매개변수 및 실행 설명:**

- 삭제는 전체 클라이언트 세트 menu hooks에 적용됩니다.

### 조치 AutoMenu 제한

```vb
# 조치 AutoMenu 제한
#
# 등록된 자동 hooks 이전 클라이언트 서버 메뉴를 모두 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # Hook는 즉시 삭제됩니다. 미래에 일치하는 메뉴는 더 이상 자동으로 선택되지 않습니다.

    # Hook는 즉시 삭제됩니다. 미래에 일치하는 메뉴는 더 이상 자동으로 선택되지 않습니다.
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelAllMenuHooks()
END SUB
```

**매개변수 및 실행 설명:**

- Hook는 즉시 삭제됩니다. 미래에 일치하는 메뉴는 더 이상 자동으로 선택되지 않습니다.

### 자동 선택을 중지하고 메뉴를 닫습니다.

```vb
# 자동 선택을 중지하고 메뉴를 닫습니다.
#
# 등록된 자동 hooks 이전 클라이언트 서버 메뉴를 모두 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 첫 번째 명령은 hooks를 제거합니다. 두 번째는 열려 있는 이전 메뉴를 별도로 취소합니다.

    # 첫 번째 명령은 hooks를 제거합니다. 두 번째는 열려 있는 이전 메뉴를 별도로 취소합니다.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 명령은 hooks를 제거합니다. 두 번째는 열려 있는 이전 메뉴를 별도로 취소합니다.

---

[ru](API-UO-CancelAllMenuHooks) · [en](API-UO-CancelAllMenuHooks-en) · [uk](API-UO-CancelAllMenuHooks-uk) · [de](API-UO-CancelAllMenuHooks-de) · [fr](API-UO-CancelAllMenuHooks-fr) · [it](API-UO-CancelAllMenuHooks-it) · [es](API-UO-CancelAllMenuHooks-es) · [zh-tw](API-UO-CancelAllMenuHooks-zh-tw) · [ja](API-UO-CancelAllMenuHooks-ja) · [ko](API-UO-CancelAllMenuHooks-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
