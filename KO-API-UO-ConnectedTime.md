[Українська](API-UO-ConnectedTime) · [Русский](RU-API-UO-ConnectedTime) · [English](EN-API-UO-ConnectedTime) · [Deutsch](DE-API-UO-ConnectedTime) · [Français](FR-API-UO-ConnectedTime) · [Italiano](IT-API-UO-ConnectedTime) · [Español](ES-API-UO-ConnectedTime) · [繁體中文](ZH-TW-API-UO-ConnectedTime) · [日本語](JA-API-UO-ConnectedTime) · [한국어](KO-API-UO-ConnectedTime)

# UO.ConnectedTime

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.ConnectedTime();
```

캐릭터가 마지막으로 월드에 성공적으로 진입한 달력 스탬프를 반환합니다. 동일한 작업을 계속하기 전에 대기하거나 일시 중지하는 동안 연결이 변경되었는지 이해하는 데 도움이 됩니다.

## 매개변수

매개변수가 없습니다.

## 반환값

double: 1899-12-30의 일수, 소수부 - 시간(OLE 자동화 날짜). 0는 해당 세션 소유자가 아직 세상에 들어오지 않았음을 의미합니다. 연결이 끊긴 후에도 마지막 입력 표시가 유지됩니다. 이것은 bool 또는 초 단위의 기간이 아닙니다.

## 동작

- 논쟁이 없습니다. 기록은 동일한 세션 소유자의 스크립트에 공통됩니다. 늦은 시작, 일시 중지 및 닫기 IDE는 표시를 변경하지 않습니다. 새로운 세션 프로세스는 새로운 이야기를 시작합니다. 모든 연결에 대한 로그는 아닙니다.
- 월드에 캐릭터가 나타나지 않고 로그인 시도에 실패하면 로그인 성공으로 간주되지 않습니다. 오프라인 확인을 반복해도 종료 시간은 변경되지 않습니다. 현재 상태의 경우 0이 아닌 날짜 대신 UO.Connected()를 사용하세요.
- 시계는 컴퓨터의 로컬 시계에서 가져옵니다. 차이에 86400을 곱하면 달력 초가 됩니다. 시계/시간대를 변경하면 결과가 왜곡될 수 있습니다. 시간 초과의 경우 단조로운 Timer()를 사용합니다. 개별 호출은 원자적 스냅샷을 형성하지 않습니다. 동일한 표시는 고유한 ID 연결이 아닙니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 첫 번째 입력 요청 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0는 이 특정 프로세스에 입력이 없는지 확인합니다. Connect 저장된 프로필을 사용하며 로그인만 요청합니다. 이 예에서는 이미 종료된 연결을 의도적으로 복원하지 않습니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 신규 로그인 후 예상 대상 재설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 30.0 — 몇 초 만에 예산 모니터링 Timer; 250 — 간격 UO.Wait(밀리초) 진입 표시를 변경한 후 CancelWaitTarget는 이전 지연 대상을 지웁니다. 새로운 입력이 없으면 이 작업 없이 루프가 종료됩니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 계속하기 전에 연결 테스트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SameConnection(로그인)은 bool을 반환합니다. 표시를 저장하고 500ms 동안 기다린 후 연결이 없거나 입력이 변경되면 계속을 금지합니다. 이는 재테스트이며 향후 서버 가용성을 보장하지 않습니다.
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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
