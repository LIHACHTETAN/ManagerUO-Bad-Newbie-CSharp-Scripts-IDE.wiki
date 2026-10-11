[Українська](API-UO-DropDelay) · [Русский](RU-API-UO-DropDelay) · [English](EN-API-UO-DropDelay) · [Deutsch](DE-API-UO-DropDelay) · [Français](FR-API-UO-DropDelay) · [Italiano](IT-API-UO-DropDelay) · [Español](ES-API-UO-DropDelay) · [繁體中文](ZH-TW-API-UO-DropDelay) · [日本語](JA-API-UO-DropDelay) · [한국어](KO-API-UO-DropDelay)

# UO.DropDelay

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? arg0);
```

아이템 전송에 사용되는 GrabDelay 런타임 지연을 읽거나 변경합니다.

## 매개변수

- `value` — 밀리초 단위의 선택적 지연; 한계를 50..10000로 제한합니다.

## 반환값

인수 int가 없고 현재 GrabDelay가 있습니다. 두 양식 모두의 메타데이터에 object?가 포함되어 있지만 항목 양식은 null를 반환합니다.

## 동작

- SetDropDelay 및 GetDropDelay는 상태를 사용합니다. GrabDelay. 이 설정은 서버에서 전송 완료를 확인하는 대신 클라이언트 전송 지연을 지정합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기 지연 - 직접 스크립트

**매개변수와 실행 흐름:**

- 읽기는 밀리초를 반환합니다.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

### 2. 지연 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 항목은 250 ms를 설정합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DropDelay(250);
    return null;
}
```

### 3. 테두리 하단 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0은 50 ms로 제한되며, 이후에는 이전 값으로 복원됩니다.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```
