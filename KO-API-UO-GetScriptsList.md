[Українська](API-UO-GetScriptsList) · [Русский](RU-API-UO-GetScriptsList) · [English](EN-API-UO-GetScriptsList) · [Deutsch](DE-API-UO-GetScriptsList) · [Français](FR-API-UO-GetScriptsList) · [Italiano](IT-API-UO-GetScriptsList) · [Español](ES-API-UO-GetScriptsList) · [繁體中文](ZH-TW-API-UO-GetScriptsList) · [日本語](JA-API-UO-GetScriptsList) · [한국어](KO-API-UO-GetScriptsList)

# UO.GetScriptsList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetScriptsList();
```

현재 숫자 스크립트 인덱스를 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int 배열: 인덱스 0..N-1 또는 빈 배열. 요소는 이름이나 텍스트 항목이 아닌 숫자입니다.

## 동작

- 실행 중 및 일시 중지된 실행이 고려됩니다. 완료 후 취소요청을 받은 경우는 제외됩니다. 실행 중인 스크립트는 일반적으로 자체를 고려합니다. 단순히 IDE 탭을 로드하는 것은 실행으로 간주되지 않습니다.
- 인덱스는 시작 순서의 현재 위치입니다. 시작/중지 스크립트는 위치를 이동할 수 있습니다. 서로 다른 호출은 공통 원자 스냅샷을 형성하지 않습니다. 다음 제어 명령 전에 목록을 다시 읽으십시오.
- GetScriptsList는 지수, GetScriptsCount 수량, GetScriptState 3가지 상태 코드를 제공합니다. 하나를 다른 것으로 대체하거나 0이 아닌 결과를 true 값으로 처리하지 마십시오.
- 논쟁이 없습니다. 각 숫자를 이름, 경로 또는 상태의 해당 getter에 전달합니다. 결과 배열은 별도의 스냅샷입니다. 이를 변경해도 스크립트는 제어되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 첫 번째 호출 및 결과 - 직접 스크립트

**매개변수와 실행 흐름:**

- 주어진 C# 스크립트를 실행하세요. 전달된 숫자 0는 인덱스를 나타냅니다. 빈 괄호는 인수가 없음을 의미합니다. Print 텍스트는 예시 메시지일 뿐입니다.
- 논쟁이 없습니다. 각 숫자를 이름, 경로 또는 상태의 해당 getter에 전달합니다. 결과 배열은 별도의 스냅샷입니다. 이를 변경해도 스크립트는 제어되지 않습니다.
- int 배열: 인덱스 0..N-1 또는 빈 배열. 요소는 이름이나 텍스트 항목이 아닌 숫자입니다.

```csharp
var indices = UO.GetScriptsList();
foreach (var index in indices)
{
    UO.Print(Convert.ToString(index) + ": " + UO.GetScriptName(index));
}
```

### 2. 루프 또는 조건에서 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이는 명령 공유의 구체적인 예입니다. 배열 인덱싱은 0부터 시작됩니다. 취급하기 전에 길이를 확인하십시오. UO.Wait(250)가 사용되는 경우 250 밀리초를 기다립니다.
- 논쟁이 없습니다. 각 숫자를 이름, 경로 또는 상태의 해당 getter에 전달합니다. 결과 배열은 별도의 스냅샷입니다. 이를 변경해도 스크립트는 제어되지 않습니다.
- int 배열: 인덱스 0..N-1 또는 빈 배열. 요소는 이름이나 텍스트 항목이 아닌 숫자입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var indices = UO.GetScriptsList();
    if (Truth(ArrayLength(indices) > 0))
    {
        var firstIndex = indices[0];
        UO.Print(UO.GetScriptPath(firstIndex));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main 아래에는 전체 기능이 있습니다. 해당 매개변수와 결과는 호출하는 API 명령과 별도로 설명됩니다.
- FindNamedScript는 현재 인덱스를 반복하고 표시 이름 또는 -1와 정확히 일치하는 첫 번째 항목을 반환합니다. 이름은 반복될 수 있으며 색인은 나중에 이동할 수 있습니다.
- int 배열: 인덱스 0..N-1 또는 빈 배열. 요소는 이름이나 텍스트 항목이 아닌 숫자입니다.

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
        var index = FindNamedScript("Mining");
        if (Truth(index >= 0))
        {
            UO.Print(Convert.ToString(index));
        }
        else
        {
            UO.Print("Name not found");
        }

        return null;
    }

    dynamic FindNamedScript(dynamic wanted)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(UO.GetScriptName(index) == wanted))
            {
                return index;
            }
        }

        return -1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
