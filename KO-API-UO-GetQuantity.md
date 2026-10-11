[Українська](API-UO-GetQuantity) · [Русский](RU-API-UO-GetQuantity) · [English](EN-API-UO-GetQuantity) · [Deutsch](DE-API-UO-GetQuantity) · [Français](FR-API-UO-GetQuantity) · [Italiano](IT-API-UO-GetQuantity) · [Español](ES-API-UO-GetQuantity) · [繁體中文](ZH-TW-API-UO-GetQuantity) · [日本語](JA-API-UO-GetQuantity) · [한국어](KO-API-UO-GetQuantity)

# UO.GetQuantity

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetQuantity(object? arg0);
```

하나의 항목 스택에 있는 단위 수를 읽습니다.

## 매개변수

- `id`는 graphic/type가 아니라 객체의 Serial/ID입니다. 숫자, 16진수 문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인합니다. 인수가 없는 등록 양식은 self을 사용합니다. 이 명령에는 ID가 필요합니다.
- `ObjID`는 graphic/type가 아니라 객체의 Serial/ID입니다. 숫자, 16진수 문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인합니다. 인수가 없는 등록 양식은 self을 사용합니다. 이 명령에는 ID가 필요합니다.

## 반환값

int — 특정 항목의 금액 필드입니다. 1000 단위 스택은 일반적으로 1000를 반환합니다. 단품 - 1. 알 수 없는 serial 및 문자의 경우 0가 반환됩니다. 이는 상자의 하위 아이템 개수도 아니고 MassMove 명령의 아이템 제한도 아닙니다.

## 동작

- 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.
- 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists와 특정 동작의 조건을 확인하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 발견된 스택의 크기 보기 - 직접 스크립트

**매개변수와 실행 흐름:**

- FindType는 배낭에서 어떤 색깔의 금색 type을 찾고 있습니다.
- 금에는 하나의 serial이 포함되어 있으므로 금액은 발견된 하나의 스택에만 적용됩니다.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 최소 수량 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- id=sample - 마지막으로 사용한 항목입니다.
- 50는 주어진 스택에 있는 것을 의미합니다. 50 개별 품목은 여기에 포함되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 스택 수와 스택 수 구별 - 시나리오 클래스

**매개변수와 실행 흐름:**

- FindCount는 마지막 검색 결과를 나타냅니다. GetQuantity - 하나의 serial로.
- 숫자는 크게 다를 수 있습니다. MassMove 수량은 스택을 포함한 전체 항목을 제한합니다.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
