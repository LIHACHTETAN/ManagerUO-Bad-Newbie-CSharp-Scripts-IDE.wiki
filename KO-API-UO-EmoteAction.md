[Українська](API-UO-EmoteAction) · [Русский](RU-API-UO-EmoteAction) · [English](EN-API-UO-EmoteAction) · [Deutsch](DE-API-UO-EmoteAction) · [Français](FR-API-UO-EmoteAction) · [Italiano](IT-API-UO-EmoteAction) · [Español](ES-API-UO-EmoteAction) · [繁體中文](ZH-TW-API-UO-EmoteAction) · [日本語](JA-API-UO-EmoteAction) · [한국어](KO-API-UO-EmoteAction)

# UO.EmoteAction

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.EmoteAction(object? arg0);
```

캐릭터 액션/애니메이션 문자열 이름을 GameActions.EmoteAction로 보냅니다.

## 매개변수

- `action` — 인사나 경례와 같은 동작 이름. string로 변환되었습니다. 동작 인식은 GameActions에 의해 수행됩니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 이것은 잡지에 문구를 인쇄하는 것이 아니라 캐릭터 액션입니다. 이 명령은 서버 확인을 반환하지 않으며 애니메이션을 기다리지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 활 - 직접 스크립트

**매개변수와 실행 흐름:**

- 액션 이름은 활입니다.

```csharp
UO.EmoteAction("bow");
```

### 2. 환영합니다 — 스크립트 기능

**매개변수와 실행 흐름:**

- 작업 이름 경례가 전달되었습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EmoteAction("salute");
    return null;
}
```

### 3. 변수의 이름 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 작업 문자열은 개체 대상을 할당하지 않고 전달됩니다.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```
