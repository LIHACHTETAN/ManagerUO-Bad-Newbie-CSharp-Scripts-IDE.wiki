[Українська](API-UO-CheckLag) · [Русский](RU-API-UO-CheckLag) · [English](EN-API-UO-CheckLag) · [Deutsch](DE-API-UO-CheckLag) · [Français](FR-API-UO-CheckLag) · [Italiano](IT-API-UO-CheckLag) · [Español](ES-API-UO-CheckLag) · [繁體中文](ZH-TW-API-UO-CheckLag) · [日本語](JA-API-UO-CheckLag) · [한국어](KO-API-UO-CheckLag)

# UO.CheckLag

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.CheckLag();
dynamic UO.CheckLag(object? arg0);
int UO.CheckLag(object? arg0, object? arg1);
```

할당된 시간 내에 게임 서버로부터 새로운 응답을 받았는지 확인합니다. 네트워크 지연 후 스크립트를 계속하기 전에 편리합니다.

## 매개변수

- `timeout` - 시간 초과 / timeoutMS - 한 번의 시도에 대한 대기 시간(밀리초)으로, int로 변환됩니다. 음수 값은 0으로 제한됩니다. 0를 사용하면 요청이 전송될 수 있지만 응답을 기대할 수는 없습니다. 무한정 타임아웃이 아닙니다.
- `timeoutMS` - 시간 초과 / timeoutMS - 한 번의 시도에 대한 대기 시간(밀리초)으로, int로 변환됩니다. 음수 값은 0으로 제한됩니다. 0를 사용하면 요청이 전송될 수 있지만 응답을 기대할 수는 없습니다. 무한정 타임아웃이 아닙니다.
- `retries` - 재시도 - 추가 반복 횟수가 아닌 총 시도 횟수입니다. int로 변환되며 아래는 1로 제한됩니다. 예를 들어 (250, 3) - 250ms에서 최대 3번 시도합니다. 성공적인 응답은 검사를 조기에 완료합니다.

## 반환값

숫자 플래그 int: 1 (조건 충족) - 새로운 응답을 받았습니다. 0 (조건 미충족) - 요청이 불가능하거나 제한 시간이 만료되었습니다. 단일 매개변수 등록 object? 실제로는 이것을 int로 반환합니다. 이는 핑 값이나 시도 횟수가 아닙니다.

## 동작

- CheckLag()는 한 번 시도하고 최대 10000ms 동안 기다립니다. CheckLag(timeoutMS) - 지정된 기대치를 가지고 한 번 시도합니다. CheckLag(timeout, retries)는 성공하거나 총 시도 횟수가 소진될 때까지 확인을 반복합니다.
- 기다리면 게임 동작을 확인하는 대신 호출 스크립트가 지연됩니다. 이 명령은 다시 연결되지 않으며 네트워크 설정을 변경하지 않습니다. 서버가 에코에 응답하지 않을 수 있습니다. 실패 자체로는 연결이 끊어졌다는 것을 증명할 수 없습니다. 타이밍은 흐름 일정에 따라 달라집니다. 모든 프레임에서 활성 검사를 호출하지 마세요. 스크립트를 중지하면 대기가 중단됩니다.
- [UO.GetPing](KO-API-UO-GetPing) · [UO.CheckLag](KO-API-UO-CheckLag) · [UO.IsOnline](KO-API-UO-IsOnline)

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. CheckLag - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없는 양식은 최대 10초까지 기다릴 수 있습니다. true는 새로운 에코 응답을 의미합니다. 숨기기는 별도의 명령으로 호출되며 게임 메커니즘에 의해 무시될 수 있습니다.

```csharp
if (Truth(Truth(UO.CheckLag()) == true))
{
    UO.UseSkill("Hiding");
}
else
{
    UO.Print("No fresh server response");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. CheckLag — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 250 — 한 번의 시도를 기다리는 중, 3 — 총 시도 횟수. 성공하면 더 이상 시도하지 않습니다. 0를 사용하면 스크립트가 계속되지 않습니다. 이는 250 ms 핑 측정이나 세 번의 추가 반복이 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var responsive = UO.CheckLag(250, 3);
    if (Truth(responsive == 0))
    {
        UO.Print("No response after the allowed attempts");
        return null;
    }

    UO.Print("Fresh response received; the script can continue");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. CheckLag - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- CanContinue(timeoutMs, 시도)는 먼저 UO.IsOnline를 확인한 다음 최신 답변을 확인합니다. false 및 0는 이 술어와 동일합니다. 500 ms 및 2 시도는 별도로 지정됩니다. 이 기능은 자동 재연결을 트리거하지 않습니다.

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
        if (!(Truth(CanContinue(500, 2))))
        {
            return null;
        }

        UO.UseSkill("Hiding");
        return null;
    }

    dynamic CanContinue(dynamic timeoutMs, dynamic attempts)
    {
        if (Truth(Truth(UO.IsOnline()) == false))
        {
            return false;
        }

        return Truth(Truth(UO.CheckLag(timeoutMs, attempts)) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
