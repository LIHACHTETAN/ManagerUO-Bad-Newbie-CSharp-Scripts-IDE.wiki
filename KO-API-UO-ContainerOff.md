[Українська](API-UO-ContainerOff) · [Русский](RU-API-UO-ContainerOff) · [English](EN-API-UO-ContainerOff) · [Deutsch](DE-API-UO-ContainerOff) · [Français](FR-API-UO-ContainerOff) · [Italiano](IT-API-UO-ContainerOff) · [Español](ES-API-UO-ContainerOff) · [繁體中文](ZH-TW-API-UO-ContainerOff) · [日本語](JA-API-UO-ContainerOff) · [한국어](KO-API-UO-ContainerOff)

# UO.ContainerOff

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ContainerOff();
```

지정된 수신 런타임 컨테이너를 재설정합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- UnsetReceivingContainer를 호출하고 State.ReceivingContainer=0를 씁니다. 명시적인 할당이 없는 다음 Grab 작업에서는 배낭이 있는 경우 배낭을 사용합니다. 항목이 이동하지 않으며 컨테이너 창이 닫히지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 할당 재설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 상태 ReceivingContainer는 0가 됩니다.

```csharp
UO.ContainerOff();
```

### 2. 할당 후 재설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 할당이 지워졌습니다. 해당 작업은 콘텐츠를 이동하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

### 3. 재설정 - 스크립트 클래스

**매개변수와 실행 흐름:**

- null 상태에서는 반복적인 재설정이 가능합니다.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```
