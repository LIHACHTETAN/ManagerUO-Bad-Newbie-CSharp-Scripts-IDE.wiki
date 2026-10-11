[Українська](API-UO-GetMapCell) · [Русский](RU-API-UO-GetMapCell) · [English](EN-API-UO-GetMapCell) · [Deutsch](DE-API-UO-GetMapCell) · [Français](FR-API-UO-GetMapCell) · [Italiano](IT-API-UO-GetMapCell) · [Español](ES-API-UO-GetMapCell) · [繁體中文](ZH-TW-API-UO-GetMapCell) · [日本語](JA-API-UO-GetMapCell) · [한국어](KO-API-UO-GetMapCell)

# UO.GetMapCell

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetMapCell(object? arg0, object? arg1, object? arg2);
```

하나의 지도 사각형에서 graphic, 높이 및 토지 플래그를 읽습니다.

## 매개변수

- `X` — 검프의 위치가 아닌 현재 지도 셀의 세계 좌표 X입니다.
- `Y` — 현재 지도 셀의 월드 Y 좌표입니다.
- `WorldNum` — 카드/패싯 번호; UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.

## 반환값

3개의 int 배열: [0] graphic/type 토지, [1] 세계 Z 기지 토지, [2] 보조 32 타일데이터 플래그 비트. 액세스할 수 없는 셀이나 다른 카드로 인해 빈 배열이 생성됩니다. 이는 serial, bool 또는 Pascal 레코드가 아닙니다. .Tile/.Z 필드를 사용하지 마세요. 필드 수는 ArrayLength(cell)을 호출하세요.

## 동작

- 이 명령은 로컬 지도를 읽고 이동이나 대상을 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터의 밑바닥을 읽어보세요 - 직접 대본

**매개변수와 실행 흐름:**

- X/Y는 self에서 가져오고, WorldNum는 현재 카드입니다. cell은 한 호출의 모든 필드를 저장합니다.
- 인덱스는 0로 시작합니다. cell[1]은 성공적인 검색을 나타내는 것이 아니라 높이입니다. 인덱싱하기 전에 빈 배열을 확인합니다.

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 인접한 두 셀 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 두 번째 호출은 모두 동일한 카드를 사용하여 동쪽의 사각형을 읽습니다.
- 지면 높이의 차이는 통행 가능성을 증명하지 않습니다. 벽, 정체 장치 및 기타 물체를 별도로 확인합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 지구의 바닥과 평균 표면 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetMapCell는 Land를 읽습니다.Z; GetSurfaceZ은 Land.AverageZ를 읽습니다.
- 두 값 모두 높이입니다. 경사진 곳에서는 다양할 수 있습니다. 이것은 집 바닥의 높이가 아닙니다.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
