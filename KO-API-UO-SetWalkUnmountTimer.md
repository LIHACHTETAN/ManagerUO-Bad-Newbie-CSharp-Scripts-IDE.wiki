[Українська](API-UO-SetWalkUnmountTimer) · [Русский](RU-API-UO-SetWalkUnmountTimer) · [English](EN-API-UO-SetWalkUnmountTimer) · [Deutsch](DE-API-UO-SetWalkUnmountTimer) · [Français](FR-API-UO-SetWalkUnmountTimer) · [Italiano](IT-API-UO-SetWalkUnmountTimer) · [Español](ES-API-UO-SetWalkUnmountTimer) · [繁體中文](ZH-TW-API-UO-SetWalkUnmountTimer) · [日本語](JA-API-UO-SetWalkUnmountTimer) · [한국어](KO-API-UO-SetWalkUnmountTimer)

# UO.SetWalkUnmountTimer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetWalkUnmountTimer(object? arg0);
```

걷는 단계 간격을 설정합니다. 의도적으로 속도를 줄이거나 표준 속도로 돌아갈 때 사용합니다. 이 명령을 사용하면 표준 템포 이상으로 이동 속도를 높일 수 없습니다.

## 매개변수

- `Value` — 필수 정수 밀리초입니다. 범위 400..2000; 0 및 음수 값을 포함한 작은 값은 400로 올라가고, 큰 값은 2000로 감소합니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 적용된 간격을 읽으려면 UO.GetWalkUnmountTimer()를 사용하세요. 이는 서버에서 단계를 확인하는 것이 아닙니다.

## 동작

- 설정은 걷기 모드에 적용됩니다. 표준 및 최소 허용 값은 400 ms입니다. 상한은 2000ms입니다. 다른 세 가지 모드에는 별도의 설정이 있습니다.
- 이는 핑, FPS, 경로 찾기 시간 초과 또는 측정된 서버 단계 지속 시간이 아닌 캐릭터의 로컬 이동 간격입니다. 숫자를 늘리면 움직임이 느려집니다. 표준 간격 아래로 줄이면 패킷 전송 속도가 빨라지지 않습니다.
- 팀 자체는 움직이지 않고, 탈것을 장착하지 않으며, 걷기/달리기 모드를 변경하지 않습니다. 운전 중에 모드가 선택됩니다. 서버에서 지정한 속도 모드와 비행도 클라이언트에서 고려됩니다.
- 설정은 이 클라이언트의 이동에 대한 일반적인 것입니다. 수동 제어, 지도 경로 및 기타 스크립트에서 사용할 수 있습니다. 일시적으로 변경하여 이전 값을 유지하고 작업 후 복원합니다. 여러 절차에서 동시에 하나의 모드를 변경하지 마십시오.
- 회전 및 이탈 단계는 일반적인 동작과 다릅니다. 서버 확인, 통신 지연 및 장애로 인해 실제 시간이 늘어날 수 있습니다. 클라이언트는 누락된 프레임을 따라잡기 위해 일련의 가속화된 단계를 보내지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 표준 템포 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=400 — 밀리초. 호출은 후속 이동을 설정하지만 경로를 시작하지는 않습니다.

```csharp
UO.SetWalkUnmountTimer(400);
```

### 2. 하나의 모션 요청을 일시적으로 느리게 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=500은 표준 간격에 100ms를 추가합니다. 변경 사항은 걷기에만 적용됩니다. 예를 들어 자유 방향을 선택합니다.
- UO.Step은 Direction=2 및 Running=false을 얻습니다. 코드 7는 회전만을 의미할 수 있습니다. 다른 코드는 true/false가 아닙니다. `finally` 정상 종료 또는 오류 처리 시 이전 설정을 복원합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 너무 낮은 값에 대한 보호 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 적용된 값=1 이후는 400과 같습니다. 이 예에서는 문자를 이동하지 않고 원래 간격을 복원합니다.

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```
