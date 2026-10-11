[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# 찾다

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

검색 영역 및 필터를 선택하고 결과, 발견된 항목 목록 및 예외를 처리합니다. 명령 카드에서 "찾을 수 없음" 값을 확인하세요: serial, 수량 및 목록 - 다른 결과.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| 항목 검색 | [UO.FindType](KO-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](KO-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](KO-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](KO-UO-Topic-search#uo-findanytype) |
| 휴대폰 검색 | [UO.FindMobile](KO-UO-Topic-search#uo-findmobile) · [UO.FindType](KO-UO-Topic-search#uo-findtype) |
| 플레이어 검색 | [UO.FindMobile](KO-UO-Topic-search#uo-findmobile) · [UO.FindType](KO-UO-Topic-search#uo-findtype) |
| 검색 NPC | [UO.FindMobile](KO-UO-Topic-search#uo-findmobile) · [UO.FindType](KO-UO-Topic-search#uo-findtype) |
| 몬스터 검색 | [UO.FindMobile](KO-UO-Topic-search#uo-findmobile) · [UO.FindType](KO-UO-Topic-search#uo-findtype) |
| 시리얼로 검색 | [UO.Exists](KO-UO-Topic-items#uo-exists) · [UO.GetSerial](KO-UO-Topic-items#uo-getserial) |
| 유형으로 검색 | [UO.FindType](KO-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](KO-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](KO-UO-Topic-search#uo-findtypesarrayex) |
| Notoriety로 검색 | [UO.FindByNotoriety](KO-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](KO-UO-Topic-search#uo-findnotoriety) |
| 거리로 검색 | [UO.FindDistance](KO-UO-Topic-search#uo-finddistance) · [UO.FindType](KO-UO-Topic-search#uo-findtype) |
| 좌표로 검색 | [UO.FindAtCoord](KO-UO-Topic-search#uo-findatcoord) |
| Z로 검색 | [UO.FindVertical](KO-UO-Topic-search#uo-findvertical) · [UO.FindType](KO-UO-Topic-search#uo-findtype) |
| 검색 Ground | [UO.FindType](KO-UO-Topic-search#uo-findtype) · [UO.CountGround](KO-UO-Topic-search#uo-countground) |
| 컨테이너 검색 | [UO.FindTypeEx](KO-UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](KO-UO-Topic-containers#uo-opencontainer) |
| FindList | [UO.AddFindList](KO-UO-Topic-search#uo-addfindlist) · [UO.FindList](KO-UO-Topic-search#uo-findlist) · [UO.GetFindedList](KO-UO-Topic-search#uo-getfindedlist) · [UO.GetFoundItems](KO-UO-Topic-search#uo-getfounditems) · [UO.FindItem](KO-UO-Topic-search#uo-finditem) · [UO.FindCount](KO-UO-Topic-search#uo-findcount) · [UO.FindQuantity](KO-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](KO-UO-Topic-search#uo-findfullquantity) |
| Ignore Lists | [UO.Ignore](KO-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](KO-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](KO-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](KO-UO-Topic-search#uo-addignorelist) · [UO.SelectIgnoreList](KO-UO-Topic-search-Part-2#uo-selectignorelist) |
| Bad Objects | [UO.SetBadObject](KO-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](KO-UO-Topic-search#uo-clearbadobjectlist) |
| Bad Locations | [UO.SetBadLocation](KO-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](KO-UO-Topic-search#uo-clearbadlocationlist) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 항목 검색

[UO.FindType](KO-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](KO-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](KO-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](KO-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](KO-UO-Topic-search#uo-findatcoord) · [UO.FindItem](KO-UO-Topic-search#uo-finditem) · [UO.FindCount](KO-UO-Topic-search#uo-findcount) · [UO.FindQuantity](KO-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](KO-UO-Topic-search#uo-findfullquantity) · [UO.Count](KO-UO-Topic-search#uo-count) · [UO.CountEx](KO-UO-Topic-search#uo-countex) · [UO.CountGround](KO-UO-Topic-search#uo-countground) · [UO.GetWorldItems](KO-UO-Topic-search#uo-getworlditems) · [UO.GetFoundItems](KO-UO-Topic-search#uo-getfounditems) · [UO.GetFindedList](KO-UO-Topic-search#uo-getfindedlist)

### 모바일 검색

[UO.FindMobile](KO-UO-Topic-search#uo-findmobile) · [UO.FindMan](KO-UO-Topic-search#uo-findman) · [UO.FindByNotoriety](KO-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](KO-UO-Topic-search#uo-findnotoriety)

### 거리로 검색 / Z

[UO.FindDistance](KO-UO-Topic-search#uo-finddistance) · [UO.FindVertical](KO-UO-Topic-search#uo-findvertical)

### FindList

[UO.AddFindList](KO-UO-Topic-search#uo-addfindlist) · [UO.ClearFindList](KO-UO-Topic-search#uo-clearfindlist) · [UO.DeleteFindList](KO-UO-Topic-search#uo-deletefindlist) · [UO.FindList](KO-UO-Topic-search#uo-findlist) · [UO.InfoFindList](KO-UO-Topic-search-Part-2#uo-infofindlist) · [UO.MFGI](KO-UO-Topic-search-Part-2#uo-mfgi)

### Ignore 목록

[UO.Ignore](KO-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](KO-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](KO-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](KO-UO-Topic-search#uo-addignorelist) · [UO.ClearIgnoreList](KO-UO-Topic-search#uo-clearignorelist) · [UO.DeleteIgnoreList](KO-UO-Topic-search#uo-deleteignorelist) · [UO.SelectIgnoreList](KO-UO-Topic-search-Part-2#uo-selectignorelist) · [UO.GetIgnoreList](KO-UO-Topic-search#uo-getignorelist)

### 잘못된 개체

[UO.SetBadObject](KO-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](KO-UO-Topic-search#uo-clearbadobjectlist)

### 나쁜 위치

[UO.SetBadLocation](KO-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](KO-UO-Topic-search#uo-clearbadlocationlist)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.FindType

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-search#uo-findtype)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-search#uo-findfullquantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

## 참조 구성

[1](KO-UO-Topic-search) · [2](KO-UO-Topic-search-Part-2)

## 전체 명령 참조

---

<a name="uo-addfindlist"></a>
## UO.AddFindList

[Українська](UO-Topic-search#uo-addfindlist) · [Русский](RU-UO-Topic-search#uo-addfindlist) · [English](EN-UO-Topic-search#uo-addfindlist) · [Deutsch](DE-UO-Topic-search#uo-addfindlist) · [Français](FR-UO-Topic-search#uo-addfindlist) · [Italiano](IT-UO-Topic-search#uo-addfindlist) · [Español](ES-UO-Topic-search#uo-addfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addfindlist) · [日本語](JA-UO-Topic-search#uo-addfindlist) · [한국어](KO-UO-Topic-search#uo-addfindlist)

<a name="uo-addfindlist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

UO.FindList의 명명된 집합에 type/hue 규칙을 추가합니다. 이 세트를 사용하면 여러 유형의 개체 또는 모바일을 반복적으로 검색할 수 있으며 추가된 순서에 따라 유형의 우선순위를 설정할 수 있습니다.

<a name="uo-addfindlist-매개변수"></a>
### 매개변수

- `list` — 규칙 세트의 이름(예: "loot") | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이는 serial 컨테이너나 발견된 항목의 배열이 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile(serial 아님). 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다.
- `color` — RGB이 아닌 물체/몸체의 색상입니다. int 0..65535; 0 - 일반 hue 0, -1 또는 0xFFFF - 모두. AddFindList에서 색상을 건너뛰는 것은 검색 시 hue를 의미합니다.

<a name="uo-addfindlist-반환값"></a>
### 반환값

void: 반환 값이 없습니다. 호출을 변수에 할당하지 말고 true/1에서 테스트하지 마세요. 정의 상태는 UO.InfoFindList()로 출력될 수 있습니다. 검색 자체는 UO.FindList()을 통해 별도로 시작됩니다.

<a name="uo-addfindlist-동작"></a>
### 동작

- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- 인수는 즉시 저장됩니다. 숫자 type/hue 확인은 FindList에서 수행됩니다. AddFindList은 검색, 아이템 운반, serial를 Ignore에 추가하지 않습니다.

<a name="uo-addfindlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-addfindlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="uo-addfindlist-1-자신만의-전리품-세트를-준비하고-결과를-얻으세요---직접-스크립트"></a>
#### 1. 자신만의 전리품 세트를 준비하고 결과를 얻으세요 - 직접 스크립트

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

<a name="uo-addfindlist-2-배낭에서-원하는-색상의-아이템만-검색---스크립트-기능"></a>
#### 2. 배낭에서 원하는 색상의 아이템만 검색 - 스크립트 기능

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

<a name="uo-addfindlist-3-신체-유형-및-다양한-악명-값---스크립트-클래스"></a>
#### 3. 신체 유형 및 다양한 악명 값 - 스크립트 클래스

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

---

<a name="uo-addignorelist"></a>
## UO.AddIgnoreList

[Українська](UO-Topic-search#uo-addignorelist) · [Русский](RU-UO-Topic-search#uo-addignorelist) · [English](EN-UO-Topic-search#uo-addignorelist) · [Deutsch](DE-UO-Topic-search#uo-addignorelist) · [Français](FR-UO-Topic-search#uo-addignorelist) · [Italiano](IT-UO-Topic-search#uo-addignorelist) · [Español](ES-UO-Topic-search#uo-addignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addignorelist) · [日本語](JA-UO-Topic-search#uo-addignorelist) · [한국어](KO-UO-Topic-search#uo-addignorelist)

<a name="uo-addignorelist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

검색 시 건너뛰어야 하는 항목의 명명된 세트를 준비합니다. 예를 들어 금색을 선택하지 않거나 특정 색상의 항목을 선택하지 마세요. 규칙은 type 및 hue로 지정되므로 나중에 나타나는 개체를 포함하여 모든 적합한 개체에 적용됩니다. 설정 후 SelectIgnoreList를 통해 다이얼링을 활성화하세요.

<a name="uo-addignorelist-매개변수"></a>
### 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip") 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도, serial 컨테이너의 이름도, FindList의 이름도 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile. 예를 들어 0x0EED는 금, 0x0191은 여성 인체입니다. 숫자 또는 숫자 문자열("0x0EED", "3821"); -1/기타 부정/0xFFFF - 모든 type. 65535보다 큰 값은 허용되지 않습니다. 여러 type의 경우 여러 규칙을 추가하세요.
- `color` - 색조: 0 - 무색만, 0x0044 - 정확한 색상의 예; 부정 또는 0xFFFF - 모두. 65535보다 큰 값은 허용되지 않습니다. 추가에서 기본값은 1입니다. 하나의 규칙 내에서 유형과 hue은 AND 조건으로 연결됩니다. 다른 규칙 - 또는.

<a name="uo-addignorelist-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 확인 =true 없이 별도의 줄에 사용하세요. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

<a name="uo-addignorelist-동작"></a>
### 동작

- 현재 선택된 목록에 관계없이 FIRST 인수로 지정된 목록에 추가합니다. 반복되는 수치적으로 동일한 쌍은 중복되지 않습니다.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 Ignore에는 특정 serial 규칙이 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 개체는 계속 표시되고 직접 UseObject/MoveItem에 액세스할 수 있습니다. 이는 Hide 또는 행위 금지가 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 하나의 명명된 목록이 활성화되어 있으며 초기에는 기본값입니다. AddIgnoreList는 자동으로 선택되지 않습니다. SelectIgnoreList("")은 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마세요.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 항목 GetMobiles, GetWorldItems, UseType을 고려합니다. WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true(제공된 경우)는 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 동사 FindMobile(human,near,...) 는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial-예외를 제거합니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.

<a name="uo-addignorelist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-addignorelist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="uo-addignorelist-1-지상-탐색-시-모든-골드-스택-건너뛰기---직접-스크립트"></a>
#### 1. 지상 탐색 시 모든 골드 스택 건너뛰기 - 직접 스크립트

**매개변수와 실행 흐름:**

- loot_skip — 이름을 설정합니다. 누락된 색상은 hue를 의미합니다. FindType는 16진수 문자열 ID 또는 빈 문자열을 반환합니다. 여기서 결과는 next_loot에 저장되고 항목은 이동되지 않습니다. 토지를 검색하면 mobile도 찾을 수 있습니다.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-2-한-가지-색상의-가운만-제외---스크립트-기능"></a>
#### 2. 한 가지 색상의 가운만 제외 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x1F03 - graphic 로브; 0x0044는 보호된 색상의 예입니다. 또 다른 hue의 Robu 검색이 가능합니다. 이는 알려진 ID에 의한 직접적인 MoveItem가 아닌 필터링 검색을 통한 선택으로부터 보호됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-3-두-개의-독립적인-세트를-만들고-하나스크립트-클래스를-포함합니다"></a>
#### 3. 두 개의 독립적인 세트를 만들고 하나(스크립트 클래스)를 포함합니다.

**매개변수와 실행 흐름:**

- 규칙은 두 목록 모두에 저장됩니다. 금과 로브를 동시에 제외하려면 동일한 목록에 type를 모두 추가하세요.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

---

<a name="uo-clearbadlocationlist"></a>
## UO.ClearBadLocationList

[Українська](UO-Topic-search#uo-clearbadlocationlist) · [Русский](RU-UO-Topic-search#uo-clearbadlocationlist) · [English](EN-UO-Topic-search#uo-clearbadlocationlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadlocationlist) · [Français](FR-UO-Topic-search#uo-clearbadlocationlist) · [Italiano](IT-UO-Topic-search#uo-clearbadlocationlist) · [Español](ES-UO-Topic-search#uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) · [日本語](JA-UO-Topic-search#uo-clearbadlocationlist) · [한국어](KO-UO-Topic-search#uo-clearbadlocationlist)

<a name="uo-clearbadlocationlist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearBadLocationList();
```

SetBadLocation에 의해 저장된 모든 쌍을 삭제합니다.

<a name="uo-clearbadlocationlist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clearbadlocationlist-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

<a name="uo-clearbadlocationlist-동작"></a>
### 동작

- 서버의 지도, 캐릭터, 장애물은 변경되지 않습니다. 애플리케이션 런타임 목록만 지워집니다.
- 이미 수신된 경로 배열과 운행 경로 금지 스냅샷은 변경되지 않습니다. 새로운 결과를 얻으려면 경로 요청을 반복하거나 이동을 다시 시작하세요. 목록 SetBadObject은 별도로 삭제됩니다.

<a name="uo-clearbadlocationlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clearbadlocationlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-1-목록-지우기---직접-스크립트"></a>
#### 1. 목록 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다.
- 반환 값이 없습니다.

```csharp
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-2-새로운-금지-세트-시작---스크립트-기능"></a>
#### 2. 새로운 금지 세트 시작 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 이전 쌍이 삭제된 다음 새 쌍이 추가됩니다.
- 이는 물리적 장애물이나 클라이언트 카드 변경이 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="uo-clearbadlocationlist-3-청소-후-반복-계산---시나리오-수업"></a>
#### 3. 청소 후 반복 계산 - 시나리오 수업

**매개변수와 실행 흐름:**

- 목표는 동쪽으로 4개 셀, 최적화=true, 정확도=0입니다.
- 삭제 후 빈 배열은 일반적인 장애물이나 검색 제한으로 인해 발생할 수 있습니다.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearbadobjectlist"></a>
## UO.ClearBadObjectList

[Українська](UO-Topic-search#uo-clearbadobjectlist) · [Русский](RU-UO-Topic-search#uo-clearbadobjectlist) · [English](EN-UO-Topic-search#uo-clearbadobjectlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadobjectlist) · [Français](FR-UO-Topic-search#uo-clearbadobjectlist) · [Italiano](IT-UO-Topic-search#uo-clearbadobjectlist) · [Español](ES-UO-Topic-search#uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) · [日本語](JA-UO-Topic-search#uo-clearbadobjectlist) · [한국어](KO-UO-Topic-search#uo-clearbadobjectlist)

<a name="uo-clearbadobjectlist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearBadObjectList();
```

현재 런타임에서 SetBadObject에 의해 추가된 모든 type/hue/radius 규칙을 제거합니다.

<a name="uo-clearbadobjectlist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clearbadobjectlist-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

<a name="uo-clearbadobjectlist-동작"></a>
### 동작

- 매개변수가 없습니다. 목록이 비어 있을 때 다시 전화하는 것이 안전합니다.
- SetBadLocation를 정화하거나 자연적인 장애물을 제거하지 않습니다. 새로운 이동이나 경로 요청은 지워진 목록을 사용합니다. 이전에 시작된 경로는 자체 스냅샷을 저장합니다.

<a name="uo-clearbadobjectlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clearbadobjectlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-1-항목-규칙-재설정---직접-스크립트"></a>
#### 1. 항목 규칙 재설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 통화는 별도의 회선에 녹음됩니다.
- 결과 true/false가 없고 삭제된 규칙도 없습니다.

```csharp
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-2-규칙-세트-바꾸기---스크립트-기능"></a>
#### 2. 규칙 세트 바꾸기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 클리어 후에는 모든 색상의 type=0x398C만 추가됩니다.
- Radius=2는 다음 경로에서 적합한 항목 주변의 5×5 사각형을 제외합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="uo-clearbadobjectlist-3-응용-프로그램-금지를-완전히-재설정한-후-경로-다시-계산---스크립트-클래스"></a>
#### 3. 응용 프로그램 금지를 완전히 재설정한 후 경로 다시 계산 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 목록은 독립적입니다. 두 명령 모두 모두 재설정하기 위해 호출됩니다.
- 동쪽에 있는 세 개의 사각형은 표적의 예입니다. 지도 통행성, 고도 및 검색 제한은 유지됩니다. 빈 배열은 여전히 ​​유효한 결과입니다.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-clearfindlist"></a>
## UO.ClearFindList

[Українська](UO-Topic-search#uo-clearfindlist) · [Русский](RU-UO-Topic-search#uo-clearfindlist) · [English](EN-UO-Topic-search#uo-clearfindlist) · [Deutsch](DE-UO-Topic-search#uo-clearfindlist) · [Français](FR-UO-Topic-search#uo-clearfindlist) · [Italiano](IT-UO-Topic-search#uo-clearfindlist) · [Español](ES-UO-Topic-search#uo-clearfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearfindlist) · [日本語](JA-UO-Topic-search#uo-clearfindlist) · [한국어](KO-UO-Topic-search#uo-clearfindlist)

<a name="uo-clearfindlist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

현재 런타임의 명명된 검색 세트 하나 또는 모든 세트 AddFindList의 정의를 제거합니다. 규칙이 쌓이는 것을 방지하기 위해 필터를 재구성하기 전에 사용됩니다.

<a name="uo-clearfindlist-매개변수"></a>
### 매개변수

- `list` — 규칙 세트의 이름(예: "loot") | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이는 serial 컨테이너나 발견된 항목의 배열이 아닙니다. 인수가 누락되면 이 런타임에서 AddFindList의 모든 정의가 제거됩니다.

<a name="uo-clearfindlist-반환값"></a>
### 반환값

void: 반환 값이 없습니다. 호출을 변수에 할당하지 말고 true/1에서 테스트하지 마세요. 정의 상태는 UO.InfoFindList()로 출력될 수 있습니다. 검색 자체는 UO.FindList()을 통해 별도로 시작됩니다.

<a name="uo-clearfindlist-동작"></a>
### 동작

- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- 존재하지 않는 이름은 안전합니다. 아무것도 삭제되지 않습니다. 이 명령은 게임 아이템을 제거하거나 Ignore를 지우거나 이동을 취소하지 않습니다.

<a name="uo-clearfindlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clearfindlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="uo-clearfindlist-1-한-세트-재구성---직접-스크립트"></a>
#### 1. 한 세트 재구성 - 직접 스크립트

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

<a name="uo-clearfindlist-2-계절-세트-교체-예비-유지---스크립트-기능"></a>
#### 2. 계절 세트 교체, 예비 유지 - 스크립트 기능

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

<a name="uo-clearfindlist-3-새-스크립트-모드-전-전체-재설정---스크립트-클래스"></a>
#### 3. 새 스크립트 모드 전 전체 재설정 - 스크립트 클래스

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

---

<a name="uo-clearignorelist"></a>
## UO.ClearIgnoreList

[Українська](UO-Topic-search#uo-clearignorelist) · [Русский](RU-UO-Topic-search#uo-clearignorelist) · [English](EN-UO-Topic-search#uo-clearignorelist) · [Deutsch](DE-UO-Topic-search#uo-clearignorelist) · [Français](FR-UO-Topic-search#uo-clearignorelist) · [Italiano](IT-UO-Topic-search#uo-clearignorelist) · [Español](ES-UO-Topic-search#uo-clearignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearignorelist) · [日本語](JA-UO-Topic-search#uo-clearignorelist) · [한국어](KO-UO-Topic-search#uo-clearignorelist)

<a name="uo-clearignorelist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

검색 예외를 재설정합니다. 이름 포함 - 단 하나의 세트 type/hue. 인수 없음 - 모든 명명된 집합과 Ignore를 통해 추가된 모든 serial. 깨끗한 규칙으로 새로운 정렬을 시작하는 것이 유용합니다.

<a name="uo-clearignorelist-매개변수"></a>
### 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip") 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도, serial 컨테이너의 이름도, FindList의 이름도 아닙니다. 선택 과목. 이 항목이 없다는 것은 활성 목록뿐만 아니라 일반적인 재설정을 의미합니다.

<a name="uo-clearignorelist-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 확인 =true 없이 별도의 줄에 사용하세요. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

<a name="uo-clearignorelist-동작"></a>
### 동작

- ClearIgnoreList("이름")은 결과적으로 DeleteIgnoreList("이름")과 동일합니다. 여기서는 빈 문자열이 허용되지 않습니다. 삭제하지 않고 비활성화하려면 SelectIgnoreList("")를 사용하세요.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 Ignore에는 특정 serial 규칙이 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 개체는 계속 표시되고 직접 UseObject/MoveItem에 액세스할 수 있습니다. 이는 Hide 또는 행위 금지가 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 하나의 명명된 목록이 활성화되어 있으며 초기에는 기본값입니다. AddIgnoreList는 자동으로 선택되지 않습니다. SelectIgnoreList("")은 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마세요.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 항목 GetMobiles, GetWorldItems, UseType을 고려합니다. WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true(제공된 경우)는 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 동사 FindMobile(human,near,...) 는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial-예외를 제거합니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.

<a name="uo-clearignorelist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clearignorelist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="uo-clearignorelist-1-임시-세트를-지우고-나머지는-유지---직접-스크립트"></a>
#### 1. 임시 세트를 지우고 나머지는 유지 - 직접 스크립트

**매개변수와 실행 흐름:**

- 임시로 제거되었으며, 로브는 계속 제외됩니다. 일반 목록 serial은 지워지지 않습니다.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="uo-clearignorelist-2-이전-예외-없이-검색-시작---스크립트-기능"></a>
#### 2. 이전 예외 없이 검색 시작 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수가 없으면 두 가지 유형의 예외가 모두 발생합니다. 이전 변수/배열은 지워지지 않습니다. 새로운 FindType는 결과를 재생성합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearignorelist-3-세트-내용-바꾸기---스크립트-클래스"></a>
#### 3. 세트 내용 바꾸기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 새로운 정렬 규칙이 추가되기 전에 이전 정렬 규칙이 제거되었습니다. 모든 금색과 로브의 0x0044 색상만 추가되었습니다. 별도의 명령 사이에서 다른 스크립트가 중간 상태를 볼 수 있습니다.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

---

<a name="uo-count"></a>
## UO.Count

[Українська](UO-Topic-search#uo-count) · [Русский](RU-UO-Topic-search#uo-count) · [English](EN-UO-Topic-search#uo-count) · [Deutsch](DE-UO-Topic-search#uo-count) · [Français](FR-UO-Topic-search#uo-count) · [Italiano](IT-UO-Topic-search#uo-count) · [Español](ES-UO-Topic-search#uo-count) · [繁體中文](ZH-TW-UO-Topic-search#uo-count) · [日本語](JA-UO-Topic-search#uo-count) · [한국어](KO-UO-Topic-search#uo-count)

<a name="uo-count-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

검색을 수행하고 찾은 항목의 단위를 요약합니다.

<a name="uo-count-매개변수"></a>
### 매개변수

- `type` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `ObjType` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.
- `Color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.
- `container` - Count(type,color,container): my 또는 숫자 -1 - 루트 소유자가 self인 모든 항목(장비 및 중첩 가방 포함) backpack/serial — 지정된 컨테이너의 콘텐츠가 재귀적입니다. UO.Ground(), 명시적 0/"0", ground 또는 1 - 지상에 있는 아이템과 모바일. CountEx에서 숫자 -1 및 0xFFFFFFFF도 지면을 의미하지만 콘크리트 serial는 직접적인 내용만 의미합니다. CountEx는 backpack을 취하고 이름은 AddObject로 지정합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 호출하기 전에 결과 serial를 확인하세요. 명시적인 null은 누락된 컨테이너가 아닌 접지를 선택합니다.
- `Container` - Count(type,color,container): my 또는 숫자 -1 - 루트 소유자가 self인 모든 항목(장비 및 중첩 가방 포함) backpack/serial — 지정된 컨테이너의 콘텐츠가 재귀적입니다. UO.Ground(), 명시적 0/"0", ground 또는 1 - 지상에 있는 아이템과 모바일. CountEx에서 숫자 -1 및 0xFFFFFFFF도 지면을 의미하지만 콘크리트 serial는 직접적인 내용만 의미합니다. CountEx는 backpack을 취하고 이름은 AddObject로 지정합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 호출하기 전에 결과 serial를 확인하세요. 명시적인 null은 누락된 컨테이너가 아닌 접지를 선택합니다.

<a name="uo-count-반환값"></a>
### 반환값

int — 발견된 항목의 최대 합계(1, Amount); 모든 모바일에는 1가 추가됩니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛 수입니다. FindItem, FindCount, FindFullQuantity, GetFoundItems가 동시에 업데이트됩니다.

<a name="uo-count-동작"></a>
### 동작

- Count는 하나 또는 두 개의 인수를 사용하여 장비 및 중첩된 가방을 포함하여 self가 소유한 항목을 검색합니다. CountGround는 일치하는 모바일을 포함하여 항상 토지를 검색하지만 self는 제외합니다.
- Count(type,color,serial)는 중첩된 백을 우회하고, CountEx(type,color,serial) - 직접 콘텐츠만 사용합니다. 제약 조건 FindDistance/FindVertical는 토지에 적용됩니다. Ignore 발견된 물체에 적용됩니다.
- 결과는 이미 받은 컨테이너의 내용물에 따라 달라집니다. 전체 인벤토리에 대한 자동 열기 또는 서버 요청은 없습니다.

<a name="uo-count-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-count-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="uo-count-1-금-단위-계산---직접-스크립트"></a>
#### 1. 금 단위 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED, 색상=-1. 지역 - 배낭; 재귀성 차이 Count/CountEx를 고려하세요.
- 1000 dast 단위=1000에서 한 발, 1가 아님.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-count-2-단위-및-개체-수를-별도로-표시---스크립트-기능"></a>
#### 2. 단위 및 개체 수를 별도로 표시 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindCount는 Count 직후, 다른 검색 전에 읽혀집니다.
- 50 두 개의 스택은 2 아이템과 100 유닛을 생산합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-count-3-수량이-충분한-경우에만-계속-진행---시나리오-수업"></a>
#### 3. 수량이 충분한 경우에만 계속 진행 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100는 이 예에서 단위 임계값입니다.
- 이는 상품 예약이 아닌 스냅샷 확인입니다. 검토 후 전송 사이에 수량은 변경될 수 있습니다.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countex"></a>
## UO.CountEx

[Українська](UO-Topic-search#uo-countex) · [Русский](RU-UO-Topic-search#uo-countex) · [English](EN-UO-Topic-search#uo-countex) · [Deutsch](DE-UO-Topic-search#uo-countex) · [Français](FR-UO-Topic-search#uo-countex) · [Italiano](IT-UO-Topic-search#uo-countex) · [Español](ES-UO-Topic-search#uo-countex) · [繁體中文](ZH-TW-UO-Topic-search#uo-countex) · [日本語](JA-UO-Topic-search#uo-countex) · [한국어](KO-UO-Topic-search#uo-countex)

<a name="uo-countex-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.CountEx(object? arg0, object? arg1, object? arg2);
```

검색을 수행하고 찾은 항목의 단위를 요약합니다.

<a name="uo-countex-매개변수"></a>
### 매개변수

- `type` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `ObjType` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.
- `Color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.
- `container` - Count(type,color,container): my 또는 숫자 -1 - 루트 소유자가 self인 모든 항목(장비 및 중첩 가방 포함) backpack/serial — 지정된 컨테이너의 콘텐츠가 재귀적입니다. UO.Ground(), 명시적 0/"0", ground 또는 1 - 지상에 있는 아이템과 모바일. CountEx에서 숫자 -1 및 0xFFFFFFFF도 지면을 의미하지만 콘크리트 serial는 직접적인 내용만 의미합니다. CountEx는 backpack을 취하고 이름은 AddObject로 지정합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 호출하기 전에 결과 serial를 확인하세요. 명시적인 null은 누락된 컨테이너가 아닌 접지를 선택합니다.
- `Container` - Count(type,color,container): my 또는 숫자 -1 - 루트 소유자가 self인 모든 항목(장비 및 중첩 가방 포함) backpack/serial — 지정된 컨테이너의 콘텐츠가 재귀적입니다. UO.Ground(), 명시적 0/"0", ground 또는 1 - 지상에 있는 아이템과 모바일. CountEx에서 숫자 -1 및 0xFFFFFFFF도 지면을 의미하지만 콘크리트 serial는 직접적인 내용만 의미합니다. CountEx는 backpack을 취하고 이름은 AddObject로 지정합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 호출하기 전에 결과 serial를 확인하세요. 명시적인 null은 누락된 컨테이너가 아닌 접지를 선택합니다.

<a name="uo-countex-반환값"></a>
### 반환값

int — 발견된 항목의 최대 합계(1, Amount); 모든 모바일에는 1가 추가됩니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛 수입니다. FindItem, FindCount, FindFullQuantity, GetFoundItems가 동시에 업데이트됩니다.

<a name="uo-countex-동작"></a>
### 동작

- Count는 하나 또는 두 개의 인수를 사용하여 장비 및 중첩된 가방을 포함하여 self가 소유한 항목을 검색합니다. CountGround는 일치하는 모바일을 포함하여 항상 토지를 검색하지만 self는 제외합니다.
- Count(type,color,serial)는 중첩된 백을 우회하고, CountEx(type,color,serial) - 직접 콘텐츠만 사용합니다. 제약 조건 FindDistance/FindVertical는 토지에 적용됩니다. Ignore 발견된 물체에 적용됩니다.
- 결과는 이미 받은 컨테이너의 내용물에 따라 달라집니다. 전체 인벤토리에 대한 자동 열기 또는 서버 요청은 없습니다.

<a name="uo-countex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-countex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("CountEx: " + Convert.ToString(result));
```

<a name="uo-countex-1-금-단위-계산---직접-스크립트"></a>
#### 1. 금 단위 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED, 색상=-1. 지역 - 배낭; 재귀성 차이 Count/CountEx를 고려하세요.
- 1000 dast 단위=1000에서 한 발, 1가 아님.

```csharp
var units = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countex-2-단위-및-개체-수를-별도로-표시---스크립트-기능"></a>
#### 2. 단위 및 개체 수를 별도로 표시 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindCount는 Count 직후, 다른 검색 전에 읽혀집니다.
- 50 두 개의 스택은 2 아이템과 100 유닛을 생산합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountEx(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countex-3-수량이-충분한-경우에만-계속-진행---시나리오-수업"></a>
#### 3. 수량이 충분한 경우에만 계속 진행 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100는 이 예에서 단위 임계값입니다.
- 이는 상품 예약이 아닌 스냅샷 확인입니다. 검토 후 전송 사이에 수량은 변경될 수 있습니다.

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
        var units = UO.CountEx(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countground"></a>
## UO.CountGround

[Українська](UO-Topic-search#uo-countground) · [Русский](RU-UO-Topic-search#uo-countground) · [English](EN-UO-Topic-search#uo-countground) · [Deutsch](DE-UO-Topic-search#uo-countground) · [Français](FR-UO-Topic-search#uo-countground) · [Italiano](IT-UO-Topic-search#uo-countground) · [Español](ES-UO-Topic-search#uo-countground) · [繁體中文](ZH-TW-UO-Topic-search#uo-countground) · [日本語](JA-UO-Topic-search#uo-countground) · [한국어](KO-UO-Topic-search#uo-countground)

<a name="uo-countground-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

검색을 수행하고 찾은 항목의 단위를 요약합니다.

<a name="uo-countground-매개변수"></a>
### 매개변수

- `type` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `ObjType` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.
- `Color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.

<a name="uo-countground-반환값"></a>
### 반환값

int — 발견된 항목의 최대 합계(1, Amount); 모든 모바일에는 1가 추가됩니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛 수입니다. FindItem, FindCount, FindFullQuantity, GetFoundItems가 동시에 업데이트됩니다.

<a name="uo-countground-동작"></a>
### 동작

- Count는 하나 또는 두 개의 인수를 사용하여 장비 및 중첩된 가방을 포함하여 self가 소유한 항목을 검색합니다. CountGround는 일치하는 모바일을 포함하여 항상 토지를 검색하지만 self는 제외합니다.
- Count(type,color,serial)는 중첩된 백을 우회하고, CountEx(type,color,serial) - 직접 콘텐츠만 사용합니다. 제약 조건 FindDistance/FindVertical는 토지에 적용됩니다. Ignore 발견된 물체에 적용됩니다.
- 결과는 이미 받은 컨테이너의 내용물에 따라 달라집니다. 전체 인벤토리에 대한 자동 열기 또는 서버 요청은 없습니다.

<a name="uo-countground-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-countground-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="uo-countground-1-금-단위-계산---직접-스크립트"></a>
#### 1. 금 단위 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED, 색상=-1. 지역은 캐릭터 옆의 토지입니다.
- 1000 dast 단위=1000에서 한 발, 1가 아님.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countground-2-단위-및-개체-수를-별도로-표시---스크립트-기능"></a>
#### 2. 단위 및 개체 수를 별도로 표시 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindCount는 Count 직후, 다른 검색 전에 읽혀집니다.
- 50 두 개의 스택은 2 아이템과 100 유닛을 생산합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countground-3-수량이-충분한-경우에만-계속-진행---시나리오-수업"></a>
#### 3. 수량이 충분한 경우에만 계속 진행 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100는 이 예에서 단위 임계값입니다.
- 이는 상품 예약이 아닌 스냅샷 확인입니다. 검토 후 전송 사이에 수량은 변경될 수 있습니다.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-deletefindlist"></a>
## UO.DeleteFindList

[Українська](UO-Topic-search#uo-deletefindlist) · [Русский](RU-UO-Topic-search#uo-deletefindlist) · [English](EN-UO-Topic-search#uo-deletefindlist) · [Deutsch](DE-UO-Topic-search#uo-deletefindlist) · [Français](FR-UO-Topic-search#uo-deletefindlist) · [Italiano](IT-UO-Topic-search#uo-deletefindlist) · [Español](ES-UO-Topic-search#uo-deletefindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deletefindlist) · [日本語](JA-UO-Topic-search#uo-deletefindlist) · [한국어](KO-UO-Topic-search#uo-deletefindlist)

<a name="uo-deletefindlist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

지정된 목록, list/type 또는 list/type/color 접두사와 일치하는 모든 정의를 제거합니다. 설정된 규칙의 나머지 부분을 유지하면서 한 가지 유형의 항목 또는 특정 hue를 제거할 수 있습니다.

<a name="uo-deletefindlist-매개변수"></a>
### 매개변수

- `list` — 규칙 세트의 이름(예: "loot") | 없이 문자열을 전달합니다. 이 문자는 레코드 내에서 구분 기호로 사용됩니다. 이름은 대소문자를 구분하지 않습니다. 이는 serial 컨테이너나 발견된 항목의 배열이 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile(serial 아님). 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다. 삭제하려면 필드 텍스트를 비교합니다. 건너뛰면 모든 이름 항목이 삭제됩니다.
- `color` — RGB이 아닌 물체/몸체의 색상입니다. int 0..65535; 0 - 일반 hue 0, -1 또는 0xFFFF - 모두. AddFindList에서 색상을 건너뛰는 것은 검색 시 hue를 의미합니다. 삭제의 경우 와일드카드가 아닌 리터럴 필드입니다. -1는 -1가 명시적으로 저장된 항목만 삭제합니다. 색상을 생략하면 hue에 관계없이 모든 목록/type 항목이 제거됩니다.

<a name="uo-deletefindlist-반환값"></a>
### 반환값

void: 반환 값이 없습니다. 호출을 변수에 할당하지 말고 true/1에서 테스트하지 마세요. 정의 상태는 UO.InfoFindList()로 출력될 수 있습니다. 검색 자체는 UO.FindList()을 통해 별도로 시작됩니다.

<a name="uo-deletefindlist-동작"></a>
### 동작

- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.
- DeleteFindList(list,type,-1)는 2개 매개변수 레코드를 삭제하지 않습니다. AddFindList(list,type): 세 번째 필드가 없습니다. 일치하는 중복 항목은 모두 삭제됩니다. 존재하지 않는 일치는 아무것도 변경하지 않습니다.

<a name="uo-deletefindlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-deletefindlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="uo-deletefindlist-1-동일한-유형의-모든-색상-제외---직접-스크립트"></a>
#### 1. 동일한 유형의 모든 색상 제외 - 직접 스크립트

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

<a name="uo-deletefindlist-2-하나만-제거-hue---스크립트-기능"></a>
#### 2. 하나만 제거 hue - 스크립트 기능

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

<a name="uo-deletefindlist-3-전체-세트-제거-및-교체-생성---스크립트-클래스"></a>
#### 3. 전체 세트 제거 및 교체 생성 - 스크립트 클래스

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

---

<a name="uo-deleteignorelist"></a>
## UO.DeleteIgnoreList

[Українська](UO-Topic-search#uo-deleteignorelist) · [Русский](RU-UO-Topic-search#uo-deleteignorelist) · [English](EN-UO-Topic-search#uo-deleteignorelist) · [Deutsch](DE-UO-Topic-search#uo-deleteignorelist) · [Français](FR-UO-Topic-search#uo-deleteignorelist) · [Italiano](IT-UO-Topic-search#uo-deleteignorelist) · [Español](ES-UO-Topic-search#uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [日本語](JA-UO-Topic-search#uo-deleteignorelist) · [한국어](KO-UO-Topic-search#uo-deleteignorelist)

<a name="uo-deleteignorelist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

전체 명명된 필터 또는 그 안에 있는 선택된 규칙을 제거합니다. 다른 예외는 유지하면서 특정 type 또는 hue를 검색에 다시 허용해야 할 때 사용하세요.

<a name="uo-deleteignorelist-매개변수"></a>
### 매개변수

- `list` — 비어 있지 않은 임의의 이름(예: "loot_skip") 이름은 대소문자를 구분하지 않습니다. 이는 아이템의 이름도, serial 컨테이너의 이름도, FindList의 이름도 아닙니다.
- `type` - 아이템의 그래픽/type 또는 body mobile. 예를 들어 0x0EED은 금, 0x0191은 여성 인체입니다. 숫자 또는 숫자 문자열("0x0EED", "3821"); -1/기타 부정/0xFFFF - 모든 type. 65535보다 큰 값은 허용되지 않습니다. 여러 type의 경우 여러 규칙을 추가하세요. 전송되지 않은 경우 전체 목록을 삭제하십시오. 색상 없이 전달되는 경우 모든 규칙은 정확히 이 type입니다.
- `color` - 색조: 0 - 무색만, 0x0044 - 정확한 색상의 예; 부정 또는 0xFFFF - 모두. 65535보다 큰 값은 허용되지 않습니다. 추가에서 기본값은 1입니다. 하나의 규칙 내에서 유형과 hue은 AND 조건으로 연결됩니다. 다른 규칙 - 또는. 삭제 시 정확한 규칙 마스크를 설정합니다. -1는 모든 개별 색상이 아닌 "모든 색상" 규칙을 제거합니다.

<a name="uo-deleteignorelist-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 확인 =true 없이 별도의 줄에 사용하세요. 이 명령은 로컬 필터를 변경합니다. 항목 수를 반환하지 않으며 서버에 아무 것도 보내지 않습니다.

<a name="uo-deleteignorelist-동작"></a>
### 동작

- 숫자 3821와 문자열 "0x0EED"는 하나의 type을 나타냅니다. 존재하지 않는 규칙을 삭제해도 아무 것도 변경되지 않습니다. 목록 자체를 삭제하더라도 선택한 목록의 이름은 유지됩니다. 텅 비게 됩니다.
- 명명된 목록에는 graphic/type + hue 규칙이 포함되어 있고 일반 Ignore에는 특정 serial 규칙이 포함되어 있습니다. 이들은 서로 다른 필터입니다. 검색이 지원되면 결합됩니다. 개체는 계속 표시되고 직접 UseObject/MoveItem에 액세스할 수 있습니다. 이는 Hide 또는 행위 금지가 아닙니다.
- 목록 이름은 대소문자를 구분하지 않습니다. 가장자리 공간이 제거됩니다. 하나의 명명된 목록이 활성화되어 있으며 초기에는 기본값입니다. AddIgnoreList는 자동으로 선택되지 않습니다. SelectIgnoreList("")은 명명된 필터만 비활성화합니다.
- 규칙은 추가된 후에 업로드된 항목을 포함하여 새로운 검색에 적용됩니다. 이미 수신된 배열과 이전 결과 FindCount는 새로운 검색이 이루어질 때까지 다시 계산되지 않습니다. 모든 것을 제외하려는 경우가 아니면 -1,-1 규칙이 있는 목록을 선택하지 마세요.
- 필터는 FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx 및 확장 선택 항목 GetMobiles, GetWorldItems, UseType을 고려합니다. WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true(제공된 경우)는 serial 및 type/hue를 모두 우회합니다. 인수가 없는 전체 열거형 GetContent/GetEquipment, GetWorldItems() 및 동사 FindMobile(human,near,...) 는 이러한 규칙을 사용하지 않습니다.
- GetIgnoreList는 명시적으로 추가된 serial만 반환합니다. 명명된 목록의 행은 이 배열에 포함되지 않습니다. IgnoreReset는 전체 serial 필터를 지우고, IgnoreOff(serial)는 하나의 serial-예외를 제거합니다. 명명된 규칙은 유지됩니다. 인수가 없는 ClearIgnoreList()는 두 보기를 모두 지웁니다.
- 상태는 클라이언트 프로필 스크립트의 일반 상태에 속합니다. 변경 사항은 이 상태의 다른 스크립트에 영향을 미칩니다. 설정은 저장된 스냅샷에 포함됩니다. 규칙을 변경한 후 다른 스크립트는 이미 이전에 찍은 스냅샷으로 검색을 수행할 수 있습니다. 다음 검색에서는 업데이트가 표시됩니다.

<a name="uo-deleteignorelist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-deleteignorelist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="uo-deleteignorelist-1-전체-세트-삭제---직접-스크립트"></a>
#### 1. 전체 세트 삭제 - 직접 스크립트

**매개변수와 실행 흐름:**

- 임시만 삭제됩니다. 다른 목록과 Ignore(serial)는 유지됩니다.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="uo-deleteignorelist-2-하나의-type-모든-색상-허용---스크립트-기능"></a>
#### 2. 하나의 type 모든 색상 허용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 두 로브 규칙이 모두 제거되었지만 황금 규칙은 그대로 유지됩니다. 일반 규칙 -1,type-다른 유형이 추가되더라도 자체적으로 제거되지는 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="uo-deleteignorelist-3-정확한-색상-규칙만-제거---스크립트-클래스"></a>
#### 3. 정확한 색상 규칙만 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 68 = 0x0044: 숫자 형태는 동일합니다. 염색되지 않은 로브는 제외됩니다. hue=-1와 함께 type에 대한 규칙도 있는 경우 색상 68는 계속 제외됩니다.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

---

<a name="uo-findanytype"></a>
## UO.FindAnyType

[Українська](UO-Topic-search#uo-findanytype) · [Русский](RU-UO-Topic-search#uo-findanytype) · [English](EN-UO-Topic-search#uo-findanytype) · [Deutsch](DE-UO-Topic-search#uo-findanytype) · [Français](FR-UO-Topic-search#uo-findanytype) · [Italiano](IT-UO-Topic-search#uo-findanytype) · [Español](ES-UO-Topic-search#uo-findanytype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findanytype) · [日本語](JA-UO-Topic-search#uo-findanytype) · [한국어](KO-UO-Topic-search#uo-findanytype)

<a name="uo-findanytype-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindAnyType(object? arg0, object? arg1);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

주어진 graphic 몸체 중 하나와 가장 가까운 로드된 mobile를 찾습니다. 특정 유형의 생물을 검색하는 데 사용됩니다. 이 팀은 상자나 땅에 있는 아이템을 찾지 않습니다. FindType/FindList가 필요합니다.

<a name="uo-findanytype-매개변수"></a>
### 매개변수

- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `type` — serial 및 graphic 객체가 아닌 mobile 본체의 그래픽입니다. 숫자 0..65534 또는 16진수 문자열(예: 0x003B). 여러 값은 OR(숫자 5, 문자열 "5|6") 또는 숫자/숫자 문자열의 단순 배열로 결합됩니다. 평면 배열과 개별 인수를 혼합할 수 있습니다. 값의 순서는 우선순위를 설정하지 않습니다. 숫자가 아닌 토큰은 제외됩니다. 완전히 잘못된 마스크는 아무것도 찾지 못합니다. 중첩 배열은 숫자가 아니며 잘못된 요소로 무시됩니다. 다차원 마스크는 지원되지 않습니다.
- `type2` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type3` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type4` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type5` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type6` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type7` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type8` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type9` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type10` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type11` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type12` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type13` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type14` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type15` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type16` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type17` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type18` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type19` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type20` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type21` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type22` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type23` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type24` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type25` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type26` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type27` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type28` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type29` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type30` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `type31` — 선택적인 추가 마스크 type; type와 같은 모양. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.

<a name="uo-findanytype-반환값"></a>
### 반환값

int - 선택한 mobile의 serial 또는 적합한 항목이 없는 경우 0. 이는 graphic/type, 발견된 개체 수 또는 true/false가 아닌 ID입니다. if (found != 0) { ... }, notfound == true를 사용하세요. 발견된 ID는 UO.AddObject, UO.Attack 또는 UO.Follow로 전달될 수 있지만 각 게임 작업은 별도로 호출됩니다.

<a name="uo-findanytype-동작"></a>
### 동작

- 검색에서는 클라이언트가 이미 다운로드한 모바일만 읽습니다. 파기된 기록과 Ignore는 제외됩니다. 호출 자체는 대상을 열지 않고, 공격하지 않으며, 대상으로 이동하지 않으며, 서버에 원격 개체를 요청하지 않습니다.
- 거리는 경로 길이가 아닌 기하학적 max(abs(dx),abs(dy))입니다. 근접성이 있다고 해서 벽이 없거나 다른 층에 대한 접근성이 보장되는 것은 아닙니다. 반품 시 상태가 변경될 수 있습니다.
- 생명, 스텔스, 시야는 자동으로 확인되지 않습니다. 중요하다면 GetMobiles를 aliveOnly/visibleOnly와 함께 사용하거나 직접 확인하세요. 적 상태의 서버가 있다고 해서 NPC를 사용할 수 있는 것은 아닙니다.
- FindItem, FindCount 또는 GetFoundItems는 변경되지 않습니다. 이 필드에는 이전 다른 명령의 결과가 포함될 수 있습니다. 반환된 ID를 직접 사용하세요.
- 2에서 32 인수: 거리와 31 마스크 type까지. 평면 배열을 사용하면 더 많은 값을 전달할 수 있습니다. type 이후의 각 값은 여전히 ​​body/type이며 hue 또는 악명이 높습니다.
- 이 명령에는 Z, 악명, 플레이어 인종 또는 의류 클래스 필터가 없습니다. Self은 제외되지 않습니다. 자신의 graphic가 마스크에 포함되어 있고 self가 Ignore에 없으면 0 거리에서 serial를 얻을 수 있습니다.
- 가장 가까운 것을 선택합니다. 더 작은 serial로 동일한 거리가 허용됩니다. -1/any/0xFFFF/구체적인 유형이 없는 빈 마스크는 0를 제공합니다. 이 명령에는 명시적인 type이 하나 이상 필요합니다. 거의 특정 type 와일드카드는 무시됩니다.

<a name="uo-findanytype-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findanytype-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="uo-findanytype-1-원하는-유형의-가장-가까운-생물을-저장하십시오---직접-스크립트"></a>
#### 1. 원하는 유형의 가장 가까운 생물을 저장하십시오 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x003B - body, ID 아님. 반환 생물 - 발견된 특정 mobile의 ID. 팀은 Z, 건강 또는 공격성을 확인하지 않습니다.

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-2-뷰-배열-및-추가-뷰---스크립트-기능"></a>
#### 2. 뷰 배열 및 추가 뷰 - 스크립트 기능

**매개변수와 실행 흐름:**

- 본체와 별도의 0x000C가 결합됩니다. self이 발견되면 이 예에서는 해당 작업을 건너뜁니다. 그는 다음 후보자를 찾고 있지 않습니다. 쿼리 자체에서 self를 제외하려면 해당 필터 GetMobiles를 사용하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-3-가장-가까운-원하는-뷰까지의-거리-반환---스크립트-클래스"></a>
#### 3. 가장 가까운 원하는 뷰까지의 거리 반환 - 스크립트 클래스

**매개변수와 실행 흐름:**

- body - graphic, 반경 - 검색 제한 X/Y. 도우미는 거리 또는 자체 코드 -1를 반환합니다. UO.FindAnyType 자체는 serial 또는 0를 반환합니다.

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findatcoord"></a>
## UO.FindAtCoord

[Українська](UO-Topic-search#uo-findatcoord) · [Русский](RU-UO-Topic-search#uo-findatcoord) · [English](EN-UO-Topic-search#uo-findatcoord) · [Deutsch](DE-UO-Topic-search#uo-findatcoord) · [Français](FR-UO-Topic-search#uo-findatcoord) · [Italiano](IT-UO-Topic-search#uo-findatcoord) · [Español](ES-UO-Topic-search#uo-findatcoord) · [繁體中文](ZH-TW-UO-Topic-search#uo-findatcoord) · [日本語](JA-UO-Topic-search#uo-findatcoord) · [한국어](KO-UO-Topic-search#uo-findatcoord)

<a name="uo-findatcoord-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

현재 지도의 정확한 X/Y 타일 하나에서 로드된 세계 객체를 검색합니다.

<a name="uo-findatcoord-매개변수"></a>
### 매개변수

- `X` — 수평 세계 좌표, int 0..65535. 필수적인; 이는 컨테이너 창 픽셀이 아닙니다.
- `Y`는 수직 세계 좌표, int 0..65535입니다. 필수의. Z, 지도, type 또는 반경에 대한 추가 옵션은 없습니다.

<a name="uo-findatcoord-반환값"></a>
### 반환값

int - serial 해당 클라이언트의 결과 목록에서 첫 번째로 일치하는 항목입니다. 0: 일치 항목 없음, 문자 누락/삭제 또는 0..65535 외부 좌표. 이는 type, 수량 또는 bool가 아닌 개체의 ID입니다. 모든 32 비트가 저장됩니다. != 0를 확인하세요. == true이 아니고 > 0이 아닙니다. 동일한 ID이 FindItem()에 기록됩니다.

<a name="uo-findatcoord-동작"></a>
### 동작

- 이 셀에 있는 캐릭터 자신을 포함하여 지상과 모바일에 있는 삭제되지 않은 아이템을 확인합니다. 컨테이너 및 착용 아이템의 내용물은 제외됩니다. 해당 아이템의 X/Y는 세계 좌표로 간주될 수 없습니다. 일련번호는 목록 Ignore에서 제외됩니다.
- 주어진 X/Y의 모든 높이 Z가 적합합니다. FindDistance 및 FindVertical는 이 검색을 정확한 셀로 제한하지 않습니다. 현재 세계의 로드된 객체만 표시됩니다. 풍경, 정적 및 기타 지도는 로드되지 않습니다. 패킷이 전송되지 않고, 대상이 열리지 않으며, 항목이 이동되지 않습니다.
- 각 호출은 먼저 이전 검색을 지웁니다. FindCount()는 개체 수를 계산하고, FindFullQuantity()는 스택의 단위를 합산하고(모바일은 1개 추가), GetFoundItems()는 찾은 항목을 반환합니다 serial. 항목이 먼저 검색된 다음 모바일이 검색됩니다. 컬렉션 내에서는 현재 열거 순서가 적용됩니다. 결과를 대체하는 다음 검색을 위해 목록을 저장합니다.
- 위의 선택 순서와 필터는 이 클라이언트의 구현을 설명합니다.

<a name="uo-findatcoord-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findatcoord-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="uo-findatcoord-1-하나-받기-id---직접-스크립트"></a>
#### 1. 하나 받기 ID - 직접 스크립트

**매개변수와 실행 흐름:**

- 1445 및 1690는 전 세계 X/Y의 예입니다. 이를 셀로 교체하세요. ID는 하나를 저장합니다 serial; HEX는 16진수로 출력합니다. != 0 수량이 아닌 결과가 있는지 확인합니다.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findatcoord-2-모든-개체를-문자-사각형으로-보기---스크립트-기능"></a>
#### 2. 모든 개체를 문자 사각형으로 보기 - 스크립트 기능

**매개변수와 실행 흐름:**

- x/y는 문자에서 읽혀집니다. ids는 현재 검색 목록을 저장합니다. 각 ID는 전체 스택을 포함하여 하나의 개체를 나타냅니다. GetType(id)는 graphic/body를 읽습니다. 항목이 선택되거나 사용되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findatcoord-3-전체-기능-countgraphicat---스크립트-클래스"></a>
#### 3. 전체 기능 CountGraphicAt - 스크립트 클래스

**매개변수와 실행 흐름:**

- CountGraphicAt(x, y, graphic)는 셀을 한 번 검색하고 저장된 ID를 반복하며 원하는 그래픽이 포함된 개체의 수를 셉니다. graphic=0x0EED – 금. true/false가 아닌 개체/스택의 개수가 반환됩니다. 개체/스택의 개수가 반환되지 않습니다. 하나의 스택이 하나를 만듭니다. 이 기능은 Main 다음에 완전히 정의됩니다.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findbynotoriety"></a>
## UO.FindByNotoriety

[Українська](UO-Topic-search#uo-findbynotoriety) · [Русский](RU-UO-Topic-search#uo-findbynotoriety) · [English](EN-UO-Topic-search#uo-findbynotoriety) · [Deutsch](DE-UO-Topic-search#uo-findbynotoriety) · [Français](FR-UO-Topic-search#uo-findbynotoriety) · [Italiano](IT-UO-Topic-search#uo-findbynotoriety) · [Español](ES-UO-Topic-search#uo-findbynotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [日本語](JA-UO-Topic-search#uo-findbynotoriety) · [한국어](KO-UO-Topic-search#uo-findbynotoriety)

<a name="uo-findbynotoriety-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindByNotoriety(object? arg0, object? arg1);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

지정된 악명 상태 중 하나와 가장 가까운 다른 문자/NPC를 찾습니다. 먼저 적, 아군 또는 관찰된 대상을 선택한 다음 공격할지 아니면 따라갈지 별도로 결정해야 할 때 유용합니다.

<a name="uo-findbynotoriety-매개변수"></a>
### 매개변수

- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `notoriety` — 서버에서 받은 캐릭터와의 관계 상태: 0 — 알 수 없음, 1 — 무죄, 2 — 동맹, 3 — 회색, 4 — 범죄, 5 — 적, 6 — 살인자, 7 - 무적입니다. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(보통 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 NPC/몬스터를 자동으로 선택하는 대신 적을 선택합니다. 실제 값은 서버에 따라 다릅니다. 여러 값은 OR(숫자 5, 문자열 "5|6" 또는 숫자/숫자 문자열의 단순 배열)로 결합됩니다. 평면 배열과 개별 인수를 혼합할 수 있습니다. 값의 순서는 우선순위를 설정하지 않습니다. 숫자가 아닌 토큰은 제외됩니다. 완전히 잘못된 마스크는 아무것도 찾지 못합니다. 중첩 배열은 숫자가 아니며 잘못된 요소로 무시됩니다. 다차원 마스크는 지원되지 않습니다.
- `notoriety2` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety3` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety4` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety5` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety6` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety7` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety8` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety9` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety10` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety11` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety12` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety13` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety14` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety15` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety16` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety17` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety18` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety19` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety20` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety21` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety22` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety23` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety24` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety25` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety26` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety27` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety28` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety29` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety30` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.
- `notoriety31` - 선택적인 추가 악명 마스크; 악명과 같은 형태. OR을 통해 이전 것들과 결합되며 별도의 반경, hue, Z 또는 우선순위를 설정하지 않습니다.

<a name="uo-findbynotoriety-반환값"></a>
### 반환값

int - 선택한 mobile의 serial 또는 적합한 항목이 없는 경우 0. 이는 graphic/type, 발견된 개체 수 또는 true/false가 아닌 ID입니다. if (found != 0) { ... }, notfound == true를 사용하세요. 발견된 ID는 UO.AddObject, UO.Attack 또는 UO.Follow로 전달될 수 있지만 각 게임 작업은 별도로 호출됩니다.

<a name="uo-findbynotoriety-동작"></a>
### 동작

- 검색에서는 클라이언트가 이미 다운로드한 모바일만 읽습니다. 파기된 기록과 Ignore는 제외됩니다. 호출 자체는 대상을 열지 않고, 공격하지 않으며, 대상으로 이동하지 않으며, 서버에 원격 개체를 요청하지 않습니다.
- 거리는 경로 길이가 아닌 기하학적 max(abs(dx),abs(dy))입니다. 근접성이 있다고 해서 벽이 없거나 다른 층에 대한 접근성이 보장되는 것은 아닙니다. 반품 시 상태가 변경될 수 있습니다.
- 생명, 스텔스, 시야는 자동으로 확인되지 않습니다. 중요하다면 GetMobiles를 aliveOnly/visibleOnly와 함께 사용하거나 직접 확인하세요. 적 상태의 서버가 있다고 해서 NPC를 사용할 수 있는 것은 아닙니다.
- FindItem, FindCount 또는 GetFoundItems는 변경되지 않습니다. 이 필드에는 이전 다른 명령의 결과가 포함될 수 있습니다. 반환된 ID를 직접 사용하세요.
- 최소한 두 가지 주장: 거리, 악명. 최대 32: 반경 및 최대 31 마스크. 더 많은 값을 얻으려면 평면 배열을 하나의 인수로 전달하세요. 필터 제거: -1/any/0xFFFF/빈 문자열 또는 빈 배열을 별도로 삭제합니다. 특정 코드가 나란히 나열되어 있으면 제한 사항이 유지됩니다.
- self는 제외됩니다. 차이 Z의 한계로 UO.FindVertical()를 준수합니다. 이 명령에는 매개변수 maxZ가 없습니다. 동일한 경우 항상 가장 가까운 것을 선택합니다(더 작은 것 serial). 악명 이후의 논쟁은 여전히 ​​악명이며 가장 가깝지도 않고 body도 아닙니다.

<a name="uo-findbynotoriety-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findbynotoriety-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindByNotoriety(12, "5|6");
UO.Print("FindByNotoriety: " + Convert.ToString(result));
```

<a name="uo-findbynotoriety-1-가장-가까운-대상을-선택하고-이름을-저장합니다---직접-스크립트"></a>
#### 1. 가장 가까운 대상을 선택하고 이름을 저장합니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 상대는 나중에 사용할 수 있습니다. 이 예는 공격하지 않습니다. 현재 FindVertical는 타겟이 X/Y 방향으로 가까이 있어도 적용됩니다.

```csharp
var found = UO.FindByNotoriety(12, "5|6");
if (Truth(found != 0))
{
    UO.AddObject("opponent", found);
    UO.Print("Selected: " + UO.GetName(found));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-2-배열의-상태-목록과-별도의-코드---스크립트-기능"></a>
#### 2. 배열의 상태 목록과 별도의 코드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 허용되는 적에는 별도의 6가 살인자를 추가합니다. 상태는 우선순위별로 정렬되지 않고 결합됩니다. 이 예에서는 살아있는 채로 발견된 사람에 대한 공격을 요청합니다 mobile; 서버 규칙은 허용되는 사항을 결정합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
    allowed[0] = 5;
    var found = UO.FindByNotoriety(8, allowed, 6);
    if (Truth(found != 0) && !(Truth(UO.IsDead(found))))
    {
        UO.Attack(found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-3-완전한-동일-높이-검색-기능---스크립트-클래스"></a>
#### 3. 완전한 동일 높이 검색 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 반경 — 셀의 반경 X/Y. FindVertical(0)에는 동일한 Z가 필요합니다. 이것은 바닥이나 벽 검사가 아닙니다. 이 함수는 ID/0를 반환하고 마지막으로 스크립트의 다른 부분에 대한 설정을 저장합니다.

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
        var found = FindOpponentAtSameLevel(10);
        if (Truth(found != 0))
        {
            UO.AddObject("same_level", found);
        }

        return null;
    }

    dynamic FindOpponentAtSameLevel(dynamic radius)
    {
        var previous = UO.FindVertical();
        try
        {
            UO.FindVertical(0);
            return UO.FindByNotoriety(radius, "5|6");
        }
        finally
        {
            UO.FindVertical(previous);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findcount"></a>
## UO.FindCount

[Українська](UO-Topic-search#uo-findcount) · [Русский](RU-UO-Topic-search#uo-findcount) · [English](EN-UO-Topic-search#uo-findcount) · [Deutsch](DE-UO-Topic-search#uo-findcount) · [Français](FR-UO-Topic-search#uo-findcount) · [Italiano](IT-UO-Topic-search#uo-findcount) · [Español](ES-UO-Topic-search#uo-findcount) · [繁體中文](ZH-TW-UO-Topic-search#uo-findcount) · [日本語](JA-UO-Topic-search#uo-findcount) · [한국어](KO-UO-Topic-search#uo-findcount)

<a name="uo-findcount-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

ID가 전달되면 지정된 스택에 있는 1의 개수를 읽습니다. 인수가 없는 형식은 마지막 검색의 개체 수라는 별도의 의미를 유지합니다.

<a name="uo-findcount-매개변수"></a>
### 매개변수

- `id` — 특정 개체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 선택적 인수. ID가 전달되면 이 특정 항목의 현재 금액을 읽습니다. finditem 별칭은 첫 번째 검색 결과를 명시적으로 선택합니다. 인수가 없으면 발견된 개체 수가 반환됩니다.

<a name="uo-findcount-반환값"></a>
### 반환값

int: FindCount(id) — 지정된 스택에 있는 단위 수(Amount); 일반적인 단일 항목은 1을 제공하고, 알 수 없거나 제거된 항목, 잘못된 별칭 또는 모바일은 0을 제공합니다. ID가 없는 FindCount()는 마지막 검색의 개체 수입니다. 하나의 스택은 양에 관계없이 하나의 개체로 간주됩니다. 예를 들어, 20, 50 및 100의 3개 스택: FindCount()=3, FindCount(두 번째 스택의 ID)=50, FindFullQuantity()=170.

<a name="uo-findcount-동작"></a>
### 동작

- FindCount(id)는 GetQuantity(id)를 읽는 것과 동일하며 검색을 실행하지 않으며 FindItem/FindCount()/FindFullQuantity/GetFoundItems를 수정하지 않습니다.
- ID는 type가 아닌 특정 항목의 serial를 의미합니다. 변경된 수량은 다음 FindCount(id) 호출 시 반영됩니다. 제거된 품목의 수량은 0입니다. 다른 스택을 자동으로 검색하지 않습니다.
- 인수가 없는 원래 호환성은 유지됩니다. FindCount()는 개체 수를 계산합니다. FindQuantity()는 발견된 스택 하나를 읽고, FindFullQuantity()는 마지막 검색에서 단위를 합산합니다.
- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

<a name="uo-findcount-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findcount-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="uo-findcount-1-id에-의한-특정-스택의-수량---직접-스크립트"></a>
#### 1. ID에 의한 특정 스택의 수량 - 직접 스크립트

**매개변수와 실행 흐름:**

- id=0x40001234는 serial 스택의 예입니다. 항목의 ID를 귀하의 것으로 바꾸세요.
- 50 단위 스택은 50를 반환합니다. 단일 항목 - 1; 알 수 없음 ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="uo-findcount-2-항목-찾기-및-수량-읽기---스크립트-기능"></a>
#### 2. 항목 찾기 및 수량 읽기 - 스크립트 기능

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

<a name="uo-findcount-3-마지막-대상의-수량과-저장된-이름의-수량은-시나리오-클래스입니다"></a>
#### 3. 마지막 대상의 수량과 저장된 이름의 수량은 시나리오 클래스입니다.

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

<a name="uo-findcount-4-금-검색-결과-측정---직접-스크립트"></a>
#### 4. 금 검색 결과 측정 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED – 금; color=-1 — 모든 hue; backpack - 이 형식에는 배낭의 직접적인 내용만 FindType로 표시됩니다.
- int — 발견된 항목/문자 수, 0 일치 항목 없음. 1000 유닛 1개 스택은 하나의 개체로 간주됩니다. 이는 단위의 합이 아닙니다. FindFullQuantity가 필요합니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-findcount-5-품목-및-단위-비교---스크립트-기능"></a>
#### 5. 품목 및 단위 비교 - 스크립트 기능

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

<a name="uo-findcount-6-다음-검색까지-결과-저장---스크립트-클래스"></a>
#### 6. 다음 검색까지 결과 저장 - 스크립트 클래스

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

---

<a name="uo-finddistance"></a>
## UO.FindDistance

[Українська](UO-Topic-search#uo-finddistance) · [Русский](RU-UO-Topic-search#uo-finddistance) · [English](EN-UO-Topic-search#uo-finddistance) · [Deutsch](DE-UO-Topic-search#uo-finddistance) · [Français](FR-UO-Topic-search#uo-finddistance) · [Italiano](IT-UO-Topic-search#uo-finddistance) · [Español](ES-UO-Topic-search#uo-finddistance) · [繁體中文](ZH-TW-UO-Topic-search#uo-finddistance) · [日本語](JA-UO-Topic-search#uo-finddistance) · [한국어](KO-UO-Topic-search#uo-finddistance)

<a name="uo-finddistance-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

기본 수평 검색 반경을 읽거나 수정합니다.

<a name="uo-finddistance-매개변수"></a>
### 매개변수

- `value` - 선택사항 int. 논쟁 없이 - 읽기; 값 - 설정. 값은 0..255 범위로 제한됩니다. 음수는 무제한이 아닌 0가 됩니다. 새 런타임: 18; 복원된 상태에는 다른 값이 포함될 수 있습니다. 분수는 0으로 잘립니다. 숫자 문자열 double/0x도 허용됩니다. 암시적 변환을 피하려면 int를 사용하세요.

<a name="uo-finddistance-반환값"></a>
### 반환값

인수 없음: int는 현재 제한(셀의 거리)이며 찾을 수 없음 ID, 개체 수 또는 bool입니다. 0는 실패가 아닌 제로 한계를 의미합니다. 값 포함: void - 값 없음; 이것은 true/false 또는 이전 설정이 아닙니다. 설치가 완료되면 FindDistance()을 읽어 저장된 값을 알아보세요.

<a name="uo-finddistance-동작"></a>
### 동작

- 거리: 클라이언트 범위의 현재 기준점으로부터 max(abs(dx), abs(dy)); 대각선 정사각형은 1로 계산됩니다. 테두리가 켜져 있습니다. 0의 경우 동일한 X/Y에 있는 개체만 적합합니다. 모바일 이동의 경우 거리는 계단 대기열의 최종 위치를 고려합니다.
- 설정은 현재 스크립트의 런타임에 저장됩니다. 해당 프로시저는 단일 값을 사용합니다. 독립 런타임에는 별도의 설정이 있습니다. 읽기 및 쓰기는 검색을 트리거하지 않으며, FindItem/FindCount/GetFoundItems를 지우고, 패킷을 보내고, 문자를 이동하거나, 멀리 있는 개체를 로드하지 않습니다.
- FindTypeEx 및 FindTypesArrayEx 지상에서 검색할 때는 이러한 제한을 사용하지만 컨테이너 내부에서는 검색하지 않습니다. 나머지 필터는 type, hue, Ignore 및 로드된 객체의 존재 여부입니다. FindAtCoord는 두 가지 제한을 모두 무시합니다. 확장 명령에서는 명시적인 거리/maxZ가 설정을 재정의할 수 있습니다. -1 이러한 매개변수에서는 설정 자체를 -1로 설정하는 것이 아니라 설정을 사용한다는 의미입니다. FindList는 컨테이너를 검색할 때 Z도 필터링합니다. 지정된 컨테이너 예외가 적용되지 않습니다.
- 임시로 검색하기 전에 해당 값을 저장하고 finally로 복원해 보세요. 설치가 자동으로 취소되지 않습니다. 마지막으로 정상적인 완료 및 잡힌 스크립트 오류에 대해 작동합니다. 비상 정지는 청소 장치로 사용할 수 없습니다.

<a name="uo-finddistance-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-finddistance-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="uo-finddistance-1-읽기-설정-및-범위-제한---직접-스크립트"></a>
#### 1. 읽기, 설정 및 범위 제한 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이전 실제 설정을 저장합니다. value:=5는 정상 한계를 설정합니다. 1000는 255까지의 한계를 나타냅니다. Print는 인수 없이 별도의 호출로 결과를 읽습니다. 마지막으로 이전을 복원합니다.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

<a name="uo-finddistance-2-임시-지상-수색---스크립트-기능"></a>
#### 2. 임시 지상 수색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전 호출 코드의 설정을 저장합니다. 5는 FindDistance만 변경됩니다. 두 번째 한도는 동일하게 유지됩니다. 0x0EED - 골드 그래픽, -1 - 모든 hue, Container=-1 - 월드, false - 컨테이너 재귀 없음. id - 하나 serial; != 0 가용성을 확인합니다. FindCount 전체 개체/스택 수를 계산합니다. 최종적으로 결과 목록이 아닌 설정을 복원합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-finddistance-3-전체-기능-countgroundinrange---스크립트-클래스"></a>
#### 3. 전체 기능 CountGroundInRange - 스크립트 클래스

**매개변수와 실행 흐름:**

- CountGroundInRange(graphic, radius, height)는 두 제한을 모두 저장하고, radius=5 및 height=10를 설정하고, graphic=0x0EED를 찾아 FindCount()를 반환합니다. 스택은 하나의 개체로 간주됩니다. 전체 기능은 Main 다음에 제공됩니다. 마지막으로 리턴을 통해 종료하는 경우에도 두 제한을 모두 복원합니다. 검색 결과는 계속 사용 가능합니다.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-findfullquantity"></a>
## UO.FindFullQuantity

[Українська](UO-Topic-search#uo-findfullquantity) · [Русский](RU-UO-Topic-search#uo-findfullquantity) · [English](EN-UO-Topic-search#uo-findfullquantity) · [Deutsch](DE-UO-Topic-search#uo-findfullquantity) · [Français](FR-UO-Topic-search#uo-findfullquantity) · [Italiano](IT-UO-Topic-search#uo-findfullquantity) · [Español](ES-UO-Topic-search#uo-findfullquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findfullquantity) · [日本語](JA-UO-Topic-search#uo-findfullquantity) · [한국어](KO-UO-Topic-search#uo-findfullquantity)

<a name="uo-findfullquantity-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.FindFullQuantity();
```

마지막 검색 스냅샷의 총 단위 수를 읽습니다.

<a name="uo-findfullquantity-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-findfullquantity-반환값"></a>
### 반환값

int — 발견된 항목의 최대 합계(1, Amount); 발견된 각 문자는 1를 추가합니다. 0 일치하는 항목이 없습니다. 50 두 묶음은 100를 산출하고, FindCount는 2을 산출합니다. 지속적으로 업데이트되는 금액이 아닌 검색 당시의 스냅샷입니다.

<a name="uo-findfullquantity-동작"></a>
### 동작

- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

<a name="uo-findfullquantity-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findfullquantity-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findfullquantity-1-금-검색-결과-측정---직접-스크립트"></a>
#### 1. 금 검색 결과 측정 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED – 금; color=-1 — 모든 hue; backpack - 이 형식에는 배낭의 직접적인 내용만 FindType로 표시됩니다.
- int — 발견된 항목의 최대 합계(1, Amount); 발견된 각 문자는 1를 추가합니다. 0 일치하는 항목이 없습니다. 50 두 묶음은 100를 산출하고, FindCount는 2을 산출합니다. 지속적으로 업데이트되는 금액이 아닌 검색 당시의 스냅샷입니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findfullquantity-2-품목-및-단위-비교---스크립트-기능"></a>
#### 2. 품목 및 단위 비교 - 스크립트 기능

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

<a name="uo-findfullquantity-3-다음-검색까지-결과-저장---스크립트-클래스"></a>
#### 3. 다음 검색까지 결과 저장 - 스크립트 클래스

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

---

<a name="uo-finditem"></a>
## UO.FindItem

[Українська](UO-Topic-search#uo-finditem) · [Русский](RU-UO-Topic-search#uo-finditem) · [English](EN-UO-Topic-search#uo-finditem) · [Deutsch](DE-UO-Topic-search#uo-finditem) · [Français](FR-UO-Topic-search#uo-finditem) · [Italiano](IT-UO-Topic-search#uo-finditem) · [Español](ES-UO-Topic-search#uo-finditem) · [繁體中文](ZH-TW-UO-Topic-search#uo-finditem) · [日本語](JA-UO-Topic-search#uo-finditem) · [한국어](KO-UO-Topic-search#uo-finditem)

<a name="uo-finditem-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.FindItem();
```

마지막 정규 검색의 첫 번째 결과의 serial를 읽습니다.

<a name="uo-finditem-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-finditem-반환값"></a>
### 반환값

int - 처음 발견한 객체의 serial/ID, 결과가 없으면 0. 이는 숫자 serial인 반면, FindType는 16진수 문자열 또는 빈 문자열을 반환합니다. type를 반환하지 않습니다.

<a name="uo-finditem-동작"></a>
### 동작

- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

<a name="uo-finditem-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-finditem-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-finditem-1-금-검색-결과-측정---직접-스크립트"></a>
#### 1. 금 검색 결과 측정 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED – 금; color=-1 — 모든 hue; backpack - 이 형식에는 배낭의 직접적인 내용만 FindType로 표시됩니다.
- int - 처음 발견한 객체의 serial/ID, 결과가 없으면 0. 이는 숫자 serial인 반면, FindType는 16진수 문자열 또는 빈 문자열을 반환합니다. type를 반환하지 않습니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="uo-finditem-2-품목-및-단위-비교---스크립트-기능"></a>
#### 2. 품목 및 단위 비교 - 스크립트 기능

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

<a name="uo-finditem-3-다음-검색까지-결과-저장---스크립트-클래스"></a>
#### 3. 다음 검색까지 결과 저장 - 스크립트 클래스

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
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

---

<a name="uo-findlist"></a>
## UO.FindList

[Українська](UO-Topic-search#uo-findlist) · [Русский](RU-UO-Topic-search#uo-findlist) · [English](EN-UO-Topic-search#uo-findlist) · [Deutsch](DE-UO-Topic-search#uo-findlist) · [Français](FR-UO-Topic-search#uo-findlist) · [Italiano](IT-UO-Topic-search#uo-findlist) · [Español](ES-UO-Topic-search#uo-findlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-findlist) · [日本語](JA-UO-Topic-search#uo-findlist) · [한국어](KO-UO-Topic-search#uo-findlist)

<a name="uo-findlist-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

여러 type/hue에서 다운로드한 항목이나 모바일을 검색합니다. 첫 번째 serial를 문자열로 반환하고 FindItem, FindCount 및 GetFoundItems에 대해 정렬된 전체 결과를 저장합니다.

<a name="uo-findlist-매개변수"></a>
### 매개변수

- `list` — 비어 있지 않은 집합의 이름 AddFindList; 또는 숫자로 구성된 평면 배열 type; 또는 "0x0EED|0x0F7A"와 같이 |, 쉼표, 세미콜론 또는 공백으로 구분된 유형의 문자열입니다. 배열/문자열 유형은 hue를 사용합니다. 배열 내의 [type,hue] 쌍은 지원되지 않습니다. hue의 경우 명명된 세트를 만듭니다. 항목의 순서에 따라 우선순위가 결정됩니다. 항목의 그래픽/type은 serial이 아닌 body mobile입니다. 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다.
- `container` — 기본값 -1: 루트 컨테이너가 문자인 아이템(중첩된 가방 및 장비 포함) "my" = -1. ground, "ground", UO.Ground(), 숫자 0 또는 1 세계 선택: self를 제외한 지상 및 모바일 아이템. 컨테이너의 "backpack" 또는 serial >1 재귀 없이 직접 콘텐츠만 검색합니다. 개체 별칭은 serial로 확인됩니다. 잘못된 별칭은 0를 제공할 수 있으므로 미리 GetSerial로 확인하세요.
- `distance` — max(abs(dx),abs(dy))에 따른 음수가 아닌 셀 반경; 대각선 - 하나의 셀. 검색에 유효함 ground; 컨테이너의 직접적인 내용물은 거리에 의해 제한되지 않습니다. 기본적으로 음수 인수를 사용하면 UO.FindDistance()가 사용됩니다. 0 - 동일 X/Y.
- `notoriety` — 기본값 - 1, 모든 코드. 단일 숫자, 문자열 "5|6" 또는 단순 숫자 배열은 허용되는 휴대폰 코드를 지정합니다. 이 필터를 사용하면 항목이 제외됩니다. 코드: 0 알 수 없음, 1 결백, 2 동맹, 3 회색, 4 범죄자, 5 적, 6 살인자, 7 무적; 관계의 의미는 서버에 의해 결정됩니다. 특정 코드가 없는 빈 마스크 /any/-1는 제한적이지 않습니다. 와일드카드와 코드를 혼합하는 경우 특정 코드에는 제한이 따릅니다. 숫자가 아닌 토큰은 유효한 토큰 옆에 무시됩니다. 잘못된 토큰으로만 구성된 마스크는 아무것도 찾지 못합니다.
- `nearest` — 기본값 false. false/0: 항목 우선순위를 먼저 나열한 다음 우선순위를 낮춥니다 serial. true/1: 거리 우선, 녹화 우선순위, serial 순입니다. 추가 필터가 아닌 주문입니다.
- `maxZ` — Z와 문자 사이에 허용되는 절대 차이가 있습니다. 기본 또는 음수 인수는 UO.FindVertical()입니다. 0는 동일한 Z만 허용합니다. 명시적인 serial 컨테이너 >1의 경우 로드된 컨테이너의 Z를 가져옵니다(아무것도 없으면 Z 항목). 다른 모드의 경우 - Z 후보. Gump에 있는 사물의 좌표는 세계의 높이가 아닙니다.
- `includeIgnored` — 기본적으로 false: 이 런타임의 Ignore에서 serial가 제외됩니다. true/1는 이 검색에만 포함되며 Ignore는 삭제되지 않습니다.

<a name="uo-findlist-반환값"></a>
### 반환값

string: 첫 번째 결과의 16진수-serial(예: "0x40000011") 또는 일치하는 항목이 없는 경우 빈 문자열 ""입니다. 이것은 type이 아닌 ID, bool이 아닌 수량입니다. 결과를 확인하세요 != "", 결과 == true가 아닙니다. 비어 있지 않은 일반적인 쿼리의 경우 FindItem는 동일한 ID 숫자, FindCount() - 개별 객체의 수, GetFoundItems() - 숫자 배열 serial을 저장합니다.

<a name="uo-findlist-동작"></a>
### 동작

- 1 ~ 7 위치 인수; 꼬리만 건너뛸 수 있습니다. maxZ를 지정하려면 앞의 인수를 명시적으로 전달하세요. 검색은 로컬로 로드된 상태를 기반으로 동기식으로 이루어집니다. 즉, 컨테이너를 열지 않고, 콘텐츠를 로드하지 않고, 시선/가용성을 확인하지 않고, 공격하지 않습니다.
- 여러 규칙과 일치하더라도 각 개체는 한 번만 포함됩니다. 우선순위는 일치하는 첫 번째 항목입니다. 알 수 없는 이름은 유형 문자열로 구문 분석을 시도합니다. 읽을 수 없는 type/hue로 인해 변환 오류가 발생합니다.
- 비어 있지 않은 쿼리는 선택 전 이전 FindItem/FindCount/GetFoundItems를 지웁니다. 일치하는 항목이 없으면 빈 결과가 남습니다. 예외: 빈 배열 또는 빈 문자열 목록은 검색하기 전에 ""를 반환하고 이전 결과를 유지합니다. 이러한 호출 후에는 FindCount를 새로운 결과로 간주하지 마세요.
- AddFindList/ClearFindList/DeleteFindList 정의를 변경해도 이미 발견된 세트는 변경되지 않습니다. 이 런타임의 다른 검색은 FindItem 및 전체 배열을 대체하므로 중첩 검색 앞에 GetFoundItems를 저장하세요.
- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.

<a name="uo-findlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="uo-findlist-1-우선순위에-따라-리소스를-선택하고-하나의-스택을-전송---직접-스크립트"></a>
#### 1. 우선순위에 따라 리소스를 선택하고 하나의 스택을 전송 - 직접 스크립트

**매개변수와 실행 흐름:**

- false에서는 더 먼 거리에서도 금이 두 번째 type보다 우선합니다. 반경 2 및 maxZ=5는 후보를 제한합니다. 그들은 물건을 집을 권리를 보장하지 않습니다.
- 이것은 실제 게임 동작입니다. 발견된 첫 번째 개체만 전송됩니다. 결과 MoveItem는 서버가 전체 이동을 확인했다는 의미는 아닙니다.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-2-두-악명-중-가장-가까운-mobile-저장---스크립트-기능"></a>
#### 2. 두 악명 중 가장 가까운 mobile 저장 - 스크립트 기능

**매개변수와 실행 흐름:**

- 7개의 매개변수: 2개의 body, 세계, 반경 12, 코드 5 또는 6, 가장 가까운 것부터, 차이 Z 10 이하, 무시 제외. 선택과 저장만 있습니다. 공격 스크립트는 적절한 조건을 별도로 확인해야 합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-3-배열에서-여러-유형의-주식-계산---스크립트-클래스"></a>
#### 3. 배열에서 여러 유형의 주식 계산 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 변수 유형[1]을 선언하면 이 엔진에서 인덱스 0 및 1가 생성됩니다. 스택 수가 아닌 두 유형의 단위를 합산합니다. backpack 직접 콘텐츠로 제한됩니다. 삽입된 가방은 여기에 포함되지 않습니다.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search#uo-findman) · [Русский](RU-UO-Topic-search#uo-findman) · [English](EN-UO-Topic-search#uo-findman) · [Deutsch](DE-UO-Topic-search#uo-findman) · [Français](FR-UO-Topic-search#uo-findman) · [Italiano](IT-UO-Topic-search#uo-findman) · [Español](ES-UO-Topic-search#uo-findman) · [繁體中文](ZH-TW-UO-Topic-search#uo-findman) · [日本語](JA-UO-Topic-search#uo-findman) · [한국어](KO-UO-Topic-search#uo-findman)

<a name="uo-findman-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? arg0);
dynamic UO.FindMan(object? arg0, object? arg1);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

악명, 거리, 키, 신체 및 hue를 기준으로 serial를 찾습니다. 자동 공격 없이 대상을 미리 선택하는 데 사용됩니다.

<a name="uo-findman-매개변수"></a>
### 매개변수

- `notoriety` — 서버에서 받은 캐릭터와의 관계 상태: 0 — 알 수 없음, 1 — 무죄, 2 — 동맹, 3 — 회색, 4 — 범죄, 5 — 적, 6 — 살인자, 7 - 무적입니다. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(보통 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 NPC/몬스터를 자동으로 선택하는 대신 적을 선택합니다. 실제 값은 서버에 따라 다릅니다.
- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `nearest` - true/1 기본적으로 - 가장 가깝고 거리가 같을수록 더 작습니다 serial; false/0 - 클라이언트 목록에서 가장 먼 것이 아닌 첫 번째입니다.
- `maxZ` — 최대 복근(Z 대상 - 캐릭터의 Z)을 포함하며, Z 세계 단위입니다. 이것은 층수나 셀수 X/Y가 아닙니다. maxZ=4 Z 플레이어 10는 Z 대상 6..14를 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z로 원하는 대상을 제거할 수 있습니다. 작은 차이 Z도 바닥의 접근성을 입증하지 못합니다.
- `body` - 특정 캐릭터의 ID나 착용한 갑옷의 type가 아닌 캐릭터의 신체/NPC 그래픽입니다. 숫자, 16진수 문자열, 문자열 "0x0190|0x0191" 또는 숫자 배열. 0x0190 (400) - 인간 남성; 0x0191 (401) - 여성 인간. 마스크는 두 몸을 하나로 묶습니다. 목록에는 다른 종족, 유령 또는 변신이 자동으로 포함되지 않습니다. 표준 그래픽 신체 유형 표. 음수(기본적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열만 - 모든 본문. 유효한 숫자가 없는 알 수 없는 텍스트는 빈 결과를 생성합니다.
- `color` — mobile 자체의 색상: int 또는 숫자/16진수 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0은 정확히 hue 0이며 어떤 값도 아닙니다. 악명 높은 스트립의 색상이나 옷의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `includeSelf` - true/1는 self에 다른 필터가 적용되도록 허용합니다. false/0는 기본적으로 제외됩니다. Ignore는 self에도 적용됩니다.

<a name="uo-findman-반환값"></a>
### 반환값

int serial 또는 0 결과가 없습니다. 아이디 확인 != 0; bool도 아니고 수량도 아닙니다. FindItem/FindCount/GetFoundItems를 변경하지 않으며 공격을 시작하지 않습니다.

<a name="uo-findman-동작"></a>
### 동작

- 지역 검색: 이미 다운로드한 모바일에만 해당됩니다. Ignore이 고려됩니다. self는 지원하는 명령에서 명시적으로 includeSelf=true를 제외하고는 제외됩니다. 컨테이너와 아이템은 모바일이 아닙니다.
- 조건이 함께 적용됩니다(AND). body/notoriety 내의 유효한 대안은 OR를 통해 결합됩니다. FindItem, FindCount 및 GetFoundItems에서는 검색이 변경되지 않습니다.
- body/notoriety에서 유효한 숫자가 있는 마스크는 다음을 사용합니다. "any|5"는 여전히 5로 제한됩니다. 유효한 숫자 옆에 있는 공백/잘못된 요소는 무시됩니다. 제한이 없으면 -1를 별도로 전달하세요. 이 규칙을 classMask에 적용하지 마세요. 알 수 없는 클래스 이름은 전체 목록을 거부합니다.
- 팀은 세계의 영역을 열지 않으며 목표를 향해 달리지 않으며 경로의 통과 가능성을 확인하지 않습니다. 선택과 서버 처리 사이에 세상의 상태가 바뀔 수 있습니다.
- true 및 1의 전송은 플래그 false 및 0에도 동일합니다. 0이 아닌 다른 숫자도 true로 변환되지만 8/9는 별도의 모드가 아닙니다. 클리어 true/false를 사용하세요.
- 정확한 순서: 악명, 거리, 가장 가까운, maxZ, body, 색상, includeSelf. AttackNearest 및 GetMobiles와 다릅니다.
- 매개변수 classMask, aliveOnly 또는 visibleOnly가 없습니다. 필요한 경우 발견된 ID를 별도로 확인하세요. 모든 살아있는/눈에 보이는 것 중에서 선택하려면 가장 가까운 죽은 것이 다른 것을 가리지 않도록 GetMobiles를 사용하십시오.

<a name="uo-findman-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findman-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findman-1-가장-가까운-동맹국-찾기-및-저장---직접-스크립트"></a>
#### 1. 가장 가까운 동맹국 찾기 및 저장 - 직접 스크립트

**매개변수와 실행 흐름:**

- 2 - 아군, 12 - 반경. 나머지: 가장 가까운=true, maxZ=FindVertical(), 모든 body/hue, self 제외. 팀은 목표물을 저장하기만 하고 공격하지는 않습니다.

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-2-추가-작업-전에-각-조건-지정---스크립트-기능"></a>
#### 2. 추가 작업 전에 각 조건 지정 - 스크립트 기능

**매개변수와 실행 흐름:**

- IsDead 확인은 별도로 수행되었습니다. body는 본문을 지정합니다. bodyHue=-1는 hue로 제한하지 않습니다. 이 팀은 의류로 분류하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-3-특정-hue로-먼저-mobile-찾기---스크립트-클래스"></a>
#### 3. 특정 hue로 먼저 mobile 찾기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 -1는 악명을 비활성화하고, 두 번째 -1는 body를 비활성화합니다. false 세 번째 위치에서는 정렬 기능이 꺼집니다. 마지막 false는 self를 제외합니다. 의류의 색상은 확인되지 않습니다.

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search#uo-findmobile) · [Русский](RU-UO-Topic-search#uo-findmobile) · [English](EN-UO-Topic-search#uo-findmobile) · [Deutsch](DE-UO-Topic-search#uo-findmobile) · [Français](FR-UO-Topic-search#uo-findmobile) · [Italiano](IT-UO-Topic-search#uo-findmobile) · [Español](ES-UO-Topic-search#uo-findmobile) · [繁體中文](ZH-TW-UO-Topic-search#uo-findmobile) · [日本語](JA-UO-Topic-search#uo-findmobile) · [한국어](KO-UO-Topic-search#uo-findmobile)

<a name="uo-findmobile-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

결합 문자열 필터를 사용하여 가장 가까운 로드된 캐릭터/생물을 찾습니다. 플레이어 자신은 제외됩니다.

<a name="uo-findmobile-매개변수"></a>
### 매개변수

- `stateFilter` - 보통 모두/살아있음/죽음; 선택 과목. 구현의 모든 인수는 필터 문자열이므로 하나의 인수에 여러 단어를 결합하는 것이 허용됩니다.
- `rangeFilter` - 일반적으로 모두 / 근거리(0..4) / 중간(5..9) / 원거리(10에서 전체 반경까지). 이 위치에서는 숫자 반경이 허용되지 않습니다. 전체 한도는 UO.FindDistance(value)을 통해 변경됩니다.
- `verticalFilter` - 모두/위/아래. 위: Candidate.Z > self.Z, 아래: Candidate.Z < self.Z. 이것은 바닥이나 Z 수치 공차가 아닙니다.
- `directionOrKind` — 4개의 인수(모두, 북쪽/남쪽/동쪽/서쪽 또는 인간/npc/몹)가 있는 양식의 네 번째 위치입니다. 복합 문자열일 수 있습니다.
- `directionFilter` — 5개의 인수가 있는 양식의 네 번째 위치: 모두 또는 비교 X/Y 북쪽/남쪽/동쪽/서쪽. 이는 보는 방향이 아닌 self를 기준으로 한 위치입니다.
- `kindFilter` - 다섯 번째 위치: all/human/npc/mob. 인간에는 남성과 여성의 신체가 포함됩니다. 0x0190 - 남성 인간, 0x0191 - 여성 인간, 그리고 표준 엘프/가고일 및 유령 신체도 포함됩니다. 전체 목록: 인간. npc - IsNpc 및 인간; 폭도 - IsNpc 인간이 아닙니다. 괴물, 여성이라는 단어는 용납되지 않습니다.

<a name="uo-findmobile-반환값"></a>
### 반환값

int: 하나의 serial mobile 또는 일치하는 항목이 없는 경우 0. 수량도 아니고 배열도 아니고 type도 아니고 bool도 아닙니다. 확인 결과 != 0는 결과가 있음을 의미합니다. 비교 발견 == true는 C#에서 유효하지 않습니다. int는 bool와 비교할 수 없습니다.

<a name="uo-findmobile-동작"></a>
### 동작

- UO.FindMobile: 0 ~ 5 인수에 적용됩니다. 누락된 꼬리 인수가 모두 있습니다. 각 인수에는 공백, 탭, 쉼표, 세미콜론, |로 구분된 한 단어 또는 여러 단어가 포함될 수 있습니다. or +. 모든 조건은 AND을 통해 결합됩니다. 기호 | 여기서는 OR를 의미하지 않습니다.
- 검색은 다운로드된 모바일만 살펴보고 self을 제외하고 거리를 최대(1, UO.FindDistance())로 제한합니다. 거리는 max(abs(dx), abs(dy)) 규칙에 따라 측정됩니다. 대각선 정사각형은 1로 계산됩니다. 움직이는 물체의 경우 거리는 계단의 대기열을 고려할 수 있으며 X/Y/Z 비교는 현재 좌표를 읽습니다.
- 적합한 것 중에서 가장 가까운 것이 선택됩니다. 같은 거리에서 - 더 작음 serial. true/false, 개수 또는 배열 대신 int serial 또는 0를 반환합니다.
- UO.FindMobile는 변경되지 않으며 FindItem/FindCount/GetFoundItems는 Ignore 및 UO.FindVertical에 적용되지 않으며 가시성, 통행성 또는 시선을 확인하지 않습니다. 원격 개체를 이동하거나 대상으로 지정하거나 로드하지 않습니다.
- 숫자 반경/Z/방향, 단어 몬스터, 북동쪽, 북서쪽, 남동쪽, 남서쪽은 필터가 아닙니다. 후보자 확인 시 알 수 없는 단어로 인해 오류가 발생합니다. 후보자가 없을 경우 이 섹션은 실행되지 않을 수 있습니다. 대각선 지역의 경우 북동쪽 등을 결합합니다. 수치 확인을 위해서는 발견된 객체의 속성 또는 UO.GetMobiles()를 사용하세요.

<a name="uo-findmobile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findmobile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="uo-findmobile-1-검색-및-결과-확인---직접-스크립트"></a>
#### 1. 검색 및 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 모두, 모두, 위를 통과함: 개체의 높이가 문자의 Z보다 엄격하게 큽니다. Z과 같으면 적합하지 않습니다.
- 0는 속성을 읽기 전에 처리됩니다. Print는 ID, 이름 및 높이를 표시합니다. 게임 작업이 실행되지 않습니다.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-2-조건과-시간-반경의-조합---스크립트-기능"></a>
#### 2. 조건과 시간 반경의 조합 - 스크립트 기능

**매개변수와 실행 흐름:**

- 18—외부 한계; 살아있는, 가까운, 모든, 모든, 군중은 협력 조건을 설정합니다. 근처는 최대 4, 중간 - 5..9, 멀리는 10까지의 범위를 유지합니다.
- 마지막으로 정상 완료 또는 처리된 오류 시 이전 반경을 반환합니다. 스크립트는 월드 로딩을 ​​확장하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-3-복합-필터를-위한-완전한-기능---스크립트-클래스"></a>
#### 3. 복합 필터를 위한 완전한 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 문자열 "north east"가 도우미에게 전달됩니다. 이는 하나의 요청에 대한 여러 조건이며 서로 다른 목표에 대한 순차적 검색이 아닙니다.
- FindAndDescribe 전체가 선언됩니다. 대상이나 캐릭터를 변경하지 않고 ID/0를 반환합니다.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findmobile-4-생물을-찾아서-정확한-거리를-따로-확인하세요---다이렉트-스크립트"></a>
#### 4. 생물을 찾아서 정확한 거리를 따로 확인하세요 - 다이렉트 스크립트

**매개변수와 실행 흐름:**

- Alive/all/all/all/mob - 5개의 지원 위치. 가장 가까운 결과를 얻은 후 거리 2를 확인합니다.
- 이러한 스크립트는 생물의 경로를 확인하지 않으며 움직이지 않습니다.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search#uo-findnotoriety) · [Русский](RU-UO-Topic-search#uo-findnotoriety) · [English](EN-UO-Topic-search#uo-findnotoriety) · [Deutsch](DE-UO-Topic-search#uo-findnotoriety) · [Français](FR-UO-Topic-search#uo-findnotoriety) · [Italiano](IT-UO-Topic-search#uo-findnotoriety) · [Español](ES-UO-Topic-search#uo-findnotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findnotoriety) · [日本語](JA-UO-Topic-search#uo-findnotoriety) · [한국어](KO-UO-Topic-search#uo-findnotoriety)

<a name="uo-findnotoriety-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

또 다른 mobile를 하나씩 body/type 찾아 악명을 허용합니다. 올바른 태도를 지닌 특정 성격이 필요할 때 적합합니다. 고급 모양을 사용하면 반경, 높이 및 hue를 제한할 수 있습니다. 이것은 공격이 아닌 개체 선택일 뿐입니다.

<a name="uo-findnotoriety-매개변수"></a>
### 매개변수

- `type` — 하나의 본문 숫자 graphic 또는 16진수 문자열; 착용한 아이템의 serial도, type도 아니고 배열도 아닙니다. 0x0190 (400) - 남성 인간, 0x0191 (401) - 여성 인간; 이들은 다른 정밀 필터입니다. 두 body는 별도의 호출이 필요하거나 마스크를 착용한 GetMobiles이 필요합니다. -1 또는 0xFFFF - 모든 신체.
- `notoriety` — 서버에서 받은 캐릭터와의 관계 상태: 0 — 알 수 없음, 1 — 무죄, 2 — 동맹, 3 — 회색, 4 — 범죄, 5 — 적, 6 — 살인자, 7 - 무적입니다. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(보통 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 NPC/몬스터를 자동으로 선택하는 대신 적을 선택합니다. 실제 값은 서버에 따라 다릅니다. 여러 값은 OR(숫자 5, 문자열 "5|6") 또는 숫자/숫자 문자열의 단순 배열로 결합됩니다. 평면 배열과 개별 인수를 혼합할 수 있습니다. 값의 순서는 우선순위를 부여하지 않습니다. 숫자가 아닌 토큰은 제외됩니다. 완전히 잘못된 마스크는 아무것도 찾지 못합니다. 중첩 배열은 숫자가 아니며 잘못된 요소로 무시됩니다. 다차원 마스크는 지원되지 않습니다. 두 개의 인수로 구성된 숫자 형식의 특징: 음수 코드만 필터를 비활성화하고 숫자 0xFFFF는 리터럴 코드로 간주되며 일반적으로 누구도 찾지 않습니다.
- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `nearest` - false/0 기본값: 세계 열거 순서에서 첫 번째 일치, 가장 가깝거나 작은 ID가 보장되지 않습니다. true/1: 가장 가깝고 같으면 더 작음 serial.
- `maxZ` — 최대 복근(Z 대상 - 캐릭터의 Z)을 포함하며, Z 세계 단위입니다. 이것은 층수나 셀수 X/Y가 아닙니다. maxZ=4 Z 플레이어 10는 Z 대상 6..14를 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z로 원하는 대상을 제거할 수 있습니다. 작은 차이 Z도 바닥의 접근성을 입증하지 못합니다.
- `color` — mobile 자체의 색상: int 또는 숫자/16진수 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0은 정확히 hue 0이며 어떤 값도 아닙니다. 악명 높은 스트립의 색상이나 옷의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `container` - 기본적으로 없음: 세계. 지정된 경우 ground/"ground"/UO.Ground(), 숫자 0/1 및 -1/"my"가 이 특정 명령에서 호환되는 세계 지정으로 허용됩니다. 명시적인 serial 컨테이너 또는 "backpack"는 0을 반환합니다. 컨테이너 내부에는 모바일이 없습니다. 사물 검색을 추가하지 않습니다.

<a name="uo-findnotoriety-반환값"></a>
### 반환값

int - 선택한 mobile의 serial 또는 적합한 항목이 없는 경우 0. 이는 graphic/type, 발견된 개체 수 또는 true/false가 아닌 ID입니다. if (found != 0) { ... }, notfound == true를 사용하세요. 발견된 ID는 UO.AddObject, UO.Attack 또는 UO.Follow로 전달될 수 있지만 각 게임 작업은 별도로 호출됩니다.

<a name="uo-findnotoriety-동작"></a>
### 동작

- 검색에서는 클라이언트가 이미 다운로드한 모바일만 읽습니다. 파기된 기록과 Ignore는 제외됩니다. 호출 자체는 대상을 열지 않고, 공격하지 않으며, 대상으로 이동하지 않으며, 서버에 원격 개체를 요청하지 않습니다.
- 거리는 경로 길이가 아닌 기하학적 max(abs(dx),abs(dy))입니다. 근접성이 있다고 해서 벽이 없거나 다른 층에 대한 접근성이 보장되는 것은 아닙니다. 반품 시 상태가 변경될 수 있습니다.
- 생명, 스텔스, 시야는 자동으로 확인되지 않습니다. 중요하다면 GetMobiles를 aliveOnly/visibleOnly와 함께 사용하거나 직접 확인하세요. 적 상태의 서버가 있다고 해서 NPC를 사용할 수 있는 것은 아닙니다.
- 2에서 7 인수. maxZ를 전송하려면 이전 거리와 가장 가까운 거리를 지정해야 합니다. 이 명령의 여러 악명을 얻으려면 두 번째 인수에 단일 마스크 "5|6" 또는 평면 배열을 사용하십시오. 세 번째 인수는 두 번째 상태가 아니라 거리입니다.
- 형식의 중요한 차이점: NUMERIC 악명 호출 브리지.FindNotoriety를 사용하는 두 인수, 이전 FindItem/FindCount/GetFoundItems를 삭제하고 모든 일치 항목을 기록합니다. 두 개의 STRING/ARARY 인수와 3..7 인수가 있는 모든 양식은 동일한 Find* 필드를 유지하면서 ID만 반환합니다. 확장된 쿼리의 결과로 FindCount를 읽지 마세요.
- 모든 양식에서는 self 및 Ignore를 제외하고 Z 제한을 사용합니다. 실시간/가시적 필터가 있으며 시야가 확보되지 않습니다. 일치하는 항목이 반환되지 않습니다 0. 읽을 수 없는 type/distance/maxZ/color로 인해 변환 오류가 발생합니다.

<a name="uo-findnotoriety-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findnotoriety-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findnotoriety-1-적-평판을-가진-남성과-여성을-계산---직접-스크립트"></a>
#### 1. 적 평판을 가진 남성과 여성을 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0190(400)는 남성 인체, 0x0191(401)는 여성 인체입니다. 5 - 적. 각 통화는 1개의 body를 수신합니다. 문자열 0x0190|0x0191는 이 위치에서 지원되지 않습니다. 현재 FindDistance/FindVertical가 사용됩니다.
- 두 번째 호출 이후 FindItem/FindCount/GetFoundItems는 여성의 신체만을 나타냅니다. 첫 번째 수량은 menCount에 저장됩니다. 반환된 남자/여자는 번호가 아닌 첫 번째 serial 또는 0입니다. NPC 이러한 신체가 포함된 경우도 결과에 포함될 수 있습니다. 유령과 다른 종족은 이 두 body에 포함되지 않습니다.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

<a name="uo-findnotoriety-2-두-가지-높이-제한-상태-중-가장-가까운-상태---스크립트-기능"></a>
#### 2. 두 가지 높이 제한 상태 중 가장 가까운 상태 - 스크립트 기능

**매개변수와 실행 흐름:**

- -1 첫 번째 매개변수 — 모든 몸체; -6번째 1 - 모든 hue. ground - 평화. FindCount 이 양식 이후 업데이트되지 않았습니다. 사용이 발견되었습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findnotoriety-3-두-번째-매개변수의-상태-배열---시나리오-클래스"></a>
#### 3. 두 번째 매개변수의 상태 배열 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 배열에는 두 개의 코드가 포함되어 있습니다. 누락된 꼬리 인수는 현재 반경/Z, 가장 가까운=false 및 모든 hue을 의미합니다. 이것은 UO.FindNotoriety(type,5,6) 항목이 아닙니다. 6가 반경이 됩니다.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search#uo-findquantity) · [Русский](RU-UO-Topic-search#uo-findquantity) · [English](EN-UO-Topic-search#uo-findquantity) · [Deutsch](DE-UO-Topic-search#uo-findquantity) · [Français](FR-UO-Topic-search#uo-findquantity) · [Italiano](IT-UO-Topic-search#uo-findquantity) · [Español](ES-UO-Topic-search#uo-findquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findquantity) · [日本語](JA-UO-Topic-search#uo-findquantity) · [한국어](KO-UO-Topic-search#uo-findquantity)

<a name="uo-findquantity-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.FindQuantity();
```

첫 번째 검색 결과에서 현재 수량을 읽습니다.

<a name="uo-findquantity-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-findquantity-반환값"></a>
### 반환값

int - 기존 캐릭터의 경우 serial FindItem, 1, 누락/삭제된 개체의 경우 0인 항목의 현재 금액입니다. 발견된 다른 스택은 누적되지 않습니다. FindFullQuantity과 달리 호출 시 현재 객체에서 수량을 읽습니다.

<a name="uo-findquantity-동작"></a>
### 동작

- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

<a name="uo-findquantity-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findquantity-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findquantity-1-금-검색-결과-측정---직접-스크립트"></a>
#### 1. 금 검색 결과 측정 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED – 금; color=-1 — 모든 hue; backpack - 이 형식에는 배낭의 직접적인 내용만 FindType로 표시됩니다.
- int - 기존 캐릭터의 경우 serial FindItem, 1, 누락/삭제된 개체의 경우 0인 항목의 현재 금액입니다. 발견된 다른 스택은 누적되지 않습니다. FindFullQuantity과 달리 호출 시 현재 객체에서 수량을 읽습니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findquantity-2-품목-및-단위-비교---스크립트-기능"></a>
#### 2. 품목 및 단위 비교 - 스크립트 기능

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

<a name="uo-findquantity-3-다음-검색까지-결과-저장---스크립트-클래스"></a>
#### 3. 다음 검색까지 결과 저장 - 스크립트 클래스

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
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search#uo-findtype) · [Русский](RU-UO-Topic-search#uo-findtype) · [English](EN-UO-Topic-search#uo-findtype) · [Deutsch](DE-UO-Topic-search#uo-findtype) · [Français](FR-UO-Topic-search#uo-findtype) · [Italiano](IT-UO-Topic-search#uo-findtype) · [Español](ES-UO-Topic-search#uo-findtype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtype) · [日本語](JA-UO-Topic-search#uo-findtype) · [한국어](KO-UO-Topic-search#uo-findtype)

<a name="uo-findtype-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 16진수 문자열 serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 이 명령 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.

<a name="uo-findtype-매개변수"></a>
### 매개변수

- `type` - 하나의 graphic 항목 또는 body 문자: 정수 또는 숫자 문자열. 0x0EED - 금; 0x0190 (400) - 인간 남성; 0x0191 (401) - 여성 인간. 하나의 type 0x0190에는 0x0191이 포함되지 않습니다. 두 성별의 문자를 모두 나열하려면 body="0x0190|0x0191"와 함께 GetMobiles를 사용하세요. 마스크는 이 단일 인수 FindType로 전달되지 않습니다. 음수 값 또는 0xFFFF는 유형 필터를 지웁니다.
- `color` - 색조/색상: 정수 또는 숫자 문자열. -1 또는 0xFFFF는 모든 색상을 의미합니다. 0 - 구체적으로 hue 0. 두 인수 형식의 특징: 두 번째 위치의 "ground", "backpack", "my" 줄은 색상 대신 검색 영역을 선택합니다. "my"를 사용하면 로드된 하위 컨테이너를 우회할 수 있습니다.
- `container` - 검색 영역: "ground" - 세계, "backpack" - 배낭의 최상위 레벨, "my" - 짧은 형식의 하위 컨테이너가 로드된 배낭. 컨테이너의 serial 또는 객체의 저장된 이름을 전달할 수도 있습니다. 컨테이너는 자동으로 열리지 않습니다. 인수의 확장된 형식 7~14은 지정된 컨테이너의 직접 콘텐츠를 반복하며 재귀 플래그가 없습니다.
- `range` — 4개 인수 형식의 네 번째 인수: 셀 내 거리. 음수 값은 일반 설정 FindDistance을 사용합니다. 0는 동일한 셀에 일치하는 항목만 남깁니다. 컨테이너에 있는 항목의 경우 세계에서 컨테이너의 위치가 고려됩니다.
- `distance` — 5개 인수 형식의 4 위치에 있는 셀의 거리입니다. -1는 FindDistance을 사용합니다. 0 이상의 숫자는 명시적인 제한을 설정합니다. 이는 경로의 길이가 아닌 검색 반경입니다.
- `recursive` - 5개 인수 형식의 다섯 번째 인수만: 1/true - 로드된 하위 컨테이너에서도 검색, 0/false - 최상위 수준만 검색합니다. 이것은 악명이 아닙니다. 6인수 형식으로 변경하면 위치 5의 의미가 변경됩니다.
- `notoriety` — 인수 형식 6–14에서 5의 위치입니다. 캐릭터 평판: 0 알 수 없음, 1 무고함, 2 아군, 3 공격 가능, 4 범죄자, 5 적, 6 살인자, 7 무적. 숫자, 문자열 "3|6" 또는 값 배열을 전달할 수 있습니다. -1, 0xFFFF 또는 "any"는 필터를 비활성화합니다. 필터가 활성화되면 항목이 제외됩니다. 해당 항목에는 악명이 없습니다.
- `nearest` - 위치 6: 1/true - 가장 가까운 적합한 문자를 선택하고 확장 형식으로 7–14 - 허용되는 유형 중 가장 가까운 후보; 거리가 같으면 serial가 사용됩니다. 0/false는 검색 순서를 유지합니다. 6인수 형식에서는 항목 찾기를 진행할 때 일반 항목 검색 순서를 사용합니다.
- `maxZ` - 위치 7: 자신의 캐릭터와의 최대 절대 Z 높이 차이. 0 - 같은 높이; -1는 FindVertical을 차지합니다. 컨테이너 안에 있는 품목의 경우 컨테이너 높이를 확인합니다. 이것은 층 번호가 아닙니다.
- `mobileOnly` — 위치 8: 1/true — 캐릭터와 몹만 남깁니다. 0/false - 아이템도 허용합니다. 인수가 없으면 false.
- `itemOnly` — 위치 9: 1/true — 개체만 남겨둡니다. 0/false - 문자도 허용됩니다. 누락된 경우 false. 동시에 mobileOnly=true 및 itemOnly=true는 빈 결과를 제공합니다.
- `includeIgnored` — 위치 10: 1/true — IgnoreList의 개체 허용; 0/false - 제외합니다. 기본값은 false입니다. IgnoreList 명령 자체는 변경되지 않습니다.
- `includeSelf` — 위치 11: 1/true — 후보 중에서 자신만의 캐릭터를 허용 mobile; 0/false - 제외됩니다. 기본값은 false입니다. 아이템에는 영향을 미치지 않습니다.
- `aliveOnly` - 위치 12: 1/true - 죽은 문자를 제외합니다. 0/false - 두 상태를 모두 허용합니다. 기본값은 false입니다. 이 필터는 항목 상태를 확인하지 않습니다.
- `visibleOnly` - 위치 13: 1/true - 긍정적인 확인 필요 IsVisible; 0/false - 사용하지 마세요. 기본값은 false입니다. 이 명령은 여전히 ​​클라이언트에 알려진 개체에만 작동합니다.
- `nameMask` — 위치 14: 이름의 텍스트 부분이며 대소문자를 구분하지 않습니다. 문자열 "orc|troll"은 두 가지 일치 중 하나를 허용합니다. 구분 기호는 쉼표나 세미콜론일 수도 있습니다. 빈 문자열("any" 또는 "-1")은 필터를 제거합니다. 이는 정규식이나 *가 포함된 마스크가 아닌 하위 문자열 검색입니다. 인수가 누락되면 필터가 비활성화됩니다.

<a name="uo-findtype-반환값"></a>
### 반환값

string: 예를 들어 "0x40001234"입니다. 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계 수와 혼동하지 마십시오.

<a name="uo-findtype-동작"></a>
### 동작

- 1~14 인수를 갖는 형식이 있지만 이는 임의로 매개변수를 생략한 하나의 긴 서명이 아닙니다. 정확한 구문 행을 선택하십시오. 인수는 위치적으로 전달됩니다.
- 양식 1–5는 일반 검색을 사용하고 FindItem/FindCount/ 결과 목록을 업데이트합니다. 6~14 형식의 경우 반환된 문자열을 직접 사용하세요. 문자 필터링은 별도의 방식으로 수행되며 이러한 공유 값 업데이트를 약속하지 않습니다.
- 짧은 형식의 경우 기본적으로 검색은 재귀 없이 전 세계, 모든 색상, 거리 FindDistance에서 수행됩니다. 문자열 "my"는 하위 컨테이너가 포함된 배낭을 나타내는 특별한 약칭 형태입니다.
- 6개의 인수 형식은 먼저 일치하는 문자를 찾습니다. 악명 필터와 적합한 캐릭터가 없으면 개체 검색이 가능합니다. 7~14 형식은 해결된 후보를 결합하고 추가 필터를 적용합니다.
- 인수 수를 5개에서 6개로 변경하는 것이 특히 중요합니다. 재귀는 악명으로 대체되고 가장 가까운 인수는 여섯 번째 인수가 됩니다. 5 위치의 1 값은 재귀 순회가 아닌 순회를 의미합니다.

<a name="uo-findtype-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findtype-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="uo-findtype-1-배낭-최상층에서-골드를-찾아-부족한-결과를-처리---직접-스크립트"></a>
#### 1. 배낭 최상층에서 골드를 찾아 부족한 결과를 처리 - 직접 스크립트

**매개변수와 실행 흐름:**

- 1: type=0x0EED - 금을 찾고 있습니다.
- 2: 색상=-1 — 모든 hue.
- 3: 컨테이너="backpack" - 배낭에 직접 담긴 내용물만.
- gold는 문자열 serial을 받습니다. gold="" 확인은 누락된 항목과 찾은 항목을 구분합니다. Info(금색)은 정보를 표시합니다. 금은 움직이지 않습니다.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-2-배낭에-담긴-가방에서-항목을-재귀적으로-검색---스크립트-기능"></a>
#### 2. 배낭에 담긴 가방에서 항목을 재귀적으로 검색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1: wantedType에는 graphic 0x0EED이 포함되어 있습니다.
- 2: -1 컬러 필터를 제거합니다.
- 3: "backpack"은 루트 컨테이너를 선택합니다.
- 4: -1는 현재 FindDistance를 사용합니다.
- 5: recursive=1는 하위 컨테이너 순회를 활성화합니다. 이것은 5개의 인수 형식입니다. 서버가 아직 보내지 않은 닫힌 가방의 내용물은 이 방식으로 로드되지 않습니다.
- AddObject는 결과를 확인한 후에만 발견된 serial를found_gold라는 이름으로 저장합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-3-두-가지-평판-중-하나를-가진-가장-가까운-캐릭터-찾기---시나리오-클래스"></a>
#### 3. 두 가지 평판 중 하나를 가진 가장 가까운 캐릭터 찾기 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 1: body=-1는 모든 body을 허용합니다.
- 2: color=-1는 모든 색상을 허용합니다.
- 3: "ground"는 로드된 월드 개체를 의미합니다.
- 4: radius=10는 거리를 10개 셀로 제한합니다.
- 5: 평판="3|6" - 공격 가능하거나 살인자. 재귀적인 것이 아니라 악명 높은 것입니다.
- 6: Nearest=1 가장 가까운 것을 선택하라는 메시지가 표시됩니다. 평판 필터는 항목을 제외합니다. 예시에서는 정보만 표시할 뿐 대상을 공격하지는 않습니다.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findtype-4-14개-매개변수-모두-적절한-이름을-가진-실시간으로-표시되는-몹---직접-스크립트"></a>
#### 4. 14개 매개변수 모두: 적절한 이름을 가진 실시간으로 표시되는 몹 - 직접 스크립트

**매개변수와 실행 흐름:**

- 1 body=-1 및 2hue=-1는 종류와 색상을 제한하지 않습니다.
- 3scope="ground" - 전 세계에서 검색합니다. 4 반경=5 - 5개 셀을 초과할 수 없습니다.
- 5 평판=-1은 모든 악명을 허용합니다. 6 최근접=1 가장 가까운 것을 선택합니다.
- 7 maxZ=16는 최대 16 단위의 절대 높이 차이를 허용합니다.
- 8 mobileOnly=1 항목은 제외됩니다. 9 itemOnly=0는 몹을 금지하지 않습니다.
- 10 includeIgnored=0는 IgnoreList의 효과를 유지합니다.
- 11 includeSelf=0는 해당 캐릭터를 제외합니다.
- 12 aliveOnly=1 및 13 visibleOnly=1 눈에 보이는 후보자를 살려둡니다.
- 14 names="orc|troll"에는 클라이언트에 이미 알려진 이름에 orc 또는 troll 하위 문자열이 필요합니다. 모든 필터는 동시에 실행되어야 합니다.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-5-배낭-검색의-약식---스크립트-기능"></a>
#### 5. 배낭 검색의 약식 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1 wantedType=0x0EED는 금입니다.
- 2 "my"는 두 인수 형식의 특수 문자열입니다. 배낭을 선택하고 재귀 및 모든 색상을 포함합니다. 여기서 두 번째 인수는 hue이 아닙니다.
- 최상위 수준의 경우 "my" 대신 "backpack"를 전달합니다. 세계를 위해 - "ground". 반대로 두 번째 위치의 숫자는 컬러 필터가 됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search#uo-findtypeex) · [Русский](RU-UO-Topic-search#uo-findtypeex) · [English](EN-UO-Topic-search#uo-findtypeex) · [Deutsch](DE-UO-Topic-search#uo-findtypeex) · [Français](FR-UO-Topic-search#uo-findtypeex) · [Italiano](IT-UO-Topic-search#uo-findtypeex) · [Español](ES-UO-Topic-search#uo-findtypeex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypeex) · [日本語](JA-UO-Topic-search#uo-findtypeex) · [한국어](KO-UO-Topic-search#uo-findtypeex)

<a name="uo-findtypeex-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

컨테이너나 지면에서 하나의 그래픽과 색상을 검색하고 찾은 하나를 반환합니다 ID.

<a name="uo-findtypeex-매개변수"></a>
### 매개변수

- `ObjType` - 그래픽/body, serial 항목 아님. 0..65534 - 특정 그래픽; -1 또는 0xFFFF - 모두. 이 클라이언트의 다른 부정적인 int도 필터를 제거합니다.
- `Color` — 항목 개수가 아닌 색상입니다. 0 - 도색되지 않은 개체; -1 또는 0xFFFF - 모든 hue. 다른 네거티브 int도 컬러 필터를 제거합니다.
- `Container` - 접지: UO.Ground(), 0, -1, 0xFFFFFFFF 또는 문자열 ground. 배낭: 문자열 backpack 또는 serial. 10진수/16진수 serial 및 이름 AddObject가 허용됩니다. my는 장비와 부착된 가방을 포함한 캐릭터의 전체 인벤토리를 선택합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 결과 serial를 확인하세요. 명시적인 0는 지면을 선택합니다. 이름 ground/backpack은 명령군마다 다른 숫자 지정보다 더 명확합니다.
- `InSub` - 필수 true/false (1/0). false - 특정 컨테이너의 직접적인 콘텐츠입니다. true – 중첩된 가방도 로드됩니다. 지구에 있어서 재귀는 아무것도 바꾸지 않습니다. my는 이미 캐릭터의 모든 장비를 선택하고 있습니다.

<a name="uo-findtypeex-반환값"></a>
### 반환값

int: serial 로컬 순회 순서에서 첫 번째 일치; 0 일치하는 항목이 없는 경우. graphic, 개수, 배열 또는 bool가 아닙니다. 결과를 확인하세요 != 0, 결과가 아님 == true 또는 결과 == 1. 스택은 하나의 개체로 간주됩니다. 모바일 - 하나의 객체와 하나의 유닛. 순서는 근접성을 의미하지 않으며 검색 간에는 보장되지 않습니다.

<a name="uo-findtypeex-동작"></a>
### 동작

- 네 가지 위치 인수가 모두 필요합니다. 선택적 인수가 없습니다.
- 어스는 이 스크립트의 FindDistance 및 FindVertical를 사용하고 self를 제외하며 적절한 항목과 모바일을 포함합니다. 특정 컨테이너 내에서 검색하면 이러한 거리/높이 제한이 적용되지 않습니다. 두 경우 모두 Ignore 및 파괴된 객체는 제외됩니다.
- 바이패스 전 FindItem, FindCount, FindFullQuantity, GetFoundItems가 클리어됩니다. 그런 다음 이 검색과 관련됩니다. 빈 검색은 0과 빈 배열을 남깁니다. FindFullQuantity는 최대 아이템(1, Amount)을 요약하고, 모바일의 경우 1로 요약합니다. FindQuantity는 현재 수량 FindItem을 읽습니다. 다시 검색한 후에도 이전 목록이 여전히 필요한 경우 GetFoundItems를 저장하세요.
- Bridge는 로드된 항목을 한 번 통과한 다음 Land가 선택된 경우 Mobile을 통과합니다. 유형, 색상 및 하나 이상의 용기가 일치해야 합니다. 여러 조건을 충족하더라도 하나의 개체는 한 번 계산됩니다. 각 조합에 대해 반복되는 완전한 세계 순회는 없습니다.
- 클라이언트가 받은 데이터만 읽습니다. 컨테이너가 열리지 않고, 맵 셀이 로드되지 않으며, 전송이 없습니다. 빈 결과는 서버의 상자가 비어 있다는 것을 증명하지 않습니다. 활성 링크가 필요한 경우 Connected를 확인하세요. 검색 자체가 로컬 상태를 읽습니다.
- 첫 번째 로컬 일치 항목이 여기에 저장됩니다. 알 수 없는 이름은 검색을 배낭으로 전환하지 않습니다. Ground도 0를 허용합니다. FindDistance 기본값 18, 최대 255. 이것이 바로 이 클라이언트의 특징입니다.

<a name="uo-findtypeex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findtypeex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="uo-findtypeex-1-다이렉트-백팩-컨텐츠---다이렉트-스크립트"></a>
#### 1. 다이렉트 백팩 컨텐츠 - 다이렉트 스크립트

**매개변수와 실행 흐름:**

- 0x0EED - 골드, -1 - 모든 hue; backpack/false 중첩된 백은 제외됩니다. 세 줄은 0x가 없는 16진수로 첫 번째 ID, 객체 수 및 객체의 합을 출력합니다. 20 및 50의 두 스택: 개체 2, 단위 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypeex-2-풀타임-지상탐색-기능---스크립트-기능"></a>
#### 2. 풀타임 지상탐색 기능 - 스크립트 기능

**매개변수와 실행 흐름:**

- 반경=5 및 높이=10는 FindGoldNearSelf 내부에서 작동합니다. 마지막으로 반환 또는 오류가 발생하더라도 두 가지 제한을 모두 복원합니다. 이 함수는 serial gold 또는 0를 반환합니다. 출력 전 주요 확인 != 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtypeex-3-컨테이너-이름-및-중첩된-가방---스크립트-클래스"></a>
#### 3. 컨테이너 이름 및 중첩된 가방 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetSerial는 backpack을 허용합니다. 0을 확인하면 무작위 접지 선택이 방지됩니다. AddObject는 ID를 search_bag로 저장합니다. true에는 중첩된 가방이 포함됩니다. GetFoundItems는 별도의 배열을 저장합니다. IsObjectExists는 ID마다 다시 확인합니다.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search#uo-findtypesarrayex) · [Русский](RU-UO-Topic-search#uo-findtypesarrayex) · [English](EN-UO-Topic-search#uo-findtypesarrayex) · [Deutsch](DE-UO-Topic-search#uo-findtypesarrayex) · [Français](FR-UO-Topic-search#uo-findtypesarrayex) · [Italiano](IT-UO-Topic-search#uo-findtypesarrayex) · [Español](ES-UO-Topic-search#uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [日本語](JA-UO-Topic-search#uo-findtypesarrayex) · [한국어](KO-UO-Topic-search#uo-findtypesarrayex)

<a name="uo-findtypesarrayex-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

한 번의 순회에서 다양한 그래픽, 색상 및 컨테이너를 검색하고 찾은 항목 ID을 반환합니다. 전체 목록은 GetFoundItems를 통해 읽습니다.

<a name="uo-findtypesarrayex-매개변수"></a>
### 매개변수

- `ObjTypes` - 그래픽/body, serial 항목 아님. 0..65534 - 특정 그래픽; -1 또는 0xFFFF - 모두. 이 클라이언트의 다른 부정적인 int도 필터를 제거합니다.
- `Colors` — 항목 개수가 아닌 색상입니다. 0 - 도색되지 않은 개체; -1 또는 0xFFFF - 모든 hue. 다른 네거티브 int도 컬러 필터를 제거합니다.
- `Containers` - 접지: UO.Ground(), 0, -1, 0xFFFFFFFF 또는 문자열 ground. 배낭: 문자열 backpack 또는 serial. 10진수/16진수 serial 및 이름 AddObject가 허용됩니다. my는 장비와 부착된 가방을 포함한 캐릭터의 전체 인벤토리를 선택합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 결과 serial를 확인하세요. 명시적인 0는 지면을 선택합니다. 이름 ground/backpack은 명령군마다 다른 숫자 지정보다 더 명확합니다.
- `InSub` - 필수 true/false (1/0). false - 특정 컨테이너의 직접적인 콘텐츠입니다. true – 중첩된 가방도 로드됩니다. 지구에 있어서 재귀는 아무것도 바꾸지 않습니다. my는 이미 캐릭터의 모든 장비를 선택하고 있습니다.

<a name="uo-findtypesarrayex-반환값"></a>
### 반환값

int: serial 로컬 순회 순서에서 첫 번째 일치; 0 일치하는 항목이 없는 경우. graphic, 개수, 배열 또는 bool가 아닙니다. 결과를 확인하세요 != 0, 결과가 아님 == true 또는 결과 == 1. 스택은 하나의 개체로 간주됩니다. 모바일 - 하나의 객체와 하나의 유닛. 순서는 근접성을 의미하지 않으며 검색 간에는 보장되지 않습니다.

<a name="uo-findtypesarrayex-동작"></a>
### 동작

- 배열이 전달되었습니다. 단일 값은 하나의 요소로 구성된 배열로도 처리됩니다. 변수 값[1]을 선언하면 인덱스 0 및 1가 생성됩니다. 각각을 채웁니다. 종류와 색상은 색인별 쌍이 아닌 독립적인 옵션입니다. 임의의 위치에 있는 "모든" 마스크 또는 유형/색상의 빈 배열은 이 필터를 제거합니다. 빈 컨테이너 배열은 캐릭터의 인벤토리를 선택합니다. 컨테이너의 반복과 교차는 ID와 중복되지 않습니다.
- 네 가지 위치 인수가 모두 필요합니다. 선택적 인수가 없습니다.
- 어스는 이 스크립트의 FindDistance 및 FindVertical를 사용하고 self를 제외하며 적절한 항목과 모바일을 포함합니다. 특정 컨테이너 내에서 검색하면 이러한 거리/높이 제한이 적용되지 않습니다. 두 경우 모두 Ignore 및 파괴된 객체는 제외됩니다.
- 바이패스 전 FindItem, FindCount, FindFullQuantity, GetFoundItems가 클리어됩니다. 그런 다음 이 검색과 관련됩니다. 빈 검색은 0과 빈 배열을 남깁니다. FindFullQuantity는 최대 아이템(1, Amount)을 요약하고, 모바일의 경우 1로 요약합니다. FindQuantity는 현재 수량 FindItem을 읽습니다. 다시 검색한 후에도 이전 목록이 여전히 필요한 경우 GetFoundItems를 저장하세요.
- Bridge는 로드된 항목을 한 번 통과한 다음 Land가 선택된 경우 Mobile을 통과합니다. 유형, 색상 및 하나 이상의 용기가 일치해야 합니다. 여러 조건을 충족하더라도 하나의 개체는 한 번 계산됩니다. 각 조합에 대해 반복되는 완전한 세계 순회는 없습니다.
- 클라이언트가 받은 데이터만 읽습니다. 컨테이너가 열리지 않고, 맵 셀이 로드되지 않으며, 전송이 없습니다. 빈 결과는 서버의 상자가 비어 있다는 것을 증명하지 않습니다. 활성 링크가 필요한 경우 Connected를 확인하세요. 검색 자체가 로컬 상태를 읽습니다.
- 첫 번째 로컬 일치 항목이 여기에 저장됩니다. 알 수 없는 이름은 검색을 배낭으로 전환하지 않습니다. Ground도 0를 허용합니다. FindDistance 기본값 18, 최대 255. 이것이 바로 이 클라이언트의 특징입니다.

<a name="uo-findtypesarrayex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findtypesarrayex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="uo-findtypesarrayex-1-지상에-있는-두-개의-그래프---직접-스크립트"></a>
#### 1. 지상에 있는 두 개의 그래프 - 직접 스크립트

**매개변수와 실행 흐름:**

- 유형에는 금 0x0EED 및 흑진주 0x0F7A가 포함됩니다. 하나의 색상=-1 - 모든 hue, 하나의 Ground - 지구. false는 지구상에 아무것도 바꾸지 않습니다. 현재 검색 제한이 적용됩니다. ID, 개체 수와 단위의 합이 출력됩니다.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypesarrayex-2-배낭과-지상의-금---스크립트-기능"></a>
#### 2. 배낭과 지상의 금 - 스크립트 기능

**매개변수와 실행 흐름:**

- 유형 - 금만; 색상 - 모든 hue. 컨테이너 - backpack 및 토지; true에는 중첩된 가방이 포함됩니다. 두 영역 모두의 개체/스택 및 단위가 출력되며 각 개체는 한 번씩 계산됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

<a name="uo-findtypesarrayex-3-결과-목록이-포함된-완전한-함수---스크립트-클래스"></a>
#### 3. 결과 목록이 포함된 완전한 함수 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SearchTypesIn(container,firstType,secondType)는 Array<int>를 반환하는 반면, 내장 명령은 단일 int ID를 반환합니다. 위의 전체 함수는 배열을 채우고 재귀적으로 검색한 후 즉시 GetFoundItems를 복사합니다. 메인은 저장된 ID 각각을 확인하여 출력합니다.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search#uo-findvertical) · [Русский](RU-UO-Topic-search#uo-findvertical) · [English](EN-UO-Topic-search#uo-findvertical) · [Deutsch](DE-UO-Topic-search#uo-findvertical) · [Français](FR-UO-Topic-search#uo-findvertical) · [Italiano](IT-UO-Topic-search#uo-findvertical) · [Español](ES-UO-Topic-search#uo-findvertical) · [繁體中文](ZH-TW-UO-Topic-search#uo-findvertical) · [日本語](JA-UO-Topic-search#uo-findvertical) · [한국어](KO-UO-Topic-search#uo-findvertical)

<a name="uo-findvertical-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindVertical();
void UO.FindVertical(object? arg0);
```

기본 검색에서 허용되는 높이 차이를 읽거나 수정합니다.

<a name="uo-findvertical-매개변수"></a>
### 매개변수

- `value` - 선택사항 int. 논쟁 없이 - 읽기; 값 - 설정. 값은 0..120 범위로 제한됩니다. 음수는 무제한이 아닌 0가 됩니다. 새 런타임: 2; 복원된 상태에는 다른 값이 포함될 수 있습니다. 분수는 0으로 잘립니다. 숫자 문자열 double/0x도 허용됩니다. 암시적 변환을 피하려면 int를 사용하세요.

<a name="uo-findvertical-반환값"></a>
### 반환값

인수 없음: int - 현재 제한(세계 단위의 차이 Z), 찾을 수 없음 ID, 객체 수 또는 bool. 0는 실패가 아닌 제로 한계를 의미합니다. 값 포함: void - 값 없음; 이것은 true/false 또는 이전 설정이 아닙니다. 설치가 완료되면 FindVertical()을 읽어 저장된 값을 알아보세요.

<a name="uo-findvertical-동작"></a>
### 동작

- 높이: abs(object.Z - player.Z), 양방향, 테두리 포함. 0의 경우 동일한 Z만 적합합니다. 이것은 층수나 가로 셀의 개수가 아닙니다.
- 설정은 현재 스크립트의 런타임에 저장됩니다. 해당 프로시저는 단일 값을 사용합니다. 독립 런타임에는 별도의 설정이 있습니다. 읽기 및 쓰기는 검색을 트리거하지 않으며, FindItem/FindCount/GetFoundItems를 지우고, 패킷을 보내고, 문자를 이동하거나, 멀리 있는 개체를 로드하지 않습니다.
- FindTypeEx 및 FindTypesArrayEx 지상에서 검색할 때는 이러한 제한을 사용하지만 컨테이너 내부에서는 검색하지 않습니다. 나머지 필터는 type, hue, Ignore 및 로드된 객체의 존재 여부입니다. FindAtCoord는 두 가지 제한을 모두 무시합니다. 확장 명령에서는 명시적인 거리/maxZ가 설정을 재정의할 수 있습니다. -1 이러한 매개변수에서는 설정 자체를 -1로 설정하는 것이 아니라 설정을 사용한다는 의미입니다. FindList는 컨테이너를 검색할 때 Z도 필터링합니다. 지정된 컨테이너 예외가 적용되지 않습니다.
- 임시로 검색하기 전에 해당 값을 저장하고 finally로 복원해 보세요. 설치가 자동으로 취소되지 않습니다. 마지막으로 정상적인 완료 및 잡힌 스크립트 오류에 대해 작동합니다. 비상 정지는 청소 장치로 사용할 수 없습니다.

<a name="uo-findvertical-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-findvertical-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="uo-findvertical-1-읽기-설정-및-범위-제한---직접-스크립트"></a>
#### 1. 읽기, 설정 및 범위 제한 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이전 실제 설정을 저장합니다. value:=10는 정상 한계를 설정합니다. 1000는 120까지의 한계를 나타냅니다. Print는 인수 없이 별도의 호출로 결과를 읽습니다. 마지막으로 이전을 복원합니다.

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="uo-findvertical-2-임시-지상-수색---스크립트-기능"></a>
#### 2. 임시 지상 수색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전 호출 코드의 설정을 저장합니다. 10는 FindVertical만 변경됩니다. 두 번째 한도는 동일하게 유지됩니다. 0x0EED - 골드 그래픽, -1 - 모든 hue, Container=-1 - 월드, false - 컨테이너 재귀 없음. id - 하나 serial; != 0 가용성을 확인합니다. FindCount 전체 개체/스택 수를 계산합니다. 최종적으로 결과 목록이 아닌 설정을 복원합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findvertical-3-전체-기능-countgroundinrange---스크립트-클래스"></a>
#### 3. 전체 기능 CountGroundInRange - 스크립트 클래스

**매개변수와 실행 흐름:**

- CountGroundInRange(graphic, radius, height)는 두 제한을 모두 저장하고, radius=5 및 height=10를 설정하고, graphic=0x0EED를 찾아 FindCount()를 반환합니다. 스택은 하나의 개체로 간주됩니다. 전체 기능은 Main 다음에 제공됩니다. 마지막으로 리턴을 통해 종료하는 경우에도 두 제한을 모두 복원합니다. 검색 결과는 계속 사용 가능합니다.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search#uo-getfindedlist) · [Русский](RU-UO-Topic-search#uo-getfindedlist) · [English](EN-UO-Topic-search#uo-getfindedlist) · [Deutsch](DE-UO-Topic-search#uo-getfindedlist) · [Français](FR-UO-Topic-search#uo-getfindedlist) · [Italiano](IT-UO-Topic-search#uo-getfindedlist) · [Español](ES-UO-Topic-search#uo-getfindedlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfindedlist) · [日本語](JA-UO-Topic-search#uo-getfindedlist) · [한국어](KO-UO-Topic-search#uo-getfindedlist)

<a name="uo-getfindedlist-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetFindedList(object? arg0);
```

마지막 일반 검색 목록 ID의 복사본을 만듭니다.

<a name="uo-getfindedlist-매개변수"></a>
### 매개변수

- `UserList` — 필수 호환성 인수입니다. 현재 구현에서는 채워지거나 수정되지 않습니다. 목록은 명령의 결과로 반환됩니다. 0를 통과할 수 있습니다. 인수가 없는 형식의 경우 GetFoundItems를 사용하세요.

<a name="uo-getfindedlist-반환값"></a>
### 반환값

배열<int>은 마지막 검색 순서에서 별도의 배열 serial/ID입니다. 일치하는 항목이 없으면 빈 배열입니다. graphic, hue 또는 금액을 포함하지 않습니다. 반환된 배열을 변경해도 저장된 검색 목록은 편집되지 않습니다.

<a name="uo-getfindedlist-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

<a name="uo-getfindedlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getfindedlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfindedlist-1-목록-크기-가져오기---직접-스크립트"></a>
#### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 배낭에 있는 금의 일반적인 FindType는 미리 만들어져 있습니다. UserList=0는 출력 매개변수가 아닙니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfindedlist-2-발견된-모든-항목-탐색-id---스크립트-기능"></a>
#### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 배낭에 있는 금의 일반적인 FindType는 미리 만들어져 있습니다. UserList=0는 출력 매개변수가 아닙니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfindedlist-3-읽기-전에-첫-번째-기록을-확인하세요---스크립트-수업"></a>
#### 3. 읽기 전에 첫 번째 기록을 확인하세요 - 스크립트 수업

**매개변수와 실행 흐름:**

- 배낭에 있는 금의 일반적인 FindType는 미리 만들어져 있습니다. UserList=0는 출력 매개변수가 아닙니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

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
        var items = UO.GetFindedList(0);
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search#uo-getfounditems) · [Русский](RU-UO-Topic-search#uo-getfounditems) · [English](EN-UO-Topic-search#uo-getfounditems) · [Deutsch](DE-UO-Topic-search#uo-getfounditems) · [Français](FR-UO-Topic-search#uo-getfounditems) · [Italiano](IT-UO-Topic-search#uo-getfounditems) · [Español](ES-UO-Topic-search#uo-getfounditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfounditems) · [日本語](JA-UO-Topic-search#uo-getfounditems) · [한국어](KO-UO-Topic-search#uo-getfounditems)

<a name="uo-getfounditems-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetFoundItems();
```

마지막 일반 검색 목록 ID의 복사본을 만듭니다.

<a name="uo-getfounditems-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getfounditems-반환값"></a>
### 반환값

배열<int>은 마지막 검색 순서에서 별도의 배열 serial/ID입니다. 일치하는 항목이 없으면 빈 배열입니다. graphic, hue 또는 금액을 포함하지 않습니다. 반환된 배열을 변경해도 저장된 검색 목록은 편집되지 않습니다.

<a name="uo-getfounditems-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

<a name="uo-getfounditems-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getfounditems-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfounditems-1-목록-크기-가져오기---직접-스크립트"></a>
#### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 배낭에 있는 금의 일반적인 FindType는 미리 만들어져 있습니다. 매개변수가 없습니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfounditems-2-발견된-모든-항목-탐색-id---스크립트-기능"></a>
#### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 배낭에 있는 금의 일반적인 FindType는 미리 만들어져 있습니다. 매개변수가 없습니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getfounditems-3-읽기-전에-첫-번째-기록을-확인하세요---스크립트-수업"></a>
#### 3. 읽기 전에 첫 번째 기록을 확인하세요 - 스크립트 수업

**매개변수와 실행 흐름:**

- 배낭에 있는 금의 일반적인 FindType는 미리 만들어져 있습니다. 매개변수가 없습니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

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
        var items = UO.GetFoundItems();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search#uo-getignorelist) · [Русский](RU-UO-Topic-search#uo-getignorelist) · [English](EN-UO-Topic-search#uo-getignorelist) · [Deutsch](DE-UO-Topic-search#uo-getignorelist) · [Français](FR-UO-Topic-search#uo-getignorelist) · [Italiano](IT-UO-Topic-search#uo-getignorelist) · [Español](ES-UO-Topic-search#uo-getignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getignorelist) · [日本語](JA-UO-Topic-search#uo-getignorelist) · [한국어](KO-UO-Topic-search#uo-getignorelist)

<a name="uo-getignorelist-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetIgnoreList();
```

Ignore를 통해 serial 필터에 추가된 특정 ID을 보여줍니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의 명명된 규칙 type/hue은 이 배열에 포함되지 않습니다.

<a name="uo-getignorelist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getignorelist-반환값"></a>
### 반환값

배열<int> - Ignore 목록의 serial(숫자 ID의 오름차순). 목록이 비어 있으면 배열이 비어 있습니다. ID은 세상에 더 이상 존재하지 않을 수도 있습니다. 이는 표시되는 항목 목록이 아닌 검색 규칙입니다.

<a name="uo-getignorelist-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 클라이언트에서 세트는 프로필 스크립트의 일반 상태에 속합니다. 배열은 복사본입니다. IgnoreOff(serial)는 하나의 예외를 지우고, IgnoreReset는 모든 serial를 지웁니다. 선택한 규칙 type/hue은 비활성화되지 않습니다. SelectIgnoreList, DeleteIgnoreList 또는 ClearIgnoreList가 필요합니다. 인수가 없는 GetContent/GetEquipment 및 GetWorldItems에는 이 필터 자체가 적용되지 않습니다.

<a name="uo-getignorelist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getignorelist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getignorelist-1-목록-크기-가져오기---직접-스크립트"></a>
#### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getignorelist-2-발견된-모든-항목-탐색-id---스크립트-기능"></a>
#### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getignorelist-3-읽기-전에-첫-번째-기록을-확인하세요---스크립트-수업"></a>
#### 3. 읽기 전에 첫 번째 기록을 확인하세요 - 스크립트 수업

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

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
        var items = UO.GetIgnoreList();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search#uo-getworlditems) · [Русский](RU-UO-Topic-search#uo-getworlditems) · [English](EN-UO-Topic-search#uo-getworlditems) · [Deutsch](DE-UO-Topic-search#uo-getworlditems) · [Français](FR-UO-Topic-search#uo-getworlditems) · [Italiano](IT-UO-Topic-search#uo-getworlditems) · [Español](ES-UO-Topic-search#uo-getworlditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getworlditems) · [日本語](JA-UO-Topic-search#uo-getworlditems) · [한국어](KO-UO-Topic-search#uo-getworlditems)

<a name="uo-getworlditems-c-시그니처"></a>
### C# 시그니처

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

<a name="uo-getworlditems-매개변수"></a>
### 매개변수

- `type` - 필터링된 형식의 첫 번째 인수: graphic/type, -1 또는 0xFFFF - 모두. 이것은 serial가 아닙니다. 모든 인수가 없으면 필터링하지 않고 별도의 형식을 사용합니다.
- `color` - 색조; 기본값 - 1, 모든 색상. 0xFFFF는 hue도 허용합니다.
- `distance` — X/Y를 따라 있는 셀의 반경입니다. 음수 또는 부재 사용 FindDistance; 0는 동일한 셀을 의미합니다. 컨테이너의 경우 내부 X/Y가 아닌 컨테이너까지의 거리가 확인됩니다.
- `container` - 기본은 접지입니다. ground, 숫자 0/1 및 해당 문자열은 접지되어 있습니다. backpack, my 및 숫자 -1는 배낭의 직접적인 내용입니다. 컨테이너의 일련번호/16진수 문자열/별칭 - 직접적인 내용입니다. self는 부모가 캐릭터인 항목을 선택합니다. 알 수 없는 이름과 사라진 배낭은 땅이 아닌 빈 배열을 제공합니다.
- `nearest` — 기본값 false. true는 거리를 기준으로 정렬한 다음 숫자 serial를 기준으로 정렬합니다. 하나의 컨테이너에 대해 모든 결과의 거리는 동일합니다.
- `maxZ` — self를 기준으로 허용되는 높이 차이. 음수 또는 부재 사용 FindVertical; 0에는 동일한 높이가 필요합니다. 컨테이너에서는 컨테이너 자체의 높이를 사용합니다.

<a name="uo-getworlditems-반환값"></a>
### 반환값

배열<int> - serial/ID 항목(type 아님, 좌표 또는 양). 일치하는 항목이 없는 빈 배열입니다. GetWorldItems()는 Ignore/범위/높이 없이 컨테이너 외부에 로드된 모든 항목을 반환합니다. GetWorldItems(type,...)는 나열된 필터와 Ignore를 사용합니다. NPC/players는 어떤 형태로도 포함되지 않습니다.

<a name="uo-getworlditems-동작"></a>
### 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 사진 FindItem/FindCount/GetFoundItems는 변경되지 않습니다. 팀은 용기를 개봉하거나 동봉된 가방을 통과하지 않습니다.
- 제한을 비활성화하려면 -1만으로는 충분하지 않습니다. 이는 무한 반경이 아닌 현재 설정의 선택입니다. 원하는 음수가 아닌 거리/maxZ를 지정하거나 로드된 모든 토지 항목에 대해 인수 없이 양식을 사용하십시오.

<a name="uo-getworlditems-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getworlditems-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworlditems-1-로드된-모든-토지-항목-수-계산---직접-스크립트"></a>
#### 1. 로드된 모든 토지 항목 수 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수 없음: 필터가 없는 특수 형식입니다.
- 결과가 모든 맵이나 서버 항목을 의미하는 것은 아닙니다. Ignore는 여기에 적용되지 않습니다.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworlditems-2-원하는-유형과-색상에-가장-가까운-스택-찾기---스크립트-기능"></a>
#### 2. 원하는 유형과 색상에 가장 가까운 스택 찾기 - 스크립트 기능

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

<a name="uo-getworlditems-3-배낭의-내용을-직접-계산---스크립트-클래스"></a>
#### 3. 배낭의 내용을 직접 계산 - 스크립트 클래스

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
