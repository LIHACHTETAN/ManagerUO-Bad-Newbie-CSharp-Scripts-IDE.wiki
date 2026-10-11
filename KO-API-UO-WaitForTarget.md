[Українська](API-UO-WaitForTarget) · [Русский](RU-API-UO-WaitForTarget) · [English](EN-API-UO-WaitForTarget) · [Deutsch](DE-API-UO-WaitForTarget) · [Français](FR-API-UO-WaitForTarget) · [Italiano](IT-API-UO-WaitForTarget) · [Español](ES-API-UO-WaitForTarget) · [繁體中文](ZH-TW-API-UO-WaitForTarget) · [日本語](JA-API-UO-WaitForTarget) · [한국어](KO-API-UO-WaitForTarget)

# UO.WaitForTarget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.WaitForTarget(object? arg0);
```

제한 시간 내에 활성 대상 커서가 나타날 때까지 기다립니다.

## 매개변수

- `MaxWaitTimeMS` — 최대 대기 시간(밀리초)입니다. 0과 음수 값은 즉시 확인을 제공합니다. 끝없는 기다림이 아닙니다.

## 반환값

int 1 — 확인 중에 커서가 활성화되었습니다. 0 - 커서 없이 시간 초과되었습니다. 로컬 콜백 대상도 이 테스트를 만족합니다. 이는 준비된 WaitTarget 사용을 확인하는 것이 아닙니다. 확인하기 전에 자동 응답이 이미 커서를 모두 사용했을 수 있습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 검사는 스크립트 스레드에서 최대 25 ms 동안 일시 중지하여 수행되며 이를 중지하면 중단될 수 있습니다.
- 메서드 자체는 십자선을 생성하거나 대상을 선택하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 스킬시력을 기다립니다 - 다이렉트 스크립트

**매개변수와 실행 흐름:**

- MaxWaitTimeMS=3000이면 self가 선택됩니다.
- WaitTargetSelf는 미리 설정되어 있지 않습니다. 이 예는 명시적으로 응답합니다.

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 원체크 - 스크립트 기능

**매개변수와 실행 흐름:**

- MaxWaitTimeMS=0.
- 준비 - 1 또는 0; 긴 멈춤이 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

### 3. 시간 초과 처리 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 500 - 0.5초.
- 시력이 없다는 것은 작업이 실패했거나 자동으로 처리되고 있음을 의미할 수 있습니다. 게임 로그를 확인하세요.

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
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
