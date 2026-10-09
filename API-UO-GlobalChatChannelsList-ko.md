# UO.GlobalChatChannelsList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다.

## 정확한 구문

```text
UO.GlobalChatChannelsList() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

이름별로 정렬된 채널 이름의 Array 행입니다. 빈 로컬 테이블은 빈 배열을 생성합니다.

## 동작

- Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다. 목록은 클라이언트에 알려지며 서버가 업데이트될 때까지 완료되지 않을 수 있습니다.
- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다.

Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다. 목록은 클라이언트에 알려지며 서버가 업데이트될 때까지 완료되지 않을 수 있습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GlobalChatChannels

Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다. 목록은 클라이언트에 알려지며 서버가 업데이트될 때까지 완료되지 않을 수 있습니다.

이름별로 정렬된 채널 이름의 Array 행입니다. 빈 로컬 테이블은 빈 배열을 생성합니다.

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GlobalChatChannels`.

현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다.
#
# 이름별로 정렬된 채널 이름의 Array 행입니다. 빈 로컬 테이블은 빈 테이블을 생성합니다.
# 배열.

Sub Main()
    # Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다.

    # Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다.
    Dim channels = UO.GlobalChatChannelsList()
    UO.Print(UO.GetArrayLength(channels))
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다.
#
# 이름별로 정렬된 채널 이름의 Array 행입니다. 빈 로컬 테이블은 빈 테이블을 생성합니다.
# 배열.

Sub Main()
    # Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다. 목록은 클라이언트에게 알려져 있으며
    # 서버 업데이트 전까지는 완료되지 않을 수 있습니다.

    # Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다. 목록은 클라이언트에 알려지며 서버가 업데이트될 때까지 완료되지 않을 수 있습니다.
    Dim channels = UO.GlobalChatChannelsList()
    If UO.GetArrayLength(channels) > 0 Then
        UO.Print(channels[0])
    End If
End Sub
```

**매개변수 및 실행 설명:**

- Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다. 목록은 클라이언트에 알려지며 서버가 업데이트될 때까지 완료되지 않을 수 있습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# Bridge는 ChatManager.Channels.Keys.OrderBy(name => name)를 반환합니다.
#
# 이름별로 정렬된 채널 이름의 Array 행입니다. 빈 로컬 테이블은 빈 테이블을 생성합니다.
# 배열.

Sub Main()
    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 별도의
    # 판독값은 다양한 상태를 볼 수 있습니다.

    # 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.
    Dim before = UO.GlobalChatChannelsList()
    UO.Wait(500)
    Dim after = UO.GlobalChatChannelsList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**매개변수 및 실행 설명:**

- 현재 로컬 상태를 읽습니다. 패키지, target 및 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

---

[ru](API-UO-GlobalChatChannelsList) · [en](API-UO-GlobalChatChannelsList-en) · [uk](API-UO-GlobalChatChannelsList-uk) · [de](API-UO-GlobalChatChannelsList-de) · [fr](API-UO-GlobalChatChannelsList-fr) · [it](API-UO-GlobalChatChannelsList-it) · [es](API-UO-GlobalChatChannelsList-es) · [zh-tw](API-UO-GlobalChatChannelsList-zh-tw) · [ja](API-UO-GlobalChatChannelsList-ja) · [ko](API-UO-GlobalChatChannelsList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
