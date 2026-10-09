# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

server menu의 필수 출현 횟수는 제한되어 있습니다.

## 정확한 구문

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## 매개변수

- `delay` — Integer timeout(밀리초), 음수는 0가 됩니다. 0를 사용하더라도 한 번의 검사가 수행됩니다.
- `delayValue` — Integer timeout(밀리초), 음수는 0가 됩니다. 0를 사용하더라도 한 번의 검사가 수행됩니다.
- `menuCount` — 선택적인 출현 횟수, 최소 1; 기본 1. 이것은 메뉴 항목의 개수가 아닙니다.
- `menuCountValue` — 선택적인 출현 횟수, 최소 1; 기본 1. 이것은 메뉴 항목의 개수가 아닙니다.
- `blockMenu` — 조건이 충족되면 선택적 0이 아닌 숫자가 menu를 닫습니다. 0가 그를 떠난다.
- `blockMenuValue` — 조건이 충족되면 선택적 0이 아닌 숫자가 menu를 닫습니다. 0가 그를 떠난다.
- `menuName` — 정확한 제목은 선택사항이며 대소문자를 구분합니다. 비어 있으면 누구나 허용됩니다.
- `menuNameValue` — 정확한 제목은 선택사항이며 대소문자를 구분합니다. 비어 있으면 누구나 허용됩니다.
- `skillOrSerial` — 선택적 마지막 인수: TriggerWaitAction는 먼저 명명된 스킬 또는 serial라는 개체를 사용할 수 있습니다. 기본적으로 0는 작업이 없습니다.

## 반환값

Integer Boolean: 1 - 적어도 menuCount 다른 모양이 발견되었으며 마지막 모양에는 원하는 제목이 있습니다. 0-timeout. 기존 메뉴는 바로 카운트가 가능합니다.

## 동작

- TriggerWaitAction가 GetLastMenuIdentity를 읽은 후; 새로운 identity는 카운터를 증가시킵니다. 빈 identity는 이전 메뉴의 메모리를 재설정하므로 닫거나 다시 연 후에 동일한 메뉴를 다시 계산할 수 있습니다.
- 경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu는 menu를 닫습니다. Wait부터 25 ms까지 수표 사이; 헤더는 substring가 아닌 Ordinal로 확인됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitingForMenu

server menu의 필수 출현 횟수는 제한되어 있습니다.

TriggerWaitAction가 GetLastMenuIdentity를 읽은 후; 새로운 identity는 카운터를 증가시킵니다. 빈 identity는 이전 메뉴의 메모리를 재설정하므로 닫거나 다시 연 후에 동일한 메뉴를 다시 계산할 수 있습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitingForMenu`.

#### 2. TriggerWaitAction

TriggerWaitAction가 GetLastMenuIdentity를 읽은 후; 새로운 identity는 카운터를 증가시킵니다. 빈 identity는 이전 메뉴의 메모리를 재설정하므로 닫거나 다시 연 후에 동일한 메뉴를 다시 계산할 수 있습니다.

경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu는 menu를 닫습니다. Wait부터 25 ms까지 수표 사이; 헤더는 substring가 아닌 Ordinal로 확인됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu는 menu를 닫습니다. Wait부터 25 ms까지 수표 사이; 헤더는 substring가 아닌 Ordinal로 확인됩니다.

경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu는 menu를 닫습니다. Wait부터 25 ms까지 수표 사이; 헤더는 substring가 아닌 Ordinal로 확인됩니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu는 menu를 닫습니다. Wait부터 25 ms까지 수표 사이; 헤더는 substring가 아닌 Ordinal로 확인됩니다.

Integer Boolean: 1 - 적어도 menuCount 다른 모양이 발견되었으며 마지막 모양에는 원하는 제목이 있습니다. 0-timeout. 기존 메뉴는 바로 카운트가 가능합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetLastMenuCaption`.

경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu는 menu를 닫습니다. Wait부터 25 ms까지 수표 사이; 헤더는 substring가 아닌 Ordinal로 확인됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# server menu의 필수 출현 횟수는 제한되어 있습니다.
#
# Integer Boolean: 1 - 최소 menuCount의 다른 모양이 발견되었으며 마지막 모양에는 원하는 모양이 있습니다.
# 제목; 0-timeout. 기존 메뉴는 바로 카운트가 가능합니다.

Sub Main()
    # server menu의 필수 출현 횟수는 제한되어 있습니다.

    # server menu의 필수 출현 횟수는 제한되어 있습니다.
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**매개변수 및 실행 설명:**

- server menu의 필수 출현 횟수는 제한되어 있습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# server menu의 필수 출현 횟수는 제한되어 있습니다.
#
# Integer Boolean: 1 - 최소 menuCount의 다른 모양이 발견되었으며 마지막 모양에는 원하는 모양이 있습니다.
# 제목; 0-timeout. 기존 메뉴는 바로 카운트가 가능합니다.

Sub Main()
    # TriggerWaitAction가 GetLastMenuIdentity를 읽은 후; 새로운 identity는 카운터를 증가시킵니다. 비어 있음
    # identity는 이전 메뉴의 메모리를 재설정하므로 닫거나 다시 연 후에도 동일한 메뉴를 사용할 수 있습니다.
    # 다시 계산해 보세요.

    # TriggerWaitAction가 GetLastMenuIdentity를 읽은 후; 새로운 identity는 카운터를 증가시킵니다. 빈 identity는 이전 메뉴의 메모리를 재설정하므로 닫거나 다시 연 후에 동일한 메뉴를 다시 계산할 수 있습니다.
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**매개변수 및 실행 설명:**

- TriggerWaitAction가 GetLastMenuIdentity를 읽은 후; 새로운 identity는 카운터를 증가시킵니다. 빈 identity는 이전 메뉴의 메모리를 재설정하므로 닫거나 다시 연 후에 동일한 메뉴를 다시 계산할 수 있습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# server menu의 필수 출현 횟수는 제한되어 있습니다.
#
# Integer Boolean: 1 - 최소 menuCount의 다른 모양이 발견되었으며 마지막 모양에는 원하는 모양이 있습니다.
# 제목; 0-timeout. 기존 메뉴는 바로 카운트가 가능합니다.

Sub Main()
    # 경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu가 닫힙니다.
    # menu. Wait부터 25 ms까지의 검사 사이; 헤더는 substring가 아닌 Ordinal에 의해 확인됩니다.

    # 경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu는 menu를 닫습니다. Wait부터 25 ms까지 수표 사이; 헤더는 substring가 아닌 Ordinal로 확인됩니다.
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 경계 count는 새로운 identity로만 검사됩니다. 일치하면 blockMenu는 menu를 닫습니다. Wait부터 25 ms까지 수표 사이; 헤더는 substring가 아닌 Ordinal로 확인됩니다.

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
