[Українська](API-UO-DisconnectedTime) · [Русский](RU-API-UO-DisconnectedTime) · [English](EN-API-UO-DisconnectedTime) · [Deutsch](DE-API-UO-DisconnectedTime) · [Français](FR-API-UO-DisconnectedTime) · [Italiano](IT-API-UO-DisconnectedTime) · [Español](ES-API-UO-DisconnectedTime) · [繁體中文](ZH-TW-API-UO-DisconnectedTime) · [日本語](JA-API-UO-DisconnectedTime) · [한국어](KO-API-UO-DisconnectedTime)

# UO.DisconnectedTime

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.DisconnectedTime();
```

마지막으로 게임 연결이 끊어졌을 때의 달력 스탬프를 반환합니다. 중단을 진단하고 연결 완료 기간을 추정하는 데 필요하며 로그인 시도 횟수를 결정하는 데는 필요하지 않습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

double: 하루 중 분수 부분이 포함된 1899-12-30의 일수입니다. 휴식 후 - 클라이언트가 중단을 인지한 시간입니다. 첫 번째 중단 전은 세션 소유자가 생성된 시간입니다. 이는 오프라인 플래그가 아니며 밀리초도 아닙니다.

## 동작

- 논쟁이 없습니다. 기록은 동일한 세션 소유자의 스크립트에 공통됩니다. 늦은 시작, 일시 중지 및 닫기 IDE는 표시를 변경하지 않습니다. 새로운 세션 프로세스는 새로운 이야기를 시작합니다. 모든 연결에 대한 로그는 아닙니다.
- 월드에 캐릭터가 나타나지 않고 로그인 시도에 실패하면 로그인 성공으로 간주되지 않습니다. 오프라인 확인을 반복해도 종료 시간은 변경되지 않습니다. 현재 상태의 경우 0이 아닌 날짜 대신 UO.Connected()를 사용하세요.
- 시계는 컴퓨터의 로컬 시계에서 가져옵니다. 차이에 86400을 곱하면 달력 초가 됩니다. 시계/시간대를 변경하면 결과가 왜곡될 수 있습니다. 시간 초과의 경우 단조로운 Timer()를 사용합니다. 개별 호출은 원자적 스냅샷을 형성하지 않습니다. 동일한 표시는 고유한 ID 연결이 아닙니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.DisconnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. 완료된 연결 기간 추정 - 직접 스크립트

**매개변수와 실행 흐름:**

- CompletedConnectionSeconds()는 연결이 완료되지 않았거나 읽기 사이에 입력이 변경된 경우 초 또는 -1를 반환합니다. 86400 — 하루의 초. 마지막 입력/중단 쌍만 다시 계산됩니다. 이 기능은 모든 세션의 기록을 요약하지 않습니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

```csharp
var seconds = CompletedConnectionSeconds();
if (Truth(seconds >= 0))
{
    UO.AddToSystemJournal("Completed connection seconds: " + Convert.ToString(seconds));
}

dynamic CompletedConnectionSeconds()
{
    var login = UO.ConnectedTime();
    var loss = UO.DisconnectedTime();
    if (Truth(login == 0) || Truth(loss < login) || Truth(UO.Connected()))
    {
        return -1;
    }
    if (Truth(UO.ConnectedTime() != login))
    {
        return -1;
    }
    return (loss - login) * 86400.0;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 오프라인으로 잠시 기다린 후 로그인 요청 - 스크립트 기능

**매개변수와 실행 흐름:**

- 자동 일시 중지가 활성화되면 이 컨트롤러는 즉시 종료됩니다. 오프라인으로 작업하려면 미리 꺼야 합니다. UO.Wait(1000) 오프라인 이후 이전 구분 기호를 다시 확인합니다. Connect는 성공을 보장하지 않으며 자동 재연결 설정을 대체하지 않습니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
    {
        return null;
    }

    if (Truth(UO.Connected()))
    {
        return null;
    }

    var loss = UO.DisconnectedTime();
    await Delay(1000);
    if (!(Truth(UO.Connected())) && Truth(UO.DisconnectedTime() == loss))
    {
        UO.Connect();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 검사 사이의 중단을 확인하세요 - 스크립트 클래스

**매개변수와 실행 흐름:**

- previousLoss와 비교하면 이미 재진입이 발생한 후에도 중단이 발생함을 알 수 있습니다. 30초는 스크립트가 실행되는 동안 모니터링을 제한하고, WaitAsync(250)는 검사 사이에 스레드를 해제합니다. 여러 방해 요소를 하나의 알림으로 결합할 수 있습니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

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
        var previousLoss = UO.DisconnectedTime();
        var started = Environment.TickCount;
        while (Truth(Environment.TickCount - started < 30.0))
        {
            if (Truth(UO.DisconnectedTime() != previousLoss))
            {
                UO.AddToSystemJournal("A connection loss occurred; check the session");
                return null;
            }

            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.DisconnectedTime()` — `UO.DisconnectedTime()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f230bc603d709397).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](KO-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "disconnectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.DisconnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
