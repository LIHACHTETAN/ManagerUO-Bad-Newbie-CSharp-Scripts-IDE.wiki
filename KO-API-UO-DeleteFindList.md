[Українська](API-UO-DeleteFindList) · [Русский](RU-API-UO-DeleteFindList) · [English](EN-API-UO-DeleteFindList) · [Deutsch](DE-API-UO-DeleteFindList) · [Français](FR-API-UO-DeleteFindList) · [Italiano](IT-API-UO-DeleteFindList) · [Español](ES-API-UO-DeleteFindList) · [繁體中文](ZH-TW-API-UO-DeleteFindList) · [日本語](JA-API-UO-DeleteFindList) · [한국어](KO-API-UO-DeleteFindList)

# UO.DeleteFindList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

지정된 목록, list/type 또는 list/type/color 접두사와 일치하는 모든 정의를 제거합니다. 설정된 규칙의 나머지 부분을 유지하면서 한 가지 유형의 항목 또는 특정 hue를 제거할 수 있습니다.

## 매개변수

- `list` — 규칙 세트의 이름(예: "loot") | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이는 serial 컨테이너나 발견된 항목의 배열이 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile(serial 아님). 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다. 삭제하려면 필드 텍스트를 비교합니다. 건너뛰면 모든 이름 항목이 삭제됩니다.
- `color` — RGB이 아닌 물체/몸체의 색상입니다. int 0..65535; 0 - 일반 hue 0, -1 또는 0xFFFF - 모두. AddFindList에서 색상을 건너뛰는 것은 검색 시 hue를 의미합니다. 삭제의 경우 와일드카드가 아닌 리터럴 필드입니다. -1는 -1가 명시적으로 저장된 항목만 삭제합니다. 색상을 생략하면 hue에 관계없이 모든 목록/type 항목이 제거됩니다.

## 반환값

void: 반환 값이 없습니다. 호출을 변수에 할당하지 말고 true/1에서 테스트하지 마세요. 정의 상태는 UO.InfoFindList()로 출력될 수 있습니다. 검색 자체는 UO.FindList()을 통해 별도로 시작됩니다.

## 동작

- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- DeleteFindList(list,type,-1)는 2개 매개변수 레코드를 삭제하지 않습니다. AddFindList(list,type): 세 번째 필드가 없습니다. 일치하는 중복 항목은 모두 삭제됩니다. 존재하지 않는 일치는 아무것도 변경하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 동일한 유형의 모든 색상 제외 - 직접 스크립트

**매개변수와 실행 흐름:**

- 두 개의 인수는 두 개의 골드 항목(모든 hue 및 hue 0x0044)을 모두 제거합니다.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 하나만 제거 hue - 스크립트 기능

**매개변수와 실행 흐름:**

- 세 가지 인수: 색상, graphic 금색, 특정 hue. 남은 것은 hue 0뿐입니다. 다른 세트에서는 이 graphic가 제거되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

### 3. 전체 세트 제거 및 교체 생성 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 하나의 인수는 모든 이전 항목을 제거합니다. 규칙이 "0x0190" 줄로 지정된 경우 동일한 줄로 삭제하거나 이름별로 세트를 삭제하세요.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```
