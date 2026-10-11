[Українська](API-UO-StartScript) · [Русский](RU-API-UO-StartScript) · [English](EN-API-UO-StartScript) · [Deutsch](DE-API-UO-StartScript) · [Français](FR-API-UO-StartScript) · [Italiano](IT-API-UO-StartScript) · [Español](ES-API-UO-StartScript) · [繁體中文](ZH-TW-API-UO-StartScript) · [日本語](JA-API-UO-StartScript) · [한국어](KO-API-UO-StartScript)

# UO.StartScript

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.StartScript(object? arg0);
```

## 매개변수

## 반환값

int: 실행이 승인된 후 활성 실행 횟수; 65535 (0xFFFF) = 시작 오류. 이는 새로운 스크립트의 인덱스도 아니고, bool도 아니고, 완성된 결과도 아닙니다.

## 동작

- 실행 중 및 일시 중지된 실행이 고려됩니다. 완료 후 취소요청을 받은 경우는 제외됩니다. 실행 중인 스크립트는 일반적으로 자체를 고려합니다. 단순히 IDE 탭을 로드하는 것은 실행으로 간주되지 않습니다.
- 인덱스는 시작 순서의 현재 위치입니다. 시작/중지 스크립트는 위치를 이동할 수 있습니다. 서로 다른 호출은 공통 원자 스냅샷을 형성하지 않습니다. 다음 제어 명령 전에 목록을 다시 읽으십시오.
- GetScriptsList는 지수, GetScriptsCount 수량, GetScriptState 3가지 상태 코드를 제공합니다. 하나를 다른 것으로 대체하거나 0이 아닌 결과를 true 값으로 처리하지 마십시오.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 첫 번째 호출 및 결과 - 직접 스크립트

**매개변수와 실행 흐름:**

- 주어진 C# 스크립트를 실행하세요. 전달된 숫자 0는 인덱스를 나타냅니다. 빈 괄호는 인수가 없음을 의미합니다. Print 텍스트는 예시 메시지일 뿐입니다.
- 예제에 앞서 지정된 Worker.csx 파일을 별도로 생성합니다. 유효하지 않거나 액세스할 수 없는 경로, 부적절한 Main, 비활성화된 C# 또는 비활성화된 병렬 실행은 오류를 초래합니다. 이전 실행이 여전히 중지된 경우 지연된 재시도가 가능합니다. 시작을 받아들인다고 해서 완성이 되는 것은 아닙니다. 반환된 수량을 읽기 전에 짧은 스크립트가 완료될 수 있습니다.
- int: 실행이 승인된 후 활성 실행 횟수; 65535 (0xFFFF) = 시작 오류. 이는 새로운 스크립트의 인덱스도 아니고, bool도 아니고, 완성된 결과도 아닙니다.
- 필수 ScriptPath는 문자열입니다. 상대 경로는 이 클라이언트의 AutoLoad 폴더에서 시작됩니다. 절대 경로가 허용됩니다. 공백이 있는 경로를 따옴표로 묶습니다. 최상위 코드가 있는 .csx 또는 지원되는 진입점 C#가 있는 일반 .cs/.csproj가 필요합니다.

```csharp
var count = UO.StartScript("Scripts/Worker.csx");
if (Truth(count==65535))
{
    UO.Print("launch failed");
}
else
{
    UO.Print("Active executions: " + Convert.ToString(count));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 루프 또는 조건에서 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이는 명령 공유의 구체적인 예입니다. 배열 인덱싱은 0부터 시작됩니다. 취급하기 전에 길이를 확인하십시오. UO.Wait(250)가 사용되는 경우 250 밀리초를 기다립니다.
- 예제에 앞서 지정된 Worker.csx 파일을 별도로 생성합니다. 유효하지 않거나 액세스할 수 없는 경로, 부적절한 Main, 비활성화된 C# 또는 비활성화된 병렬 실행은 오류를 초래합니다. 이전 실행이 여전히 중지된 경우 지연된 재시도가 가능합니다. 시작을 받아들인다고 해서 완성이 되는 것은 아닙니다. 반환된 수량을 읽기 전에 짧은 스크립트가 완료될 수 있습니다.
- int: 실행이 승인된 후 활성 실행 횟수; 65535 (0xFFFF) = 시작 오류. 이는 새로운 스크립트의 인덱스도 아니고, bool도 아니고, 완성된 결과도 아닙니다.
- 필수 ScriptPath는 문자열입니다. 상대 경로는 이 클라이언트의 AutoLoad 폴더에서 시작됩니다. 절대 경로가 허용됩니다. 공백이 있는 경로를 따옴표로 묶습니다. 최상위 코드가 있는 .csx 또는 지원되는 진입점 C#가 있는 일반 .cs/.csproj가 필요합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.StartScript("Scripts/My Worker.csx");
    if (Truth(count != 65535))
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            UO.Print(Convert.ToString(index) + ": " + UO.GetScriptPath(index));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main 아래에는 전체 기능이 있습니다. 해당 매개변수와 결과는 호출하는 API 명령과 별도로 설명됩니다.
- TryStartCSharp는 결과를 65535와 비교하고 true/false를 반환합니다. 완료를 기다리지 않고 수량을 인덱스로 변환하지 않습니다.
- int: 실행이 승인된 후 활성 실행 횟수; 65535 (0xFFFF) = 시작 오류. 이는 새로운 스크립트의 인덱스도 아니고, bool도 아니고, 완성된 결과도 아닙니다.
- 필수 ScriptPath는 문자열입니다. 상대 경로는 이 클라이언트의 AutoLoad 폴더에서 시작됩니다. 절대 경로가 허용됩니다. 공백이 있는 경로를 따옴표로 묶습니다. 최상위 코드가 있는 .csx 또는 지원되는 진입점 C#가 있는 일반 .cs/.csproj가 필요합니다.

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
        if (Truth(TryStartCSharp("Scripts/Worker.csx")))
        {
            UO.Print("launch accepted");
        }
        else
        {
            UO.Print("check file, Main and execution settings");
        }

        return null;
    }

    dynamic TryStartCSharp(dynamic fileName)
    {
        var count = UO.StartScript(fileName);
        return Truth(count != 65535);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
