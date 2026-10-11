[Українська](API-UO-AddFindList) · [Русский](RU-API-UO-AddFindList) · [English](EN-API-UO-AddFindList) · [Deutsch](DE-API-UO-AddFindList) · [Français](FR-API-UO-AddFindList) · [Italiano](IT-API-UO-AddFindList) · [Español](ES-API-UO-AddFindList) · [繁體中文](ZH-TW-API-UO-AddFindList) · [日本語](JA-API-UO-AddFindList) · [한국어](KO-API-UO-AddFindList)

# UO.AddFindList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

UO.FindList의 명명된 집합에 type/hue 규칙을 추가합니다. 이 세트를 사용하면 여러 유형의 개체 또는 모바일을 반복적으로 검색할 수 있으며 추가된 순서에 따라 유형의 우선순위를 설정할 수 있습니다.

## 매개변수

- `list` — 규칙 세트의 이름(예: "loot") | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이는 serial 컨테이너나 발견된 항목의 배열이 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile(serial 아님). 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다.
- `color` — RGB이 아닌 물체/몸체의 색상입니다. int 0..65535; 0 - 일반 hue 0, -1 또는 0xFFFF - 모두. AddFindList에서 색상을 건너뛰는 것은 검색 시 hue를 의미합니다.

## 반환값

void: 반환 값이 없습니다. 호출을 변수에 할당하지 말고 true/1에서 테스트하지 마세요. 정의 상태는 UO.InfoFindList()로 출력될 수 있습니다. 검색 자체는 UO.FindList()을 통해 별도로 시작됩니다.

## 동작

- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- 인수는 즉시 저장됩니다. 숫자 type/hue 확인은 FindList에서 수행됩니다. AddFindList은 검색, 아이템 운반, serial를 Ignore에 추가하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 자신만의 전리품 세트를 준비하고 결과를 얻으세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0EED는 골드, 0x0F7A는 세트의 두 번째 graphic입니다. 다른 서버 데이터의 경우 그래픽을 교체하세요. 전체 BuildLoot 절차는 위에 나와 있습니다.
- FindCount(item)은 특정 스택의 단위 수를 읽습니다. GetFoundItems에는 고유한 serial가 포함되어 있습니다. 이 예에서는 전송을 수행하지 않습니다.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 배낭에서 원하는 색상의 아이템만 검색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x0044 필터 hue; 이건 serial가 아닙니다. backpack 배낭의 내용물을 직접 검색합니다. AddObject는 이 런타임에서 선택한 개체를 이름으로 저장합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 신체 유형 및 다양한 악명 값 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 각 항목에서 누락된 색상은 hue을 의미합니다. "5|6" 줄에는 두 개의 악명 코드가 허용됩니다. 이 필터는 일반 품목을 제외합니다. 검색은 공격하거나 실행하지 않습니다 Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
