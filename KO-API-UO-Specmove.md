[Українська](API-UO-Specmove) · [Русский](RU-API-UO-Specmove) · [English](EN-API-UO-Specmove) · [Deutsch](DE-API-UO-Specmove) · [Français](FR-API-UO-Specmove) · [Italiano](IT-API-UO-Specmove) · [Español](ES-API-UO-Specmove) · [繁體中文](ZH-TW-API-UO-Specmove) · [日本語](JA-API-UO-Specmove) · [한국어](KO-API-UO-Specmove)

# UO.Specmove

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Specmove(object? arg0);
void UO.Specmove(object? arg0, object? arg1);
```

한 단계 요청을 브리지에 직접 보냅니다.

## 매개변수

- `direction` — int; 방향 및 7 daët 0..7 N,NE,E,SE,S,SW,W,NW.
- `running` - 선택적 숫자 플래그 int: 0/none - 걷기, 0이 아닌 - 달리기.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- ExecuteLegacyManualAlias 브리지를 호출합니다.Step(방향 & 7, 실행 != 0) 모든 결과 코드 0/2/3/4/5/7; void는 밖으로 돌아옵니다. 이것은 경로가 아닌 한 단계/회전입니다. Step~10000 ms 이내의 대기는 유지되지만 스크립트는 승인, 실패 또는 타임아웃 코드를 받지 못합니다.
- 분기가 UO.Step의 런타임 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor을 충족하지 않습니다. Bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.
- 게임 스트림의 QueueStep는 플레이어, 연결, 방향, 대기열, 템포 및 로컬 트래픽을 확인합니다. Player.Walk 이전에는 각 호출이 해당 시퀀스와 Walker의 확인/거부 세대를 별도로 기록합니다. 그런 다음 이 스냅샷과 함께 Result를 반환합니다. Step 및 보류 중 StepControlled 다음 요청의 공통 필드가 아닌 이 저장된 쌍만 확인합니다. 교체 플레이어/워커는 일반적인 거부로 대기를 종료합니다. 다른 일반 명령을 확인한다고 해서 이 단계가 확인되는 것은 아닙니다. 움직임이 없는 회전은 별도의 경우로 유지됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 한 단계 요청을 브리지에 직접 보냅니다.

```csharp
UO.Specmove(0);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 bridge.Step(direction&7,running!=0)을 호출한 다음 반환된 1/0를 삭제합니다. 이는 한 단계이지 좌표로 가는 경로가 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Specmove(2, 1);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 분기가 UO.Step의 런타임 조건 MoveCheckStamina/MoveExitOnDisconnect/MoveOpenDoor을 충족하지 않습니다. Bridge/Player.Walk 자체와 서버는 여전히 움직임을 확인합니다.

## 표준 주행 속도

최소 걸음 간격: 걷기 - 걷기 400 ms, 달리기 200 ms; 라이딩 - 걷기 200 ms, 달리기 100 ms.

이는 샤드에 대해 자동으로 정의된 설정이 아닌 표준 클라이언트 제한입니다. 서버 속도와 비행 모드는 별도로 계산됩니다. 스크립트 타이머는 이동 속도를 늦출 수 있지만 이러한 제한을 줄이지는 않습니다.

단계, 경로, Follow, 마우스/키 제어 및 지도는 캐릭터의 공유 대기열을 사용합니다. 서버가 경로를 바꾸거나 방향을 바꾸거나 위치를 조정해도 걸음 요청 후 남은 일시정지는 취소되지 않습니다. 지연 후에는 손실된 프레임을 보상할 빠른 버스트가 없습니다. 확인을 기다리는 동안 장애물, 의사소통 불량으로 인해 움직임이 느려질 수 있습니다.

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
        var before = UO.GetX();
        UO.Specmove(2, 0);
        UO.Wait(500);
        UO.Print(UO.GetX() - before);
        return null;
    }
}
```
