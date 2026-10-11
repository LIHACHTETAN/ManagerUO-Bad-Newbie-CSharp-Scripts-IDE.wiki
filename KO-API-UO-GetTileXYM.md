[Українська](API-UO-GetTileXYM) · [Русский](RU-API-UO-GetTileXYM) · [English](EN-API-UO-GetTileXYM) · [Deutsch](DE-API-UO-GetTileXYM) · [Français](FR-API-UO-GetTileXYM) · [Italiano](IT-API-UO-GetTileXYM) · [Español](ES-API-UO-GetTileXYM) · [繁體中文](ZH-TW-API-UO-GetTileXYM) · [日本語](JA-API-UO-GetTileXYM) · [한국어](KO-API-UO-GetTileXYM)

# UO.GetTileXYM

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

현재 로드된 게임 카드 셀의 개체 체인에서 일치하는 graphic ID를 읽습니다.

## 매개변수

- `x` — 좌표 X 셀, int.
- `y` — 좌표 Y 셀, int.
- `map` — 카드 번호; World.MapIndex와 일치해야 하며, World.Map이 존재해야 합니다.
- `tileStart` — 활성화된 그래픽 테두리가 낮아졌습니다.
- `tileEnd` — 그래픽의 위쪽 포함 테두리입니다. 역방향 범위는 재배열되지 않으며 일치 항목을 생성하지 않습니다.
- `uoPath` - 호환성 매개변수가 string로 변환되었으나 현재 브리지에서는 이를 사용하지 않고 다른 파일 폴더인 UO을 로드하지 않습니다.

## 반환값

평면 쿼드 [graphic,x,y,z,graphic,x,y,z,...]가 있는 배열 int. 지도 오류는 빈 배열과 메시지를 제공합니다. 일치하는 항목이 없으면 빈 배열이 생성됩니다.

## 동작

- World.Map.GetTile(x,y).TNext를 따르고 tileStart<=Graphic<=tileEnd을 확인합니다. 개체 유형은 별도로 필터링되지 않습니다. 이는 단순한 정적 항목이 아니라 셀 체인입니다.
- 이 명령은 클라이언트에 로드된 형상을 읽습니다. 다른 지도/패싯의 데이터는 로드되지 않습니다. uoPath 매개변수는 파일을 다운로드하는 데 사용되지 않습니다. 항목 수는 배열/4의 길이와 같습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 현재 셀의 모든 그래프는 직접 스크립트입니다.

**매개변수와 실행 흐름:**

- 각 항목은 4개의 int를 차지합니다.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. graphic 및 높이 인쇄 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인덱스 i와 i+3는 동일한 레코드의 graphic 및 z에 해당합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. 역방향 범위 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 100..99 범위에는 graphic가 포함되지 않으며 빈 배열이 생성됩니다.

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
