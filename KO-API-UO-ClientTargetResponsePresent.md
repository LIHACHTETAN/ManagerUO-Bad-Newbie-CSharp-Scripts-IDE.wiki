[Українська](API-UO-ClientTargetResponsePresent) · [Русский](RU-API-UO-ClientTargetResponsePresent) · [English](EN-API-UO-ClientTargetResponsePresent) · [Deutsch](DE-API-UO-ClientTargetResponsePresent) · [Français](FR-API-UO-ClientTargetResponsePresent) · [Italiano](IT-API-UO-ClientTargetResponsePresent) · [Español](ES-API-UO-ClientTargetResponsePresent) · [繁體中文](ZH-TW-API-UO-ClientTargetResponsePresent) · [日本語](JA-API-UO-ClientTargetResponsePresent) · [한국어](KO-API-UO-ClientTargetResponsePresent)

# UO.ClientTargetResponsePresent

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ClientTargetResponsePresent();
```

마지막 로컬 선택 요청에 대한 응답이 수신되었는지 확인합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int 1 — 취소를 포함하여 콜백이 이미 응답했습니다. 0 - 새로운 선택이 아직 완료되지 않았습니다. 1 값은 객체의 존재를 보장하지 않습니다. 취소하면 ClientTargetResponse가 빈 배열을 반환합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 서버 시야의 존재를 나타내지 않으며 WaitTarget 대기열을 설명하지 않습니다.
- 결과를 읽어도 이 플래그는 재설정되지 않습니다. 다음 ClientRequest*에 의해 재설정됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 취소는 응답이지만 객체는 아닙니다. - 직선 스크립트

**매개변수와 실행 흐름:**

- CancelTarget는 로컬 선택을 취소합니다. 콜백은 빈 결과를 반환합니다.
- ClientTargetResponsePresent는 1을 제공하지만 배열의 길이는 0입니다. 길이를 확인하지 않고 결과[0]에 액세스하지 마세요.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 개체 선택 후 준비 상태 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 응답 준비 상태와 내용이 모두 확인됩니다. 1 속성은 serial 개체가 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

### 3. 셀 선택 준비 상태 설문조사 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 폴링은 5초로 제한됩니다. 응답이 없으면 커서가 취소됩니다. X/Y/Z 필드는 전체 응답에서만 읽혀집니다.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```
