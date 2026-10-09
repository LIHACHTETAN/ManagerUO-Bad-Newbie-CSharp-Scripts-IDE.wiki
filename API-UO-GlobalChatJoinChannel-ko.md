# UO.GlobalChatJoinChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

글로벌 채팅 채널에 입장을 요청합니다.

## 정확한 구문

```text
UO.GlobalChatJoinChannel(ChName:Any) -> Unit
```

## 매개변수

- `ChName` — ToString를 통한 문자 메시지; 전송된 상태로 저장됩니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 전달된 채널 이름과 함께 Send_ChatJoinCommand를 보냅니다. 채널의 존재 여부와 들어갈 수 있는 권한은 서버에 의해 결정됩니다. 로컬 활성 채널의 이름은 별도로 읽혀집니다.
- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

글로벌 채팅 채널에 입장을 요청합니다.

전달된 채널 이름과 함께 Send_ChatJoinCommand를 보냅니다. 채널의 존재 여부와 들어갈 수 있는 권한은 서버에 의해 결정됩니다. 로컬 활성 채널의 이름은 별도로 읽혀집니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatJoin

전달된 채널 이름과 함께 Send_ChatJoinCommand를 보냅니다. 채널의 존재 여부와 들어갈 수 있는 권한은 서버에 의해 결정됩니다. 로컬 활성 채널의 이름은 별도로 읽혀집니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GlobalChatJoin`.

Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 글로벌 채팅 채널에 입장을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 글로벌 채팅 채널에 입장을 요청합니다.

    # 글로벌 채팅 채널에 입장을 요청합니다.
    UO.GlobalChatJoinChannel("General")
End Sub
```

**매개변수 및 실행 설명:**

- 글로벌 채팅 채널에 입장을 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 글로벌 채팅 채널에 입장을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 전달된 채널 이름과 함께 Send_ChatJoinCommand를 보냅니다. 채널 가용성 및 진입 권한
    # 서버를 정의합니다. 로컬 활성 채널의 이름은 별도로 읽혀집니다.

    # 전달된 채널 이름과 함께 Send_ChatJoinCommand를 보냅니다. 채널의 존재 여부와 들어갈 수 있는 권한은 서버에 의해 결정됩니다. 로컬 활성 채널의 이름은 별도로 읽혀집니다.
    Dim message = "General"
    If UO.IsOnline() Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- 전달된 채널 이름과 함께 Send_ChatJoinCommand를 보냅니다. 채널의 존재 여부와 들어갈 수 있는 권한은 서버에 의해 결정됩니다. 로컬 활성 채널의 이름은 별도로 읽혀집니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 글로벌 채팅 채널에 입장을 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 내장 대기
    # 확인이 없습니다.

    # Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.
    SendText("General")
End Sub

Sub SendText(message)
    # 예제에서는 여기서 API가 아닌 빈 줄을 건너뜁니다.
    If Len(message) > 0 Then
        UO.GlobalChatJoinChannel(message)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 게임 스트림에 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

---

[ru](API-UO-GlobalChatJoinChannel) · [en](API-UO-GlobalChatJoinChannel-en) · [uk](API-UO-GlobalChatJoinChannel-uk) · [de](API-UO-GlobalChatJoinChannel-de) · [fr](API-UO-GlobalChatJoinChannel-fr) · [it](API-UO-GlobalChatJoinChannel-it) · [es](API-UO-GlobalChatJoinChannel-es) · [zh-tw](API-UO-GlobalChatJoinChannel-zh-tw) · [ja](API-UO-GlobalChatJoinChannel-ja) · [ko](API-UO-GlobalChatJoinChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
