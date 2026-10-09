# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

CancelForYoko를 통해 모든 활성 이전 서버 메뉴를 취소합니다.

## 정확한 구문

```text
UO.CloseMenu() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 스냅샷 ServerMenus를 반복하고 각 모델을 삭제합니다. 자동 menu hooks를 삭제하지 않으며 임의의 gump/interface 창을 닫지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

CancelForYoko를 통해 모든 활성 이전 서버 메뉴를 취소합니다. 이 단계에서는 `CloseMenu`가 호출됩니다. 스냅샷 ServerMenus를 반복하고 각 모델을 삭제합니다. 자동 menu hooks를 삭제하지 않으며 임의의 gump/interface 창을 닫지 않습니다.

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

`CloseMenu` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CloseMenu`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 열려 있는 메뉴 취소

```vb
# 열려 있는 메뉴 취소
#
# CancelForYoko를 통해 모든 활성 이전 서버 메뉴를 취소합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 취소는 이전 MenuGump/서버 메뉴에 적용됩니다.

    # 취소는 이전 MenuGump/서버 메뉴에 적용됩니다.
    UO.CloseMenu()
END SUB
```

**매개변수 및 실행 설명:**

- 취소는 이전 MenuGump/서버 메뉴에 적용됩니다.

### hooks 제거 및 메뉴 취소

```vb
# hooks 제거 및 메뉴 취소
#
# CancelForYoko를 통해 모든 활성 이전 서버 메뉴를 취소합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 자동 선택과 메뉴 열기는 별도의 명령으로 처리됩니다.

    # 자동 선택과 메뉴 열기는 별도의 명령으로 처리됩니다.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**매개변수 및 실행 설명:**

- 자동 선택과 메뉴 열기는 별도의 명령으로 처리됩니다.

### 시청 후 취소

```vb
# 시청 후 취소
#
# CancelForYoko를 통해 모든 활성 이전 서버 메뉴를 취소합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 메뉴를 취소한 후에도 목록의 스냅샷은 items에 저장됩니다.

    # 메뉴를 취소한 후에도 목록의 스냅샷은 items에 저장됩니다.
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**매개변수 및 실행 설명:**

- 메뉴를 취소한 후에도 목록의 스냅샷은 items에 저장됩니다.

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
