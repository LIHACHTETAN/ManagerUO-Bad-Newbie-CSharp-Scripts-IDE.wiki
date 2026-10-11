[Українська](API-UO-StopScript) · [Русский](RU-API-UO-StopScript) · [English](EN-API-UO-StopScript) · [Deutsch](DE-API-UO-StopScript) · [Français](FR-API-UO-StopScript) · [Italiano](IT-API-UO-StopScript) · [Español](ES-API-UO-StopScript) · [繁體中文](ZH-TW-API-UO-StopScript) · [日本語](JA-API-UO-StopScript) · [한국어](KO-API-UO-StopScript)

# UO.StopScript

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.StopScript(object? arg0);
```

일시 중지된 실행을 포함하여 하나의 활성 실행 취소를 요청합니다. 나중에 계속하기보다는 이 실행을 완료해야 할 때 사용합니다.

## 매개변수

- `ScriptIndex` - 필수 ScriptIndex - 현재 실행 인덱스: 0는 첫 번째를 의미하고 그 다음은 1, 2... GetScriptsList를 통해 가져옵니다. 파일 이름인 serial도 아니고 StartScript의 결과도 아닙니다. 음수/누락 색인은 아무 것도 변경하지 않습니다.

## 반환값

void - 반환 값이 없습니다. 호출을 true/1와 비교하지 마세요. GetScriptState를 별도로 읽어서 상태를 확인하세요. 이러한 판독 결과는 0(시작 없음), 1(실행 중), 2(일시 중지)입니다.

## 동작

- 현재 세션 실행에서만 작동합니다. 실행되지 않은 열린 탭은 활성 실행이 아닙니다. 중지해도 원본 파일이 삭제되거나 서버 연결이 끊어지지는 않습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.
- 취소는 협력적입니다. 일시 중지를 기다렸다가 엔진에서 확인합니다. 이미 서버로 전송된 작업은 취소되지 않습니다. 취소된 실행은 활성 목록에서 즉시 제거되지만 리소스 릴리스는 계속될 수 있습니다. 이전 인덱스에 대해 완료를 확인하지 마십시오. 이미 그 아래에 다른 실행이 있을 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 하나의 프로시저 중지 - 직접 스크립트

**매개변수와 실행 흐름:**

- MineOre — 실행 이름. -1는 StopScript로 이전되지 않습니다. 중지 후에는 저장된 인덱스가 더 이상 사용되지 않습니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.StopScript(index);
}

dynamic FindNamedRun(dynamic wanted)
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
```

### 2. 일시 중지된 시작 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- 코드 2는 일시 중지된 실행을 선택합니다. StopScript 일시중지를 해제하지 않고 종료합니다. 다른 작업은 계속됩니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            UO.StopScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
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
```

### 3. 특정 파일에서 실행 중지 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 절대 경로는 파일의 첫 번째 활성 실행을 선택합니다. 이는 파일을 삭제하거나 해당 파일에서 모든 절차를 중지하는 것이 아닙니다.
- 인덱스는 동적입니다. 다른 실행이 완료된 후 위치가 이동할 수 있습니다. 다중 API 호출은 원자적 작업이 아닙니다. 예제는 목록에 대한 병렬 변경이 없도록 설계되었습니다. 작업 전에 원하는 실행을 다시 찾고 UO.Wait를 통해 인덱스를 저장하지 마십시오.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.StopScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```
