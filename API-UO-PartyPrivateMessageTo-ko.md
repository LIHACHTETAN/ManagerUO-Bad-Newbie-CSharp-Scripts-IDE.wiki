# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

그룹 구성원에게 비공개 메시지를 보냅니다.

## 정확한 구문

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## 매개변수

- `ObjID` — Serial/ID 개체: Integer, 숫자/hex 문자열 또는 설정된 별칭(예: "lasttarget"). 이것은 graphic/type가 아닙니다. 조치를 취하기 전에 로드된 개체를 확인하십시오.
- `Msg` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- PartySay는 Text(1) 및 Arg(0)를 수신합니다. GameActions.SayParty(text, serial)는 전송된 serial로 메시지 주소를 지정합니다. 순서는 먼저 ObjID, 그 다음 Msg입니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

그룹 구성원에게 비공개 메시지를 보냅니다.

PartySay는 Text(1) 및 Arg(0)를 수신합니다. GameActions.SayParty(text, serial)는 전송된 serial로 메시지 주소를 지정합니다. 순서는 먼저 ObjID, 그 다음 Msg입니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay는 Text(1) 및 Arg(0)를 수신합니다. GameActions.SayParty(text, serial)는 전송된 serial로 메시지 주소를 지정합니다. 순서는 먼저 ObjID, 그 다음 Msg입니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `PartySay`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 그룹 구성원에게 비공개 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 그룹 구성원에게 비공개 메시지를 보냅니다.

    # 그룹 구성원에게 비공개 메시지를 보냅니다.
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**매개변수 및 실행 설명:**

- 그룹 구성원에게 비공개 메시지를 보냅니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 그룹 구성원에게 비공개 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # PartySay는 Text(1) 및 Arg(0)를 수신합니다. GameActions.SayParty(text, serial)는 메시지 주소를 지정합니다.
    # serial에 의해 전송됩니다. 순서는 먼저 ObjID, 그 다음 Msg입니다.

    # PartySay는 Text(1) 및 Arg(0)를 수신합니다. GameActions.SayParty(text, serial)는 전송된 serial로 메시지 주소를 지정합니다. 순서는 먼저 ObjID, 그 다음 Msg입니다.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**매개변수 및 실행 설명:**

- PartySay는 Text(1) 및 Arg(0)를 수신합니다. GameActions.SayParty(text, serial)는 전송된 serial로 메시지 주소를 지정합니다. 순서는 먼저 ObjID, 그 다음 Msg입니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 그룹 구성원에게 비공개 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID는 올바른 그룹 구성원을 참조해야 합니다.
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
