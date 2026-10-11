[Українська](API-UO-GlobalChatActiveChannel) · [Русский](RU-API-UO-GlobalChatActiveChannel) · [English](EN-API-UO-GlobalChatActiveChannel) · [Deutsch](DE-API-UO-GlobalChatActiveChannel) · [Français](FR-API-UO-GlobalChatActiveChannel) · [Italiano](IT-API-UO-GlobalChatActiveChannel) · [Español](ES-API-UO-GlobalChatActiveChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatActiveChannel) · [日本語](JA-API-UO-GlobalChatActiveChannel) · [한국어](KO-API-UO-GlobalChatActiveChannel)

# UO.GlobalChatActiveChannel

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GlobalChatActiveChannel();
```

ChatManager.CurrentChannelName을 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string — CurrentChannelName 또는 채널이 선택되지 않은 경우 빈 문자열입니다.

## 동작

- ChatManager.CurrentChannelName을 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- ChatManager.CurrentChannelName을 읽습니다.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ChatManager.CurrentChannelName을 읽습니다. 빈 줄 - 이름 없음, 오류 코드 없음; 채널 자체는 입력되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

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
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
