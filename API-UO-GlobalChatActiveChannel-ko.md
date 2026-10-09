# UO.GlobalChatActiveChannel

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

ChatManager.CurrentChannelName를 읽습니다.

## 정확한 구문

```text
UO.GlobalChatActiveChannel() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

String - CurrentChannelName 또는 채널이 선택되지 않은 경우 빈 줄입니다.

## 동작

- ChatManager.CurrentChannelName를 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

ChatManager.CurrentChannelName를 읽습니다.

ChatManager.CurrentChannelName를 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatActiveChannel

ChatManager.CurrentChannelName를 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.

String - CurrentChannelName 또는 채널이 선택되지 않은 경우 빈 줄입니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GlobalChatActiveChannel`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# ChatManager.CurrentChannelName를 읽습니다.
#
# String - CurrentChannelName 또는 채널이 선택되지 않은 경우 빈 줄입니다.

Sub Main()
    # ChatManager.CurrentChannelName를 읽습니다.

    # ChatManager.CurrentChannelName를 읽습니다.
    UO.Print(UO.GlobalChatActiveChannel())
End Sub
```

**매개변수 및 실행 설명:**

- ChatManager.CurrentChannelName를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# ChatManager.CurrentChannelName를 읽습니다.
#
# String - CurrentChannelName 또는 채널이 선택되지 않은 경우 빈 줄입니다.

Sub Main()
    # ChatManager.CurrentChannelName를 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 입구
    # 채널 자체는 실행되지 않습니다.

    # ChatManager.CurrentChannelName를 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.
    Dim channel = UO.GlobalChatActiveChannel()
    If Len(channel) > 0 Then
        UO.Print(channel)
    End If
End Sub
```

**매개변수 및 실행 설명:**

- ChatManager.CurrentChannelName를 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# ChatManager.CurrentChannelName를 읽습니다.
#
# String - CurrentChannelName 또는 채널이 선택되지 않은 경우 빈 줄입니다.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.GlobalChatActiveChannel()
    UO.Wait(500)
    Dim after = UO.GlobalChatActiveChannel()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-GlobalChatActiveChannel) · [en](API-UO-GlobalChatActiveChannel-en) · [uk](API-UO-GlobalChatActiveChannel-uk) · [de](API-UO-GlobalChatActiveChannel-de) · [fr](API-UO-GlobalChatActiveChannel-fr) · [it](API-UO-GlobalChatActiveChannel-it) · [es](API-UO-GlobalChatActiveChannel-es) · [zh-tw](API-UO-GlobalChatActiveChannel-zh-tw) · [ja](API-UO-GlobalChatActiveChannel-ja) · [ko](API-UO-GlobalChatActiveChannel-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
