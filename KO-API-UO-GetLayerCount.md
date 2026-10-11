[Українська](API-UO-GetLayerCount) · [Русский](RU-API-UO-GetLayerCount) · [English](EN-API-UO-GetLayerCount) · [Deutsch](DE-API-UO-GetLayerCount) · [Français](FR-API-UO-GetLayerCount) · [Italiano](IT-API-UO-GetLayerCount) · [Español](ES-API-UO-GetLayerCount) · [繁體中文](ZH-TW-API-UO-GetLayerCount) · [日本語](JA-API-UO-GetLayerCount) · [한국어](KO-API-UO-GetLayerCount)

# UO.GetLayerCount

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

하나의 셀에 있는 비지구 기하학 기록을 계산합니다.

## 매개변수

- `X` — 검프의 위치가 아닌 현재 지도 셀의 세계 좌표 X입니다.
- `Y` — 현재 지도 셀의 월드 Y 좌표입니다.
- `WorldNum` — 카드/패싯 번호; UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.

## 반환값

int — GetStaticTiles가 수신한 트리플 graphic/Z/hue 수. 현재 클라이언트에서는 Static, Multi 및 Item이 고려됩니다. 동일한 높이의 여러 레코드가 별도로 계산됩니다. 빈 사각형/다른 카드는 0을 제공합니다. 이는 장비 레이어 번호, 층수, 고유 높이 수, bool가 아닙니다.

## 동작

- 이 명령은 로컬 지도를 읽고 이동이나 대상을 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.
- 구성은 GetLayer 또는 ObjAtLayer가 아닌 ReadStaticsXY에 해당합니다. 이 클라이언트에는 동적 항목과 다중 부품이 포함되어 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 문자 아래의 레코드 수 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 개수 - 셀 레코드 수 1는 논리적인 성공이 아니라 하나의 항목을 의미합니다.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

### 2. 인접한 셀 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 기록이 없다고 해서 토지의 통행이 증명되는 것은 아닙니다. 녹음이 있다고 해서 그것이 벽이라는 것을 증명하는 것도 아니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 두 맵 레이어의 콘텐츠 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 같은 월드에 있는 현재 셀과 주변 셀을 확인합니다. 레이어 수는 높이나 graphic가 아닙니다.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```
