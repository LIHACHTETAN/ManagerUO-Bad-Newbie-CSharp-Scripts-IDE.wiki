[Українська](API-UO-ConsoleEntryUnicodeReply) · [Русский](RU-API-UO-ConsoleEntryUnicodeReply) · [English](EN-API-UO-ConsoleEntryUnicodeReply) · [Deutsch](DE-API-UO-ConsoleEntryUnicodeReply) · [Français](FR-API-UO-ConsoleEntryUnicodeReply) · [Italiano](IT-API-UO-ConsoleEntryUnicodeReply) · [Español](ES-API-UO-ConsoleEntryUnicodeReply) · [繁體中文](ZH-TW-API-UO-ConsoleEntryUnicodeReply) · [日本語](JA-API-UO-ConsoleEntryUnicodeReply) · [한국어](KO-API-UO-ConsoleEntryUnicodeReply)

# UO.ConsoleEntryUnicodeReply

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ConsoleEntryUnicodeReply(object? arg0);
```

MessageManager.SendServerPromptResponse를 통해 활성 서버 프롬프트에 텍스트로 응답합니다.

## 매개변수

- `Text` — 문자열로 변환할 값입니다. 빈 문자열이 빈 응답으로 전송됩니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 두 팀 모두 ReplyServerPrompt로 향합니다. 패키지 유형 ASCII/유니코드는 저장된 서버 프롬프트 상태에 따라 선택됩니다. 명령 이름은 별도의 인코딩을 강제하지 않습니다. 활성 프롬프트가 없으면 관리자는 응답을 보내지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 프롬프트에 응답 - 직접 스크립트

**매개변수와 실행 흐름:**

- 전송은 현재 서버 입력 요청을 나타냅니다.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

### 2. 빈 응답 - 스크립트 기능

**매개변수와 실행 흐름:**

- 빈 텍스트는 빈 응답으로 관리자에게 전송됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

### 3. 변수의 응답 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 변수 이름은 선택한 서버 프롬프트 형식에 영향을 주지 않습니다.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```
