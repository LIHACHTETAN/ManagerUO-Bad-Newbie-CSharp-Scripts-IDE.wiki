[Українська](API-UO-SetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-SetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-SetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-SetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-SetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-SetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-SetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-SetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-SetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-SetPauseScriptOnDisconnectStatus)

# UO.SetPauseScriptOnDisconnectStatus

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? arg0);
```

연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.

## 매개변수

- `Value` - 0가 꺼집니다. 0이 아닌 모든 정수가 포함됩니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- SetPauseScriptOnDisconnectStatus는 _manager를 설정합니다.PauseScriptsOnDisconnect = 활성화 != 0. 이미 실행 중인 스크립트는 여기서 PauseResumeScript 명령을 받지 않습니다.
- 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 연결이 끊어지면 스크립트가 일시 중지되는 규칙을 변경합니다.

```csharp
UO.SetPauseScriptOnDisconnectStatus(1);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetPauseScriptOnDisconnectStatus는 _manager를 설정합니다.PauseScriptsOnDisconnect = 활성화 != 0. 이미 실행 중인 스크립트는 여기서 PauseResumeScript 명령을 받지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetPauseScriptOnDisconnectStatus(0);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 클라이언트 설정을 변경합니다. 이 값은 연결 테스트의 결과가 아니며 서버의 처리를 확인하지 않습니다.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetPauseScriptOnDisconnectStatus(mode);
    }
}
```
