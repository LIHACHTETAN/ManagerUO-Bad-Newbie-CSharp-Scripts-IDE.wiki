[Українська](API-UO-GetStaticTileData) · [Русский](RU-API-UO-GetStaticTileData) · [English](EN-API-UO-GetStaticTileData) · [Deutsch](DE-API-UO-GetStaticTileData) · [Français](FR-API-UO-GetStaticTileData) · [Italiano](IT-API-UO-GetStaticTileData) · [Español](ES-API-UO-GetStaticTileData) · [繁體中文](ZH-TW-API-UO-GetStaticTileData) · [日本語](JA-API-UO-GetStaticTileData) · [한국어](KO-API-UO-GetStaticTileData)

# UO.GetStaticTileData

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetStaticTileData(object? arg0);
```

타일데이터에서 정적 확장 참조 항목 graphic를 읽습니다.

## 매개변수

- `Tile`는 serial가 아닌 그래픽/type 항목이며 셀 내의 인덱스도 아닙니다. 정적 테이블은 명령 이름 자체로 선택됩니다.

## 반환값

유효한 graphic에 대한 17 필드 배열. 이름(string)을 제외한 모든 필드 int:

- `[0] graphic` — graphic/type 기록.
- `[1] flags` — 하위 32 플래그 비트.
- `[2] name` - 타일 데이터의 이름(string).
- `[3] weight` — 타일 데이터의 가중치.
- `[4] layer` — 장비 레이어 번호.
- `[5] count`는 타일데이터의 Count 필드이며 전 세계의 항목 수가 아닙니다.
- `[6] animId` - ID 애니메이션.
- `[7] hue` — 타일 데이터의 hue.
- `[8] lightIndex` — 광원의 인덱스.
- `[9] height` — 높이 graphic, 세계 높이 Z가 아닙니다.
- `[10] wet` — 1 습식 설치인 경우, 그렇지 않은 경우 0.
- `[11] impassable` — 통과할 수 없는 경우 1, 그렇지 않은 경우 0.
- `[12] surface` — 표면인 경우 1, 그렇지 않은 경우 0.
- `[13] foliage` — 나뭇잎이면 1, 그렇지 않으면 0.
- `[14] door` — 문인 경우 1, 그렇지 않은 경우 0.
- `[15] wall` — 벽인 경우 1, 그렇지 않은 경우 0.
- `[16] container` — 컨테이너인 경우 1, 그렇지 않은 경우 0.

잘못된 graphic의 경우 참조 속성이 없습니다. 짧은 배열 `[переданный graphic, 0, ""]`이 반환됩니다. 속성을 읽기 전에 전체 길이를 확인하세요. 이것은 파스칼 레코드나 객체 목록이 아닙니다.

## 동작

- 이 명령은 타일 데이터를 읽고 세계에서 graphic가 있는 항목이 필요하지 않습니다. 플래그는 리소스를 설명합니다. 결과는 전체 경로 확인을 대체하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 항목 이름 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 타일은 선택한 테이블의 숫자 graphic입니다.
- data[2]에는 이름이 포함됩니다. 길이 확인은 유효하지 않은 graphic의 짧은 항목과 전체 항목을 구분합니다.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 개별 부울 플래그 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- data[11]는 별도의 전달 불가능한 필드입니다: 1(조건 충족), 0(조건 충족되지 않음).
- 이 검사는 셀의 다른 개체나 캐릭터의 능력을 고려하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. graphic 및 일반 플래그 마스크 인쇄 - 스크립트 클래스

**매개변수와 실행 흐름:**

- data[0]는 전송된 graphic를 반복하며, data[1]는 일반 플래그 마스크입니다.
- 마스크에는 동시에 여러 비트가 포함될 수 있습니다. 그 수치는 serial가 아닙니다.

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
