[Українська](API-UO-UseFromGround) · [Русский](RU-API-UO-UseFromGround) · [English](EN-API-UO-UseFromGround) · [Deutsch](DE-API-UO-UseFromGround) · [Français](FR-API-UO-UseFromGround) · [Italiano](IT-API-UO-UseFromGround) · [Español](ES-API-UO-UseFromGround) · [繁體中文](ZH-TW-API-UO-UseFromGround) · [日本語](JA-API-UO-UseFromGround) · [한국어](KO-API-UO-UseFromGround)

# UO.UseFromGround

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

지상/세계에서 주어진 graphic의 객체를 검색하고 즉시 해당 애플리케이션을 호출합니다. 일반적으로 배낭을 여는 등 가까운 물체에 사용됩니다. 이 런타임의 중요한 기능: 검색은 FindType를 기반으로 하며 동일한 body로 mobile도 찾을 수 있습니다. 이는 엄밀히 말하면 항목만 선택하는 것이 아닙니다. 명시적인 반경과 가장 가까운 선택 항목이 있는 항목의 경우 UseType(..., ground, ...)를 사용하세요.

## 매개변수

- `type` - 필수 graphic. 예를 들어 0x0E75는 배낭입니다. 숫자 또는 숫자 16진수 문자열. 음수/0xFFFF — 모든 graphic. 0x0190(남성) 및 0x0191(여성)과 같은 신체 값은 mobile를 선택할 수 있습니다. type 항목을 대체하지 마세요. 이 양식에서는 두 가지 유형이 동시에 전송되지 않습니다.
- `color` - 선택 사항 hue, 기본값 - 1(모든 것). 음수/0xFFFF - 모두, 0 - hue 0만. 다른 매개변수는 없습니다. 컨테이너, 거리, 가장 가까운 및 maxZ는 이 명령에 추가되지 않습니다.

## 반환값

int - 발견된 첫 번째 개체의 serial는 UseObject 또는 0에 전달됩니다. 이것은 graphic도 아니고 true/false도 아닌 개체의 개수가 아닙니다. 개체를 찾을 수 있지만 서버에서 해당 개체의 사용을 허용하지 않을 수 있습니다. id != 0 와 예상되는 게임 효과를 별도로 확인하세요.

## 동작

- 현재 FindDistance 및 FindVertical를 사용하고 Ignore를 고려합니다. 검색 컨테이너는 ground로 고정되고 중첩된 콘텐츠는 탐색되지 않습니다. 모바일은 self를 제외합니다. 생명/가시성/악명에 대한 별도의 제한은 없습니다.
- FindItem/FindCount/GetFoundItems를 모든 검색 일치 항목으로 업데이트하지만 첫 번째 결과만 적용합니다. 가장 가까운 것이 보장되지는 않습니다. 월드 객체는 모바일보다 먼저 확인됩니다.
- 배낭에 있는 아이템을 집거나, 캐릭터를 움직이지 않으며, 서버 응답이나 대상의 종료를 기다리지 않습니다. 일치하는 항목이 없으면 메시지를 인쇄합니다. 아무런 조치 없이 검색하려면 [UO.FindType](KO-API-UO-FindType)를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 표준 유형의 누워있는 배낭 열기 - 직접 스크립트

**매개변수와 실행 흐름:**

- type만 해당; 모든 hue. 현재 FindDistance/FindVertical가 사용됩니다. bag - 첫 번째 결과의 ID, 반드시 가장 가까운 결과일 필요는 없습니다. 콘텐츠는 서버에서 허용하는 경우에만 열립니다.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 같은 높이 근처에 원하는 색상의 백팩을 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 검색은 두 개의 셀로 제한되며 동일한 Z입니다. 색상 0x0044는 예시로 제공됩니다. 해당 색상을 아이템의 hue로 바꾸세요. 오류가 있어도 설정이 복원됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 명시적 검색 반경을 포함한 전체 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 반경은 세 번째 인수 UseFromGround 대신 FindDistance를 지정합니다. 3000 ms — 열기 확인이 아닌 예제를 보는 시간입니다. 창 유형 3 - 컨테이너. 이 검색 결과는 찾기*에 남아 있습니다.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
