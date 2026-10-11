[Українська](API-UO-GetMultiAllParts) · [Русский](RU-API-UO-GetMultiAllParts) · [English](EN-API-UO-GetMultiAllParts) · [Deutsch](DE-API-UO-GetMultiAllParts) · [Français](FR-API-UO-GetMultiAllParts) · [Italiano](IT-API-UO-GetMultiAllParts) · [Español](ES-API-UO-GetMultiAllParts) · [繁體中文](ZH-TW-API-UO-GetMultiAllParts) · [日本語](JA-API-UO-GetMultiAllParts) · [한국어](KO-API-UO-GetMultiAllParts)

# UO.GetMultiAllParts

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetMultiAllParts(object? arg0);
```

한 집의 구성 요소에 대한 기록을 읽습니다.

## 매개변수

- `MultiID` — 특정 객체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. HouseManager에는 집에 ID가 로드되어 있어야 합니다.

## 반환값

배열<배열<int>>. 각 줄에는 9 필드가 포함됩니다: [0] graphic/type 구성요소, [1] hue, [2] world X, [3] world Y, [4] 세계 Z, [5] multiOffsetX - 다중의 오프셋 X, [6] multiOffsetY - 오프셋 Y, [7] multiOffsetZ - 오프셋 Z, [8] multiSerial - serial 집에서. 구성요소 없음 - 빈 배열. 그래픽이 ID가 아닙니다. 개별 정적 구성 요소에는 여기에 자체 serial이 없습니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 알려진 삭제되지 않은 구성 요소 HouseManager가 반환됩니다. 별도의 정적 지도와 토지는 이 목록에 포함되지 않습니다. 행은 스냅샷입니다. 고정 순서 또는 Z 정렬은 약속되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 구성요소 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 먼저, 로드된 주택을 선택합니다.
- 길이는 높이나 주택 수가 아닌 구성요소의 수입니다.

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. graphic 읽기 및 첫 번째 구성요소 위치 - 스크립트 기능

**매개변수와 실행 흐름:**

- parts[0]는 배열의 첫 번째 줄입니다. 그녀의 [0] - type, [2]/[3]/[4] - 세계 X/Y/Z.
- 대신 인덱스 [5]/[6]/[7]에는 상대 오프셋이 포함됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 트래버스 구성 요소 및 출력 소유자 - 스크립트 클래스

**매개변수와 실행 흐름:**

- [8]는 집에서 serial이고, [7]는 Z 구성요소의 오프셋입니다.
- 집에서 serial가 예상되는 명령에 부분[0]을 전달하지 마세요. 이는 별도의 구성요소의 graphic입니다.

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
