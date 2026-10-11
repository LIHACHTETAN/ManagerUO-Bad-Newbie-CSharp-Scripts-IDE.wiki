[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Exec(object? arg0);
```

텍스트 게임 명령을 실행하거나 등록된 C# 대리자 또는 로드된 C# 파일을 실행합니다.

## 매개변수

- `arg0` - 명령 문자열: 예: "useskill Hiding", "exec Worker 42" 또는 "exec Child.csx::Main 'northgate' 42". 문자열 내부의 2+3와 같은 표현식 C#은 자동으로 평가되지 않습니다.

## 반환값

void: 결과가 없습니다. 제어권을 반환한다고 해서 게임 시작이 종료되거나 서버에서 게임 작업이 확인되는 것은 아닙니다.

## 동작

- 로컬 레지스트리 RegisterRoutine가 먼저 확인됩니다. "Name args", "exec Name args" 및 "_exec Name args"가 지원됩니다. 대리자는 string[]를 받습니다. 인수 42는 문자열 "42"로 유지되고 '00123'은 선행 0을 유지합니다. 작은따옴표나 큰따옴표는 인수를 공백으로 연결합니다. ''는 빈 문자열을 지정합니다. 닫히지 않은 견적으로 인해 오류가 발생합니다. 이 경로에서는 백슬래시가 그대로 유지됩니다. 미리 작성된 명령 텍스트 내에서는 C# 이스케이프 구문을 사용하지 마세요.
- 로컬 대리자는 비동기적으로 실행됩니다. 완료될 때까지 기다리려면 FunRunning 및 WaitAsync를 사용하세요. 활성 이름을 다시 시작해도 복사본이 생성되지 않으며 일시 중지가 제거되지 않습니다. 도우미 오류는 체크포인트에서 기본 스크립트로 전달됩니다.
- 명시적으로 로드된 파일 항목은 자체 Args 및 수명을 사용하여 현재 관리자에 의해 시작됩니다. 시작 요청을 수락한다고 해서 파일 작업이 완료된 것은 아닙니다.
- 일반 게임 명령은 기본 디스패처에 전달됩니다. 해당 UO 명령의 매개변수 계약이 여기에 저장됩니다. Print/Msg/Say/ConsolePrint/TextPrint 줄의 나머지 부분을 텍스트로 결합합니다. 정확한 C# 유형 및 표현을 위해서는 UO.UseSkill("Hiding")와 같은 직접 호출을 사용하세요. 알 수 없는 명령, 잘못된 인수 또는 따옴표로 인해 try/catch에서 예외가 포착될 수 있습니다.
- 콘솔 별칭: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround,clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

## 업로드된 C# 파일

로컬 대리자 외에도 현재 관리자는 Child.csx::Main과 같은 키를 사용하여 명시적으로 로드된 C# 항목을 지원합니다. SubExists 및 FunRunning는 이러한 키를 허용합니다. CallSub는 Args 없이 파일을 실행하고 Exec("exec Child.csx::Main 'northgate' 42")는 Args를 전달합니다. 공백이 있는 키는 Exec 안에 따옴표로 묶여 있습니다. 고유한 짧은 이름이 허용되며, 모호한 이름은 임의의 파일을 선택하지 않습니다. 로컬 등록이 우선적으로 적용됩니다. 파일 실행은 현재 월드/관리자에서 고유한 컨텍스트와 수명을 갖습니다. 로컬 대리자는 이를 등록한 실행에 속합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 선택한 스킬 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 숨기기는 UseSkill에 대한 유일한 주장입니다. 세계에 입장하면 클라이언트는 스킬 사용 요청을 보냅니다. 숨기기 성공 여부는 서버에 의해 결정됩니다. 직접 호출로 동일한 작업: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

### 2. 문자열 레이블을 로컬 프로시저에 전달 - 스크립트 함수

**매개변수와 실행 흐름:**

- SelectSavedRoute는 아래에 정의되어 있으며 선택한 경로의 이름을 기록합니다. 00123 주위의 따옴표는 선행 0을 유지합니다. Exec 등록된 대리자를 비동기적으로 실행합니다. FunRunning 및 WaitAsync가 포함된 루프는 명시적으로 루프가 완료될 때까지 기다린 다음 스크립트에서 00123 문자열을 반환합니다. 이는 이동 명령이 아닌 훈련 이름 저장입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3. 별도의 관찰자 실행 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 C# 스크립트를 실행하세요. RegisterRoutine는 이름 WeightWatch를 현재 실행에서 선언된 함수와 연결합니다. exec WeightWatch는 1000 ms 간격으로 3개의 가중치 측정을 시작하고 완료될 때까지 기다리지 않습니다. 로컬 어시스턴트가 실행되는 동안 기본 스크립트는 활성 상태로 유지됩니다. 보조자는 별도의 관리자 색인을 가지고 있지 않습니다. 작업이 이미 일시 중지된 경우 Exec는 다시 시작하지 않습니다.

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
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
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

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4. 공백이 있는 폴더에서 스크립트 로드 - 직접 스크립트

**매개변수와 실행 흐름:**

- Main 프로시저를 사용하여 경로를 기존 C# 파일로 바꿉니다. startscript는 파일을 로드하고 Main에게 실행을 요청합니다. 따옴표는 text 명령에 속합니다. 경로 백슬래시는 유지됩니다. 시작 오류의 경우 IDE을 참조하세요. Exec는 승인을 반환하지 않기 때문입니다.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
