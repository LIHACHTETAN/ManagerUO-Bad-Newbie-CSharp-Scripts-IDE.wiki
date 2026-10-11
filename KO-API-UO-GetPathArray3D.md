[Українська](API-UO-GetPathArray3D) · [Русский](RU-API-UO-GetPathArray3D) · [English](EN-API-UO-GetPathArray3D) · [Deutsch](DE-API-UO-GetPathArray3D) · [Français](FR-API-UO-GetPathArray3D) · [Italiano](IT-API-UO-GetPathArray3D) · [Español](ES-API-UO-GetPathArray3D) · [繁體中文](ZH-TW-API-UO-GetPathArray3D) · [日本語](JA-API-UO-GetPathArray3D) · [한국어](KO-API-UO-GetPathArray3D)

# UO.GetPathArray3D

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

높이 제어 및 추가 필터를 사용하여 세계의 두 지점 사이의 전체 경로 배열을 계산합니다.

## 매개변수

- `startX` — 초기 세계 X, 0..65535.
- `startY` — 초기 세계 Y, 0..65535.
- `startZ` — 초기 높이 -128..127.
- `finishX` — 대상 세계 X, 0..65535.
- `finishY` — 대상 세계 Y, 0..65535.
- `finishZ` — 타겟 높이 -128..127.
- `map` — 현재 로드된 카드의 번호(예: UO.WorldNum()). 다른 맵은 일치하는 X/Y/Z를 포함하는 빈 배열을 제공합니다.
- `accuracyXY` — 셀의 X 및 Y에 대한 공차: 두 편차가 모두 그 안에 맞아야 합니다. 값은 0..20 범위로 제한됩니다. 0에는 정확한 X/Y가 필요합니다.
- `accuracyZ` — 높이 공차: 절대(실제 Z - 필수 Z), 0..255로 제한됩니다. 0에는 정확한 고도가 필요합니다. 255는 사실상 Z 제한을 비활성화합니다.
- `run` - 호환 가능한 실행 플래그가 필요합니다. 요청은 아무것도 이동하지 않습니다. 이 형식에서는 최적화가 항상 true이므로 실행해도 셀 순서나 단계 수는 변경되지 않습니다.
- `maxSteps` — 시작점 없이 경로 가장자리 수에 대한 선택적 제한입니다. 0/음수/결석은 일반 한계 4096를 사용합니다. 여기서는 NewMoveXY에서 관찰된 변화와 달리 세포를 고려합니다.
- `maxDistance` — 대상까지의 초기 거리 max(abs(dx),abs(dy))에 대한 선택적 제한입니다. 0/absence는 이를 비활성화합니다. 이는 탐색 중에 허용되는 편차가 아니며 발견된 경로의 길이도 아닙니다.
- `avoidMobiles` - true는 호출 시작 시 스냅샷을 통해 self를 제외한 X/Y 로드된 문자를 제외합니다. 이 필터의 높이는 고려되지 않습니다. 기본값은 false입니다. 일반 클라이언트 통관 확인은 계속 적용됩니다.
- `avoidStatics` - true는 이동 가능하거나 다른 높이에 있는 정적 항목이 있는 셀을 제외합니다. 기본값은 false입니다. 이것은 통과할 수 없는 벽을 금지하는 것이 아니라 엄격한 필터입니다.
- `allowDoors` - true는 닫힌 문이 정상적인 검사에 실패하더라도 발견된 문 타일을 통한 임시 경로를 허용합니다. 기본값은 false입니다. 문이 열리지 않습니다. 실행 중에 접근, Z, 투자율을 다시 확인해야 합니다.
- `allowDiagonal` - true/absent는 각도 확인을 통해 8개 방향을 허용합니다. false - 앞으로 4방향만 가능합니다.

## 반환값

레코드 배열 `[x,y,z]`, 각 필드는 int입니다. 외부 배열의 `[0]`이 시작점입니다. 마지막 항목은 지정된 목표 허용오차 내에 있습니다. 단계 수는 비어 있지 않은 배열의 경우에만 ArrayLength(경로)-1입니다. 빈 배열 `[]`는 유효한 전체 경로를 얻지 못했음을 의미합니다(도달할 수 없는 대상/지도, 제한 사항 또는 검색 제한). 시작점이 이미 적합한 경우 하나의 레코드가 반환되고 단계 수는 0입니다. 부분 경로는 반환되지 않습니다.

## 동작

- 팀은 경로만 계산합니다. 움직이거나 문을 열지 않습니다. 실행하려면 NewMoveXY/MoveXYZ를 사용하고 자체 결과를 확인하세요.
- 검색은 인접한 이동을 동일한 비용으로 고려하여 장애물을 피합니다. 상수 맵에서는 단계 수가 가장 적은 경로를 찾습니다. 고객의 대각선 높이와 한계를 포함하여 각 갈비뼈의 실제 개방성을 확인합니다.
- 최대 4096 노드가 열려야 하며 최대 4096 단계가 열려야 합니다. 길고 복잡한 경로가 있더라도 작업 제한으로 인해 빈 배열이 생성될 수 있습니다. 긴 경로를 여러 섹션으로 나눕니다.
- 클라이언트에서 계산은 노드 간 약 1 ms의 예산 확인을 통해 최대 32 노드 부분으로 나뉩니다. 취소는 서빙 사이에 확인됩니다. 카드 읽기는 게임 스레드에 남아 있습니다. 고정된 개별 디스크 읽기 시간을 약속하는 것은 아닙니다.
- 확인 후 지도가 변경될 수 있습니다. 캐릭터가 움직이고, 문이 닫히고, 서버가 상황을 수정합니다. 결과 배열은 서버 확인이 아닌 사용 가능한 로컬 데이터에 대한 계획입니다.
- SetBadLocation는 셀을 제외하고, SetBadObject는 로드된 적합한 월드 객체 주변 영역을 제외합니다. 요청 시 런타임 목록의 스냅샷이 사용됩니다. 다른 출시의 금지 사항은 상속되지 않습니다. 시작 셀은 대기 상태인지 확인되지 않습니다. 호출 코드에 의해 지정됩니다. 벽 내부의 임의의 Z를 유효한 시작 위치로 사용할 수 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 정확한 공차를 갖는 동일한 높이의 경로 - 직접 스크립트

**매개변수와 실행 흐름:**

- 처음 세 값은 원본 X/Y/Z입니다. 다음 세 가지가 목적입니다.
- map=WorldNum(), accuracyXY=0, accuracyZ=0에는 정확한 위치가 필요합니다. run=false는 걷기를 실행하지 않습니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 필터가 있는 모든 매개변수는 스크립트 기능입니다.

**매개변수와 실행 흐름:**

- 타겟 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true는 호환성 플래그로 유지됩니다.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. 배열이 비어 있을 수 있습니다.
- 문 정리는 계획상의 가정입니다. 개방 및 통과에 대한 보장은 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. 마지막 도달 지점 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- accuracyXY=2/accuracyZ=5 가장 가까운 적합한 지점을 결정합니다. maxSteps=100.
- last는 캐릭터의 현재 위치가 아니라 계획의 마지막 항목입니다. 팀은 그를 움직이지 않는다.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
