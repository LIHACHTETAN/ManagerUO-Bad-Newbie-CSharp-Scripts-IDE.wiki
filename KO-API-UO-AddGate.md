[Українська](API-UO-AddGate) · [Русский](RU-API-UO-AddGate) · [English](EN-API-UO-AddGate) · [Deutsch](DE-API-UO-AddGate) · [Français](FR-API-UO-AddGate) · [Italiano](IT-API-UO-AddGate) · [Español](ES-API-UO-AddGate) · [繁體中文](ZH-TW-API-UO-AddGate) · [日本語](JA-API-UO-AddGate) · [한국어](KO-API-UO-AddGate)

# UO.AddGate

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddGate(object? arg0);
```

## 매개변수

- `bookSerial`는 호환 스크립트가 레거시 목록 항목으로 저장하는 식별자 값입니다. 현재 런타임에서는 값이 문자열로 직렬화됩니다. 이 명령은 월드에 객체가 있는지 확인하지 않습니다.

## 반환값

`void`. 팀은 책의 가용성이나 게임 포털 생성을 확인하지 않습니다.

## 동작

- 값은 현재 런타임 상태의 목록 `AddGate`에 추가됩니다. ClassicUO에서 이 호환성 목록은 게임 작업을 호출하지 않으며 읽을 수 있는 문서화된 공개 getter가 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 게이트를 열지 않고도 ID를 레거시 데이터로 저장할 수 있습니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 게이트를 열지 않고도 ID를 레거시 데이터로 저장할 수 있습니다.

```csharp
UO.AddGate("0x40012345");
```

### 2. 호환되는 스크립트에 전달된 문자열의 값을 사용합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 호환되는 스크립트에 전달된 문자열의 값을 사용합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

### 3. 런타임 목록 AddGate에 값을 씁니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 런타임 목록 AddGate에 값을 씁니다.
- 호출은 호환성 데이터를 저장합니다. 그는 세상에서 책을 사용하지 않습니다.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```
