[Українська](API-UO-Forget) · [Русский](RU-API-UO-Forget) · [English](EN-API-UO-Forget) · [Deutsch](DE-API-UO-Forget) · [Français](FR-API-UO-Forget) · [Italiano](IT-API-UO-Forget) · [Español](ES-API-UO-Forget) · [繁體中文](ZH-TW-API-UO-Forget) · [日本語](JA-API-UO-Forget) · [한국어](KO-API-UO-Forget)

# UO.Forget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Forget(object? arg0);
```

메시지 없이 런타임 개체에서 저장된 이름을 제거합니다.

## 매개변수

- `name` — string로 변환되는 항목 이름입니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 분기는 state.Objects.Remove를 호출합니다. DeleteObject와 달리 이 양식은 확인을 인쇄하거나 누락된 이름을 보고하지 않습니다. 게임 월드 개체는 삭제되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 임시 이름 삭제 - 직접 스크립트

**매개변수와 실행 흐름:**

- serial와의 이름 연결만 제거됩니다.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

### 2. 이름 누락 - 스크립트 기능

**매개변수와 실행 흐름:**

- 메시지 없이 누락된 이름이 허용됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Forget("missing-example-name");
    return null;
}
```

### 3. 변수의 이름 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 삭제는 정확한 이름 문자열을 참조합니다.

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```
