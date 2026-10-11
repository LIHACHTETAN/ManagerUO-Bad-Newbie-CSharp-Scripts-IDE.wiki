[Українська](API-UO-GetLandscapeTile) · [Русский](RU-API-UO-GetLandscapeTile) · [English](EN-API-UO-GetLandscapeTile) · [Deutsch](DE-API-UO-GetLandscapeTile) · [Français](FR-API-UO-GetLandscapeTile) · [Italiano](IT-API-UO-GetLandscapeTile) · [Español](ES-API-UO-GetLandscapeTile) · [繁體中文](ZH-TW-API-UO-GetLandscapeTile) · [日本語](JA-API-UO-GetLandscapeTile) · [한국어](KO-API-UO-GetLandscapeTile)

# UO.GetLandscapeTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetLandscapeTile(object? arg0, object? arg1, object? arg2);
```

현재 카드의 한 셀의 토지를 읽습니다.

## 매개변수

- `x` — 현재 로드된 지도의 X 셀. 검프 내부 위치가 아닌 세계 좌표입니다.
- `y` — 현재 로드된 지도의 Y 셀. 검프 내부 위치가 아닌 세계 좌표입니다.
- `map` — 카드 번호. 이 인수가 선택한 양식에 없으면 현재 맵이 사용됩니다. 실제 클라이언트는 현재 로드된 지도에서만 타일을 읽습니다.

## 반환값

3개의 배열 int: `[0] graphic` - type 토지; `[1] z` — 지구의 세계 고도; `[2] flags` — 타일 데이터 플래그의 낮은 32 비트. 카드/타일을 사용할 수 없거나 토지가 없으면 빈 배열 `[]`이 반환됩니다. 이것은 세 개의 타일 목록이 아닌 단순한 기록입니다.

## 동작

- 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.
- 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 ArrayLength를 확인하세요. Z은 세계 고도를 의미합니다. 레이어는 타일데이터의 장비 속성이고 인덱스는 셀 항목의 일련번호입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터 아래의 땅을 보여주세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y는 캐릭터의 위치에서 가져옵니다. map=WorldNum() 현재 지도를 선택합니다.
- 인덱싱하기 전에 세 개의 필드가 있는지 확인합니다. 토지[0] - graphic, 토지[1] - Z.

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 인접한 셀의 높이 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- x+1는 이웃 셀이고, y와 지도는 보존됩니다.
- deltaZ 토지와 캐릭터를 비교합니다. 이것은 통과성 테스트가 아닙니다. 브리지와 정적 장치는 별도로 계산됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 발견한 땅의 이름 읽기 - 시나리오 수업

**매개변수와 실행 흐름:**

- group=0 토지를 선택합니다. 땅[0] — graphic.
- GetTileName는 텍스트를 반환하고 GetLandscapeTile는 배열을 반환합니다.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
