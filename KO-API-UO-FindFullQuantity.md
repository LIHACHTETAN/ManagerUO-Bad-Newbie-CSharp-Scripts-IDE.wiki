[Українська](API-UO-FindFullQuantity) · [Русский](RU-API-UO-FindFullQuantity) · [English](EN-API-UO-FindFullQuantity) · [Deutsch](DE-API-UO-FindFullQuantity) · [Français](FR-API-UO-FindFullQuantity) · [Italiano](IT-API-UO-FindFullQuantity) · [Español](ES-API-UO-FindFullQuantity) · [繁體中文](ZH-TW-API-UO-FindFullQuantity) · [日本語](JA-API-UO-FindFullQuantity) · [한국어](KO-API-UO-FindFullQuantity)

# UO.FindFullQuantity

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.FindFullQuantity();
```

마지막 검색 스냅샷의 총 단위 수를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int — 발견된 항목의 최대 합계(1, Amount); 발견된 각 문자는 1를 추가합니다. 0 일치하는 항목이 없습니다. 50 두 묶음은 100를 산출하고, FindCount는 2을 산출합니다. 지속적으로 업데이트되는 금액이 아닌 검색 당시의 스냅샷입니다.

## 동작

- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 금 검색 결과 측정 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED – 금; color=-1 — 모든 hue; backpack - 이 형식에는 배낭의 직접적인 내용만 FindType로 표시됩니다.
- int — 발견된 항목의 최대 합계(1, Amount); 발견된 각 문자는 1를 추가합니다. 0 일치하는 항목이 없습니다. 50 두 묶음은 100를 산출하고, FindCount는 2을 산출합니다. 지속적으로 업데이트되는 금액이 아닌 검색 당시의 스냅샷입니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

### 2. 품목 및 단위 비교 - 스크립트 기능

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

### 3. 다음 검색까지 결과 저장 - 스크립트 클래스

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
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```
