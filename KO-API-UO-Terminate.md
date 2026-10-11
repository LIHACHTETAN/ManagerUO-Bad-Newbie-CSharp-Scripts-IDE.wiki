[Українська](API-UO-Terminate) · [Русский](RU-API-UO-Terminate) · [English](EN-API-UO-Terminate) · [Deutsch](DE-API-UO-Terminate) · [Français](FR-API-UO-Terminate) · [Italiano](IT-API-UO-Terminate) · [Español](ES-API-UO-Terminate) · [繁體中文](ZH-TW-API-UO-Terminate) · [日本語](JA-API-UO-Terminate) · [한국어](KO-API-UO-Terminate)

# UO.Terminate

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Terminate();
void UO.Terminate(object? arg0);
```

## 매개변수

- `subrutineName` - 선택적 문자열: 실행 중인 프로시저의 이름(예: Harvest) 또는 디렉터리의 정확한 키(예: Harvest.csx::Main)입니다. 사례는 중요하지 않습니다. "all"은 모두 중지를 의미하며 UO.TerminateAll()와 같습니다. 인수가 없는 것처럼 빈 문자열은 마지막으로 실행 중인 프로시저를 선택합니다. 알 수 없는 비어 있지 않은 이름은 아무것도 중지하지 않습니다.

## 반환값

void: 명령은 숫자를 반환하지 않으며 작업자 스레드가 종료될 때까지 기다리지 않습니다. 그녀는 즉시 취소를 요청합니다. 다음 취소 확인 시 실행이 중지됩니다. 일시정지, 중단점 및 내장된 대기가 중단됩니다. 취소 전에 이미 전달된 서버 작업은 롤백되지 않습니다.

## 동작

- UO.Terminate()는 이름, 편집기 줄, 마지막 작업 시간 또는 표시 순서가 아닌 실행 순서로 프로시저를 선택합니다. 일시 중지된 프로시저도 실행 중인 것으로 간주됩니다.
- 이 런에 속한 로컬 목표가 지워지고 나머지 자동 경로가 취소됩니다. 모션 취소는 게임 스레드에서 수행됩니다. 경로가 이미 다른 실행이나 사용자로 대체된 경우 이전 소유자는 경로를 중지하지 않습니다. 서버로 전송된 단계는 회수되지 않습니다.
- 한 번의 동시 실행에 대한 설정이 활성화되면 명령을 계속 사용할 수 있습니다. 취소된 프로시저는 작업자 스레드가 지워진 후에만 공간을 확보합니다. 그 전에는 새로운 출시를 건너뜁니다.
- 이름으로 중지하면 해당 보류 중인 시작도 취소됩니다. 완료된 절차는 변경되지 않습니다. 클라이언트는 상태에 적합한 실행이 없다고 보고합니다. 취소를 지원하지 않는 타사 기본 플러그인에 대한 중단된 호출은 스레드를 강제로 종료해도 안전하게 중단될 수 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 이름으로 수집을 중지하고 다른 절차는 그대로 유지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 단일 매개변수 subrutineName는 Harvest 문자열인 procedureName 값을 받습니다.
- Harvest라는 이름으로 동시에 실행되는 모든 프로시저는 다른 파일을 포함하여 취소를 받습니다. Heal과 같은 다른 이름의 프로시저가 계속 실행됩니다.
- Print는 모든 스레드의 완료를 확인하는 것이 아니라 취소 요청이 전송되었음을 나타냅니다. 이 유틸리티 메소드는 실행 가능해야 합니다. 병렬 프로시저 금지가 활성화되면 명령 매크로에서 동일한 UO.Terminate("Harvest")를 직접 사용하십시오.

```csharp
var procedureName = "Harvest";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for Harvest");
```

### 2. 특정 파일에서만 Main 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- subrutineName 매개변수는 전체 키 Harvest.csx::Main(자동 로드와 관련된 파일 이름, 두 개의 콜론 및 프로시저 이름)을 받습니다.
- 예제 키를 프로시저의 정확한 키로 바꾸십시오. 동일한 이름의 두 번째 광고의 경우 디렉터리에 접미사 #2가 포함될 수 있습니다.
- 이 키는 heal.csx::Main과 일치하지 않습니다. 다른 파일은 계속 실행 중입니다. 키를 찾을 수 없으면 무작위 절차가 선택되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

### 3. Exec를 통한 호환 가능한 콘솔 형식 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Exec는 하나의 문자열 명령 매개변수를 받습니다. 줄 내에서 종료는 명령이고 Harvest는 프로시저 이름이 포함된 유일한 인수입니다.
- UO.Terminate("Harvest")와 동일한 중지 요청입니다. 게임 채팅에서 표준 접두사는 ​​,terminate Harvest입니다.
- ::; 없이 프로시저 이름 대신 파일 이름을 추가하지 마십시오. 분리 기호. 정확한 선택을 위해 이전 예의 형식을 사용합니다.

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
        var command = "terminate Harvest";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

### 4. 상태가 낮을 때 마지막 실행 중지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 양식은 일시 중지된 스크립트를 포함하여 마지막으로 실행 중인 스크립트를 선택합니다. 이는 건강 문제에 대한 의무적 대응이 아닌 예시적인 정책입니다. 취소 요청 전에 메시지가 표시됩니다.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```
