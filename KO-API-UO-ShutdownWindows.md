[Українська](API-UO-ShutdownWindows) · [Русский](RU-API-UO-ShutdownWindows) · [English](EN-API-UO-ShutdownWindows) · [Deutsch](DE-API-UO-ShutdownWindows) · [Français](FR-API-UO-ShutdownWindows) · [Italiano](IT-API-UO-ShutdownWindows) · [Español](ES-API-UO-ShutdownWindows) · [繁體中文](ZH-TW-API-UO-ShutdownWindows) · [日本語](JA-API-UO-ShutdownWindows) · [한국어](KO-API-UO-ShutdownWindows)

# UO.ShutdownWindows

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ShutdownWindows(object? arg0);
```

스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.

## 매개변수

- `state` - 레거시 인수가 서명에 저장되지만 사용되지 않습니다. 모든 호출이 차단됩니다.

## 반환값

정상적인 결과는 없습니다. NativeSubrutineException에 "shutdownwindows가 의도적으로 차단되었습니다. 스크립트가 Windows를 종료할 수 없습니다."라는 메시지가 표시됩니다.

## 동작

- ExecuteLegacyManualAlias는 즉시 예외를 발생시킵니다. 종료, 재부팅 또는 외부 프로세스 시작이 수행되지 않습니다.
- 세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 성공적인 종료를 위한 조건으로 사용할 수 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 스크립트에서 Windows를 종료하려는 시도를 항상 거부합니다.

```csharp
UO.ShutdownWindows(0);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 즉시 예외를 발생시킵니다. 종료, 재부팅 또는 외부 프로세스 시작이 수행되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ShutdownWindows(1);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 세 가지 예제 모두 의도적으로 금지된 호출을 표시하고 실행 시 실패합니다. 성공적인 종료를 위한 조건으로 사용할 수 없습니다.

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
        UO.Print("The next command is expected to fail");
        UO.ShutdownWindows(0);
        return null;
    }
}
```
