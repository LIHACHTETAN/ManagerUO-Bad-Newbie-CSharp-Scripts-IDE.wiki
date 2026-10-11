[Українська](API-UO-AddChatUserIgnore) · [Русский](RU-API-UO-AddChatUserIgnore) · [English](EN-API-UO-AddChatUserIgnore) · [Deutsch](DE-API-UO-AddChatUserIgnore) · [Français](FR-API-UO-AddChatUserIgnore) · [Italiano](IT-API-UO-AddChatUserIgnore) · [Español](ES-API-UO-AddChatUserIgnore) · [繁體中文](ZH-TW-API-UO-AddChatUserIgnore) · [日本語](JA-API-UO-AddChatUserIgnore) · [한국어](KO-API-UO-AddChatUserIgnore)

# UO.AddChatUserIgnore

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

로컬 로그 메시지 필터링 목록에 보낸 사람의 이름을 추가합니다. 필터는 이 클라이언트에서 작동하며 서버에 요청을 보내지 않습니다.

## 매개변수

- `UserName`는 로그 보낸 사람의 이름입니다. 비어 있거나 공백이 포함된 값은 무시됩니다. 가장자리 공간이 제거됩니다.

## 반환값

`void`. 이 명령은 성공적인 추가를 반환하지 않습니다.

## 동작

- 보낸 사람 이름 비교에서는 대소문자를 구분하지 않습니다. 일치하는 이름의 메시지는 로컬 로그 필터에 의해 숨겨집니다. 이는 서버의 플레이어를 차단하는 것이 아닙니다. `UO.ClearChatUserIgnore()` 전체 로컬 이름 목록을 지웁니다. 필터를 지워도 이미 표시에서 제외된 기록은 복원되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 테넌트에서 이 이름으로 새 로그 항목을 숨깁니다.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

### 2. 문자열 변수를 통해 이름을 전달합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자열 변수를 통해 이름을 전달합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

### 3. 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 로컬 필터에 두 개의 이름을 추가합니다. 호출은 서버에서 이를 차단하지 않습니다.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```
