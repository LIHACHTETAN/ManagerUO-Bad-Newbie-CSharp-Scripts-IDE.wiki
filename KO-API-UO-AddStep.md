[Українська](API-UO-AddStep) · [Русский](RU-API-UO-AddStep) · [English](EN-API-UO-AddStep) · [Deutsch](DE-API-UO-AddStep) · [Français](FR-API-UO-AddStep) · [Italiano](IT-API-UO-AddStep) · [Español](ES-API-UO-AddStep) · [繁體中文](ZH-TW-API-UO-AddStep) · [日本語](JA-API-UO-AddStep) · [한국어](KO-API-UO-AddStep)

# UO.AddStep

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddStep(object? arg0);
```

## 매개변수

- `directions`는 런타임이 텍스트로 변환하고 호환성 목록 `AddStep`에 추가하는 값입니다. 방향 자체는 해석할 수 없습니다.

## 반환값

`void`. 호출은 값을 반환하지 않으며 이동을 확인하지 않습니다.

## 동작

- 각 호출은 현재 런타임 상태의 목록 `AddStep`에 인수의 문자열 표현을 추가합니다. 이 레거시 항목은 모션 명령을 보내지 않으며 현재 구현에는 공개 getter가 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 레거시 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 레거시 목록에 값을 씁니다. 캐릭터가 움직이지 않습니다.

```csharp
UO.AddStep(2);
```

### 2. 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 텍스트 값 전달: 방향으로 실행되지 않고 레코드로 저장됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

### 3. 각 호출은 현재 런타임의 AddStep에 별도의 항목을 추가합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 각 호출은 현재 런타임의 AddStep에 별도의 항목을 추가합니다.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```
