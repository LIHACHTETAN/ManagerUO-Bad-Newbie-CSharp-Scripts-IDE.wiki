# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다.

## 정확한 구문

```text
UO.PartyMembersList() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

로컬 Party.Members의 Array Integer serial 멤버입니다. 빈 항목/Serial=0는 제외됩니다. 배열이 비어 있을 수 있습니다.

## 동작

- Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다. 호출은 서버에서 그룹을 업데이트하지 않으며 구성원을 초대하지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다.

Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다. 호출은 서버에서 그룹을 업데이트하지 않으며 구성원을 초대하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다. 호출은 서버에서 그룹을 업데이트하지 않으며 구성원을 초대하지 않습니다.

로컬 Party.Members의 Array Integer serial 멤버입니다. 빈 항목/Serial=0는 제외됩니다. 배열이 비어 있을 수 있습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PartyMembersList`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다.
#
# 로컬 Party.Members의 Array Integer serial 멤버입니다. 빈 항목/Serial=0
# 제외됩니다. 배열이 비어 있을 수 있습니다.

Sub Main()
    # Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다.

    # Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다.
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다.
#
# 로컬 Party.Members의 Array Integer serial 멤버입니다. 빈 항목/Serial=0
# 제외됩니다. 배열이 비어 있을 수 있습니다.

Sub Main()
    # Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다. 도전
    # 서버에서 그룹을 업데이트하지 않으며 참가자를 초대하지 않습니다.

    # Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다. 호출은 서버에서 그룹을 업데이트하지 않으며 구성원을 초대하지 않습니다.
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다. 호출은 서버에서 그룹을 업데이트하지 않으며 구성원을 초대하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# Bridge는 Party.Members의 비어 있지 않은 항목을 필터링하고 serial를 목록 순서로 저장합니다.
#
# 로컬 Party.Members의 Array Integer serial 멤버입니다. 빈 항목/Serial=0
# 제외됩니다. 배열이 비어 있을 수 있습니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
