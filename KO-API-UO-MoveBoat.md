[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

보트의 방향과 속도를 요청합니다.

## 매개변수

- `Direction` - int, 낮은 3 비트는 방향을 설정합니다. 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, 0..255로 제한되고 byte로 축소됩니다. 0—중지 요청. 셀/초 단위의 속도가 아닌 프로토콜 코드입니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(방향&7), 클램프(속도,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.
- 패스파인더를 통해 캐릭터를 이동하지 않고, 발걸음을 기다리지 않으며, 보트 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 보트의 방향과 속도를 요청합니다.

```csharp
UO.MoveBoat(0, 1);
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(방향&7), 클램프(속도,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 패스파인더를 통해 캐릭터를 이동하지 않고, 발걸음을 기다리지 않으며, 보트 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```
