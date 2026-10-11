[Українська](API-UO-GlobalChatSendMsg) · [Русский](RU-API-UO-GlobalChatSendMsg) · [English](EN-API-UO-GlobalChatSendMsg) · [Deutsch](DE-API-UO-GlobalChatSendMsg) · [Français](FR-API-UO-GlobalChatSendMsg) · [Italiano](IT-API-UO-GlobalChatSendMsg) · [Español](ES-API-UO-GlobalChatSendMsg) · [繁體中文](ZH-TW-API-UO-GlobalChatSendMsg) · [日本語](JA-API-UO-GlobalChatSendMsg) · [한국어](KO-API-UO-GlobalChatSendMsg)

# UO.GlobalChatSendMsg

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.GlobalChatSendMsg(object? arg0);
```

글로벌 채팅에 메시지를 보냅니다.

## 매개변수

- `MsgText` — ToString을 통한 텍스트; 전송된 상태로 저장됩니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- 전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 글로벌 채팅에 메시지를 보냅니다.

```csharp
UO.GlobalChatSendMsg("Hello");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전송된 텍스트와 함께 Send_ChatMessageCommand를 보냅니다. 채널은 클라이언트/서버 채팅 상태를 사용합니다. 팀은 채널 자체를 선택하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Hello";
    if (Truth(UO.IsOnline()))
    {
        UO.GlobalChatSendMsg(message);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        SendText("Hello");
        return null;
    }

    void SendText(dynamic message)
    {
        if (Truth(Len(message) > 0))
        {
            UO.GlobalChatSendMsg(message);
        }
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
