[Українська](API-UO-CancelMove) · [Русский](RU-API-UO-CancelMove) · [English](EN-API-UO-CancelMove) · [Deutsch](DE-API-UO-CancelMove) · [Français](FR-API-UO-CancelMove) · [Italiano](IT-API-UO-CancelMove) · [Español](ES-API-UO-CancelMove) · [繁體中文](ZH-TW-API-UO-CancelMove) · [日本語](JA-API-UO-CancelMove) · [한국어](KO-API-UO-CancelMove)

# UO.CancelMove

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.CancelMove();
```

MoveOff를 통한 스크립트의 추가 이동 허용을 비활성화합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 런타임/관리자를 MoveEnabled=false 상태로 만드는 MoveOff를 호출합니다. 다시 이동을 활성화하려면 MoveOn가 필요합니다. 이 명령은 이미 전송된 단계를 롤백하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 이동 거부 - 직접 스크립트

**매개변수와 실행 흐름:**

- 다음 동작 명령은 꺼지는 해상도를 따릅니다.

```csharp
UO.CancelMove();
```

### 2. 다시 이동 허용 - 스크립트 기능

**매개변수와 실행 흐름:**

- MoveOn는 명시적으로 해상도를 복원합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

### 3. 연결이 없을 때 보호 중지 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 연결 끊김은 후속 단계를 금지하는 조건으로 사용됩니다.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
