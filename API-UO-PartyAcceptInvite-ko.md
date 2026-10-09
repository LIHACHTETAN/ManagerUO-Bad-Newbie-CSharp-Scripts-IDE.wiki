# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

저장된 그룹 초대를 수락합니다.

## 정확한 구문

```text
UO.PartyAcceptInvite() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- PartyAcceptInvite Party.Inviter가 0이 아닌 경우 RequestPartyAccept를 보내고 로컬로 Leader=Inviter를 할당하고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

저장된 그룹 초대를 수락합니다.

PartyAcceptInvite Party.Inviter가 0이 아닌 경우 RequestPartyAccept를 보내고 로컬로 Leader=Inviter를 할당하고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite Party.Inviter가 0이 아닌 경우 RequestPartyAccept를 보내고 로컬로 Leader=Inviter를 할당하고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PartyAcceptInvite`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 저장된 그룹 초대를 수락합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 저장된 그룹 초대를 수락합니다.

    # 저장된 그룹 초대를 수락합니다.
    UO.PartyAcceptInvite()
End Sub
```

**매개변수 및 실행 설명:**

- 저장된 그룹 초대를 수락합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 저장된 그룹 초대를 수락합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # PartyAcceptInvite Party.Inviter가 0이 아닌 경우 RequestPartyAccept를 로컬로 보냅니다.
    # Leader=Inviter를 할당하고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.

    # PartyAcceptInvite Party.Inviter가 0이 아닌 경우 RequestPartyAccept를 보내고 로컬로 Leader=Inviter를 할당하고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**매개변수 및 실행 설명:**

- PartyAcceptInvite Party.Inviter가 0이 아닌 경우 RequestPartyAccept를 보내고 로컬로 Leader=Inviter를 할당하고 Inviter를 지웁니다. 초대가 없으면 아무 조치도 없습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 저장된 그룹 초대를 수락합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
