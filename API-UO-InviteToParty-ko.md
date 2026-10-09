# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

그룹에 가입할 캐릭터의 초대를 요청합니다.

## 정확한 구문

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## 매개변수

- `id` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `serialOrName` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- PartyInvite는 serial를 _manager.QueueTarget에 넣은 다음 RequestPartyInviteByTarget를 호출합니다. 먼저 대상의 대기열이 준비된 다음 초대 요청이 전송됩니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

그룹에 가입할 캐릭터의 초대를 요청합니다.

PartyInvite는 serial를 _manager.QueueTarget에 넣은 다음 RequestPartyInviteByTarget를 호출합니다. 먼저 대상의 대기열이 준비된 다음 초대 요청이 전송됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite는 serial를 _manager.QueueTarget에 넣은 다음 RequestPartyInviteByTarget를 호출합니다. 먼저 대상의 대기열이 준비된 다음 초대 요청이 전송됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PartyInvite`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 그룹에 가입할 캐릭터의 초대를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 그룹에 가입할 캐릭터의 초대를 요청합니다.

    # 그룹에 가입할 캐릭터의 초대를 요청합니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 그룹에 가입할 캐릭터의 초대를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 그룹에 가입할 캐릭터의 초대를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # PartyInvite는 serial를 _manager.QueueTarget에 넣은 다음 호출합니다.
    # RequestPartyInviteByTarget. 먼저 대상의 대기열이 준비된 다음 요청이 전송됩니다.
    # 초대장.

    # PartyInvite는 serial를 _manager.QueueTarget에 넣은 다음 RequestPartyInviteByTarget를 호출합니다. 먼저 대상의 대기열이 준비된 다음 초대 요청이 전송됩니다.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- PartyInvite는 serial를 _manager.QueueTarget에 넣은 다음 RequestPartyInviteByTarget를 호출합니다. 먼저 대상의 대기열이 준비된 다음 초대 요청이 전송됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 그룹에 가입할 캐릭터의 초대를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists는 로컬 객체 로딩만 확인합니다.
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
