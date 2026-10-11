[Українська](API-UO-CheckLOS) · [Русский](RU-API-UO-CheckLOS) · [English](EN-API-UO-CheckLOS) · [Deutsch](DE-API-UO-CheckLOS) · [Français](FR-API-UO-CheckLOS) · [Italiano](IT-API-UO-CheckLOS) · [Español](ES-API-UO-CheckLOS) · [繁體中文](ZH-TW-API-UO-CheckLOS) · [日本語](JA-API-UO-CheckLOS) · [한국어](KO-API-UO-CheckLOS)

# UO.CheckLOS

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.CheckLOS(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

CheckPortableLineOfSight를 통해 두 지도 지점 사이의 선의 로컬 통과 가능성을 확인합니다.

## 매개변수

- `Xfrom` — 소스 X: 0..65535.
- `Yfrom` — 소스 Y: 0..65535.
- `Zfrom` — 초기 Z, int.
- `Xto` - 끝 X: 0..65535.
- `Yto` - 끝 Y: 0..65535.
- `Zto` — 최종 Z, int.
- `WorldNum` - 0..255. 0이 아닌 길이의 빔은 현재 로드된 _world.Map/World.Map만 읽습니다. CheckWorldStep을 통해 WorldNum == _world.MapIndex 및 라이브 Player.Pathfinder가 필요합니다. 다른 패싯은 로드되거나 요청되지 않습니다. 지도/캐릭터/패스파인더가 없거나 해당 단계를 사용할 수 없습니다. - 0. 동일한 X/Y을 제외하면 전체 세포 주기를 건너뜁니다. 0..65535의 X/Y, 0..255의 WorldNum 및 abs(Zfrom-Zto)<=20는 로드된 카드가 없거나 다른 카드 번호를 사용해도 1를 반환합니다. 이는 기하학이나 도달 가능성에 대한 증거가 아닙니다. 결과는 LOS 서버 솔루션이 아닌 로컬입니다.

## 반환값

int 1 - 로컬 광선이 X/Y에 도달했으며 최종 높이는 Zto와 20 이상 차이가 나지 않습니다. 0—좌표, 장애물 또는 확인 제한이 잘못되었습니다.

## 동작

- 빔은 Bresenham 알고리즘을 사용하여 최대 4096 단계로 이동합니다. 각 셀에서 BadLocations, CheckWorldStep 및 반환된 높이가 고려됩니다.
- LosOptions != 0 추가로 CheckLosCell 을 사용하는 경우; 비트 0x100는 대각선의 양쪽 사각형을 확인합니다. 로컬 지오메트리 검사는 서버별 LOS 규칙을 확인하지 않으며 아무것도 이동하지 않습니다.
- 사소한 byte(값 & 0xFF)은 알고리즘 1..4을 선택합니다. CheckLosCell의 부 byte의 다른 값은 3 알고리즘을 사용합니다. 알고리즘 1/2는 벽 및 통행 불가능을 차단하고, 3는 추가로 NoShoot, 4는 0x200에서만 NoShoot를 활성화하고 0x400에서만 창 장애물을 허용합니다. 비트 0x100는 선택한 알고리즘에 대해 각 대각선 빔 단계의 양쪽 측면 셀을 추가로 확인합니다. value=0는 추가 CheckLosCell/대각선 검사를 비활성화하지만 BadLocations 및 CheckWorldStep는 그대로 유지됩니다. 예를 들어 4+0x100+0x200+0x400는 세 개의 플래그로 사용자 정의를 선택합니다. setter는 정규화된 알고리즘이 아닌 원본 int을 유지합니다.
- 0이 아닌 길이의 빔은 현재 로드된 _world.Map/World.Map만 읽습니다. CheckWorldStep를 통해 WorldNum == _world.MapIndex 및 라이브 Player.Pathfinder가 필요합니다. 다른 패싯은 로드되거나 요청되지 않습니다. 지도/캐릭터/패스파인더가 없거나 해당 단계를 사용할 수 없습니다. - 0. 동일한 X/Y를 제외하면 전체 세포 주기를 건너뜁니다. 0..65535의 X/Y, 0..255의 WorldNum 및 abs(Zfrom-Zto)<=20는 로드된 카드가 없거나 다른 카드 번호를 사용해도 1를 반환합니다. 이는 기하학이나 도달 가능성에 대한 증거가 아닙니다. 결과는 LOS 서버 솔루션이 아닌 로컬입니다.
- CheckLosCell는 한 셀의 로드된 Land/Static/Multi/Item을 우회합니다. ABS(rayZ-land.Z)<=20에 있는 통과할 수 없는 토지 블록. 정적/다중/항목 플래그는 범위 타일에서만 유효합니다.Z-2 .. 타일.Z+max(1,Height)+2; 허용되는 사용자 정의 창은 Wall/Impassable/NoShoot가 선택될 때까지 건너뜁니다. 빔 X/Y는 Bresenham을 사용하며 최대 4096 단계입니다. Z는 표면 CheckWorldStep에서 가져오며 Zto에 보간되지 않고 최종 높이 공차는 20입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 현재 셀의 줄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 허용 가능한 X/Y/맵 내에서 동일한 지점이 통과합니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

### 2. 인접한 셀 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이웃 셀의 높이와 투자율은 로컬 맵에서 읽혀집니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

### 3. 잘못된 좌표 — 스크립트 클래스

**매개변수와 실행 흐름:**

- 부정 X은 맵을 통과하지 않고 0의 결과로 거부됩니다.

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```
