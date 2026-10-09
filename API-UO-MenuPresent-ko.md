# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

MenuPresent는 WaitingMenu를 직접 호출합니다.

## 정확한 구문

```text
UO.MenuPresent() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer Boolean: 1 - 예 server menu, 0 - 아니요.

## 동작

- MenuPresent는 WaitingMenu를 직접 호출합니다. GetGumpsCount, 컨텍스트 메뉴, 등록된 hooks는 확인하지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

MenuPresent는 WaitingMenu를 직접 호출합니다.

MenuPresent는 WaitingMenu를 직접 호출합니다. GetGumpsCount, 컨텍스트 메뉴, 등록된 hooks는 확인하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent는 WaitingMenu를 직접 호출합니다. GetGumpsCount, 컨텍스트 메뉴, 등록된 hooks는 확인하지 않습니다.

Integer Boolean: 1 - 예 server menu, 0 - 아니요.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `MenuPresent`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# MenuPresent는 WaitingMenu를 직접 호출합니다.
#
# Integer Boolean: 1 - 예 server menu, 0 - 아니요.

Sub Main()
    # MenuPresent는 WaitingMenu를 직접 호출합니다.

    # MenuPresent는 WaitingMenu를 직접 호출합니다.
    UO.Print(UO.MenuPresent())
End Sub
```

**매개변수 및 실행 설명:**

- MenuPresent는 WaitingMenu를 직접 호출합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# MenuPresent는 WaitingMenu를 직접 호출합니다.
#
# Integer Boolean: 1 - 예 server menu, 0 - 아니요.

Sub Main()
    # MenuPresent는 WaitingMenu를 직접 호출합니다. GetGumpsCount, 상황에 맞는 메뉴 또는
    # hooks를 등록했습니다.

    # MenuPresent는 WaitingMenu를 직접 호출합니다. GetGumpsCount, 컨텍스트 메뉴, 등록된 hooks는 확인하지 않습니다.
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**매개변수 및 실행 설명:**

- MenuPresent는 WaitingMenu를 직접 호출합니다. GetGumpsCount, 컨텍스트 메뉴, 등록된 hooks는 확인하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# MenuPresent는 WaitingMenu를 직접 호출합니다.
#
# Integer Boolean: 1 - 예 server menu, 0 - 아니요.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
