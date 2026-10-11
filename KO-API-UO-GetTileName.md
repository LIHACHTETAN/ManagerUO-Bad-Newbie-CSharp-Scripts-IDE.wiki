[Українська](API-UO-GetTileName) · [Русский](RU-API-UO-GetTileName) · [English](EN-API-UO-GetTileName) · [Deutsch](DE-API-UO-GetTileName) · [Français](FR-API-UO-GetTileName) · [Italiano](IT-API-UO-GetTileName) · [Español](ES-API-UO-GetTileName) · [繁體中文](ZH-TW-API-UO-GetTileName) · [日本語](JA-API-UO-GetTileName) · [한국어](KO-API-UO-GetTileName)

# UO.GetTileName

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetTileName(object? arg0, object? arg1);
```

타일데이터 항목에서 이름 graphic을 읽습니다.

## 매개변수

- `group` - 0 - 랜드 테이블; 1 — 정적 graphic 테이블. 구현에서는 null이 아닌 그룹을 두 번째 테이블로 간주합니다. 0 또는 1를 사용하세요.
- `tileId` — 타일 데이터의 그래픽/type 항목, 일반적으로 정수 0…65535입니다. 이것은 객체의 serial도 아니고 셀 내부의 정적 인덱스도 아닙니다.

## 반환값

string - 게임 타일 데이터 파일의 이름입니다. 빈 문자열은 빈 이름 또는 잘못된 tileId을 의미합니다. 이름은 게임 리소스에서 따온 것이며 인터페이스 언어 IDE로 자동 번역되지 않습니다. 이는 서버의 특정 항목 이름이 아닙니다.

## 동작

- 이 명령은 참조 항목 graphic을 읽습니다. 세계 좌표는 필요하지 않습니다. group=0 및 group=1 tileId가 동일하더라도 다른 테이블을 선택합니다.
- 속성은 특정 항목의 현재 상태가 아닌 graphic 데이터에서 읽혀집니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 알려진 정적 graphic의 속성 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- group=1는 정적 타일 데이터를 선택합니다. tileId=0x0CCA - graphic 트리.
- value에는 반품 섹션에 설명된 결과가 포함됩니다. 그 의미는 serial와 일치하지 않습니다.

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 찾은 항목의 속성 graphic 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindType는 serial를 반환합니다. GetType는 숫자 graphic로 바꿉니다.
- group=1는 항목에 사용됩니다. tileId graphic에서는 항목이 아닌 전송됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 캐릭터-시나리오 클래스 아래 땅의 속성을 읽어보세요.

**매개변수와 실행 흐름:**

- 처음 두 인수 GetLandscapeTile는 현재 세계 X/Y입니다. 세 번째는 현재 지도입니다.
- 토지[0]에는 graphic 토지가 포함되어 있습니다. group=0는 토지 타일 데이터를 선택합니다. GetTileLayer/GetTileHeight의 경우 지면은 0를 제공합니다.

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
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
