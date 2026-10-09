# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

_world.ServerMenus.Snapshot().Length != 0를 읽습니다.

## 정확한 구문

```text
UO.WaitingMenu() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer Boolean: 1 - ServerMenus에는 하나 이상의 메뉴가 있지만 0에는 메뉴가 없습니다. 이것은 스크립트를 기다리지 않고 메뉴를 갖는 것입니다.

## 동작

- _world.ServerMenus.Snapshot().Length != 0를 읽습니다. Legacy server menus는 일반적인 서버 gumps 및 컨텍스트 메뉴와 분리되어 있습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitingMenu

_world.ServerMenus.Snapshot().Length != 0를 읽습니다.

_world.ServerMenus.Snapshot().Length != 0를 읽습니다. Legacy server menus는 일반적인 서버 gumps 및 컨텍스트 메뉴와 분리되어 있습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitingMenu`.

#### 2. WaitingMenu

_world.ServerMenus.Snapshot().Length != 0를 읽습니다. Legacy server menus는 일반적인 서버 gumps 및 컨텍스트 메뉴와 분리되어 있습니다.

Integer Boolean: 1 - ServerMenus에는 하나 이상의 메뉴가 있지만 0에는 메뉴가 없습니다. 이것은 스크립트를 기다리지 않고 메뉴를 갖는 것입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `WaitingMenu`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# _world.ServerMenus.Snapshot().Length != 0를 읽습니다.
#
# Integer Boolean: 1 - ServerMenus에는 하나 이상의 메뉴가 있지만 0에는 메뉴가 없습니다. 이것은 메뉴의 존재입니다.
# 스크립트를 기다리고 있습니다.

Sub Main()
    # _world.ServerMenus.Snapshot().Length != 0를 읽습니다.

    # _world.ServerMenus.Snapshot().Length != 0를 읽습니다.
    UO.Print(UO.WaitingMenu())
End Sub
```

**매개변수 및 실행 설명:**

- _world.ServerMenus.Snapshot().Length != 0를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# _world.ServerMenus.Snapshot().Length != 0를 읽습니다.
#
# Integer Boolean: 1 - ServerMenus에는 하나 이상의 메뉴가 있지만 0에는 메뉴가 없습니다. 이것은 메뉴의 존재입니다.
# 스크립트를 기다리고 있습니다.

Sub Main()
    # _world.ServerMenus.Snapshot().Length != 0를 읽습니다. Legacy server menus는 평소와 분리되어 있습니다.
    # 서버 gumps 및 상황에 맞는 메뉴.

    # _world.ServerMenus.Snapshot().Length != 0를 읽습니다. Legacy server menus는 일반적인 서버 gumps 및 컨텍스트 메뉴와 분리되어 있습니다.
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**매개변수 및 실행 설명:**

- _world.ServerMenus.Snapshot().Length != 0를 읽습니다. Legacy server menus는 일반적인 서버 gumps 및 컨텍스트 메뉴와 분리되어 있습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# _world.ServerMenus.Snapshot().Length != 0를 읽습니다.
#
# Integer Boolean: 1 - ServerMenus에는 하나 이상의 메뉴가 있지만 0에는 메뉴가 없습니다. 이것은 메뉴의 존재입니다.
# 스크립트를 기다리고 있습니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
