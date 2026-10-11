[Українська](API-UO-IsWaterTile) · [Русский](RU-API-UO-IsWaterTile) · [English](EN-API-UO-IsWaterTile) · [Deutsch](DE-API-UO-IsWaterTile) · [Français](FR-API-UO-IsWaterTile) · [Italiano](IT-API-UO-IsWaterTile) · [Español](ES-API-UO-IsWaterTile) · [繁體中文](ZH-TW-API-UO-IsWaterTile) · [日本語](JA-API-UO-IsWaterTile) · [한국어](KO-API-UO-IsWaterTile)

# UO.IsWaterTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.IsWaterTile(object? arg0, object? arg1);
```

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

## 매개변수

- `x` — 현재 카드의 int X 셀; 화면 픽셀이 아닌 세계 좌표.
- `y` — 현재 카드의 int Y 셀; 화면 픽셀이 아닌 세계 좌표.

## 반환값

숫자 플래그 int: 1 — 조건과 일치하는 개체가 발견되었습니다. 0 - 그러한 물체가 없거나 셀/카드에 접근할 수 없습니다.

## 동작

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet 또는 유효한 정적 graphic 및 플래그 IsWet가 있는 물체에 착륙합니다.
- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet 또는 유효한 정적 graphic 및 플래그 IsWet가 있는 물체에 착륙합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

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
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```
