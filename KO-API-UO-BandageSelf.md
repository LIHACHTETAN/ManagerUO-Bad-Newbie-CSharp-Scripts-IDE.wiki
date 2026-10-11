[Українська](API-UO-BandageSelf) · [Русский](RU-API-UO-BandageSelf) · [English](EN-API-UO-BandageSelf) · [Deutsch](DE-API-UO-BandageSelf) · [Français](FR-API-UO-BandageSelf) · [Italiano](IT-API-UO-BandageSelf) · [Español](ES-API-UO-BandageSelf) · [繁體中文](ZH-TW-API-UO-BandageSelf) · [日本語](JA-API-UO-BandageSelf) · [한국어](KO-API-UO-BandageSelf)

# UO.BandageSelf

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.BandageSelf();
```

캐릭터를 UO.Wait-타겟으로 설정하고 배낭에서 선택한 `0x0E21` 유형의 붕대를 사용합니다. 작업은 클라이언트에 의해 전송되고 서버에 의해 비동기적으로 실행됩니다.

## 매개변수

매개변수가 없습니다.

## 반환값

`void`. 이 메서드는 치료 상태를 반환하지 않으며 붕대 감기가 완료될 때까지 기다리지 않습니다.

## 동작

- 런타임은 목표 `Self`를 설정한 다음 배낭에서 hue와 가장 가깝게 일치하는 유형 `0x0E21` 항목을 검색하여 사용합니다. 붕대가 발견되지 않으면 검색 결과가 시스템 로그에 보고됩니다. 검색 결과는 호출 스크립트로 반환되지 않습니다. 캐릭터의 서버 상태에 따라 치료 가능성과 결과가 달라집니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 배낭에 있는 붕대를 한 번 자신에게 사용하세요. - 직접 스크립트

**매개변수와 실행 흐름:**

- 배낭에 있는 붕대를 한 번 자신에게 사용하세요.

```csharp
UO.BandageSelf();
```

### 2. 먼저 연결을 확인한 다음 작업을 전달합니다. 통화는 치료가 끝날 때까지 기다리지 않습니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 연결을 확인한 다음 작업을 전달합니다. 통화는 치료가 끝날 때까지 기다리지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 이 시술에서는 붕대 사용만 보고할 뿐 치료 성공 여부는 보고하지 않습니다. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 시술에서는 붕대 사용만 보고할 뿐 치료 성공 여부는 보고하지 않습니다.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```
