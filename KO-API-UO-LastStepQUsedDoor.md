[Українська](API-UO-LastStepQUsedDoor) · [Русский](RU-API-UO-LastStepQUsedDoor) · [English](EN-API-UO-LastStepQUsedDoor) · [Deutsch](DE-API-UO-LastStepQUsedDoor) · [Français](FR-API-UO-LastStepQUsedDoor) · [Italiano](IT-API-UO-LastStepQUsedDoor) · [Español](ES-API-UO-LastStepQUsedDoor) · [繁體中文](ZH-TW-API-UO-LastStepQUsedDoor) · [日本語](JA-API-UO-LastStepQUsedDoor) · [한국어](KO-API-UO-LastStepQUsedDoor)

# UO.LastStepQUsedDoor

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

마지막 StepQ 명령의 도어 열기 시도 플래그를 읽거나 수동으로 변경합니다.

## 매개변수

- `value` — 선택적 정수. 정확히 이 숫자는 인수와 함께 저장됩니다. 인수가 없으면 읽기가 수행됩니다.

## 반환값

int — 저장된 표시. 일반적인 StepQ는 이를 0로 재설정하고 moveOpenDoor가 활성화되면 TryOpenDoorForStep의 결과를 기록합니다. 시도가 감지되면 1, 그렇지 않으면 0입니다. 수동 양식에서는 다른 번호를 허용합니다. 이것은 serial 문이나 열림 확인이 아닙니다.

## 동작

- 검사는 서버에서 도어 상태를 읽지 않습니다. 대체 호출 OpenDoor은 0 표시를 변경하지 않습니다.
- 접속/내구력으로 인해 StepQ가 조기에 실패할 경우 아직 재설정이 이루어지지 않아 이전 값이 그대로 유지될 수 있습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으면 저장된 숫자를 읽습니다.
- UseObject에 ID처럼 사용하지 마세요.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

### 2. 단계를 시도하기 전에 재설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- value=0 이전 표시를 지웁니다. 방향=2 — E; 실행=false.
- StepQ 결과와 도어마크는 다른 의미를 가지고 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

### 3. 저장 및 복원 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전 — 저장된 값.
- 수동 복구는 도어에 대해 어떤 작업도 수행하지 않습니다.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```
