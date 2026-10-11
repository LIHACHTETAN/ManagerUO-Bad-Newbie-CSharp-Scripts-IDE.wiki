[Українська](API-UO-moveThroughNPC) · [Русский](RU-API-UO-moveThroughNPC) · [English](EN-API-UO-moveThroughNPC) · [Deutsch](DE-API-UO-moveThroughNPC) · [Français](FR-API-UO-moveThroughNPC) · [Italiano](IT-API-UO-moveThroughNPC) · [Español](ES-API-UO-moveThroughNPC) · [繁體中文](ZH-TW-API-UO-moveThroughNPC) · [日本語](JA-API-UO-moveThroughNPC) · [한국어](KO-API-UO-moveThroughNPC)

# UO.moveThroughNPC

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? arg0);
```

문자 통과 시도를 허용합니다.

## 매개변수

- `value` — 선택적인 새 값입니다. 정수 >=0, 음수는 0가 됩니다. 긍정적인 경우 시도가 허용됩니다. 명시적인 avoidMobiles는 단일 호출에 대한 역방향 제약 조건을 지정합니다.

## 반환값

int - 현재 저장된 값. 인수 없이는 읽기만 합니다. 인수를 사용하면 위의 규칙을 적용한 후 값을 반환합니다. 이것은 움직임의 결과가 아니라 설정입니다.

## 동작

- 설정은 런타임 상태에 저장되며 시작 시 해당 명령에 의해 사용됩니다. 변경 사항은 이미 빌드된 경로를 자동으로 덮어쓰지 않습니다.
- 정상적으로 완료되면 원래 값을 반환하는 것으로 표시됩니다. 충돌 후에는 다음 복구 라인이 실행되지 않습니다.
- 기본값은 1000입니다. 0 값은 로드된 캐릭터를 장애물로 저장합니다. >0 값은 통과 시도를 허용합니다. 이는 지구력 임계값이 아닙니다. 1 및 1000 값에는 동일한 체제가 포함됩니다. 서버 접근 금지 조치는 여전히 유효합니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으며 상태가 변경되지 않습니다.
- value는 이 설정의 숫자 값입니다.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

### 2. 명시적 값 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 값=0. 정수 >=0, 음수는 0가 됩니다. 긍정적인 경우 시도가 허용됩니다. 명시적인 avoidMobiles는 단일 호출에 대한 역방향 제약 조건을 지정합니다.
- 적용된 값은 목표의 성공적인 달성이 아닌 저장된 값을 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

### 3. 스크립트의 한 섹션에 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전은 초기 설정을 저장합니다. NewMoveXY는 3000ms로 제한됩니다.
- 마지막 명령은 일반 모션 복귀 후 설정을 복원합니다.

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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
