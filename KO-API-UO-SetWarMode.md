[Українська](API-UO-SetWarMode) · [Русский](RU-API-UO-SetWarMode) · [English](EN-API-UO-SetWarMode) · [Deutsch](DE-API-UO-SetWarMode) · [Français](FR-API-UO-SetWarMode) · [Italiano](IT-API-UO-SetWarMode) · [Español](ES-API-UO-SetWarMode) · [繁體中文](ZH-TW-API-UO-SetWarMode) · [日本語](JA-API-UO-SetWarMode) · [한국어](KO-API-UO-SetWarMode)

# UO.SetWarMode

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetWarMode(object? arg0);
```

캐릭터의 전투 모드 또는 평화 모드를 요청합니다.

## 매개변수

- `Value` - 0 - 평화 모드; 0이 아닌 정수는 전투 모드입니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- WarMode는 모드를 GameActions로 전달합니다.ToggleWarMode: 0는 비활성화되고 0이 아닌 값은 활성화됩니다. 플레이어가 없으면 아무 작업도 수행되지 않습니다.
- Bridge는 게임 스트림에 대한 요청을 보냅니다. 서버 규칙이 적용됩니다. 확인을 기다리는 내장은 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 전투 모드 또는 평화 모드를 요청합니다.

```csharp
UO.SetWarMode(1);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- WarMode는 모드를 GameActions로 전달합니다.ToggleWarMode: 0는 비활성화되고 0이 아닌 값은 활성화됩니다. 플레이어가 없으면 아무 작업도 수행되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetWarMode(0);
    return null;
}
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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetWarMode(mode);
    }
}
```
