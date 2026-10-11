[Українська](API-UO-GetWorldTilesArray) · [Русский](RU-API-UO-GetWorldTilesArray) · [English](EN-API-UO-GetWorldTilesArray) · [Deutsch](DE-API-UO-GetWorldTilesArray) · [Français](FR-API-UO-GetWorldTilesArray) · [Italiano](IT-API-UO-GetWorldTilesArray) · [Español](ES-API-UO-GetWorldTilesArray) · [繁體中文](ZH-TW-API-UO-GetWorldTilesArray) · [日本語](JA-API-UO-GetWorldTilesArray) · [한국어](KO-API-UO-GetWorldTilesArray)

# UO.GetWorldTilesArray

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

선택한 지역에 확장된 지상 기록, 지상 기록, 로드된 월드 아이템을 읽습니다.

## 매개변수

- `minX` — 포함된 직사각형의 첫 번째 X 테두리입니다. 0…65535.
- `minY` — 포함된 직사각형의 첫 번째 Y 테두리입니다. 0…65535.
- `maxX` — 두 번째 포함된 경계 X; 두 개의 X 중 더 작은/큰 것이 자동으로 선택됩니다.
- `maxY` — 두 번째 포함된 경계 Y; 두 개의 Y 중 더 작은/큰 것이 자동으로 선택됩니다.
- `map` — 카드 번호. 이 인수가 선택한 양식에 없으면 현재 맵이 사용됩니다. 실제 클라이언트는 현재 로드된 지도에서만 타일을 읽습니다.

## 반환값

레코드 배열. 각 결과[i] 요소의 형식은 다음과 같습니다.

한 레코드의 11 필드 배열. 인덱스는 0로 시작합니다.

- `[0] kind` — string: "랜드", "정적" 또는 "object".
- `[1] serial` - int: serial 동적 아이템; 육상/정적의 경우 0입니다.
- `[2] graphic` - int: type 그래픽.
- `[3] x`, `[4] y` - int: 셀의 세계 좌표.
- `[5] z` - int: 월드의 베이스 높이.
- `[6] hue` - int: 색상, 지면 근처 0.
- `[7] flags` - int: 타일 데이터 플래그의 낮은 32 비트입니다.
- `[8] name` - string: 타일데이터의 이름입니다.
- `[9] layer` - int: 타일 데이터의 장비 레이어, 지상 근처 0; 정적 인덱스가 아닙니다.
- `[10] height` - int: 타일 데이터의 높이 graphic, 지면 근처 0; 좌표 Z가 아닙니다.

ArrayLength(결과) - 셀 수나 경로 단계 수가 아닌 레코드 수입니다. 결과가 비어 있을 수 있습니다. 하나의 x/y에는 Z가 다른 여러 항목이 있을 수 있습니다. "object" 항목에는 serial이 있습니다. "정적" 항목에는 사용 가능한 serial이 없습니다.

## 동작

- 데이터는 현재 로드된 지도를 참조합니다. 다른 카드나 연결할 수 없는 셀은 빈 배열이 됩니다. 직접 타일 쿼리는 지도 불일치를 추가로 보고할 수 있습니다. GetWorldCell 및 GetWorldTilesArray는 이러한 메시지 없이 즉시 빈 배열을 반환합니다.
- 배열 인덱스는 0로 시작합니다. 필드를 읽기 전에 ArrayLength를 확인하세요. Z은 세계 고도를 의미합니다. 레이어는 타일데이터의 장비 속성이고 인덱스는 셀 항목의 일련번호입니다.
- 정적 부분은 GetStaticTiles를 사용합니다. 현재 선택에는 다중/항목도 포함됩니다. 월드 아이템은 serial와 함께 "object"로 추가로 나타날 수 있습니다. 각 항목을 고유한 항목으로 취급하지 마십시오.
- GetWorldTilesArray는 1 000 000 셀의 영역을 제한합니다. 0…65535/지도 외부 0…255을 초과하거나 좌표를 지정하면 부분 배열이 아닌 명령 오류가 발생합니다. 빈번한 폴링을 위해서는 작은 영역을 선택하십시오.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 레코드 수 계산 및 나열 - 직접 스크립트

**매개변수와 실행 흐름:**

- GetWorldCell는 하나의 셀을 읽습니다. 이 예에서 GetWorldTilesArray는 테두리가 활성화된 정사각형 3×3를 읽습니다.
- 세포[i]는 중첩 배열입니다. 타일[0] - 카테고리, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. serial 항목이 있는 항목만 표시 - 스크립트 기능

**매개변수와 실행 흐름:**

- 영역은 컨테이너가 아닌 좌표로 선택됩니다.
- kind="object" 검사는 직렬 항목을 지상/고정 항목과 분리합니다. [1]에는 serial이 포함되어 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 문자 높이에서 레코드 선택 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Tile[5] 및 GetZ()는 동일한 표준 높이 단위로 비교됩니다.
- 동등 Z는 기반을 필터링하지만 전체 층의 개통성이나 우연의 일치를 의미하지는 않습니다.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
