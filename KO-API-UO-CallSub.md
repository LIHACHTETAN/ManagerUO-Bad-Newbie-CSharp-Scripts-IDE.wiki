[Українська](API-UO-CallSub) · [Русский](RU-API-UO-CallSub) · [English](EN-API-UO-CallSub) · [Deutsch](DE-API-UO-CallSub) · [Français](FR-API-UO-CallSub) · [Italiano](IT-API-UO-CallSub) · [Español](ES-API-UO-CallSub) · [繁體中文](ZH-TW-API-UO-CallSub) · [日本語](JA-API-UO-CallSub) · [한국어](KO-API-UO-CallSub)

# UO.CallSub

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.CallSub(object? arg0);
```

RegisterRoutine(이름, 핸들러)를 통해 현재 실행에 이전에 등록된 C# 대리자를 시작합니다. 호출은 도우미가 완료되기 전에 제어를 반환합니다. 등록된 하나의 작업을 자체적으로 부과할 수는 없습니다.

## 매개변수

- `arg0`는 RegisterRoutine에서 제공하는 문자열 이름입니다. 가장자리 주변의 공백이 제거됩니다. 등록된 이름 검색은 대소문자를 구분하지 않습니다.

## 반환값

void - 결과가 없습니다. 알 수 없는 이름 CallSub로 인해 오류가 발생하고 이미 활성화된 이름을 다시 실행하는 것은 건너뜁니다.

## 동작

- 등록과 작업은 동일한 실행에 속합니다. 다른 캐릭터, 프로필 또는 후속 실행에는 자체 레지스트리가 있습니다.
- RegisterRoutine는 `Action`, `Func<Task>` 또는 Exec에 대한 문자열 인수 배열이 있는 대리자를 허용합니다. 등록을 제거하면 코드가 실행되지 않으며 더 이상 이름을 검색할 수 없습니다.
- 도우미가 필요한 동안 기본 스크립트는 활성 상태로 유지되어야 합니다. 완료 후에는 작업이 취소되고 등록 및 구독이 해제됩니다.
- FunRunning는 관리자 지수가 아닙니다. GetScriptsList 및 GetScriptState는 독립적인 파일 실행을 설명합니다. 로컬 콜백은 별도의 인덱스를 받지 않습니다.
- 콜백 오류는 다음 검사 시 기본 스크립트로 전달됩니다. WaitAsync, UO.Wait 및 계측된 C# 루프는 일시 중지, 취소 및 이벤트 대기열 처리를 지원합니다.

## 업로드된 C# 파일

로컬 대리자 외에도 현재 관리자는 Child.csx::Main과 같은 키를 사용하여 명시적으로 로드된 C# 항목을 지원합니다. SubExists 및 FunRunning는 이러한 키를 허용합니다. CallSub는 Args 없이 파일을 실행하고 Exec("exec Child.csx::Main 'northgate' 42")는 Args를 전달합니다. 공백이 있는 키는 Exec 안에 따옴표로 묶여 있습니다. 고유한 짧은 이름이 허용되며, 모호한 이름은 임의의 파일을 선택하지 않습니다. 로컬 등록이 우선적으로 적용됩니다. 파일 실행은 현재 월드/관리자에서 고유한 컨텍스트와 수명을 갖습니다. 로컬 대리자는 이를 등록한 실행에 속합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 관찰자를 시작하고 Main - 직접 스크립트를 계속합니다.

**매개변수와 실행 흐름:**

- WeightWatch는 아래 절차의 이름입니다. 3개의 샘플을 기다리지 않고 주요 반품 77; 77는 CallSub이 아니라 Main의 결과입니다.
- 예제를 별도의 파일로 저장하고 IDE/manager에 로드한 다음 Main을 실행하여 나머지 절차가 디렉터리에 있도록 합니다. WeightWatch/ManaWatch - 여기에 완전히 정의된 훈련 절차: UO.Wait(1000) 간격, 즉 1000ms 간격으로 3개의 무게/마나 측정값, 세계에 들어갈 때만 출력됩니다. 이는 지속적인 모니터링이 아닙니다. 잠시 멈추면 시간이 길어질 수 있습니다. 두 개의 작업이 있는 예에서는 프로시저의 동시 실행이 허용되어야 합니다.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);
return 77;

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 활성 또는 일시 중지된 작업을 다시 시작하지 마십시오 - 스크립트 기능

**매개변수와 실행 흐름:**

- StartIfIdle는 정의를 먼저 확인한 다음 활동을 확인합니다. false는 요청이 전송되지 않았음을 의미합니다. true는 요청 CallSub만 전송되었으며 시작 또는 완료 확인은 전송되지 않았음을 의미합니다.
- 예제를 별도의 파일로 저장하고 IDE/manager에 로드한 다음 Main을 실행하여 나머지 절차가 디렉터리에 있도록 합니다. WeightWatch/ManaWatch - 여기에 완전히 정의된 훈련 절차: UO.Wait(1000) 간격, 즉 1000ms 간격으로 3개의 무게/마나 측정값, 세계에 들어갈 때만 출력됩니다. 이는 지속적인 모니터링이 아닙니다. 잠시 멈추면 시간이 길어질 수 있습니다. 두 개의 작업이 있는 예에서는 프로시저의 동시 실행이 허용되어야 합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
    var launched = StartIfIdle("WeightWatch");
    while (UO.FunRunning("WeightWatch") != 0)
        await WaitAsync(25);
    return launched;
    return null;
}

dynamic StartIfIdle(dynamic name)
{
    if (!(Truth(UO.SubExists(name))))
    {
        return false;
    }

    if (Truth(UO.FunRunning(name)))
    {
        return false;
    }

    UO.CallSub(name);
    return true;
}

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 두 명의 독립 관찰자 - 시나리오 수업

**매개변수와 실행 흐름:**

- 첫 번째 CallSub는 WeightWatch, 두 번째는 ManaWatch로 시작됩니다. 실행은 독립적이며 지역 변수를 교환하지 않습니다. 출력 순서는 보장되지 않습니다.
- 예제를 별도의 파일로 저장하고 IDE/manager에 로드한 다음 Main을 실행하여 나머지 절차가 디렉터리에 있도록 합니다. WeightWatch/ManaWatch - 여기에 완전히 정의된 훈련 절차: UO.Wait(1000) 간격, 즉 1000ms 간격으로 3개의 무게/마나 측정값, 세계에 들어갈 때만 출력됩니다. 이는 지속적인 모니터링이 아닙니다. 잠시 멈추면 시간이 길어질 수 있습니다. 두 개의 작업이 있는 예에서는 프로시저의 동시 실행이 허용되어야 합니다.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        UO.CallSub("WeightWatch");
        UO.CallSub("ManaWatch");
        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
