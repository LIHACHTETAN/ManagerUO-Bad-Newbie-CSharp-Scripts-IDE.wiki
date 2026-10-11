[Українська](API-UO-ActivateHandle) · [Русский](RU-API-UO-ActivateHandle) · [English](EN-API-UO-ActivateHandle) · [Deutsch](DE-API-UO-ActivateHandle) · [Français](FR-API-UO-ActivateHandle) · [Italiano](IT-API-UO-ActivateHandle) · [Español](ES-API-UO-ActivateHandle) · [繁體中文](ZH-TW-API-UO-ActivateHandle) · [日本語](JA-API-UO-ActivateHandle) · [한국어](KO-API-UO-ActivateHandle)

# UO.ActivateHandle

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ActivateHandle();
```

Windows/SDL에 현재 클라이언트 창을 앞으로 가져오도록 요청합니다. 논쟁이나 결과가 없습니다. 이는 아이템, 스킬 또는 대상 애플리케이션이 아닌 창 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.

## 매개변수

매개변수가 없습니다.

## 반환값

`void`. 호출은 창 활성화만을 요청합니다. 윈도우 시스템이 그것을 포그라운드로 가져온 것을 인정하지 않습니다.

## 동작

- 클라이언트는 SDL를 통해 게임 보기 창을 올립니다. 이 명령은 게임 패킷을 보내거나 월드에서 작업을 수행하지 않습니다. 최소화된 창이나 창 시스템의 제한으로 인해 실제 초점이 맞지 않을 수 있습니다.
- RequireGameView에는 Client.Game이 필요합니다. ClassicUO 그래픽 창이 열려 있지 않으면 브리지는 InvalidOperationException을 발생시킵니다. SDL_RaiseWindow는 기존 창을 올리도록 요청합니다. 초점에 대한 결정은 윈도우 시스템에 달려 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 클라이언트 창을 전경으로 가져오도록 요청합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트 창을 전경으로 가져오도록 요청합니다.

```csharp
UO.ActivateHandle();
```

### 2. 게임에 연결하기 전에 창 포커스를 요청하지 마세요. - 스크립트 기능

**매개변수와 실행 흐름:**

- 게임에 연결하기 전에 창 포커스를 요청하지 마세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 창 작업을 재사용 가능한 프로시저로 래핑합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 창 작업을 재사용 가능한 프로시저로 래핑합니다.
- 보조 프로시저를 통해 요청을 실행합니다.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```
