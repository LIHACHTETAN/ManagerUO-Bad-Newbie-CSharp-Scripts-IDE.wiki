# UO.GlobalChatLeaveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

글로벌 채팅 채널 탈퇴를 요청합니다.

## 정확한 구문

```text
UO.GlobalChatLeaveChannel() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- GlobalChatLeave는 Send_ChatLeaveChannelCommand를 보냅니다. 채팅 데이터가 처리된 후 로컬 채널 이름이 변경됩니다.
- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

글로벌 채팅 채널 탈퇴를 요청합니다.

GlobalChatLeave는 Send_ChatLeaveChannelCommand를 보냅니다. 채팅 데이터가 처리된 후 로컬 채널 이름이 변경됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatLeave

GlobalChatLeave는 Send_ChatLeaveChannelCommand를 보냅니다. 채팅 데이터가 처리된 후 로컬 채널 이름이 변경됩니다.

Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GlobalChatLeave`.

예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 글로벌 채팅 채널 탈퇴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 글로벌 채팅 채널 탈퇴를 요청합니다.

    # 글로벌 채팅 채널 탈퇴를 요청합니다.
    UO.GlobalChatLeaveChannel()
End Sub
```

**매개변수 및 실행 설명:**

- 글로벌 채팅 채널 탈퇴를 요청합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 글로벌 채팅 채널 탈퇴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # GlobalChatLeave는 Send_ChatLeaveChannelCommand를 보냅니다. 로컬 채널 이름은 다음 이후에 변경됩니다.
    # 채팅 데이터를 처리 중입니다.

    # GlobalChatLeave는 Send_ChatLeaveChannelCommand를 보냅니다. 채팅 데이터가 처리된 후 로컬 채널 이름이 변경됩니다.
    UO.Print(UO.GlobalChatActiveChannel())
    UO.GlobalChatLeaveChannel()
End Sub
```

**매개변수 및 실행 설명:**

- GlobalChatLeave는 Send_ChatLeaveChannelCommand를 보냅니다. 채팅 데이터가 처리된 후 로컬 채널 이름이 변경됩니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 글로벌 채팅 채널 탈퇴를 요청합니다.
#
# Unit - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

Sub Main()
    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 요청이 완료되었음을 증명하는 것은 아닙니다.
    # 서버.

    # 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
    UO.GlobalChatLeaveChannel()
    UO.Wait(500)
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**매개변수 및 실행 설명:**

- 예제에서 WAIT는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

---

[ru](API-UO-GlobalChatLeaveChannel) · [en](API-UO-GlobalChatLeaveChannel-en) · [uk](API-UO-GlobalChatLeaveChannel-uk) · [de](API-UO-GlobalChatLeaveChannel-de) · [fr](API-UO-GlobalChatLeaveChannel-fr) · [it](API-UO-GlobalChatLeaveChannel-it) · [es](API-UO-GlobalChatLeaveChannel-es) · [zh-tw](API-UO-GlobalChatLeaveChannel-zh-tw) · [ja](API-UO-GlobalChatLeaveChannel-ja) · [ko](API-UO-GlobalChatLeaveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
