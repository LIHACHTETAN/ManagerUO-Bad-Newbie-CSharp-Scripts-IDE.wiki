[Українська](API-UO-FunRunning) · [Русский](RU-API-UO-FunRunning) · [English](EN-API-UO-FunRunning) · [Deutsch](DE-API-UO-FunRunning) · [Français](FR-API-UO-FunRunning) · [Italiano](IT-API-UO-FunRunning) · [Español](ES-API-UO-FunRunning) · [繁體中文](ZH-TW-API-UO-FunRunning) · [日本語](JA-API-UO-FunRunning) · [한국어](KO-API-UO-FunRunning)

# UO.FunRunning

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.FunRunning(object? arg0);
```

등록된 지정된 이름의 C#-콜백이 실행되는지 확인합니다. 결과 1는 수동 일시 중지를 활성화합니다. 완료되거나 취소된 작업은 0를 제공합니다.

## 매개변수

- `arg0`는 RegisterRoutine에서 제공하는 문자열 이름입니다. 가장자리 주변의 공백이 제거됩니다. 등록된 이름 검색은 대소문자를 구분하지 않습니다.

## 반환값

int: 1 - 조건이 충족됨, 0 - 충족되지 않음. 여러 검사에 필요한 경우 한 번의 호출 결과를 저장하세요.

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

### 1. 오버레이 없이 등록된 관찰자 실행 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, RegisterRoutine는 이름을 C# 함수와 연결합니다. FunRunning는 일시 중지를 포함하여 이 실행 작업을 확인합니다. 기본 스크립트는 도우미가 완료될 때까지 활성 상태로 유지됩니다.

```csharp
var registration = RegisterRoutine("WeightWatch", WatchWeight);
if (UO.FunRunning("WeightWatch") == 0) UO.CallSub("WeightWatch");
while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

async Task WatchWeight()
{
    for (int sample = 0; sample < 3; sample++)
    {
        UO.Print($"Weight: {UO.Weight()}");
        await WaitAsync(250);
    }
}
```

### 2. 완료 대기 및 백그라운드 작업 결과 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 비동기 대리자는 `Interlocked`를 통해 공유 카운터를 변경합니다. FunRunning=0 이후에는 `Volatile`을 통해 결과를 읽습니다. 이것은 로컬 콜백입니다. 별도의 색인 GetScriptsList이 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int completed = 0;
    var registration = RegisterRoutine("Worker", async () =>
    {
        await WaitAsync(150);
        Interlocked.Exchange(ref completed, 1);
    });
    UO.CallSub("Worker");
    UO.Print($"Worker active: {UO.FunRunning("Worker") != 0}");
    while (UO.FunRunning("Worker") != 0)
        await WaitAsync(25);
    return Volatile.Read(ref completed) == 1;
    return null;
}
```

### 3. 등록된 비동기 도우미 취소 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Terminate 현재 실행에 등록된 작업을 선택합니다. WaitAsync가 취소 토큰을 사용하기를 기다리고 있습니다. `finally`는 청소를 수행합니다. 취소된 작업의 추가 게임 작업은 허용되지 않습니다.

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
        int cleanupDone = 0;
        var registration = RegisterRoutine("Worker", async () =>
        {
            try
            {
                await WaitAsync(5000);
            }
            finally
            {
                Interlocked.Exchange(ref cleanupDone, 1);
            }
        });
        UO.CallSub("Worker");
        await WaitAsync(100);
        if (UO.FunRunning("Worker") != 0)
            UO.Terminate("Worker");
        while (UO.FunRunning("Worker") != 0)
            await WaitAsync(25);
        while (Volatile.Read(ref cleanupDone) == 0)
            await WaitAsync(25);
        return true;
        return null;
    }

    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
