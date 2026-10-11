[Українська](API-UO-GetAutoSellDelay) · [Русский](RU-API-UO-GetAutoSellDelay) · [English](EN-API-UO-GetAutoSellDelay) · [Deutsch](DE-API-UO-GetAutoSellDelay) · [Français](FR-API-UO-GetAutoSellDelay) · [Italiano](IT-API-UO-GetAutoSellDelay) · [Español](ES-API-UO-GetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-GetAutoSellDelay) · [日本語](JA-API-UO-GetAutoSellDelay) · [한국어](KO-API-UO-GetAutoSellDelay)

# UO.GetAutoSellDelay

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetAutoSellDelay();
```

고객 프로필에서 현재 자동 판매 지연을 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int — 현재 지연(밀리초)입니다. setter가 쓰는 값은 0…65535로 제한됩니다. 0는 추가 지연이 없음을 의미합니다. 이것은 실수가 아닙니다. 로드된 프로필이 없으면 3가 반환됩니다. 읽기는 항목 수량을 반환하거나 거래를 확인하지 않습니다.

## 동작

- 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.
- 기본값은 3ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 트리거하지 않으며 구매/판매 자체를 보내지 않습니다.
- 이는 MassMove, Drag/Drop 또는 수동 거래의 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 현재 지연 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 지연 — 밀리초 단위의 시간입니다.
- 값은 호출 당시의 프로필을 반영합니다. 저장된 var는 추후 업데이트되지 않습니다.

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2. 설정 변경 및 제한값 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 세터는 70000 ms를 얻습니다. 허용되는 최대값은 65535입니다. 이 예에서는 프로필 설정을 변경합니다.
- 프로필이 로드될 때 실제에는 65535가 포함되어야 합니다. Getter는 원래 인수 70000 대신 실제 제한된 값을 반환합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3. 0 지연과 0이 아닌 지연 구별 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 0은 명시적으로 확인됩니다. 이 예에서는 프로필을 변경하지 않습니다.
- 대기 시간이 0이라고 해서 작업이 완료되었음을 의미하는 것은 아닙니다. 거래 결과는 게임오브젝트를 확인하세요.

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
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
