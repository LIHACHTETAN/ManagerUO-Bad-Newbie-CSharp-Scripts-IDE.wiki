# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

등록된 menu hooks의 존재를 읽습니다.

## 정확한 구문

```text
UO.MenuHookPresent() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks 번호. 메뉴 자체가 여전히 누락되었을 수 있습니다.

## 동작

- 등록된 menu hooks의 존재를 읽습니다. 메뉴를 기다리지 않고, 서버 gump의 존재를 확인하지 않으며, hook를 소비하지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

등록된 menu hooks의 존재를 읽습니다.

등록된 menu hooks의 존재를 읽습니다. 메뉴를 기다리지 않고, 서버 gump의 존재를 확인하지 않으며, hook를 소비하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

등록된 menu hooks의 존재를 읽습니다. 메뉴를 기다리지 않고, 서버 gump의 존재를 확인하지 않으며, hook를 소비하지 않습니다.

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks 번호. 메뉴 자체가 여전히 누락되었을 수 있습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MenuHookPresent`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 등록된 menu hooks의 존재를 읽습니다.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks 번호. 메뉴 자체가 여전히 누락되었을 수 있습니다.

Sub Main()
    # 등록된 menu hooks의 존재를 읽습니다.

    # 등록된 menu hooks의 존재를 읽습니다.
    UO.Print(UO.MenuHookPresent())
End Sub
```

**매개변수 및 실행 설명:**

- 등록된 menu hooks의 존재를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 등록된 menu hooks의 존재를 읽습니다.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks 번호. 메뉴 자체가 여전히 누락되었을 수 있습니다.

Sub Main()
    # 등록된 menu hooks의 존재를 읽습니다. 메뉴를 기다리지 않고 서버 가용성을 확인하지 않습니다.
    # gump이며 hook를 소비하지 않습니다.

    # 등록된 menu hooks의 존재를 읽습니다. 메뉴를 기다리지 않고, 서버 gump의 존재를 확인하지 않으며, hook를 소비하지 않습니다.
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**매개변수 및 실행 설명:**

- 등록된 menu hooks의 존재를 읽습니다. 메뉴를 기다리지 않고, 서버 gump의 존재를 확인하지 않으며, hook를 소비하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 등록된 menu hooks의 존재를 읽습니다.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks 번호. 메뉴 자체가 여전히 누락되었을 수 있습니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
