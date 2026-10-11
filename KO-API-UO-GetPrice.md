[Українська](API-UO-GetPrice) · [Русский](RU-API-UO-GetPrice) · [English](EN-API-UO-GetPrice) · [Deutsch](DE-API-UO-GetPrice) · [Français](FR-API-UO-GetPrice) · [Italiano](IT-API-UO-GetPrice) · [Español](ES-API-UO-GetPrice) · [繁體中文](ZH-TW-API-UO-GetPrice) · [日本語](JA-API-UO-GetPrice) · [한국어](KO-API-UO-GetPrice)

# UO.GetPrice

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetPrice(object? arg0);
```

serial 항목에 대해 클라이언트에게 알려진 Item.Price를 읽습니다.

## 매개변수

- `ObjID` — self/backpack/lasttarget/저장된 객체의 객체 일련번호 또는 지원되는 이름입니다. 숫자 문자열과 0x 문자열은 런타임에 의해 해결됩니다.

## 반환값

int — uint Item.Price가 int로 변환되는지 확인되지 않음. 누락된 항목은 0를 제공합니다. 2147483647 이상의 가격은 음수 int로 표시됩니다.

## 동작

- 팀은 벤더 제안을 요청하지 않습니다. 값은 클라이언트가 이전에 수신한 데이터에 따라 달라집니다. 0은 가격을 알 수 없거나 가격이 0이거나 품목이 없음을 나타낼 수 있습니다. 객체를 테스트하려면 Exists를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 선택한 항목의 가격 - 직접 스크립트

**매개변수와 실행 흐름:**

- 결과는 캐시된 Item.Price입니다.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Zero serial – 스크립트 기능

**매개변수와 실행 흐름:**

- 누락된 항목은 0를 제공합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

### 3. 가격 스냅샷 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 새로운 호출만이 모델을 다시 읽습니다. 일시 중지 자체는 가격을 요구하지 않습니다.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
