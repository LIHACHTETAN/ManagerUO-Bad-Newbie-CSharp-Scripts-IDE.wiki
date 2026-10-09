# UO.GlobalChatSendMsg

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

글로벌 채팅에 메시지를 보냅니다.

## 정확한 구문

```text
UO.GlobalChatSendMsg(MsgText:Any) -> Unit
```

## 매개변수

- `MsgText` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

글로벌 채팅에 메시지를 보냅니다.

전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatSend

전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GlobalChatSend`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 글로벌 채팅에 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 글로벌 채팅에 메시지를 보냅니다.

    # 글로벌 채팅에 메시지를 보냅니다.
    UO.GlobalChatSendMsg("Hello")
End Sub
```

**매개변수 및 실행 설명:**

- 글로벌 채팅에 메시지를 보냅니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 글로벌 채팅에 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 채팅 상태를 사용합니다.
    # 클라이언트/서버; 팀은 채널 자체를 선택하지 않습니다.

    # 전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.
    Dim message = "Hello"
    If UO.IsOnline() Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 글로벌 채팅에 메시지를 보냅니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    SendText("Hello")
End Sub

Sub SendText(message)
    # 예제에서는 여기서 API가 아닌 빈 줄을 건너뜁니다.
    If Len(message) > 0 Then
        UO.GlobalChatSendMsg(message)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-GlobalChatSendMsg) · [en](API-UO-GlobalChatSendMsg-en) · [uk](API-UO-GlobalChatSendMsg-uk) · [de](API-UO-GlobalChatSendMsg-de) · [fr](API-UO-GlobalChatSendMsg-fr) · [it](API-UO-GlobalChatSendMsg-it) · [es](API-UO-GlobalChatSendMsg-es) · [zh-tw](API-UO-GlobalChatSendMsg-zh-tw) · [ja](API-UO-GlobalChatSendMsg-ja) · [ko](API-UO-GlobalChatSendMsg-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
