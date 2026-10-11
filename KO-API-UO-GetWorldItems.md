[Українська](API-UO-GetWorldItems) · [Русский](RU-API-UO-GetWorldItems) · [English](EN-API-UO-GetWorldItems) · [Deutsch](DE-API-UO-GetWorldItems) · [Français](FR-API-UO-GetWorldItems) · [Italiano](IT-API-UO-GetWorldItems) · [Español](ES-API-UO-GetWorldItems) · [繁體中文](ZH-TW-API-UO-GetWorldItems) · [日本語](JA-API-UO-GetWorldItems) · [한국어](KO-API-UO-GetWorldItems)

# UO.GetWorldItems

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

월드 아이템 또는 선택한 컨테이너의 배열 ID을 반환합니다.

## 매개변수

- `type` - 필터링된 형식의 첫 번째 인수: graphic/type, -1 또는 0xFFFF - 모두. 이것은 serial가 아닙니다. 모든 인수가 없으면 필터링하지 않고 별도의 형식을 사용합니다.
- `color` - 색조; 기본값 - 1, 모든 색상. 0xFFFF는 hue도 허용합니다.
- `distance` — X/Y를 따라 있는 셀의 반경입니다. 음수 또는 부재 사용 FindDistance; 0는 동일한 셀을 의미합니다. 컨테이너의 경우 내부 X/Y가 아닌 컨테이너까지의 거리가 확인됩니다.
- `container` - 기본은 접지입니다. ground, 숫자 0/1 및 해당 문자열은 접지되어 있습니다. backpack, my 및 숫자 -1는 배낭의 직접적인 내용입니다. 컨테이너의 일련번호/16진수 문자열/별칭 - 직접적인 내용입니다. self는 부모가 캐릭터인 항목을 선택합니다. 알 수 없는 이름과 사라진 배낭은 땅이 아닌 빈 배열을 제공합니다.
- `nearest` — 기본값 false. true는 거리를 기준으로 정렬한 다음 숫자 serial를 기준으로 정렬합니다. 하나의 컨테이너에 대해 모든 결과의 거리는 동일합니다.
- `maxZ` — self를 기준으로 허용되는 높이 차이. 음수 또는 부재 사용 FindVertical; 0에는 동일한 높이가 필요합니다. 컨테이너에서는 컨테이너 자체의 높이를 사용합니다.

## 반환값

배열<int> - serial/ID 항목(type 아님, 좌표 또는 양). 일치하는 항목이 없는 빈 배열입니다. GetWorldItems()는 Ignore/범위/높이 없이 컨테이너 외부에 로드된 모든 항목을 반환합니다. GetWorldItems(type,...)는 나열된 필터와 Ignore를 사용합니다. NPC/players는 어떤 형태로도 포함되지 않습니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 사진 FindItem/FindCount/GetFoundItems는 변경되지 않습니다. 팀은 용기를 개봉하거나 동봉된 가방을 통과하지 않습니다.
- 제한을 비활성화하려면 -1만으로는 충분하지 않습니다. 이는 무한 반경이 아닌 현재 설정의 선택입니다. 원하는 음수가 아닌 거리/maxZ를 지정하거나 로드된 모든 토지 항목에 대해 인수 없이 양식을 사용하십시오.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 로드된 모든 토지 항목 수 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수 없음: 필터가 없는 특수 형식입니다.
- 결과가 모든 맵이나 서버 항목을 의미하는 것은 아닙니다. Ignore는 여기에 적용되지 않습니다.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. 원하는 유형과 색상에 가장 가까운 스택 찾기 - 스크립트 기능

**매개변수와 실행 흐름:**

- type=0x0EED — 금색, 색상=-1 — 모두; 거리=5, 컨테이너=ground, 가장 가까운=true, maxZ=3.
- 첫 번째 항목은 가장 가까운 무시할 수 없는 항목입니다. 거리는 벽을 확인하거나 접근성을 전달하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 배낭의 내용을 직접 계산 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 모든 type/색상; my은 배낭을 선택합니다. 거리 20와 차이 Z 255는 컨테이너를 나타냅니다. false는 원래 순서를 유지합니다.
- 스택에 있는 단위나 중첩된 가방의 내용물이 아닌 직접 품목이 계산됩니다. 배낭이 없으면 빈 배열이 반환됩니다.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
