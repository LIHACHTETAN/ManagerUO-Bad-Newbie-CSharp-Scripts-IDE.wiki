# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.

## 정확한 구문

```text
UO.ClearContextMenu() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 모델이 있는 경우 ServerMenus.Context에서 Dispose를 호출합니다. 다음 요청 후에 새 서버 메뉴가 나타날 수 있습니다. 이것은 CloseMenu가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

현재 로컬 상황에 맞는 메뉴 모델을 제거합니다. 이 단계에서는 `ClearContextMenu`가 호출됩니다. 모델이 있는 경우 ServerMenus.Context에서 Dispose를 호출합니다. 다음 요청 후에 새 서버 메뉴가 나타날 수 있습니다. 이것은 CloseMenu가 아닙니다.

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

`ClearContextMenu` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ClearContextMenu`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 상태 지우기

```vb
# 상태 지우기
#
# 현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.

    # 현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.
    UO.ClearContextMenu()
END SUB
```

**매개변수 및 실행 설명:**

- 현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.

### 설정 후 지우기

```vb
# 설정 후 지우기
#
# 현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 스냅샷을 읽은 후 로컬 컨텍스트 메뉴를 제거합니다.

    # 스냅샷을 읽은 후 로컬 컨텍스트 메뉴를 제거합니다.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**매개변수 및 실행 설명:**

- 스냅샷을 읽은 후 로컬 컨텍스트 메뉴를 제거합니다.

### 재청소

```vb
# 재청소
#
# 현재 로컬 상황에 맞는 메뉴 모델을 제거합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

    # 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**매개변수 및 실행 설명:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
