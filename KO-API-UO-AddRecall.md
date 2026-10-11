[Українська](API-UO-AddRecall) · [Русский](RU-API-UO-AddRecall) · [English](EN-API-UO-AddRecall) · [Deutsch](DE-API-UO-AddRecall) · [Français](FR-API-UO-AddRecall) · [Italiano](IT-API-UO-AddRecall) · [Español](ES-API-UO-AddRecall) · [繁體中文](ZH-TW-API-UO-AddRecall) · [日本語](JA-API-UO-AddRecall) · [한국어](KO-API-UO-AddRecall)

# UO.AddRecall

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddRecall(object? arg0);
```

## 매개변수

- `bookSerial`는 호환 스크립트가 레거시 목록 항목으로 저장하는 식별자 값입니다. 런타임은 전달된 값을 문자열로 직렬화합니다.

## 반환값

`void`. 호출은 결과를 반환하지 않으며 책이 있는지 확인하지 않습니다.

## 동작

- 값은 현재 런타임 상태의 목록 `AddRecall`에 추가됩니다. ClassicUO에서 이 호환성 목록 자체는 게임 명령을 보내지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 값을 호환성 데이터로 저장하고 Recall을 실행하지 마십시오. - 직접 스크립트

**매개변수와 실행 흐름:**

- 값을 호환성 데이터로 저장하고 Recall을 실행하지 마십시오.

```csharp
UO.AddRecall("0x40012345");
```

### 2. 문자열 변수를 통해 식별자를 전달합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자열 변수를 통해 식별자를 전달합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

### 3. 각 호출은 현재 런타임의 AddRecall에 별도의 항목을 추가합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 각 호출은 현재 런타임의 AddRecall에 별도의 항목을 추가합니다.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```
