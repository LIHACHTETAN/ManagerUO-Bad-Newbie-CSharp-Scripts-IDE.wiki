[Українська](API-UO-AddGumpIgnoreBySerial) · [Русский](RU-API-UO-AddGumpIgnoreBySerial) · [English](EN-API-UO-AddGumpIgnoreBySerial) · [Deutsch](DE-API-UO-AddGumpIgnoreBySerial) · [Français](FR-API-UO-AddGumpIgnoreBySerial) · [Italiano](IT-API-UO-AddGumpIgnoreBySerial) · [Español](ES-API-UO-AddGumpIgnoreBySerial) · [繁體中文](ZH-TW-API-UO-AddGumpIgnoreBySerial) · [日本語](JA-API-UO-AddGumpIgnoreBySerial) · [한국어](KO-API-UO-AddGumpIgnoreBySerial)

# UO.AddGumpIgnoreBySerial

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddGumpIgnoreBySerial(object? arg0);
```

`UO.GetGumpInfo`에서 사용하는 로컬 예외 목록에 serial gump를 추가합니다.

## 매개변수

- `Serial`는 `UO.GetGumpInfo`을 반환하는 숫자 serial 검프입니다.

## 반환값

`void`. serial을 추가해도 창이 닫히거나 서버가 처리했는지 확인하지 않습니다.

## 동작

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 결과 UO.GetGumpInfo에서 serial 1073741824로 검프를 제거합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 결과 UO.GetGumpInfo에서 serial 1073741824로 검프를 제거합니다.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

### 2. 변수에서 serial를 전달합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 변수에서 serial를 전달합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

### 3. GetGumpInfo 출력에서 ​​두 개의 serial 덩어리를 제거합니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetGumpInfo 출력에서 ​​두 개의 serial 덩어리를 제거합니다.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```
