[Українська](API-UO-GetStaticTilesArrayEx) · [Русский](RU-API-UO-GetStaticTilesArrayEx) · [English](EN-API-UO-GetStaticTilesArrayEx) · [Deutsch](DE-API-UO-GetStaticTilesArrayEx) · [Français](FR-API-UO-GetStaticTilesArrayEx) · [Italiano](IT-API-UO-GetStaticTilesArrayEx) · [Español](ES-API-UO-GetStaticTilesArrayEx) · [繁體中文](ZH-TW-API-UO-GetStaticTilesArrayEx) · [日本語](JA-API-UO-GetStaticTilesArrayEx) · [한국어](KO-API-UO-GetStaticTilesArrayEx)

# UO.GetStaticTilesArrayEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

직사각형 내에서 graphic/type로 정적/다중/항목 항목을 검색합니다.

## 매개변수

- `Xmin` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `Ymin` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `Xmax` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `Ymax` — 두 각도를 포함한 세계 좌표입니다. 0..65535. 재배열된 각도는 정규화됩니다. 영역은 1 000 000 셀 이하입니다. 잘못된 경계로 인해 지도를 읽기 전에 스크립트 오류가 발생합니다.
- `WorldNum` — 지도/패싯 0..255; UO.WorldNum()를 사용하세요. 또 다른 맵은 빈 배열을 제공합니다. 청크 간에 맵이 변경되면 부분 결과가 삭제됩니다.
- `TileTypes` — 숫자 배열 graphic/type; 일치하는 각 type가 켜집니다. type를 반복해도 항목이 중복되지 않습니다. 스칼라도 하나의 type로 간주됩니다. 빈 배열은 모든 것을 의미합니다 type; 하나의 0 배열은 0만 검색합니다.

## 반환값

배열 항목 [graphic, X, Y, Z, hue]; 모든 분야 int. graphic - type, Z - 베이스, hue - 컬러. 여러 셀 항목은 별도로 유지됩니다. 일치 항목 없음: 빈 배열. 수량은 결과 자체가 아니라 ArrayLength(결과)입니다. 아래 첨자는 0로 시작합니다. 이는 bool, serial 또는 Pascal 레코드가 아닙니다. 일곱 번째 출력 매개변수가 없습니다.

## 동작

- 로컬 데이터를 읽습니다. 검색은 FindItem/FindCount을 변경하지 않으며 이동, 대상 또는 네트워크 명령을 수행하지 않습니다.
- 순서: X 오름차순, X - Y 오름차순. 한 셀의 기록은 브리지의 순서를 보존합니다. 거리나 높이를 기준으로 정렬되지 않습니다.
- 검색은 약 1ms의 소프트 예산으로 최대 32 셀 단위로 처리됩니다. 취소는 서빙 사이에 확인됩니다. 복잡한 셀이나 콜드 읽기는 예산을 초과할 수 있습니다. 넓은 영역을 나누는 것이 좋습니다. 책을 읽는 동안 세상은 바뀔 수 있다.
- 현재 클라이언트의 Static 분기에는 지상에 로드된 항목을 포함하여 셀의 Static, Multi 및 Item이 포함됩니다. 육상 및 모바일은 포함되지 않습니다. 이는 정적 파일만 선택하는 고전적인 선택보다 더 넓습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 문자 근처 검색 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y — 위치 self, 지도 — 현재 지도. 3×3 영역에는 경계가 포함됩니다. Ex 2에서는 type가 일반 형식 1로 전송됩니다. 귀하의 리소스에 맞게 샘플을 변경하십시오. 이것은 ID 객체가 아닌 graphic 객체입니다.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. 재배치된 각도 및 모든 필드 출력 - 스크립트 기능

**매개변수와 실행 흐름:**

- 2×2 영역은 큰 각도에서 작은 각도로 이동됩니다. 알고리즘 자체는 경계를 정규화합니다. 행 - 하나의 레코드; PrintTile는 전체적으로 선언되었으며 아무것도 이동하지 않고 숫자 형식만 지정합니다. graphic - type, x/y - 좌표, z - 높이, hue - 색상. 토지의 경우 조건부 hue=0가 전달됩니다. 토지 기록에 색상 필드가 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 재시도 제한을 사용하여 다시 폴링 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 하나의 셀에 대해 최대 3번의 검색이 가능합니다. 시도 사이 WaitAsync(250). 호출할 때마다 새로운 결과가 생성됩니다. 길이가 0인 것은 객체가 서버에서 영구적으로 누락된 것이 아니라 현재 일치하는 항목이 없음을 의미합니다.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
