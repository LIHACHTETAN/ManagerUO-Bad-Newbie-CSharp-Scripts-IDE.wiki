[Українська](API-UO-ClearFindList) · [Русский](RU-API-UO-ClearFindList) · [English](EN-API-UO-ClearFindList) · [Deutsch](DE-API-UO-ClearFindList) · [Français](FR-API-UO-ClearFindList) · [Italiano](IT-API-UO-ClearFindList) · [Español](ES-API-UO-ClearFindList) · [繁體中文](ZH-TW-API-UO-ClearFindList) · [日本語](JA-API-UO-ClearFindList) · [한국어](KO-API-UO-ClearFindList)

# UO.ClearFindList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

현재 런타임의 명명된 검색 세트 하나 또는 모든 세트 AddFindList의 정의를 제거합니다. 규칙이 쌓이는 것을 방지하기 위해 필터를 재구성하기 전에 사용됩니다.

## 매개변수

- `list` — 규칙 세트의 이름(예: "loot") | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이는 serial 컨테이너나 발견된 항목의 배열이 아닙니다. 인수가 누락되면 이 런타임에서 AddFindList의 모든 정의가 제거됩니다.

## 반환값

void: 반환 값이 없습니다. 호출을 변수에 할당하지 말고 true/1에서 테스트하지 마세요. 정의 상태는 UO.InfoFindList()로 출력될 수 있습니다. 검색 자체는 UO.FindList()을 통해 별도로 시작됩니다.

## 동작

- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- 존재하지 않는 이름은 안전합니다. 아무것도 삭제되지 않습니다. 이 명령은 게임 아이템을 제거하거나 Ignore를 지우거나 이동을 취소하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 한 세트 재구성 - 직접 스크립트

**매개변수와 실행 흐름:**

- BuildLoot 내부에서는 전리품만 삭제됩니다. 이 스크립트의 다른 명명된 세트는 보존됩니다.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

### 2. 계절 세트 교체, 예비 유지 - 스크립트 기능

**매개변수와 실행 흐름:**

- SEASON 레지스터는 중요하지 않습니다. 예비 잔액; 시즌에는 이제 새로운 type/hue만 있습니다. 정리 후 기록이 먼저 추가된 후 이름으로 검색이 허용됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

### 3. 새 스크립트 모드 전 전체 재설정 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ClearFindList()는 현재 런타임의 모든 정의에 영향을 미치므로 일반적으로 라이브러리 프로시저에는 자체 이름이 지정된 형식이 더 좋습니다.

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
