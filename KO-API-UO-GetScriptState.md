[Українська](API-UO-GetScriptState) · [Русский](RU-API-UO-GetScriptState) · [English](EN-API-UO-GetScriptState) · [Deutsch](DE-API-UO-GetScriptState) · [Français](FR-API-UO-GetScriptState) · [Italiano](IT-API-UO-GetScriptState) · [Español](ES-API-UO-GetScriptState) · [繁體中文](ZH-TW-API-UO-GetScriptState) · [日本語](JA-API-UO-GetScriptState) · [한국어](KO-API-UO-GetScriptState)

# UO.GetScriptState

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetScriptState(object? arg0);
```

인덱스별로 실행 상태를 읽습니다.

## 매개변수

- `ScriptIndex` - 필수 ScriptIndex - 정수, 새로운 GetScriptsList에서 0부터 시작하는 인덱스. 음수 또는 누락된 인덱스의 경우 설명된 빈/알 수 없는 결과가 반환됩니다. 주제의 serial, 절차의 이름 또는 IDE에서 실행의 ID를 전달하지 마십시오.

## 반환값

int - 상태 코드: 0 = 알 수 없음/알 수 없음, 1 = 실행 중, 2 = 일시 중지. 이는 bool이 아닙니다. 1 또는 2와 명시적으로 비교하세요.

## 동작

- 실행 중 및 일시 중지된 실행이 고려됩니다. 완료 후 취소요청을 받은 경우는 제외됩니다. 실행 중인 스크립트는 일반적으로 자체를 고려합니다. 단순히 IDE 탭을 로드하는 것은 실행으로 간주되지 않습니다.
- 인덱스는 시작 순서의 현재 위치입니다. 시작/중지 스크립트는 위치를 이동할 수 있습니다. 서로 다른 호출은 공통 원자 스냅샷을 형성하지 않습니다. 다음 제어 명령 전에 목록을 다시 읽으십시오.
- GetScriptsList는 지수, GetScriptsCount 수량, GetScriptState 3가지 상태 코드를 제공합니다. 하나를 다른 것으로 대체하거나 0이 아닌 결과를 true 값으로 처리하지 마십시오.
- 수동/디버그 일시 중지 및 구성된 종료 일시 중지가 고려됩니다. 1 상태는 스크립트가 현재 CPU를 사용하고 있거나 서버 데이터를 수신하고 있음을 보장하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 첫 번째 호출 및 결과 - 직접 스크립트

**매개변수와 실행 흐름:**

- 주어진 C# 스크립트를 실행하세요. 전달된 숫자 0는 인덱스를 나타냅니다. 빈 괄호는 인수가 없음을 의미합니다. Print 텍스트는 예시 메시지일 뿐입니다.
- 수동/디버그 일시 중지 및 구성된 종료 일시 중지가 고려됩니다. 1 상태는 스크립트가 현재 CPU를 사용하고 있거나 서버 데이터를 수신하고 있음을 보장하지 않습니다.
- int - 상태 코드: 0 = 알 수 없음/알 수 없음, 1 = 실행 중, 2 = 일시 중지. 이는 bool이 아닙니다. 1 또는 2와 명시적으로 비교하세요.
- 필수 ScriptIndex는 정수이며, 새로운 GetScriptsList에서 0부터 시작하는 인덱스입니다. 음수 또는 누락된 인덱스의 경우 설명된 빈/알 수 없는 결과가 반환됩니다. 항목의 serial, 절차 이름 또는 IDE에서 실행의 ID를 전달하지 마세요.

```csharp
int state = UO.GetScriptState(0);
string text = state switch
{
    1 => "running",
    2 => "paused",
    _ => "unknown"
};
UO.Print(text);
```

### 2. 루프 또는 조건에서 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이는 명령 공유의 구체적인 예입니다. 배열 인덱싱은 0부터 시작됩니다. 취급하기 전에 길이를 확인하십시오. UO.Wait(250)가 사용되는 경우 250 밀리초를 기다립니다.
- 수동/디버그 일시 중지 및 구성된 종료 일시 중지가 고려됩니다. 1 상태는 스크립트가 현재 CPU를 사용하고 있거나 서버 데이터를 수신하고 있음을 보장하지 않습니다.
- int - 상태 코드: 0 = 알 수 없음/알 수 없음, 1 = 실행 중, 2 = 일시 중지. 이는 bool이 아닙니다. 1 또는 2와 명시적으로 비교하세요.
- 필수 ScriptIndex는 정수이며, 새로운 GetScriptsList에서 0부터 시작하는 인덱스입니다. 음수 또는 누락된 인덱스의 경우 설명된 빈/알 수 없는 결과가 반환됩니다. 항목의 serial, 절차 이름 또는 IDE에서 실행의 ID를 전달하지 마세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var paused = 0;
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            paused += 1;
        }
    }

    UO.Print(Convert.ToString(paused));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main 아래에는 전체 기능이 있습니다. 해당 매개변수와 결과는 호출하는 API 명령과 별도로 설명됩니다.
- IsScriptActive는 1 및 2를 true로, 0를 false로 변환합니다. GetScriptState 자체는 여전히 숫자 상태 코드를 반환합니다.
- int - 상태 코드: 0 = 알 수 없음/알 수 없음, 1 = 실행 중, 2 = 일시 중지. 이는 bool이 아닙니다. 1 또는 2와 명시적으로 비교하세요.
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
        if (Truth(Truth(IsScriptActive(0)) == true))
        {
            UO.Print("running or paused");
        }
        else
        {
            UO.Print("not active");
        }

        return null;
    }

    dynamic IsScriptActive(dynamic index)
    {
        var state = UO.GetScriptState(index);
        return Truth(state == 1) || Truth(state == 2);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
