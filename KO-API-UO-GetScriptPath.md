[Українська](API-UO-GetScriptPath) · [Русский](RU-API-UO-GetScriptPath) · [English](EN-API-UO-GetScriptPath) · [Deutsch](DE-API-UO-GetScriptPath) · [Français](FR-API-UO-GetScriptPath) · [Italiano](IT-API-UO-GetScriptPath) · [Español](ES-API-UO-GetScriptPath) · [繁體中文](ZH-TW-API-UO-GetScriptPath) · [日本語](JA-API-UO-GetScriptPath) · [한국어](KO-API-UO-GetScriptPath)

# UO.GetScriptPath

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetScriptPath(object? arg0);
```

활성 시작 소스 파일의 경로를 읽습니다.

## 매개변수

- `ScriptIndex` - 필수 ScriptIndex - 정수, 새로운 GetScriptsList에서 0부터 시작하는 인덱스. 음수 또는 누락된 인덱스의 경우 설명된 빈/알 수 없는 결과가 반환됩니다. 주제의 serial, 절차의 이름 또는 IDE에서 실행의 ID를 전달하지 마십시오.

## 반환값

string: 원본 파일의 저장된 경로 또는 색인이 없는 경우 ""입니다. 파일을 실행할 때 이는 일반적으로 전체 경로입니다. 명령이나 소스가 메모리에 일반 파일을 갖고 있지 않을 수 있습니다.

## 동작

- 실행 중 및 일시 중지된 실행이 고려됩니다. 완료 후 취소요청을 받은 경우는 제외됩니다. 실행 중인 스크립트는 일반적으로 자체를 고려합니다. 단순히 IDE 탭을 로드하는 것은 실행으로 간주되지 않습니다.
- 인덱스는 시작 순서의 현재 위치입니다. 시작/중지 스크립트는 위치를 이동할 수 있습니다. 서로 다른 호출은 공통 원자 스냅샷을 형성하지 않습니다. 다음 제어 명령 전에 목록을 다시 읽으십시오.
- GetScriptsList는 지수, GetScriptsCount 수량, GetScriptState 3가지 상태 코드를 제공합니다. 하나를 다른 것으로 대체하거나 0이 아닌 결과를 true 값으로 처리하지 마십시오.
- ScriptIndex=0는 첫 번째 현재 실행을 선택합니다. 결과는 소스를 나타냅니다. 명령은 이 파일을 열거나 저장하거나 실행하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 첫 번째 호출 및 결과 - 직접 스크립트

**매개변수와 실행 흐름:**

- 주어진 C# 스크립트를 실행하세요. 전달된 숫자 0는 인덱스를 나타냅니다. 빈 괄호는 인수가 없음을 의미합니다. Print 텍스트는 예시 메시지일 뿐입니다.
- ScriptIndex=0는 첫 번째 현재 실행을 선택합니다. 결과는 소스를 나타냅니다. 명령은 이 파일을 열거나 저장하거나 실행하지 않습니다.
- string: 원본 파일의 저장된 경로 또는 색인이 없는 경우 ""입니다. 파일을 실행할 때 이는 일반적으로 전체 경로입니다. 명령이나 소스가 메모리에 일반 파일을 갖고 있지 않을 수 있습니다.
- 필수 ScriptIndex는 정수이며, 새로운 GetScriptsList에서 0부터 시작하는 인덱스입니다. 음수 또는 누락된 인덱스의 경우 설명된 빈/알 수 없는 결과가 반환됩니다. 항목의 serial, 절차 이름 또는 IDE에서 실행의 ID를 전달하지 마세요.

```csharp
var index = 0;
var path = UO.GetScriptPath(index);
if (Truth(path!=""))
{
    UO.Print(path);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 루프 또는 조건에서 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이는 명령 공유의 구체적인 예입니다. 배열 인덱싱은 0부터 시작됩니다. 취급하기 전에 길이를 확인하십시오. UO.Wait(250)가 사용되는 경우 250 밀리초를 기다립니다.
- ScriptIndex=0는 첫 번째 현재 실행을 선택합니다. 결과는 소스를 나타냅니다. 명령은 이 파일을 열거나 저장하거나 실행하지 않습니다.
- string: 원본 파일의 저장된 경로 또는 색인이 없는 경우 ""입니다. 파일을 실행할 때 이는 일반적으로 전체 경로입니다. 명령이나 소스가 메모리에 일반 파일을 갖고 있지 않을 수 있습니다.
- 필수 ScriptIndex는 정수이며, 새로운 GetScriptsList에서 0부터 시작하는 인덱스입니다. 음수 또는 누락된 인덱스의 경우 설명된 빈/알 수 없는 결과가 반환됩니다. 항목의 serial, 절차 이름 또는 IDE에서 실행의 ID를 전달하지 마세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        UO.Print(UO.GetScriptName(index) + " -> " + UO.GetScriptPath(index));
    }

    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main 아래에는 전체 기능이 있습니다. 해당 매개변수와 결과는 호출하는 API 명령과 별도로 설명됩니다.
- ReadScriptPath는 경로가 비어 있는 경우에만 fallback 매개변수를 대체합니다. 이는 새로운 GetScriptPath 오버로드가 아닌 별도의 기능입니다.
- string: 원본 파일의 저장된 경로 또는 색인이 없는 경우 ""입니다. 파일을 실행할 때 이는 일반적으로 전체 경로입니다. 명령이나 소스가 메모리에 일반 파일을 갖고 있지 않을 수 있습니다.
- 필수 ScriptIndex는 정수이며, 새로운 GetScriptsList에서 0부터 시작하는 인덱스입니다. 음수 또는 누락된 인덱스의 경우 설명된 빈/알 수 없는 결과가 반환됩니다. 항목의 serial, 절차 이름 또는 IDE에서 실행의 ID를 전달하지 마세요.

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
        UO.Print(ReadScriptPath(0, "path unavailable"));
        return null;
    }

    dynamic ReadScriptPath(dynamic index, dynamic fallback)
    {
        var path = UO.GetScriptPath(index);
        if (Truth(path == ""))
        {
            return fallback;
        }

        return path;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
