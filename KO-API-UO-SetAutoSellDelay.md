[Українська](API-UO-SetAutoSellDelay) · [Русский](RU-API-UO-SetAutoSellDelay) · [English](EN-API-UO-SetAutoSellDelay) · [Deutsch](DE-API-UO-SetAutoSellDelay) · [Français](FR-API-UO-SetAutoSellDelay) · [Italiano](IT-API-UO-SetAutoSellDelay) · [Español](ES-API-UO-SetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-SetAutoSellDelay) · [日本語](JA-API-UO-SetAutoSellDelay) · [한국어](KO-API-UO-SetAutoSellDelay)

# UO.SetAutoSellDelay

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetAutoSellDelay(object? arg0);
```

자동 판매 지연을 설정하고 현재 프로필을 저장합니다.

## 매개변수

- `Value` — 필요한 밀리초 수입니다. 음수 값은 0로 제한되고, 65535보다 큰 값은 65535 수로 제한됩니다. 0는 추가 지연을 비활성화하지만 자동 거래 자체를 비활성화하지는 않습니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 호출한 다음 GetAutoSellDelay()를 사용하여 효과적인 설정을 읽습니다. 프로필이 없으면 setter는 아무것도 저장하지 않습니다. 이 상태의 getter는 표준 3 ms를 제공합니다.

## 동작

- 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.
- 기본값은 3ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 트리거하지 않으며 구매/판매 자체를 보내지 않습니다.
- 이는 MassMove, Drag/Drop 또는 수동 거래의 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 간격 설정 350 ms - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=350 — 허용되는 자동 작업 사이의 밀리초입니다.
- 설정은 현재 프로필에 저장되며 다른 스크립트에 표시됩니다.

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

### 2. 추가 지연 제거 - 스크립트 기능

**매개변수와 실행 흐름:**

- Value=0는 독립적인 의미를 갖습니다. 0이 아닌 이전 값으로 대체되지 않습니다.
- 지연만 변경됩니다. 룰, 리스트, 일반 자동매매 스위치는 별도로 설정됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 계산된 값 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 요청=70000이 최대값을 초과했습니다. Apply는 설정자 제한 후 프로필을 읽습니다.
- 프로필이 로드되면 결과는 65535가 됩니다. 표준 지연으로 되돌리려면 3를 사용하여 명시적으로 setter를 호출하세요.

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
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```
