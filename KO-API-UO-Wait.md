[Українська](API-UO-Wait) · [Русский](RU-API-UO-Wait) · [English](EN-API-UO-Wait) · [Deutsch](DE-API-UO-Wait) · [Français](FR-API-UO-Wait) · [Italiano](IT-API-UO-Wait) · [Español](ES-API-UO-Wait) · [繁體中文](ZH-TW-API-UO-Wait) · [日本語](JA-API-UO-Wait) · [한국어](KO-API-UO-Wait)

# UO.Wait

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Wait(object? waitTimeMS);
```

지정된 밀리초 동안 현재 스크립트를 일시 중지합니다. 스크립트가 연속 루프에서 실행되는 것을 방지하기 위해 반복되는 상태 확인 사이에 유용합니다.

## 매개변수

- `waitTimeMS` — 밀리초 단위의 정수 시간: 1000 = 1초. 0..2147483647를 사용하세요. 이는 단계 수가 아니고 초도 아니며 서버 확인 시간 초과도 아닙니다.

## 반환값

void - 결과가 없습니다. 별도의 회선으로 전화하세요. 지연이 끝났다고 해서 물체가 이동했거나, 주문이 완료되었거나, 연결이 설정되었음을 의미하는 것은 아닙니다. 원하는 상태를 별도로 확인하세요.

## 동작

- 0은 실제 지연을 생성하지 않으며 빠른 루프의 일시 중지로 적합하지 않습니다. 음수 시간은 무한대를 의미하지 않습니다. UO.Wait는 이를 0로 줄입니다. UO.Wait/sleep은 활성 콜백을 사용하여 이를 거부할 수 있으며 콜백이 없는 클라이언트 브리지에서는 기다리지 않습니다. 이식 가능한 스크립트의 경우 음수가 아닌 시간만 사용하세요.

## 예시 .csx

```csharp
UO.Wait(100);
// For an asynchronous script, use the host helper:
await WaitAsync(100);
```

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Wait");
UO.Wait(250);
```

### 1. UO.Wait - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 250 - 1/4초. 대기 후 다음 줄이 실행됩니다. 지연 완료 메시지는 반환된 결과가 아니라 예시의 텍스트입니다.

```csharp
UO.Wait(250);
UO.Print("Delay complete");
```

### 2. UO.Wait — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- WaitForOnline는 이 스크립트에서 완전히 선언되었습니다. 20 인수는 250ms의 최대 20번의 일시 중지를 의미합니다. 연결은 일시 중지되기 전에 확인되고 마지막 연결 후에 다시 확인됩니다. 도우미는 Connected (1/0) 상태를 반환합니다. wait 명령 자체는 아무것도 반환하지 않으며 서버에 연결하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return WaitForOnline(20);
    return null;
}

dynamic WaitForOnline(dynamic checks)
{
    while (Truth(checks > 0))
    {
        if (Truth(UO.Connected()))
        {
            return 1;
        }

        UO.Wait(250);
        checks = checks - 1;
    }

    return UO.Connected();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.Wait - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 루프는 정확히 3개의 중량 판독값을 만듭니다. 판독값 사이에는 500 ms의 두 번의 일시 중지가 있으며, 마지막 이후에는 일시 중지가 없습니다. 메시지를 처음 읽을 때와 무게가 변경될 때 메시지가 인쇄됩니다. 이전 변수는 게임 가중치를 조정하는 것이 아니라 비교할 값을 저장합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = -1;
        var checks = 0;
        while (Truth(checks < 3))
        {
            var weight = UO.Weight();
            if (Truth(weight != previous))
            {
                UO.Print("Weight: " + Convert.ToString(weight));
                previous = weight;
            }

            checks = checks + 1;
            if (Truth(checks < 3))
            {
                UO.Wait(500);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.Wait(waitTimeMS)` — `UO.Wait(Any)`

**매개변수:** `waitTimeMS` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`ClassicUO.CSharp.CSharpScriptGlobals.WaitAsync`](KO-Runtime-Helpers-9#helper-9c101b0f584344bd).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-cdc8797b38537800).
- [`InjectionScript.Runtime.InjectionApiUO.WaitWithEvents`](KO-Runtime-Helpers-0#helper-0b888612bd2babbf): `WaitWithEvents(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public async Task WaitAsync(int milliseconds)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(milliseconds);
        Checkpoint();
        // Short slices allow Pause to suspend further script progress promptly.
        int remaining = milliseconds;
        while (remaining > 0)
        {
            int slice = Math.Min(remaining, 25);
            await Task.Delay(slice, Cancellation).ConfigureAwait(false);
            Checkpoint(); remaining -= slice;
        }
    }
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "wait": WaitWithEvents(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
