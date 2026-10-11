[Українська](API-UO-FindCount) · [Русский](RU-API-UO-FindCount) · [English](EN-API-UO-FindCount) · [Deutsch](DE-API-UO-FindCount) · [Français](FR-API-UO-FindCount) · [Italiano](IT-API-UO-FindCount) · [Español](ES-API-UO-FindCount) · [繁體中文](ZH-TW-API-UO-FindCount) · [日本語](JA-API-UO-FindCount) · [한국어](KO-API-UO-FindCount)

# UO.FindCount

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

ID가 전달되면 지정된 스택에 있는 1의 개수를 읽습니다. 인수가 없는 형식은 마지막 검색의 개체 수라는 별도의 의미를 유지합니다.

## 매개변수

- `id` — 특정 개체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 선택적 인수. ID가 전달되면 이 특정 항목의 현재 금액을 읽습니다. finditem 별칭은 첫 번째 검색 결과를 명시적으로 선택합니다. 인수가 없으면 발견된 개체 수가 반환됩니다.

## 반환값

int: FindCount(id) — 지정된 스택에 있는 단위 수(Amount); 일반적인 단일 항목은 1을 제공하고, 알 수 없거나 제거된 항목, 잘못된 별칭 또는 모바일은 0을 제공합니다. ID가 없는 FindCount()는 마지막 검색의 개체 수입니다. 하나의 스택은 양에 관계없이 하나의 개체로 간주됩니다. 예를 들어, 20, 50 및 100의 3개 스택: FindCount()=3, FindCount(두 번째 스택의 ID)=50, FindFullQuantity()=170.

## 동작

- FindCount(id)는 GetQuantity(id)를 읽는 것과 동일하며 검색을 실행하지 않으며 FindItem/FindCount()/FindFullQuantity/GetFoundItems를 수정하지 않습니다.
- ID는 type가 아닌 특정 항목의 serial를 의미합니다. 변경된 수량은 다음 FindCount(id) 호출 시 반영됩니다. 제거된 품목의 수량은 0입니다. 다른 스택을 자동으로 검색하지 않습니다.
- 인수가 없는 원래 호환성은 유지됩니다. FindCount()는 개체 수를 계산합니다. FindQuantity()는 발견된 스택 하나를 읽고, FindFullQuantity()는 마지막 검색에서 단위를 합산합니다.
- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. ID에 의한 특정 스택의 수량 - 직접 스크립트

**매개변수와 실행 흐름:**

- id=0x40001234는 serial 스택의 예입니다. 항목의 ID를 귀하의 것으로 바꾸세요.
- 50 단위 스택은 50를 반환합니다. 단일 항목 - 1; 알 수 없음 ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

### 2. 항목 찾기 및 수량 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindType는 type 골드 0x0EED, 모든 hue=-1, 지역 backpack을 받고 serial를 반환합니다.
- 반환된 serial 항목은 FindCount로 전달됩니다. type 0x0EED 자체는 여기로 전송할 수 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 마지막 대상의 수량과 저장된 이름의 수량은 시나리오 클래스입니다.

**매개변수와 실행 흐름:**

- lasttarget 주제를 가리켜야 합니다. AddObject 이것을 저장합니다 serial selected_stack이라는 이름으로.
- FindCount는 이름을 ID로 확인하고 금액을 읽습니다. 문자 대상을 선택하면 0가 반환됩니다.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. 금 검색 결과 측정 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED – 금; color=-1 — 모든 hue; backpack - 이 형식에는 배낭의 직접적인 내용만 FindType로 표시됩니다.
- int — 발견된 항목/문자 수, 0 일치 항목 없음. 1000 유닛 1개 스택은 하나의 개체로 간주됩니다. 이는 단위의 합이 아닙니다. FindFullQuantity가 필요합니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

### 5. 품목 및 단위 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 4개의 읽기는 모두 다른 검색이 호출될 때까지 하나의 검색에 속합니다.
- 예를 들어, 50 두 개의 스택: Items=2, 첫 번째 스택=50, 모든 유닛=100; 첫 번째 ID에는 한 스택의 고유한 ID이 포함됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 6. 다음 검색까지 결과 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 type는 금이고, 두 번째 0x0F7A는 별도의 시약입니다. 새로운 팀은 전체적인 샷을 바꾼다.
- 저장된 번호는 첫 번째 검색의 번호로 유지됩니다. 두 번째 판독값은 일치하는 것이 없더라도 시약에 적용됩니다.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```
