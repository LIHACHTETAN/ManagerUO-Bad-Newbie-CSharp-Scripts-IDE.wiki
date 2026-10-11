[Українська](API-UO-AddObject) · [Русский](RU-API-UO-AddObject) · [English](EN-API-UO-AddObject) · [Deutsch](DE-API-UO-AddObject) · [Français](FR-API-UO-AddObject) · [Italiano](IT-API-UO-AddObject) · [Español](ES-API-UO-AddObject) · [繁體中文](ZH-TW-API-UO-AddObject) · [日本語](JA-API-UO-AddObject) · [한국어](KO-API-UO-AddObject)

# UO.AddObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddObject(object? arg0);
void UO.AddObject(object? arg0, object? arg1);
```

나중에 스크립트에서 사용할 수 있도록 명명된 serial 개체를 저장합니다. 두 개의 인수 형식은 개체를 즉시 지정합니다. 단일 인수는 커서로 개체를 선택하도록 트리거합니다.

## 매개변수

- `name`는 런타임에 객체를 사용할 수 있는 비어 있지 않은 이름입니다.
- `objectRawId` - serial 또는 이미 저장된 개체 이름입니다. 단일 인수 오버로드는 이 매개 변수를 허용하지 않지만 대신 개체 선택을 요청합니다.

## 반환값

`void`. 이름별로 개체를 읽어서 저장된 바인딩을 확인하세요. 호출이 serial로 반환되지 않습니다.

## 동작

- 두 개의 인수가 주어지면 런타임은 `objectRawId`를 확인하고 serial를 `name` 아래에 저장합니다. 하나의 인수를 사용하여 클라이언트는 개체 선택을 요청합니다. 즉, 항목 또는 mobile이 선택되지만 카드 셀은 선택되지 않습니다. 선택하기 전에 동일한 이름의 이전 바인딩이 삭제됩니다. 커서를 취소하거나 잃어도 커서가 복원되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 알려진 항목의 serial를 편리한 이름으로 저장하세요. - 직접 스크립트

**매개변수와 실행 흐름:**

- 알려진 항목의 serial를 편리한 이름으로 저장하세요.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

### 2. 항목 선택을 요청하거나 커서로 mobile를 누르고 대상 이름을 지정합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 항목 선택을 요청하거나 커서로 mobile를 누르고 대상 이름을 지정합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("target");
    return null;
}
```

### 3. 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이름을 다시 저장하면 바인딩이 새 serial로 대체됩니다.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```
