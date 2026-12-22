# UO 명령 8

<a name="entry-api-uo-findlist"></a>

[Українська](UO-Commands-09#entry-api-uo-findlist) · [Русский](RU-UO-Commands-09#entry-api-uo-findlist) · [English](EN-UO-Commands-07#entry-api-uo-findlist) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findlist) · [Français](FR-UO-Commands-08#entry-api-uo-findlist) · [Italiano](IT-UO-Commands-07#entry-api-uo-findlist) · [Español](ES-UO-Commands-07#entry-api-uo-findlist) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findlist) · [日本語](JA-UO-Commands-08#entry-api-uo-findlist) · [한국어](KO-UO-Commands-08#entry-api-uo-findlist)

<a name="entry-api-uo-findlist-uofindlist"></a>
## UO.FindList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findlist-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.FindList(object? list);
string UO.FindList(object? list, object? container);
string UO.FindList(object? list, object? container, object? distance);
string UO.FindList(object? list, object? container, object? distance, object? notoriety);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest, object? maxZ);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? includeIgnored);
```

여러 type/hue에서 다운로드한 항목이나 모바일을 검색합니다. 첫 번째 serial를 문자열로 반환하고 FindItem, FindCount 및 GetFoundItems에 대해 정렬된 전체 결과를 저장합니다.

<a name="entry-api-uo-findlist-매개변수"></a>
### 매개변수

- `list` — 비어 있지 않은 집합의 이름 AddFindList; 또는 숫자로 구성된 평면 배열 type; 또는 "0x0EED|0x0F7A"와 같이 |, 쉼표, 세미콜론 또는 공백으로 구분된 유형의 문자열입니다. 배열/문자열 유형은 hue를 사용합니다. 배열 내의 [type,hue] 쌍은 지원되지 않습니다. hue의 경우 명명된 세트를 만듭니다. 항목의 순서에 따라 우선순위가 결정됩니다. 항목의 그래픽/type은 serial이 아닌 body mobile입니다. 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다.
- `container` — 기본값 -1: 루트 컨테이너가 문자인 아이템(중첩된 가방 및 장비 포함) "my" = -1. ground, "ground", UO.Ground(), 숫자 0 또는 1 세계 선택: self를 제외한 지상 및 모바일 아이템. 컨테이너의 "backpack" 또는 serial >1 재귀 없이 직접 콘텐츠만 검색합니다. 개체 별칭은 serial로 확인됩니다. 잘못된 별칭은 0를 제공할 수 있으므로 미리 GetSerial로 확인하세요.
- `distance` — max(abs(dx),abs(dy))에 따른 음수가 아닌 셀 반경; 대각선 - 하나의 셀. 검색에 유효함 ground; 컨테이너의 직접적인 내용물은 거리에 의해 제한되지 않습니다. 기본적으로 음수 인수를 사용하면 UO.FindDistance()가 사용됩니다. 0 - 동일 X/Y.
- `notoriety` — 기본값 - 1, 모든 코드. 단일 숫자, 문자열 "5|6" 또는 단순 숫자 배열은 허용되는 휴대폰 코드를 지정합니다. 이 필터를 사용하면 항목이 제외됩니다. 코드: 0 알 수 없음, 1 결백, 2 동맹, 3 회색, 4 범죄자, 5 적, 6 살인자, 7 무적; 관계의 의미는 서버에 의해 결정됩니다. 특정 코드가 없는 빈 마스크 /any/-1는 제한적이지 않습니다. 와일드카드와 코드를 혼합하는 경우 특정 코드에는 제한이 따릅니다. 숫자가 아닌 토큰은 유효한 토큰 옆에 무시됩니다. 잘못된 토큰으로만 구성된 마스크는 아무것도 찾지 못합니다.
- `nearest` — 기본값 false. false/0: 항목 우선순위를 먼저 나열한 다음 우선순위를 낮춥니다 serial. true/1: 거리 우선, 녹화 우선순위, serial 순입니다. 추가 필터가 아닌 주문입니다.
- `maxZ` — Z와 문자 사이에 허용되는 절대 차이가 있습니다. 기본 또는 음수 인수는 UO.FindVertical()입니다. 0는 동일한 Z만 허용합니다. 명시적인 serial 컨테이너 >1의 경우 로드된 컨테이너의 Z를 가져옵니다(아무것도 없으면 Z 항목). 다른 모드의 경우 - Z 후보. Gump에 있는 사물의 좌표는 세계의 높이가 아닙니다.
- `includeIgnored` — 기본적으로 false: 이 런타임의 Ignore에서 serial가 제외됩니다. true/1는 이 검색에만 포함되며 Ignore는 삭제되지 않습니다.

<a name="entry-api-uo-findlist-반환값"></a>
### 반환값

string: 첫 번째 결과의 16진수-serial(예: "0x40000011") 또는 일치하는 항목이 없는 경우 빈 문자열 ""입니다. 이것은 type이 아닌 ID, bool이 아닌 수량입니다. 결과를 확인하세요 != "", 결과 == true가 아닙니다. 비어 있지 않은 일반적인 쿼리의 경우 FindItem는 동일한 ID 숫자, FindCount() - 개별 객체의 수, GetFoundItems() - 숫자 배열 serial을 저장합니다.

<a name="entry-api-uo-findlist-동작"></a>
### 동작

- 1 ~ 7 위치 인수; 꼬리만 건너뛸 수 있습니다. maxZ를 지정하려면 앞의 인수를 명시적으로 전달하세요. 검색은 로컬로 로드된 상태를 기반으로 동기식으로 이루어집니다. 즉, 컨테이너를 열지 않고, 콘텐츠를 로드하지 않고, 시선/가용성을 확인하지 않고, 공격하지 않습니다.
- 여러 규칙과 일치하더라도 각 개체는 한 번만 포함됩니다. 우선순위는 일치하는 첫 번째 항목입니다. 알 수 없는 이름은 유형 문자열로 구문 분석을 시도합니다. 읽을 수 없는 type/hue로 인해 변환 오류가 발생합니다.
- 비어 있지 않은 쿼리는 선택 전 이전 FindItem/FindCount/GetFoundItems를 지웁니다. 일치하는 항목이 없으면 빈 결과가 남습니다. 예외: 빈 배열 또는 빈 문자열 목록은 검색하기 전에 ""를 반환하고 이전 결과를 유지합니다. 이러한 호출 후에는 FindCount를 새로운 결과로 간주하지 마세요.
- AddFindList/ClearFindList/DeleteFindList 정의를 변경해도 이미 발견된 세트는 변경되지 않습니다. 이 런타임의 다른 검색은 FindItem 및 전체 배열을 대체하므로 중첩 검색 앞에 GetFoundItems를 저장하세요.
- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.

<a name="entry-api-uo-findlist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findlist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="entry-api-uo-findlist-1-우선순위에-따라-리소스를-선택하고-하나의-스택을-전송---직접-스크립트"></a>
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

<a name="entry-api-uo-findlist-2-두-악명-중-가장-가까운-mobile-저장---스크립트-기능"></a>
#### 2. 두 악명 중 가장 가까운 mobile 저장 - 스크립트 기능

**매개변수와 실행 흐름:**

- 7개의 매개변수: 2개의 body, 세계, 반경 12, 코드 5 또는 6, 가장 가까운 것부터, 차이 Z 10 이하, 무시 제외. 선택과 저장만 있습니다. 공격 스크립트는 적절한 조건을 별도로 확인해야 합니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findlist-3-배열에서-여러-유형의-주식-계산---스크립트-클래스"></a>
#### 3. 배열에서 여러 유형의 주식 계산 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 변수 유형[1]을 선언하면 이 엔진에서 인덱스 0 및 1가 생성됩니다. 스택 수가 아닌 두 유형의 단위를 합산합니다. backpack 직접 콘텐츠로 제한됩니다. 삽입된 가방은 여기에 포함되지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findlist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findlist-uofindlistlist--uofindlistany"></a>
#### `UO.FindList(list)` — `UO.FindList(Any)`

**매개변수:** `list` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](KO-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](KO-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container--uofindlistanyany"></a>
#### `UO.FindList(list, container)` — `UO.FindList(Any,Any)`

**매개변수:** `list` (Any), `container` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](KO-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](KO-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance--uofindlistanyanyany"></a>
#### `UO.FindList(list, container, distance)` — `UO.FindList(Any,Any,Any)`

**매개변수:** `list` (Any), `container` (Any), `distance` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](KO-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](KO-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance-notoriety--uofindlistanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety)` — `UO.FindList(Any,Any,Any,Any)`

**매개변수:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](KO-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](KO-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance-notoriety-nearest--uofindlistanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest)` — `UO.FindList(Any,Any,Any,Any,Any)`

**매개변수:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](KO-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](KO-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance-notoriety-nearest-maxz--uofindlistanyanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest, maxZ)` — `UO.FindList(Any,Any,Any,Any,Any,Any)`

**매개변수:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](KO-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](KO-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="entry-api-uo-findlist-uofindlistlist-container-distance-notoriety-nearest-maxz-includeignored--uofindlistanyanyanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest, maxZ, includeIgnored)` — `UO.FindList(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `includeIgnored` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](KO-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](KO-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findman"></a>

[Українська](UO-Commands-09#entry-api-uo-findman) · [Русский](RU-UO-Commands-09#entry-api-uo-findman) · [English](EN-UO-Commands-07#entry-api-uo-findman) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findman) · [Français](FR-UO-Commands-08#entry-api-uo-findman) · [Italiano](IT-UO-Commands-07#entry-api-uo-findman) · [Español](ES-UO-Commands-07#entry-api-uo-findman) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findman) · [日本語](JA-UO-Commands-08#entry-api-uo-findman) · [한국어](KO-UO-Commands-08#entry-api-uo-findman)

<a name="entry-api-uo-findman-uofindman"></a>
## UO.FindMan

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findman-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? notoriety);
dynamic UO.FindMan(object? notoriety, object? distance);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body, object? color);
dynamic UO.FindMan(object? notoriety, object? distance, object? nearest, object? maxZ, object? body, object? color, object? includeSelf);
```

악명, 거리, 키, 신체 및 hue를 기준으로 serial를 찾습니다. 자동 공격 없이 대상을 미리 선택하는 데 사용됩니다.

<a name="entry-api-uo-findman-매개변수"></a>
### 매개변수

- `notoriety` — 서버에서 받은 캐릭터와의 관계 상태: 0 — 알 수 없음, 1 — 무죄, 2 — 동맹, 3 — 회색, 4 — 범죄, 5 — 적, 6 — 살인자, 7 - 무적입니다. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(보통 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 NPC/몬스터를 자동으로 선택하는 대신 적을 선택합니다. 실제 값은 서버에 따라 다릅니다.
- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `nearest` - true/1 기본적으로 - 가장 가깝고 거리가 같을수록 더 작습니다 serial; false/0 - 클라이언트 목록에서 가장 먼 것이 아닌 첫 번째입니다.
- `maxZ` — 최대 복근(Z 대상 - 캐릭터의 Z)을 포함하며, Z 세계 단위입니다. 이것은 층수나 셀수 X/Y가 아닙니다. maxZ=4 Z 플레이어 10는 Z 대상 6..14를 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z로 원하는 대상을 제거할 수 있습니다. 작은 차이 Z도 바닥의 접근성을 입증하지 못합니다.
- `body` - 특정 캐릭터의 ID나 착용한 갑옷의 type가 아닌 캐릭터의 신체/NPC 그래픽입니다. 숫자, 16진수 문자열, 문자열 "0x0190|0x0191" 또는 숫자 배열. 0x0190 (400) - 인간 남성; 0x0191 (401) - 여성 인간. 마스크는 두 몸을 하나로 묶습니다. 목록에는 다른 종족, 유령 또는 변신이 자동으로 포함되지 않습니다. 표준 그래픽 신체 유형 표. 음수(기본적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열만 - 모든 본문. 유효한 숫자가 없는 알 수 없는 텍스트는 빈 결과를 생성합니다.
- `color` — mobile 자체의 색상: int 또는 숫자/16진수 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0은 정확히 hue 0이며 어떤 값도 아닙니다. 악명 높은 스트립의 색상이나 옷의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `includeSelf` - true/1는 self에 다른 필터가 적용되도록 허용합니다. false/0는 기본적으로 제외됩니다. Ignore는 self에도 적용됩니다.

<a name="entry-api-uo-findman-반환값"></a>
### 반환값

int serial 또는 0 결과가 없습니다. 아이디 확인 != 0; bool도 아니고 수량도 아닙니다. FindItem/FindCount/GetFoundItems를 변경하지 않으며 공격을 시작하지 않습니다.

<a name="entry-api-uo-findman-동작"></a>
### 동작

- 지역 검색: 이미 다운로드한 모바일에만 해당됩니다. Ignore이 고려됩니다. self는 지원하는 명령에서 명시적으로 includeSelf=true를 제외하고는 제외됩니다. 컨테이너와 아이템은 모바일이 아닙니다.
- 조건이 함께 적용됩니다(AND). body/notoriety 내의 유효한 대안은 OR를 통해 결합됩니다. FindItem, FindCount 및 GetFoundItems에서는 검색이 변경되지 않습니다.
- body/notoriety에서 유효한 숫자가 있는 마스크는 다음을 사용합니다. "any|5"는 여전히 5로 제한됩니다. 유효한 숫자 옆에 있는 공백/잘못된 요소는 무시됩니다. 제한이 없으면 -1를 별도로 전달하세요. 이 규칙을 classMask에 적용하지 마세요. 알 수 없는 클래스 이름은 전체 목록을 거부합니다.
- 팀은 세계의 영역을 열지 않으며 목표를 향해 달리지 않으며 경로의 통과 가능성을 확인하지 않습니다. 선택과 서버 처리 사이에 세상의 상태가 바뀔 수 있습니다.
- true 및 1의 전송은 플래그 false 및 0에도 동일합니다. 0이 아닌 다른 숫자도 true로 변환되지만 8/9는 별도의 모드가 아닙니다. 클리어 true/false를 사용하세요.
- 정확한 순서: 악명, 거리, 가장 가까운, maxZ, body, 색상, includeSelf. AttackNearest 및 GetMobiles와 다릅니다.
- 매개변수 classMask, aliveOnly 또는 visibleOnly가 없습니다. 필요한 경우 발견된 ID를 별도로 확인하세요. 모든 살아있는/눈에 보이는 것 중에서 선택하려면 가장 가까운 죽은 것이 다른 것을 가리지 않도록 GetMobiles를 사용하십시오.

<a name="entry-api-uo-findman-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findman-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-findman-1-가장-가까운-동맹국-찾기-및-저장---직접-스크립트"></a>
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

<a name="entry-api-uo-findman-2-추가-작업-전에-각-조건-지정---스크립트-기능"></a>
#### 2. 추가 작업 전에 각 조건 지정 - 스크립트 기능

**매개변수와 실행 흐름:**

- IsDead 확인은 별도로 수행되었습니다. body는 본문을 지정합니다. bodyHue=-1는 hue로 제한하지 않습니다. 이 팀은 의류로 분류하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findman-3-특정-hue로-먼저-mobile-찾기---스크립트-클래스"></a>
#### 3. 특정 hue로 먼저 mobile 찾기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 -1는 악명을 비활성화하고, 두 번째 -1는 body를 비활성화합니다. false 세 번째 위치에서는 정렬 기능이 꺼집니다. 마지막 false는 self를 제외합니다. 의류의 색상은 확인되지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findman-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findman-uofindman--uofindman"></a>
#### `UO.FindMan()` — `UO.FindMan()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-9#helper-97e5d5bf7186fd53).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMobiles`](KO-Runtime-Helpers-D#helper-df514fc24611d9e9): `bridge.GetMobiles()`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](KO-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "findman":

                {

                    int mobile = bridge.GetMobiles().FirstOrDefault();

                    if (mobile != 0) state.Objects.Set(arguments.Length > 0 ? Text(0) : "findman", mobile);

                    break;

                }
```

<a name="entry-api-uo-findman-uofindmannotoriety--uofindmanany"></a>
#### `UO.FindMan(notoriety)` — `UO.FindMan(Any)`

**매개변수:** `notoriety` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](KO-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](KO-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance--uofindmananyany"></a>
#### `UO.FindMan(notoriety, distance)` — `UO.FindMan(Any,Any)`

**매개변수:** `notoriety` (Any), `distance` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](KO-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](KO-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest--uofindmananyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest)` — `UO.FindMan(Any,Any,Any)`

**매개변수:** `notoriety` (Any), `distance` (Any), `nearest` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](KO-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](KO-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest-maxz--uofindmananyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ)` — `UO.FindMan(Any,Any,Any,Any)`

**매개변수:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](KO-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](KO-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest-maxz-body--uofindmananyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body)` — `UO.FindMan(Any,Any,Any,Any,Any)`

**매개변수:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](KO-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](KO-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest-maxz-body-color--uofindmananyanyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body, color)` — `UO.FindMan(Any,Any,Any,Any,Any,Any)`

**매개변수:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any), `color` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](KO-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](KO-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<a name="entry-api-uo-findman-uofindmannotoriety-distance-nearest-maxz-body-color-includeself--uofindmananyanyanyanyanyanyany"></a>
#### `UO.FindMan(notoriety, distance, nearest, maxZ, body, color, includeSelf)` — `UO.FindMan(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `body` (Any), `color` (Any), `includeSelf` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindMan]`](KO-Runtime-Helpers-6#helper-63f844a063d41b62).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindMan`](KO-Runtime-Helpers-5#helper-5b5a72940cbed222): `CompactFindMan(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindMan(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findmobile"></a>

[Українська](UO-Commands-09#entry-api-uo-findmobile) · [Русский](RU-UO-Commands-09#entry-api-uo-findmobile) · [English](EN-UO-Commands-07#entry-api-uo-findmobile) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findmobile) · [Français](FR-UO-Commands-08#entry-api-uo-findmobile) · [Italiano](IT-UO-Commands-07#entry-api-uo-findmobile) · [Español](ES-UO-Commands-07#entry-api-uo-findmobile) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findmobile) · [日本語](JA-UO-Commands-08#entry-api-uo-findmobile) · [한국어](KO-UO-Commands-08#entry-api-uo-findmobile)

<a name="entry-api-uo-findmobile-uofindmobile"></a>
## UO.FindMobile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findmobile-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindMobile();
int UO.FindMobile(object? stateFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter, object? directionOrKind);
int UO.FindMobile(object? stateFilter, object? rangeFilter, object? verticalFilter, object? directionFilter, object? kindFilter);
```

결합 문자열 필터를 사용하여 가장 가까운 로드된 캐릭터/생물을 찾습니다. 플레이어 자신은 제외됩니다.

<a name="entry-api-uo-findmobile-매개변수"></a>
### 매개변수

- `stateFilter` - 보통 모두/살아있음/죽음; 선택 과목. 구현의 모든 인수는 필터 문자열이므로 하나의 인수에 여러 단어를 결합하는 것이 허용됩니다.
- `rangeFilter` - 일반적으로 모두 / 근거리(0..4) / 중간(5..9) / 원거리(10에서 전체 반경까지). 이 위치에서는 숫자 반경이 허용되지 않습니다. 전체 한도는 UO.FindDistance(value)을 통해 변경됩니다.
- `verticalFilter` - 모두/위/아래. 위: Candidate.Z > self.Z, 아래: Candidate.Z < self.Z. 이것은 바닥이나 Z 수치 공차가 아닙니다.
- `directionOrKind` — 4개의 인수(모두, 북쪽/남쪽/동쪽/서쪽 또는 인간/npc/몹)가 있는 양식의 네 번째 위치입니다. 복합 문자열일 수 있습니다.
- `directionFilter` — 5개의 인수가 있는 양식의 네 번째 위치: 모두 또는 비교 X/Y 북쪽/남쪽/동쪽/서쪽. 이는 보는 방향이 아닌 self를 기준으로 한 위치입니다.
- `kindFilter` - 다섯 번째 위치: all/human/npc/mob. 인간에는 남성과 여성의 신체가 포함됩니다. 0x0190 - 남성 인간, 0x0191 - 여성 인간, 그리고 표준 엘프/가고일 및 유령 신체도 포함됩니다. 전체 목록: 인간. npc - IsNpc 및 인간; 폭도 - IsNpc 인간이 아닙니다. 괴물, 여성이라는 단어는 용납되지 않습니다.

<a name="entry-api-uo-findmobile-반환값"></a>
### 반환값

int: 하나의 serial mobile 또는 일치하는 항목이 없는 경우 0. 수량도 아니고 배열도 아니고 type도 아니고 bool도 아닙니다. 확인 결과 != 0는 결과가 있음을 의미합니다. 비교 발견 == true는 C#에서 유효하지 않습니다. int는 bool와 비교할 수 없습니다.

<a name="entry-api-uo-findmobile-동작"></a>
### 동작

- UO.FindMobile: 0 ~ 5 인수에 적용됩니다. 누락된 꼬리 인수가 모두 있습니다. 각 인수에는 공백, 탭, 쉼표, 세미콜론, |로 구분된 한 단어 또는 여러 단어가 포함될 수 있습니다. or +. 모든 조건은 AND을 통해 결합됩니다. 기호 | 여기서는 OR를 의미하지 않습니다.
- 검색은 다운로드된 모바일만 살펴보고 self을 제외하고 거리를 최대(1, UO.FindDistance())로 제한합니다. 거리는 max(abs(dx), abs(dy)) 규칙에 따라 측정됩니다. 대각선 정사각형은 1로 계산됩니다. 움직이는 물체의 경우 거리는 계단의 대기열을 고려할 수 있으며 X/Y/Z 비교는 현재 좌표를 읽습니다.
- 적합한 것 중에서 가장 가까운 것이 선택됩니다. 같은 거리에서 - 더 작음 serial. true/false, 개수 또는 배열 대신 int serial 또는 0를 반환합니다.
- UO.FindMobile는 변경되지 않으며 FindItem/FindCount/GetFoundItems는 Ignore 및 UO.FindVertical에 적용되지 않으며 가시성, 통행성 또는 시선을 확인하지 않습니다. 원격 개체를 이동하거나 대상으로 지정하거나 로드하지 않습니다.
- 숫자 반경/Z/방향, 단어 몬스터, 북동쪽, 북서쪽, 남동쪽, 남서쪽은 필터가 아닙니다. 후보자 확인 시 알 수 없는 단어로 인해 오류가 발생합니다. 후보자가 없을 경우 이 섹션은 실행되지 않을 수 있습니다. 대각선 지역의 경우 북동쪽 등을 결합합니다. 수치 확인을 위해서는 발견된 객체의 속성 또는 UO.GetMobiles()를 사용하세요.

<a name="entry-api-uo-findmobile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findmobile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="entry-api-uo-findmobile-1-검색-및-결과-확인---직접-스크립트"></a>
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

<a name="entry-api-uo-findmobile-2-조건과-시간-반경의-조합---스크립트-기능"></a>
#### 2. 조건과 시간 반경의 조합 - 스크립트 기능

**매개변수와 실행 흐름:**

- 18—외부 한계; 살아있는, 가까운, 모든, 모든, 군중은 협력 조건을 설정합니다. 근처는 최대 4, 중간 - 5..9, 멀리는 10까지의 범위를 유지합니다.
- 마지막으로 정상 완료 또는 처리된 오류 시 이전 반경을 반환합니다. 스크립트는 월드 로딩을 ​​확장하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findmobile-3-복합-필터를-위한-완전한-기능---스크립트-클래스"></a>
#### 3. 복합 필터를 위한 완전한 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 문자열 "north east"가 도우미에게 전달됩니다. 이는 하나의 요청에 대한 여러 조건이며 서로 다른 목표에 대한 순차적 검색이 아닙니다.
- FindAndDescribe 전체가 선언됩니다. 대상이나 캐릭터를 변경하지 않고 ID/0를 반환합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="entry-api-uo-findmobile-4-생물을-찾아서-정확한-거리를-따로-확인하세요---다이렉트-스크립트"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findmobile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findmobile-uofindmobile--uofindmobile"></a>
#### `UO.FindMobile()` — `UO.FindMobile()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-8#helper-82c664293d06153a).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int FindMobile() => FindMobile(new InjectionValue("all"), new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter--uofindmobileany"></a>
#### `UO.FindMobile(stateFilter)` — `UO.FindMobile(Any)`

**매개변수:** `stateFilter` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-D#helper-d9141fe30e2b7e6a).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, new InjectionValue("all"), new InjectionValue("all"), new InjectionValue("all"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter) => FindMobile(stateFilter, new InjectionValue("all"),

            new InjectionValue("all"), new InjectionValue("all"));
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter-rangefilter--uofindmobileanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter)` — `UO.FindMobile(Any,Any)`

**매개변수:** `stateFilter` (Any), `rangeFilter` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-C#helper-c40cf04bc1df54c0).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, rangeFilter, new InjectionValue("all"), new InjectionValue("all"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter) => FindMobile(stateFilter,

            rangeFilter, new InjectionValue("all"), new InjectionValue("all"));
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter--uofindmobileanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter)` — `UO.FindMobile(Any,Any,Any)`

**매개변수:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-A#helper-ab6c551967ac809e).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int FindMobile(InjectionValue stateFilter, InjectionValue rangeFilter, InjectionValue verticalFilter) =>

            FindMobile(stateFilter, rangeFilter, verticalFilter, new InjectionValue("all"));
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter-directionorkind--uofindmobileanyanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter, directionOrKind)` — `UO.FindMobile(Any,Any,Any,Any)`

**매개변수:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any), `directionOrKind` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`](KO-Runtime-Helpers-C#helper-c5537f2d211ea9d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-3#helper-37310f1df27789e1): `FindMobile(values[0], values[1], values[2], values[3])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3]))
```

<a name="entry-api-uo-findmobile-uofindmobilestatefilter-rangefilter-verticalfilter-directionfilter-kindfilter--uofindmobileanyanyanyanyany"></a>
#### `UO.FindMobile(stateFilter, rangeFilter, verticalFilter, directionFilter, kindFilter)` — `UO.FindMobile(Any,Any,Any,Any,Any)`

**매개변수:** `stateFilter` (Any), `rangeFilter` (Any), `verticalFilter` (Any), `directionFilter` (Any), `kindFilter` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindMobile]`](KO-Runtime-Helpers-3#helper-3b33ff494f4be826).
- [`InjectionScript.Runtime.InjectionApiUO.FindMobile`](KO-Runtime-Helpers-5#helper-54ae6763c6d5807d): `FindMobile(values[0], values[1], values[2], values[3], values[4])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(

                    FindMobile(values[0], values[1], values[2], values[3], values[4]))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findnotoriety"></a>

[Українська](UO-Commands-09#entry-api-uo-findnotoriety) · [Русский](RU-UO-Commands-09#entry-api-uo-findnotoriety) · [English](EN-UO-Commands-07#entry-api-uo-findnotoriety) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findnotoriety) · [Français](FR-UO-Commands-08#entry-api-uo-findnotoriety) · [Italiano](IT-UO-Commands-07#entry-api-uo-findnotoriety) · [Español](ES-UO-Commands-07#entry-api-uo-findnotoriety) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findnotoriety) · [日本語](JA-UO-Commands-08#entry-api-uo-findnotoriety) · [한국어](KO-UO-Commands-08#entry-api-uo-findnotoriety)

<a name="entry-api-uo-findnotoriety-uofindnotoriety"></a>
## UO.FindNotoriety

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findnotoriety-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.FindNotoriety(object? @type, object? notoriety);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ, object? color);
dynamic UO.FindNotoriety(object? @type, object? notoriety, object? distance, object? nearest, object? maxZ, object? color, object? container);
```

또 다른 mobile를 하나씩 body/type 찾아 악명을 허용합니다. 올바른 태도를 지닌 특정 성격이 필요할 때 적합합니다. 고급 모양을 사용하면 반경, 높이 및 hue를 제한할 수 있습니다. 이것은 공격이 아닌 개체 선택일 뿐입니다.

<a name="entry-api-uo-findnotoriety-매개변수"></a>
### 매개변수

- `type` — 하나의 본문 숫자 graphic 또는 16진수 문자열; 착용한 아이템의 serial도, type도 아니고 배열도 아닙니다. 0x0190 (400) - 남성 인간, 0x0191 (401) - 여성 인간; 이들은 다른 정밀 필터입니다. 두 body는 별도의 호출이 필요하거나 마스크를 착용한 GetMobiles이 필요합니다. -1 또는 0xFFFF - 모든 신체.
- `notoriety` — 서버에서 받은 캐릭터와의 관계 상태: 0 — 알 수 없음, 1 — 무죄, 2 — 동맹, 3 — 회색, 4 — 범죄, 5 — 적, 6 — 살인자, 7 - 무적입니다. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(보통 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 NPC/몬스터를 자동으로 선택하는 대신 적을 선택합니다. 실제 값은 서버에 따라 다릅니다. 여러 값은 OR(숫자 5, 문자열 "5|6") 또는 숫자/숫자 문자열의 단순 배열로 결합됩니다. 평면 배열과 개별 인수를 혼합할 수 있습니다. 값의 순서는 우선순위를 부여하지 않습니다. 숫자가 아닌 토큰은 제외됩니다. 완전히 잘못된 마스크는 아무것도 찾지 못합니다. 중첩 배열은 숫자가 아니며 잘못된 요소로 무시됩니다. 다차원 마스크는 지원되지 않습니다. 두 개의 인수로 구성된 숫자 형식의 특징: 음수 코드만 필터를 비활성화하고 숫자 0xFFFF는 리터럴 코드로 간주되며 일반적으로 누구도 찾지 않습니다.
- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `nearest` - false/0 기본값: 세계 열거 순서에서 첫 번째 일치, 가장 가깝거나 작은 ID가 보장되지 않습니다. true/1: 가장 가깝고 같으면 더 작음 serial.
- `maxZ` — 최대 복근(Z 대상 - 캐릭터의 Z)을 포함하며, Z 세계 단위입니다. 이것은 층수나 셀수 X/Y가 아닙니다. maxZ=4 Z 플레이어 10는 Z 대상 6..14를 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z로 원하는 대상을 제거할 수 있습니다. 작은 차이 Z도 바닥의 접근성을 입증하지 못합니다.
- `color` — mobile 자체의 색상: int 또는 숫자/16진수 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0은 정확히 hue 0이며 어떤 값도 아닙니다. 악명 높은 스트립의 색상이나 옷의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `container` - 기본적으로 없음: 세계. 지정된 경우 ground/"ground"/UO.Ground(), 숫자 0/1 및 -1/"my"가 이 특정 명령에서 호환되는 세계 지정으로 허용됩니다. 명시적인 serial 컨테이너 또는 "backpack"는 0을 반환합니다. 컨테이너 내부에는 모바일이 없습니다. 사물 검색을 추가하지 않습니다.

<a name="entry-api-uo-findnotoriety-반환값"></a>
### 반환값

int - 선택한 mobile의 serial 또는 적합한 항목이 없는 경우 0. 이는 graphic/type, 발견된 개체 수 또는 true/false가 아닌 ID입니다. if (found != 0) { ... }, notfound == true를 사용하세요. 발견된 ID는 UO.AddObject, UO.Attack 또는 UO.Follow로 전달될 수 있지만 각 게임 작업은 별도로 호출됩니다.

<a name="entry-api-uo-findnotoriety-동작"></a>
### 동작

- 검색에서는 클라이언트가 이미 다운로드한 모바일만 읽습니다. 파기된 기록과 Ignore는 제외됩니다. 호출 자체는 대상을 열지 않고, 공격하지 않으며, 대상으로 이동하지 않으며, 서버에 원격 개체를 요청하지 않습니다.
- 거리는 경로 길이가 아닌 기하학적 max(abs(dx),abs(dy))입니다. 근접성이 있다고 해서 벽이 없거나 다른 층에 대한 접근성이 보장되는 것은 아닙니다. 반품 시 상태가 변경될 수 있습니다.
- 생명, 스텔스, 시야는 자동으로 확인되지 않습니다. 중요하다면 GetMobiles를 aliveOnly/visibleOnly와 함께 사용하거나 직접 확인하세요. 적 상태의 서버가 있다고 해서 NPC를 사용할 수 있는 것은 아닙니다.
- 2에서 7 인수. maxZ를 전송하려면 이전 거리와 가장 가까운 거리를 지정해야 합니다. 이 명령의 여러 악명을 얻으려면 두 번째 인수에 단일 마스크 "5|6" 또는 평면 배열을 사용하십시오. 세 번째 인수는 두 번째 상태가 아니라 거리입니다.
- 형식의 중요한 차이점: NUMERIC 악명 호출 브리지.FindNotoriety를 사용하는 두 인수, 이전 FindItem/FindCount/GetFoundItems를 삭제하고 모든 일치 항목을 기록합니다. 두 개의 STRING/ARARY 인수와 3..7 인수가 있는 모든 양식은 동일한 Find* 필드를 유지하면서 ID만 반환합니다. 확장된 쿼리의 결과로 FindCount를 읽지 마세요.
- 모든 양식에서는 self 및 Ignore를 제외하고 Z 제한을 사용합니다. 실시간/가시적 필터가 있으며 시야가 확보되지 않습니다. 일치하는 항목이 반환되지 않습니다 0. 읽을 수 없는 type/distance/maxZ/color로 인해 변환 오류가 발생합니다.

<a name="entry-api-uo-findnotoriety-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findnotoriety-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-findnotoriety-1-적-평판을-가진-남성과-여성을-계산---직접-스크립트"></a>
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

<a name="entry-api-uo-findnotoriety-2-두-가지-높이-제한-상태-중-가장-가까운-상태---스크립트-기능"></a>
#### 2. 두 가지 높이 제한 상태 중 가장 가까운 상태 - 스크립트 기능

**매개변수와 실행 흐름:**

- -1 첫 번째 매개변수 — 모든 몸체; -6번째 1 - 모든 hue. ground - 평화. FindCount 이 양식 이후 업데이트되지 않았습니다. 사용이 발견되었습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findnotoriety-3-두-번째-매개변수의-상태-배열---시나리오-클래스"></a>
#### 3. 두 번째 매개변수의 상태 배열 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 배열에는 두 개의 코드가 포함되어 있습니다. 누락된 꼬리 인수는 현재 반경/Z, 가장 가까운=false 및 모든 hue을 의미합니다. 이것은 UO.FindNotoriety(type,5,6) 항목이 아닙니다. 6가 반경이 됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findnotoriety-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety--uofindnotorietyanyany"></a>
#### `UO.FindNotoriety(type, notoriety)` — `UO.FindNotoriety(Any,Any)`

**매개변수:** `type` (Any), `notoriety` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](KO-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](KO-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance--uofindnotorietyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance)` — `UO.FindNotoriety(Any,Any,Any)`

**매개변수:** `type` (Any), `notoriety` (Any), `distance` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](KO-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](KO-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest--uofindnotorietyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest)` — `UO.FindNotoriety(Any,Any,Any,Any)`

**매개변수:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](KO-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](KO-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz--uofindnotorietyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ)` — `UO.FindNotoriety(Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](KO-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](KO-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz-color--uofindnotorietyanyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ, color)` — `UO.FindNotoriety(Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `color` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](KO-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](KO-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<a name="entry-api-uo-findnotoriety-uofindnotorietytype-notoriety-distance-nearest-maxz-color-container--uofindnotorietyanyanyanyanyanyanyany"></a>
#### `UO.FindNotoriety(type, notoriety, distance, nearest, maxZ, color, container)` — `UO.FindNotoriety(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `notoriety` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any), `color` (Any), `container` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindNotoriety]`](KO-Runtime-Helpers-3#helper-349450745b0ef0ed).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindNotoriety`](KO-Runtime-Helpers-F#helper-fd1bfe16034773e2): `CompactFindNotoriety(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindNotoriety(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findquantity"></a>

[Українська](UO-Commands-09#entry-api-uo-findquantity) · [Русский](RU-UO-Commands-09#entry-api-uo-findquantity) · [English](EN-UO-Commands-07#entry-api-uo-findquantity) · [Deutsch](DE-UO-Commands-07#entry-api-uo-findquantity) · [Français](FR-UO-Commands-08#entry-api-uo-findquantity) · [Italiano](IT-UO-Commands-07#entry-api-uo-findquantity) · [Español](ES-UO-Commands-07#entry-api-uo-findquantity) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findquantity) · [日本語](JA-UO-Commands-08#entry-api-uo-findquantity) · [한국어](KO-UO-Commands-08#entry-api-uo-findquantity)

<a name="entry-api-uo-findquantity-uofindquantity"></a>
## UO.FindQuantity

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findquantity-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.FindQuantity();
```

첫 번째 검색 결과에서 현재 수량을 읽습니다.

<a name="entry-api-uo-findquantity-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-findquantity-반환값"></a>
### 반환값

int - 기존 캐릭터의 경우 serial FindItem, 1, 누락/삭제된 개체의 경우 0인 항목의 현재 금액입니다. 발견된 다른 스택은 누적되지 않습니다. FindFullQuantity과 달리 호출 시 현재 객체에서 수량을 읽습니다.

<a name="entry-api-uo-findquantity-동작"></a>
### 동작

- 데이터는 이 스크립트의 마지막 일반 검색에 속합니다. FindType는 1–5 인수, FindTypeEx, Count/CountEx/CountGround로 결과를 바꿉니다. 이 스냅샷을 변경하는 데는 고급 필터링된 문자 명령이 필요하지 않습니다.
- 일치하는 항목이 없는 새 검색에서는 FindItem, FindCount 및 FindFullQuantity가 지워지고 GetFoundItems가 지워집니다. 결과를 읽는 것만으로는 새로운 검색이 실행되지 않습니다.

<a name="entry-api-uo-findquantity-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findquantity-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-findquantity-1-금-검색-결과-측정---직접-스크립트"></a>
#### 1. 금 검색 결과 측정 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED – 금; color=-1 — 모든 hue; backpack - 이 형식에는 배낭의 직접적인 내용만 FindType로 표시됩니다.
- int - 기존 캐릭터의 경우 serial FindItem, 1, 누락/삭제된 개체의 경우 0인 항목의 현재 금액입니다. 발견된 다른 스택은 누적되지 않습니다. FindFullQuantity과 달리 호출 시 현재 객체에서 수량을 읽습니다.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-findquantity-2-품목-및-단위-비교---스크립트-기능"></a>
#### 2. 품목 및 단위 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 4개의 읽기는 모두 다른 검색이 호출될 때까지 하나의 검색에 속합니다.
- 예를 들어, 50 두 개의 스택: Items=2, 첫 번째 스택=50, 모든 유닛=100; 첫 번째 ID에는 한 스택의 고유한 ID이 포함됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findquantity-3-다음-검색까지-결과-저장---스크립트-클래스"></a>
#### 3. 다음 검색까지 결과 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 type는 금이고, 두 번째 0x0F7A는 별도의 시약입니다. 새로운 팀은 전체적인 샷을 바꾼다.
- 저장된 번호는 첫 번째 검색의 번호로 유지됩니다. 두 번째 판독값은 일치하는 것이 없더라도 시약에 적용됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findquantity-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findquantity-uofindquantity--uofindquantity"></a>
#### `UO.FindQuantity()` — `UO.FindQuantity()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-496cd933fe013ff9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindQuantity`](KO-Runtime-Helpers-D#helper-d1fd026ba4599c59): `bridge.FindQuantity()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findtype"></a>

[Українська](UO-Commands-09#entry-api-uo-findtype) · [Русский](RU-UO-Commands-09#entry-api-uo-findtype) · [English](EN-UO-Commands-07#entry-api-uo-findtype) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtype) · [Français](FR-UO-Commands-08#entry-api-uo-findtype) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtype) · [Español](ES-UO-Commands-08#entry-api-uo-findtype) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtype) · [日本語](JA-UO-Commands-08#entry-api-uo-findtype) · [한국어](KO-UO-Commands-08#entry-api-uo-findtype)

<a name="entry-api-uo-findtype-uofindtype"></a>
## UO.FindType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findtype-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.FindType(object? @type);
string UO.FindType(object? @type, object? color);
string UO.FindType(object? @type, object? color, object? container);
string UO.FindType(object? @type, object? color, object? container, object? range);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? recursive);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly);
string UO.FindType(object? @type, object? color, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? mobileOnly, object? itemOnly, object? includeIgnored, object? includeSelf, object? aliveOnly, object? visibleOnly, object? nameMask);
```

클라이언트가 이미 다운로드한 아이템과 캐릭터를 검색합니다. 종류, 색상, 용기, 거리, 추가 필터로 검색할 수 있습니다. 결과는 선택한 개체의 16진수 문자열 serial입니다. 빈 문자열은 일치 항목이 없음을 의미합니다. 이 명령 자체는 컨테이너를 열지 않고, 아이템을 집지 않으며, 발견된 대상을 공격하지 않습니다.

<a name="entry-api-uo-findtype-매개변수"></a>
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

<a name="entry-api-uo-findtype-반환값"></a>
### 반환값

string: 예를 들어 "0x40001234"입니다. 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계 수와 혼동하지 마십시오.

<a name="entry-api-uo-findtype-동작"></a>
### 동작

- 1~14 인수를 갖는 형식이 있지만 이는 임의로 매개변수를 생략한 하나의 긴 서명이 아닙니다. 정확한 구문 행을 선택하십시오. 인수는 위치적으로 전달됩니다.
- 양식 1–5는 일반 검색을 사용하고 FindItem/FindCount/ 결과 목록을 업데이트합니다. 6~14 형식의 경우 반환된 문자열을 직접 사용하세요. 문자 필터링은 별도의 방식으로 수행되며 이러한 공유 값 업데이트를 약속하지 않습니다.
- 짧은 형식의 경우 기본적으로 검색은 재귀 없이 전 세계, 모든 색상, 거리 FindDistance에서 수행됩니다. 문자열 "my"는 하위 컨테이너가 포함된 배낭을 나타내는 특별한 약칭 형태입니다.
- 6개의 인수 형식은 먼저 일치하는 문자를 찾습니다. 악명 필터와 적합한 캐릭터가 없으면 개체 검색이 가능합니다. 7~14 형식은 해결된 후보를 결합하고 추가 필터를 적용합니다.
- 인수 수를 5개에서 6개로 변경하는 것이 특히 중요합니다. 재귀는 악명으로 대체되고 가장 가까운 인수는 여섯 번째 인수가 됩니다. 5 위치의 1 값은 재귀 순회가 아닌 순회를 의미합니다.

<a name="entry-api-uo-findtype-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findtype-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtype-1-배낭-최상층에서-골드를-찾아-부족한-결과를-처리---직접-스크립트"></a>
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

<a name="entry-api-uo-findtype-2-배낭에-담긴-가방에서-항목을-재귀적으로-검색---스크립트-기능"></a>
#### 2. 배낭에 담긴 가방에서 항목을 재귀적으로 검색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1: wantedType에는 graphic 0x0EED이 포함되어 있습니다.
- 2: -1 컬러 필터를 제거합니다.
- 3: "backpack"은 루트 컨테이너를 선택합니다.
- 4: -1는 현재 FindDistance를 사용합니다.
- 5: recursive=1는 하위 컨테이너 순회를 활성화합니다. 이것은 5개의 인수 형식입니다. 서버가 아직 보내지 않은 닫힌 가방의 내용물은 이 방식으로 로드되지 않습니다.
- AddObject는 결과를 확인한 후에만 발견된 serial를found_gold라는 이름으로 저장합니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findtype-3-두-가지-평판-중-하나를-가진-가장-가까운-캐릭터-찾기---시나리오-클래스"></a>
#### 3. 두 가지 평판 중 하나를 가진 가장 가까운 캐릭터 찾기 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 1: body=-1는 모든 body을 허용합니다.
- 2: color=-1는 모든 색상을 허용합니다.
- 3: "ground"는 로드된 월드 개체를 의미합니다.
- 4: radius=10는 거리를 10개 셀로 제한합니다.
- 5: 평판="3|6" - 공격 가능하거나 살인자. 재귀적인 것이 아니라 악명 높은 것입니다.
- 6: Nearest=1 가장 가까운 것을 선택하라는 메시지가 표시됩니다. 평판 필터는 항목을 제외합니다. 예시에서는 정보만 표시할 뿐 대상을 공격하지는 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<a name="entry-api-uo-findtype-4-14개-매개변수-모두-적절한-이름을-가진-실시간으로-표시되는-몹---직접-스크립트"></a>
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

<a name="entry-api-uo-findtype-5-배낭-검색의-약식---스크립트-기능"></a>
#### 5. 배낭 검색의 약식 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1 wantedType=0x0EED는 금입니다.
- 2 "my"는 두 인수 형식의 특수 문자열입니다. 배낭을 선택하고 재귀 및 모든 색상을 포함합니다. 여기서 두 번째 인수는 hue이 아닙니다.
- 최상위 수준의 경우 "my" 대신 "backpack"를 전달합니다. 세계를 위해 - "ground". 반대로 두 번째 위치의 숫자는 컬러 필터가 됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtype-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findtype-uofindtypetype--uofindtypeany"></a>
#### `UO.FindType(type)` — `UO.FindType(Any)`

**매개변수:** `type` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-0#helper-0bcf4904598b7439).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-8#helper-8df9db3f1df05390): `FindType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type)

            => FindType(ResolveType(type));
```

<a name="entry-api-uo-findtype-uofindtypetype-color--uofindtypeanyany"></a>
#### `UO.FindType(type, color)` — `UO.FindType(Any,Any)`

**매개변수:** `type` (Any), `color` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-7#helper-7de8216d2a645787).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](KO-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(color)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color)

        {

            if (color.Kind == InjectionValueKind.String

                && (color.String.Equals("ground", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("backpack", StringComparison.OrdinalIgnoreCase)

                    || color.String.Equals("my", StringComparison.OrdinalIgnoreCase)))

            {

                return FindType(ResolveType(type), -1, ConvertContainer(color), -1, color.String.Equals("my", StringComparison.OrdinalIgnoreCase));

            }



            return FindType(ResolveType(type), NumberConversions.ToInt(color), -1, -1, false);

        }
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container--uofindtypeanyanyany"></a>
#### `UO.FindType(type, color, container)` — `UO.FindType(Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-8#helper-8060738c230a8785).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-2#helper-2ab81841a345092b): `FindType(type, color, container, new InjectionValue(-1))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container)

            => FindType(type, color, container, new InjectionValue(-1));
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-range--uofindtypeanyanyanyany"></a>
#### `UO.FindType(type, color, container, range)` — `UO.FindType(Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `range` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-2#helper-2ab81841a345092b).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-4#helper-4c39f6d71e8788ef): `FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](KO-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string FindType(InjectionValue type, InjectionValue color, InjectionValue container, InjectionValue range)

        {

            if (container.Kind == InjectionValueKind.String && container.String.Equals("my", StringComparison.OrdinalIgnoreCase))

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), true);

            else

                return FindType(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container), NumberConversions.ToInt(range), false);

        }
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-recursive--uofindtypeanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, recursive)` — `UO.FindType(Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `recursive` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-B#helper-b1b92b1fab6922d0).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](KO-Runtime-Helpers-5#helper-5bf18893f49e3e3e): `FindType(values[0], values[1], values[2], values[3], values[4])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                new InjectionValue(FindType(values[0], values[1], values[2], values[3], values[4]))
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest--uofindtypeanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest)` — `UO.FindType(Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-7#helper-79ad20afd9049d96).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindType`](KO-Runtime-Helpers-D#helper-d2dcfa8f8037ede2): `CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values =>

                CompactFindType(values[0], values[1], values[2], values[3], values[4], values[5])
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz--uofindtypeanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](KO-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly--uofindtypeanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](KO-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly--uofindtypeanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](KO-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored--uofindtypeanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](KO-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself--uofindtypeanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](KO-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](KO-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](KO-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<a name="entry-api-uo-findtype-uofindtypetype-color-container-distance-notoriety-nearest-maxz-mobileonly-itemonly-includeignored-includeself-aliveonly-visibleonly-namemask--uofindtypeanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindType(type, color, container, distance, notoriety, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, nameMask)` — `UO.FindType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `mobileOnly` (Any), `itemOnly` (Any), `includeIgnored` (Any), `includeSelf` (Any), `aliveOnly` (Any), `visibleOnly` (Any), `nameMask` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindType]`](KO-Runtime-Helpers-4#helper-4bfb8e5a4900a6cd).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindTypeExtended`](KO-Runtime-Helpers-0#helper-0b7f8cba9a736891): `CompactFindTypeExtended(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => CompactFindTypeExtended(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findtypeex"></a>

[Українська](UO-Commands-09#entry-api-uo-findtypeex) · [Русский](RU-UO-Commands-09#entry-api-uo-findtypeex) · [English](EN-UO-Commands-07#entry-api-uo-findtypeex) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtypeex) · [Français](FR-UO-Commands-08#entry-api-uo-findtypeex) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtypeex) · [Español](ES-UO-Commands-08#entry-api-uo-findtypeex) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtypeex) · [日本語](JA-UO-Commands-08#entry-api-uo-findtypeex) · [한국어](KO-UO-Commands-08#entry-api-uo-findtypeex)

<a name="entry-api-uo-findtypeex-uofindtypeex"></a>
## UO.FindTypeEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findtypeex-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindTypeEx(object? objType, object? color, object? container, object? inSub);
```

컨테이너나 지면에서 하나의 그래픽과 색상을 검색하고 찾은 하나를 반환합니다 ID.

<a name="entry-api-uo-findtypeex-매개변수"></a>
### 매개변수

- `objType` - 그래픽/body, serial 항목 아님. 0..65534 - 특정 그래픽; -1 또는 0xFFFF - 모두. 이 클라이언트의 다른 부정적인 int도 필터를 제거합니다.
- `color` — 항목 개수가 아닌 색상입니다. 0 - 도색되지 않은 개체; -1 또는 0xFFFF - 모든 hue. 다른 네거티브 int도 컬러 필터를 제거합니다.
- `container` - 접지: UO.Ground(), 0, -1, 0xFFFFFFFF 또는 문자열 ground. 배낭: 문자열 backpack 또는 serial. 10진수/16진수 serial 및 이름 AddObject가 허용됩니다. my는 장비와 부착된 가방을 포함한 캐릭터의 전체 인벤토리를 선택합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 결과 serial를 확인하세요. 명시적인 0는 지면을 선택합니다. 이름 ground/backpack은 명령군마다 다른 숫자 지정보다 더 명확합니다.
- `inSub` - 필수 true/false (1/0). false - 특정 컨테이너의 직접적인 콘텐츠입니다. true – 중첩된 가방도 로드됩니다. 지구에 있어서 재귀는 아무것도 바꾸지 않습니다. my는 이미 캐릭터의 모든 장비를 선택하고 있습니다.

<a name="entry-api-uo-findtypeex-반환값"></a>
### 반환값

int: serial 로컬 순회 순서에서 첫 번째 일치; 0 일치하는 항목이 없는 경우. graphic, 개수, 배열 또는 bool가 아닙니다. 결과를 확인하세요 != 0, 결과가 아님 == true 또는 결과 == 1. 스택은 하나의 개체로 간주됩니다. 모바일 - 하나의 객체와 하나의 유닛. 순서는 근접성을 의미하지 않으며 검색 간에는 보장되지 않습니다.

<a name="entry-api-uo-findtypeex-동작"></a>
### 동작

- 네 가지 위치 인수가 모두 필요합니다. 선택적 인수가 없습니다.
- 어스는 이 스크립트의 FindDistance 및 FindVertical를 사용하고 self를 제외하며 적절한 항목과 모바일을 포함합니다. 특정 컨테이너 내에서 검색하면 이러한 거리/높이 제한이 적용되지 않습니다. 두 경우 모두 Ignore 및 파괴된 객체는 제외됩니다.
- 바이패스 전 FindItem, FindCount, FindFullQuantity, GetFoundItems가 클리어됩니다. 그런 다음 이 검색과 관련됩니다. 빈 검색은 0과 빈 배열을 남깁니다. FindFullQuantity는 최대 아이템(1, Amount)을 요약하고, 모바일의 경우 1로 요약합니다. FindQuantity는 현재 수량 FindItem을 읽습니다. 다시 검색한 후에도 이전 목록이 여전히 필요한 경우 GetFoundItems를 저장하세요.
- Bridge는 로드된 항목을 한 번 통과한 다음 Land가 선택된 경우 Mobile을 통과합니다. 유형, 색상 및 하나 이상의 용기가 일치해야 합니다. 여러 조건을 충족하더라도 하나의 개체는 한 번 계산됩니다. 각 조합에 대해 반복되는 완전한 세계 순회는 없습니다.
- 클라이언트가 받은 데이터만 읽습니다. 컨테이너가 열리지 않고, 맵 셀이 로드되지 않으며, 전송이 없습니다. 빈 결과는 서버의 상자가 비어 있다는 것을 증명하지 않습니다. 활성 링크가 필요한 경우 Connected를 확인하세요. 검색 자체가 로컬 상태를 읽습니다.
- 첫 번째 로컬 일치 항목이 여기에 저장됩니다. 알 수 없는 이름은 검색을 배낭으로 전환하지 않습니다. Ground도 0를 허용합니다. FindDistance 기본값 18, 최대 255. 이것이 바로 이 클라이언트의 특징입니다.

<a name="entry-api-uo-findtypeex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findtypeex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtypeex-1-다이렉트-백팩-컨텐츠---다이렉트-스크립트"></a>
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

<a name="entry-api-uo-findtypeex-2-풀타임-지상탐색-기능---스크립트-기능"></a>
#### 2. 풀타임 지상탐색 기능 - 스크립트 기능

**매개변수와 실행 흐름:**

- 반경=5 및 높이=10는 FindGoldNearSelf 내부에서 작동합니다. 마지막으로 반환 또는 오류가 발생하더라도 두 가지 제한을 모두 복원합니다. 이 함수는 serial gold 또는 0를 반환합니다. 출력 전 주요 확인 != 0.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findtypeex-3-컨테이너-이름-및-중첩된-가방---스크립트-클래스"></a>
#### 3. 컨테이너 이름 및 중첩된 가방 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetSerial는 backpack을 허용합니다. 0을 확인하면 무작위 접지 선택이 방지됩니다. AddObject는 ID를 search_bag로 저장합니다. true에는 중첩된 가방이 포함됩니다. GetFoundItems는 별도의 배열을 저장합니다. IsObjectExists는 ID마다 다시 확인합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtypeex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findtypeex-uofindtypeexobjtype-color-container-insub--uofindtypeexanyanyanyany"></a>
#### `UO.FindTypeEx(objType, color, container, inSub)` — `UO.FindTypeEx(Any,Any,Any,Any)`

**매개변수:** `objType` (Any), `color` (Any), `container` (Any), `inSub` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-69f8cd050831ea82).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](KO-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](KO-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "findtypeex": return new InjectionValue(bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findtypesarrayex"></a>

[Українська](UO-Commands-09#entry-api-uo-findtypesarrayex) · [Русский](RU-UO-Commands-09#entry-api-uo-findtypesarrayex) · [English](EN-UO-Commands-07#entry-api-uo-findtypesarrayex) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Français](FR-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Italiano](IT-UO-Commands-08#entry-api-uo-findtypesarrayex) · [Español](ES-UO-Commands-08#entry-api-uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findtypesarrayex) · [日本語](JA-UO-Commands-08#entry-api-uo-findtypesarrayex) · [한국어](KO-UO-Commands-08#entry-api-uo-findtypesarrayex)

<a name="entry-api-uo-findtypesarrayex-uofindtypesarrayex"></a>
## UO.FindTypesArrayEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findtypesarrayex-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindTypesArrayEx(object? objTypes, object? colors, object? containers, object? inSub);
```

한 번의 순회에서 다양한 그래픽, 색상 및 컨테이너를 검색하고 찾은 항목 ID을 반환합니다. 전체 목록은 GetFoundItems를 통해 읽습니다.

<a name="entry-api-uo-findtypesarrayex-매개변수"></a>
### 매개변수

- `objTypes` - 그래픽/body, serial 항목 아님. 0..65534 - 특정 그래픽; -1 또는 0xFFFF - 모두. 이 클라이언트의 다른 부정적인 int도 필터를 제거합니다.
- `colors` — 항목 개수가 아닌 색상입니다. 0 - 도색되지 않은 개체; -1 또는 0xFFFF - 모든 hue. 다른 네거티브 int도 컬러 필터를 제거합니다.
- `containers` - 접지: UO.Ground(), 0, -1, 0xFFFFFFFF 또는 문자열 ground. 배낭: 문자열 backpack 또는 serial. 10진수/16진수 serial 및 이름 AddObject가 허용됩니다. my는 장비와 부착된 가방을 포함한 캐릭터의 전체 인벤토리를 선택합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 결과 serial를 확인하세요. 명시적인 0는 지면을 선택합니다. 이름 ground/backpack은 명령군마다 다른 숫자 지정보다 더 명확합니다.
- `inSub` - 필수 true/false (1/0). false - 특정 컨테이너의 직접적인 콘텐츠입니다. true – 중첩된 가방도 로드됩니다. 지구에 있어서 재귀는 아무것도 바꾸지 않습니다. my는 이미 캐릭터의 모든 장비를 선택하고 있습니다.

<a name="entry-api-uo-findtypesarrayex-반환값"></a>
### 반환값

int: serial 로컬 순회 순서에서 첫 번째 일치; 0 일치하는 항목이 없는 경우. graphic, 개수, 배열 또는 bool가 아닙니다. 결과를 확인하세요 != 0, 결과가 아님 == true 또는 결과 == 1. 스택은 하나의 개체로 간주됩니다. 모바일 - 하나의 객체와 하나의 유닛. 순서는 근접성을 의미하지 않으며 검색 간에는 보장되지 않습니다.

<a name="entry-api-uo-findtypesarrayex-동작"></a>
### 동작

- 배열이 전달되었습니다. 단일 값은 하나의 요소로 구성된 배열로도 처리됩니다. 변수 값[1]을 선언하면 인덱스 0 및 1가 생성됩니다. 각각을 채웁니다. 종류와 색상은 색인별 쌍이 아닌 독립적인 옵션입니다. 임의의 위치에 있는 "모든" 마스크 또는 유형/색상의 빈 배열은 이 필터를 제거합니다. 빈 컨테이너 배열은 캐릭터의 인벤토리를 선택합니다. 컨테이너의 반복과 교차는 ID와 중복되지 않습니다.
- 네 가지 위치 인수가 모두 필요합니다. 선택적 인수가 없습니다.
- 어스는 이 스크립트의 FindDistance 및 FindVertical를 사용하고 self를 제외하며 적절한 항목과 모바일을 포함합니다. 특정 컨테이너 내에서 검색하면 이러한 거리/높이 제한이 적용되지 않습니다. 두 경우 모두 Ignore 및 파괴된 객체는 제외됩니다.
- 바이패스 전 FindItem, FindCount, FindFullQuantity, GetFoundItems가 클리어됩니다. 그런 다음 이 검색과 관련됩니다. 빈 검색은 0과 빈 배열을 남깁니다. FindFullQuantity는 최대 아이템(1, Amount)을 요약하고, 모바일의 경우 1로 요약합니다. FindQuantity는 현재 수량 FindItem을 읽습니다. 다시 검색한 후에도 이전 목록이 여전히 필요한 경우 GetFoundItems를 저장하세요.
- Bridge는 로드된 항목을 한 번 통과한 다음 Land가 선택된 경우 Mobile을 통과합니다. 유형, 색상 및 하나 이상의 용기가 일치해야 합니다. 여러 조건을 충족하더라도 하나의 개체는 한 번 계산됩니다. 각 조합에 대해 반복되는 완전한 세계 순회는 없습니다.
- 클라이언트가 받은 데이터만 읽습니다. 컨테이너가 열리지 않고, 맵 셀이 로드되지 않으며, 전송이 없습니다. 빈 결과는 서버의 상자가 비어 있다는 것을 증명하지 않습니다. 활성 링크가 필요한 경우 Connected를 확인하세요. 검색 자체가 로컬 상태를 읽습니다.
- 첫 번째 로컬 일치 항목이 여기에 저장됩니다. 알 수 없는 이름은 검색을 배낭으로 전환하지 않습니다. Ground도 0를 허용합니다. FindDistance 기본값 18, 최대 255. 이것이 바로 이 클라이언트의 특징입니다.

<a name="entry-api-uo-findtypesarrayex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findtypesarrayex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="entry-api-uo-findtypesarrayex-1-지상에-있는-두-개의-그래프---직접-스크립트"></a>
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

<a name="entry-api-uo-findtypesarrayex-2-배낭과-지상의-금---스크립트-기능"></a>
#### 2. 배낭과 지상의 금 - 스크립트 기능

**매개변수와 실행 흐름:**

- 유형 - 금만; 색상 - 모든 hue. 컨테이너 - backpack 및 토지; true에는 중첩된 가방이 포함됩니다. 두 영역 모두의 개체/스택 및 단위가 출력되며 각 개체는 한 번씩 계산됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findtypesarrayex-3-결과-목록이-포함된-완전한-함수---스크립트-클래스"></a>
#### 3. 결과 목록이 포함된 완전한 함수 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SearchTypesIn(container,firstType,secondType)는 Array<int>를 반환하는 반면, 내장 명령은 단일 int ID를 반환합니다. 위의 전체 함수는 배열을 채우고 재귀적으로 검색한 후 즉시 GetFoundItems를 복사합니다. 메인은 저장된 ID 각각을 확인하여 출력합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findtypesarrayex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findtypesarrayex-uofindtypesarrayexobjtypes-colors-containers-insub--uofindtypesarrayexanyanyanyany"></a>
#### `UO.FindTypesArrayEx(objTypes, colors, containers, inSub)` — `UO.FindTypesArrayEx(Any,Any,Any,Any)`

**매개변수:** `objTypes` (Any), `colors` (Any), `containers` (Any), `inSub` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-5#helper-5cc810478c26d940).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindTypes`](KO-Runtime-Helpers-3#helper-3e7af55ca025133f): `bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1), searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](KO-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(3)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "findtypesarrayex":

                    InjectionValue[] searchContainers = arguments[2].Kind == InjectionValueKind.Array

                        ? arguments[2].Array : new[] { arguments[2] };

                    return new InjectionValue(bridge.FindTypes(arguments[0].Kind == InjectionValueKind.Array

                        ? arguments[0].Array.Select(ResolveType).ToArray() : new[] { ResolveType(arguments[0]) }, ArrayArg(1),

                        searchContainers.Select(ConvertClientSearchContainer).ToArray(), Arg(3) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findvertical"></a>

[Українська](UO-Commands-09#entry-api-uo-findvertical) · [Русский](RU-UO-Commands-09#entry-api-uo-findvertical) · [English](EN-UO-Commands-07#entry-api-uo-findvertical) · [Deutsch](DE-UO-Commands-08#entry-api-uo-findvertical) · [Français](FR-UO-Commands-08#entry-api-uo-findvertical) · [Italiano](IT-UO-Commands-08#entry-api-uo-findvertical) · [Español](ES-UO-Commands-08#entry-api-uo-findvertical) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-findvertical) · [日本語](JA-UO-Commands-08#entry-api-uo-findvertical) · [한국어](KO-UO-Commands-08#entry-api-uo-findvertical)

<a name="entry-api-uo-findvertical-uofindvertical"></a>
## UO.FindVertical

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-findvertical-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FindVertical();
void UO.FindVertical(object? value);
```

기본 검색에서 허용되는 높이 차이를 읽거나 수정합니다.

<a name="entry-api-uo-findvertical-매개변수"></a>
### 매개변수

- `value` - 선택사항 int. 논쟁 없이 - 읽기; 값 - 설정. 값은 0..120 범위로 제한됩니다. 음수는 무제한이 아닌 0가 됩니다. 새 런타임: 2; 복원된 상태에는 다른 값이 포함될 수 있습니다. 분수는 0으로 잘립니다. 숫자 문자열 double/0x도 허용됩니다. 암시적 변환을 피하려면 int를 사용하세요.

<a name="entry-api-uo-findvertical-반환값"></a>
### 반환값

인수 없음: int - 현재 제한(세계 단위의 차이 Z), 찾을 수 없음 ID, 객체 수 또는 bool. 0는 실패가 아닌 제로 한계를 의미합니다. 값 포함: void - 값 없음; 이것은 true/false 또는 이전 설정이 아닙니다. 설치가 완료되면 FindVertical()을 읽어 저장된 값을 알아보세요.

<a name="entry-api-uo-findvertical-동작"></a>
### 동작

- 높이: abs(object.Z - player.Z), 양방향, 테두리 포함. 0의 경우 동일한 Z만 적합합니다. 이것은 층수나 가로 셀의 개수가 아닙니다.
- 설정은 현재 스크립트의 런타임에 저장됩니다. 해당 프로시저는 단일 값을 사용합니다. 독립 런타임에는 별도의 설정이 있습니다. 읽기 및 쓰기는 검색을 트리거하지 않으며, FindItem/FindCount/GetFoundItems를 지우고, 패킷을 보내고, 문자를 이동하거나, 멀리 있는 개체를 로드하지 않습니다.
- FindTypeEx 및 FindTypesArrayEx 지상에서 검색할 때는 이러한 제한을 사용하지만 컨테이너 내부에서는 검색하지 않습니다. 나머지 필터는 type, hue, Ignore 및 로드된 객체의 존재 여부입니다. FindAtCoord는 두 가지 제한을 모두 무시합니다. 확장 명령에서는 명시적인 거리/maxZ가 설정을 재정의할 수 있습니다. -1 이러한 매개변수에서는 설정 자체를 -1로 설정하는 것이 아니라 설정을 사용한다는 의미입니다. FindList는 컨테이너를 검색할 때 Z도 필터링합니다. 지정된 컨테이너 예외가 적용되지 않습니다.
- 임시로 검색하기 전에 해당 값을 저장하고 finally로 복원해 보세요. 설치가 자동으로 취소되지 않습니다. 마지막으로 정상적인 완료 및 잡힌 스크립트 오류에 대해 작동합니다. 비상 정지는 청소 장치로 사용할 수 없습니다.

<a name="entry-api-uo-findvertical-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-findvertical-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="entry-api-uo-findvertical-1-읽기-설정-및-범위-제한---직접-스크립트"></a>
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

<a name="entry-api-uo-findvertical-2-임시-지상-수색---스크립트-기능"></a>
#### 2. 임시 지상 수색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전 호출 코드의 설정을 저장합니다. 10는 FindVertical만 변경됩니다. 두 번째 한도는 동일하게 유지됩니다. 0x0EED - 골드 그래픽, -1 - 모든 hue, Container=-1 - 월드, false - 컨테이너 재귀 없음. id - 하나 serial; != 0 가용성을 확인합니다. FindCount 전체 개체/스택 수를 계산합니다. 최종적으로 결과 목록이 아닌 설정을 복원합니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-findvertical-3-전체-기능-countgroundinrange---스크립트-클래스"></a>
#### 3. 전체 기능 CountGroundInRange - 스크립트 클래스

**매개변수와 실행 흐름:**

- CountGroundInRange(graphic, radius, height)는 두 제한을 모두 저장하고, radius=5 및 height=10를 설정하고, graphic=0x0EED를 찾아 FindCount()를 반환합니다. 스택은 하나의 개체로 간주됩니다. 전체 기능은 Main 다음에 제공됩니다. 마지막으로 리턴을 통해 종료하는 경우에도 두 제한을 모두 복원합니다. 검색 결과는 계속 사용 가능합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findvertical-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-findvertical-uofindvertical--uofindvertical"></a>
#### `UO.FindVertical()` — `UO.FindVertical()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-c8671ba0e30df4a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](KO-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](KO-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<a name="entry-api-uo-findvertical-uofindverticalvalue--uofindverticalany"></a>
#### `UO.FindVertical(value)` — `UO.FindVertical(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-C#helper-c8671ba0e30df4a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindVertical`](KO-Runtime-Helpers-8#helper-8a6e36f69d4d46ac): `bridge.SetFindVertical(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](KO-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "findvertical":

                    if (arguments.Length > 0) { bridge.SetFindVertical(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindVertical());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fireresist"></a>

[Українська](UO-Commands-09#entry-api-uo-fireresist) · [Русский](RU-UO-Commands-09#entry-api-uo-fireresist) · [English](EN-UO-Commands-07#entry-api-uo-fireresist) · [Deutsch](DE-UO-Commands-08#entry-api-uo-fireresist) · [Français](FR-UO-Commands-08#entry-api-uo-fireresist) · [Italiano](IT-UO-Commands-08#entry-api-uo-fireresist) · [Español](ES-UO-Commands-08#entry-api-uo-fireresist) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-fireresist) · [日本語](JA-UO-Commands-08#entry-api-uo-fireresist) · [한국어](KO-UO-Commands-08#entry-api-uo-fireresist)

<a name="entry-api-uo-fireresist-uofireresist"></a>
## UO.FireResist

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-fireresist-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FireResist();
```

현재 캐릭터의 저항 필드인 불을 읽습니다.

<a name="entry-api-uo-fireresist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-fireresist-반환값"></a>
### 반환값

int는 클라이언트 모델의 서명된 상태 값, -32768..32767입니다. 음수 값이 유지됩니다. 0는 실제 저항, 데이터 부족 또는 플레이어 누락/파괴일 수 있습니다. GetResist는 알 수 없는 선택기에 대해 0도 제공합니다. bool, ID, 스킬 한계나 저항 한계가 아닙니다. 1는 성공이 아닌 1점을 의미합니다.

<a name="entry-api-uo-fireresist-동작"></a>
### 동작

- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.FireResistance 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- 요소 필드는 확장된 CharacterStatus (0x11), type >= 4로 제공됩니다. 명령 자체는 서버 시대를 확인하지 않습니다. 이러한 필드가 없는 압축/이전 상태는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음에는 0입니다. 독 저항은 Poisoned 플래그가 아닙니다. 또한 주문 저항 스킬도 아닙니다.
- CharacterStatus는 이름, 체력, 자신의 특성을 변경하기 전에 필요한 신체를 확인한 다음 각 저항 단어를 서명된 Int16으로 변환합니다. 잘린 필수 본문은 이전 데이터를 변경하지 않습니다. 선택적 꼬리 type 6는 동일한 규칙을 유지합니다. 저항 명령은 최대 한계를 읽지 않습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-fireresist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-fireresist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FireResist();
UO.Print("FireResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-fireresist-1-저장된-값-인쇄---직접-스크립트"></a>
#### 1. 저장된 값 인쇄 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번의 호출 결과를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다. 논쟁은 없습니다. 자신의 성격을 읽을 수 있습니다.

```csharp
var value = UO.FireResist();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-fireresist-2-두-이미지-비교---스크립트-기능"></a>
#### 2. 두 이미지 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전후 사이에는 UO.Wait(500) 밀리초가 있습니다. 차이는 음수가 될 수 있습니다. 중간 업데이트가 누락될 수 있습니다. 일시 정지는 지연 API이 아닌 예를 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.FireResist();
    await Delay(500);
    var after = UO.FireResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-fireresist-3-최소-저항-테스트-기능-완료---스크립트-클래스"></a>
#### 3. 최소 저항 테스트 기능 완료 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소=50는 클라이언트 제한이 아닌 요구 사항의 예입니다. ResistanceAtLeast는 누락된 플레이어를 거부하고 하나의 값을 읽고 bool를 반환합니다: true 또는 값 >= 최소인 경우 false. 저항 자체는 bool가 아닙니다. 함수는 아래에 완전히 선언되어 있습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.FireResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fireresist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-fireresist-uofireresist--uofireresist"></a>
#### `UO.FireResist()` — `UO.FireResist()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f10bb012b7c803ed).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](KO-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "fireresist": return new InjectionValue(bridge.FireResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-flying"></a>

[Українська](UO-Commands-09#entry-api-uo-flying) · [Русский](RU-UO-Commands-09#entry-api-uo-flying) · [English](EN-UO-Commands-07#entry-api-uo-flying) · [Deutsch](DE-UO-Commands-08#entry-api-uo-flying) · [Français](FR-UO-Commands-08#entry-api-uo-flying) · [Italiano](IT-UO-Commands-08#entry-api-uo-flying) · [Español](ES-UO-Commands-08#entry-api-uo-flying) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-flying) · [日本語](JA-UO-Commands-08#entry-api-uo-flying) · [한국어](KO-UO-Commands-08#entry-api-uo-flying)

<a name="entry-api-uo-flying-uoflying"></a>
## UO.Flying

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-flying-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Flying();
int UO.Flying(object? id);
```

캐릭터가 현재 날고 있는지 확인합니다. 이는 일반적으로 Gargoyle에 필요합니다. 예를 들어 경로를 시작하기 전이나 비행 활성화를 요청하기 전입니다. "내 캐릭터가 지금 날고 있나요?"라는 질문에 답합니다. 논쟁없이. 이 명령은 상태만 읽습니다. 비행, 착륙 또는 캐릭터 이동을 활성화하지 않습니다.

<a name="entry-api-uo-flying-매개변수"></a>
### 매개변수

- `id` - 선택 사항 serial 문자: 숫자, 16진수 문자열, self, lasttarget 또는 UO.AddObject을 통해 저장된 이름. 인수가 없으면 귀하의 캐릭터가 사용됩니다. 이것은 특정 mobile의 ID이며, graphic/type도 아니고 Z의 좌표도 아닙니다. 알 수 없는 이름, 누락/제거된 mobile 또는 항목에 0이 표시됩니다.

<a name="entry-api-uo-flying-반환값"></a>
### 반환값

숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이것은 숫자 플래그입니다: C#에서 결과를 확인하세요!= 0 또는 결과 == 0. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다. 1 - mobile에는 IsFlying이 있고, 0에는 플래그가 없거나 mobile가 없습니다. 고도 Z 자체가 비행을 의미하는 것은 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-flying-동작"></a>
### 동작

- 주요 게임 응용 프로그램은 가고일의 비행입니다. 그러나 getter는 경합을 확인하지 않습니다. 이 클라이언트에서는 프로토콜 버전 7.0.0.0 이상을 사용하여 mobile에서 0x04 비트를 읽습니다. 이전 프로토콜에서는 0를 반환합니다. 지붕 위에 서기, 높은 Z, 날개 애니메이션 또는 가고일 경주 자체는 비행이 가능하다는 증거가 아닙니다.
- 상태 변경을 위한 별도의 UO.ToggleFly()가 있습니다. "켜기" 명령이 아닌 스위치 요청을 보냅니다. 이미 비행 중이라면 착륙을 요청하는 전화가 반복됩니다. 서버가 실패할 수 있습니다. 메시지가 표시된 후 제한적으로 기다리면서 Flying을 다시 읽으세요. false도 캐릭터/데이터가 없어도 가능하므로 액션 플레이 전 Connected를 확인하세요.
- 로컬 모델을 읽습니다. 대상을 열지 않고, 상태를 요청하지 않으며, 플래그를 변경하지 않으며, 패킷을 보내지 않습니다. 삭제된 개체는 해당 항목이 사전에서 삭제되기 전에도 누락된 것으로 간주됩니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.

<a name="entry-api-uo-flying-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-flying-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Flying();
UO.Print("Flying: " + Convert.ToString(result));
```

<a name="entry-api-uo-flying-1-다음-스크립트-단계-전-모드-확인---직접-스크립트"></a>
#### 1. 다음 스크립트 단계 전 모드 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 괄호는 self을 나타냅니다. true는 1와 같고, false는 0와 같습니다. UO.Flying() { ... }가 허용되는 경우. 이 예에서는 아무것도 전환하지 않습니다.

```csharp
var active = UO.Flying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-flying-2-이전에-선택한-캐릭터-확인---스크립트-기능"></a>
#### 2. 이전에 선택한 캐릭터 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- ReadState(obj)는 serial/alias를 취하고 상태를 반환합니다. 전체 정의는 아래와 같습니다. 객체가 없으면 읽기 전에 처리됩니다. 다른 사람의 캐릭터도 클라이언트가 이미 받은 데이터와 비교하여 확인됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.Flying(obj);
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

<a name="entry-api-uo-flying-3-한-번-비행을-요청하고-결과를-기다리세요---시나리오-수업"></a>
#### 3. 한 번 비행을 요청하고 결과를 기다리세요 - 시나리오 수업

**매개변수와 실행 흐름:**

- 비행 지원 서버의 가고일에 대한 예입니다. EnsureFlight(timeoutMs)는 비행이 관찰되면 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. 2000 — 대기 제한(밀리초); 50 ms마다 확인합니다. 이미 비행 중이라면 ToggleFly가 호출되지 않습니다. 최대 1개의 요청이 전송되면 응답 상태가 확인됩니다. 스크립트 일시 중지/스케줄러 지연으로 인해 실시간이 늘어날 수 있습니다.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.Flying()))
        {
            return true;
        }

        UO.ToggleFly();
        var waited = 0;
        while (Truth(waited < timeoutMs))
        {
            if (!(Truth(UO.Connected())))
            {
                return false;
            }

            if (Truth(UO.Flying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.Flying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-flying-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-flying-uoflying--uoflying"></a>
#### `UO.Flying()` — `UO.Flying()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](KO-Runtime-Helpers-B#helper-ba1d4031a6773bc6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](KO-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Flying() => bridge.Flying(bridge.Self);
```

<a name="entry-api-uo-flying-uoflyingid--uoflyingany"></a>
#### `UO.Flying(id)` — `UO.Flying(Any)`

**매개변수:** `id` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Flying`](KO-Runtime-Helpers-E#helper-e6eaa8d95ceee015).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Flying`](KO-Runtime-Helpers-E#helper-eb9172be848e2db4): `bridge.Flying(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Flying(InjectionValue id) => bridge.Flying(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-followers"></a>

[Українська](UO-Commands-09#entry-api-uo-followers) · [Русский](RU-UO-Commands-10#entry-api-uo-followers) · [English](EN-UO-Commands-07#entry-api-uo-followers) · [Deutsch](DE-UO-Commands-08#entry-api-uo-followers) · [Français](FR-UO-Commands-08#entry-api-uo-followers) · [Italiano](IT-UO-Commands-08#entry-api-uo-followers) · [Español](ES-UO-Commands-08#entry-api-uo-followers) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-followers) · [日本語](JA-UO-Commands-09#entry-api-uo-followers) · [한국어](KO-UO-Commands-08#entry-api-uo-followers)

<a name="entry-api-uo-followers-uofollowers"></a>
## UO.Followers

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-followers-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Followers();
```

캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
캐릭터의 상태 카운터(점유된 애완동물 제어 슬롯)를 읽습니다.

<a name="entry-api-uo-followers-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-followers-반환값"></a>
### 반환값

int - 클라이언트 모델에서는 애완동물 제어 슬롯, 0..255를 차지합니다. 0는 실제 값이거나, 데이터가 없거나, 누락/파괴된 플레이어일 수 있습니다. 이는 bool, ID 또는 type가 아닌 수량입니다. 1는 성공이 아니라 하나의 단위를 의미합니다. 이 명령은 개체를 반복하지 않으며 배열을 반환하지 않습니다.

<a name="entry-api-uo-followers-동작"></a>
### 동작

- 예를 들어, 5의 3이 사용 중이고 2 슬롯은 비어 있습니다. 4 값은 한 슬롯에 생물 4개, 4개에 생물 1개 또는 기타 조합을 의미할 수 있습니다. 2에 있는 생물의 경우 "busy < maximum" 체크 슬롯으로는 충분하지 않습니다. 최대 - 현재 >= 2가 필요합니다. 특정 생물의 비용과 한도는 서버에 의해 결정됩니다. FollowersMax를 상수 5로 대체하지 마세요.
- 0는 애완동물이 분실, 사망 또는 석방되었음을 증명하지 않습니다. 애완동물이 비어 있거나 상태가 아직 업데이트되지 않았을 수 있습니다. 카운터의 증가는 제어권 변경의 추가적인 신호일 뿐입니다. 어떤 생물이 길들여졌는지 결정하지 않습니다. 서버와 펫 자체의 메시지도 확인해보세요. 이 슬롯은 마구간의 장소와 동일하지 않습니다.
- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.Followers 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- PetsCurrent/Followers는 상태 type >= 3에서 점유된 제어 슬롯을 보고합니다. 애완동물 한 마리가 여러 슬롯을 차지할 수 있습니다. 소환 및 길들인 생물에 대한 규칙은 서버에서 설정합니다. 이것은 보이는 mobile의 숫자도 아니고, ID 애완동물의 목록도 아니고, 근처에 있는 동물의 숫자도 아닙니다.
- CharacterStatus는 업데이트하기 전에 필요한 본문을 확인합니다. Weight는 자체 확장 상태인 슬롯 - type 3, Luck - type 4, 서버 WeightMax - type 5에서 사용할 수 있습니다. 선택적 카운터가 없는 컴팩트/오래된 패키지는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음부터 시작됩니다. 통화는 새로운 상태를 받았다는 것을 증명하지 않습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

<a name="entry-api-uo-followers-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-followers-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Followers();
UO.Print("Followers: " + Convert.ToString(result));
```

<a name="entry-api-uo-followers-1-종료하기-전에-사용-가능한-슬롯-계산---직접-스크립트"></a>
#### 1. 종료하기 전에 사용 가능한 슬롯 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 - 사용 중, 최대 - 제한, freeSlots - 차이. 알 수 없는/0 제한 또는 일관성 없는 데이터가 있는 경우 공간이 사용 가능하다고 주장하지 않고 예제가 종료됩니다. 이 명령은 최신 상태만 읽고 새 업데이트를 요청하지 않습니다.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-followers-2-동물-길들이기-전-용량-확인---스크립트-기능"></a>
#### 2. 동물 길들이기 전 용량 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 ID가 lasttarget에 있도록 원하는 동물을 선택하세요. requiredSlots=2 - 예시 설정, 서버에 있는 이 생물의 실제 비용으로 대체하세요. 공간이 부족할 경우 대상이 설정되지 않으며 스킬이 호출되지 않습니다. 그렇지 않으면 대상의 대기열은 단일 인수 UseSkill("동물 길들이기") 이전에 준비됩니다. 시도를 시작한다고 해서 성공이 보장되는 것은 아닙니다. 기술, 범위, 길들임 가능성 및 서버 응답이 중요합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-followers-3-비용이-다른-생물에-대한-재사용-확인---시나리오-클래스"></a>
#### 3. 비용이 다른 생물에 대한 재사용 확인 - 시나리오 클래스

**매개변수와 실행 흐름:**

- CanAddFollower는 새로운 UO 명령이 아니라 완전히 선언된 사용자 도우미입니다. 캐시 제한이 충분하면 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. extraSlots 매개변수는 type/ID가 아니라 ADDED되는 생물의 비용입니다. 2 - 예; 해당 기능은 길들이거나 소환하지 않습니다. 점검은 조치 직전에 반복되어야 합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Followers();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-followers-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-followers-uofollowers--uofollowers"></a>
#### `UO.Followers()` — `UO.Followers()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Followers]`](KO-Runtime-Helpers-F#helper-f2cd726d2294c454).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](KO-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-followersmax"></a>

[Українська](UO-Commands-10#entry-api-uo-followersmax) · [Русский](RU-UO-Commands-10#entry-api-uo-followersmax) · [English](EN-UO-Commands-07#entry-api-uo-followersmax) · [Deutsch](DE-UO-Commands-08#entry-api-uo-followersmax) · [Français](FR-UO-Commands-08#entry-api-uo-followersmax) · [Italiano](IT-UO-Commands-08#entry-api-uo-followersmax) · [Español](ES-UO-Commands-08#entry-api-uo-followersmax) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-followersmax) · [日本語](JA-UO-Commands-09#entry-api-uo-followersmax) · [한국어](KO-UO-Commands-08#entry-api-uo-followersmax)

<a name="entry-api-uo-followersmax-uofollowersmax"></a>
## UO.FollowersMax

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-followersmax-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.FollowersMax();
```

캐릭터에 다음 길들여지거나 소환되는 생물을 위한 충분한 공간이 있는지 미리 결정하는 데 도움이 됩니다. Followers는 점유된 제어 슬롯을 표시하고, FollowersMax는 총 한도를 나타냅니다. 이것은 근처에 있는 동물의 수나 이동 명령 Follow가 아닙니다.
캐릭터의 상태 카운터(최대 애완동물 제어 슬롯)를 읽습니다.

<a name="entry-api-uo-followersmax-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-followersmax-반환값"></a>
### 반환값

int - 클라이언트 모델에서는 최대 애완동물 제어 슬롯, 0..255. 0는 실제 값이거나, 데이터가 없거나, 누락/파괴된 플레이어일 수 있습니다. 이는 bool, ID 또는 type가 아닌 수량입니다. 1는 성공이 아니라 하나의 단위를 의미합니다. 이 명령은 개체를 반복하지 않으며 배열을 반환하지 않습니다.

<a name="entry-api-uo-followersmax-동작"></a>
### 동작

- 예를 들어, 5의 3이 사용 중이고 2 슬롯은 비어 있습니다. 4 값은 한 슬롯에 생물 4개, 4개에 생물 1개 또는 기타 조합을 의미할 수 있습니다. 2에 있는 생물의 경우 "busy < maximum" 체크 슬롯으로는 충분하지 않습니다. 최대 - 현재 >= 2가 필요합니다. 특정 생물의 비용과 한도는 서버에 의해 결정됩니다. FollowersMax를 상수 5로 대체하지 마세요.
- 0는 애완동물이 분실, 사망 또는 석방되었음을 증명하지 않습니다. 애완동물이 비어 있거나 상태가 아직 업데이트되지 않았을 수 있습니다. 카운터의 증가는 제어권 변경의 추가적인 신호일 뿐입니다. 어떤 생물이 길들여졌는지 결정하지 않습니다. 서버와 펫 자체의 메시지도 확인해보세요. 이 슬롯은 마구간의 장소와 동일하지 않습니다.
- 이 명령은 인수를 사용하지 않습니다. 위의 정확한 서명을 사용하세요.
- 게임 스레드에서 읽으면 Player가 필요합니다.FollowersMax 현재 플레이어가 존재하고 파괴되지 않은 경우; 그렇지 않으면 0. 장비가 정렬되지 않고, 보너스가 다시 계산되지 않으며, 상태가 요청되지 않으며, 업데이트를 기다리지 않습니다. 현재 유령은 파괴된 플레이어와 동일하지 않습니다.
- PetsMax/FollowersMax는 여유 슬롯이 아닌 type >= 3 상태에서 서버가 허용하는 총 슬롯 제한을 보고합니다. 한도보다 더 많은 슬롯이 점유되어 있을 수 있습니다. 여유 용량을 최대 전류로 간주하고 음의 결과를 0로 바꿉니다. 팀은 아무것도 공개하지 않으며, 길들이거나 요구하지도 않습니다.
- CharacterStatus는 업데이트하기 전에 필요한 본문을 확인합니다. Weight는 자체 확장 상태인 슬롯 - type 3, Luck - type 4, 서버 WeightMax - type 5에서 사용할 수 있습니다. 선택적 카운터가 없는 컴팩트/오래된 패키지는 이전 캐시를 그대로 유지합니다. 새 플레이어는 처음부터 시작됩니다. 통화는 새로운 상태를 받았다는 것을 증명하지 않습니다.
- 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다. C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

<a name="entry-api-uo-followersmax-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-followersmax-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.FollowersMax();
UO.Print("FollowersMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-followersmax-1-종료하기-전에-사용-가능한-슬롯-계산---직접-스크립트"></a>
#### 1. 종료하기 전에 사용 가능한 슬롯 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 - 사용 중, 최대 - 제한, freeSlots - 차이. 알 수 없는/0 제한 또는 일관성 없는 데이터가 있는 경우 공간이 사용 가능하다고 주장하지 않고 예제가 종료됩니다. 이 명령은 최신 상태만 읽고 새 업데이트를 요청하지 않습니다.

```csharp
var current = UO.Followers();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-followersmax-2-동물-길들이기-전-용량-확인---스크립트-기능"></a>
#### 2. 동물 길들이기 전 용량 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 먼저 ID가 lasttarget에 있도록 원하는 동물을 선택하세요. requiredSlots=2 - 예시 설정, 서버에 있는 이 생물의 실제 비용으로 대체하세요. 공간이 부족할 경우 대상이 설정되지 않으며 스킬이 호출되지 않습니다. 그렇지 않으면 대상의 대기열은 단일 인수 UseSkill("동물 길들이기") 이전에 준비됩니다. 시도를 시작한다고 해서 성공이 보장되는 것은 아닙니다. 기술, 범위, 길들임 가능성 및 서버 응답이 중요합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-followersmax-3-비용이-다른-생물에-대한-재사용-확인---시나리오-클래스"></a>
#### 3. 비용이 다른 생물에 대한 재사용 확인 - 시나리오 클래스

**매개변수와 실행 흐름:**

- CanAddFollower는 새로운 UO 명령이 아니라 완전히 선언된 사용자 도우미입니다. 캐시 제한이 충분하면 1/true를 반환하고, 그렇지 않으면 0/false를 반환합니다. extraSlots 매개변수는 type/ID가 아니라 ADDED되는 생물의 비용입니다. 2 - 예; 해당 기능은 길들이거나 소환하지 않습니다. 점검은 조치 직전에 반복되어야 합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.FollowersMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-followersmax-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-followersmax-uofollowersmax--uofollowersmax"></a>
#### `UO.FollowersMax()` — `UO.FollowersMax()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [FollowersMax]`](KO-Runtime-Helpers-0#helper-0105e30390d979e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](KO-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](KO-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fontcolor"></a>

[Українська](UO-Commands-10#entry-api-uo-fontcolor) · [Русский](RU-UO-Commands-10#entry-api-uo-fontcolor) · [English](EN-UO-Commands-07#entry-api-uo-fontcolor) · [Deutsch](DE-UO-Commands-08#entry-api-uo-fontcolor) · [Français](FR-UO-Commands-08#entry-api-uo-fontcolor) · [Italiano](IT-UO-Commands-08#entry-api-uo-fontcolor) · [Español](ES-UO-Commands-08#entry-api-uo-fontcolor) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-fontcolor) · [日本語](JA-UO-Commands-09#entry-api-uo-fontcolor) · [한국어](KO-UO-Commands-08#entry-api-uo-fontcolor)

<a name="entry-api-uo-fontcolor-uofontcolor"></a>
## UO.FontColor

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-fontcolor-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.FontColor(object? color);
```

hue를 이 스크립트의 후속 로컬 UO.UOAMessage로 설정합니다. 캐릭터의 음성 색상, 일반 UO.Print, InfoFindList 또는 IDE 테마를 변경하지 않습니다.

<a name="entry-api-uo-fontcolor-매개변수"></a>
### 매개변수

- `color` — 필수 숫자 인덱스 hue 0..65535(예: 0x0044). 이것은 RGB이 아닙니다. int는 내부에 저장되며, 출력이 ushort로 줄어들면; -1은 재설정을 의미하지 않으며 65535가 됩니다. 새 런타임의 초기 값은 0x03B2입니다. 논쟁이 없으면 형식도 없습니다.

<a name="entry-api-uo-fontcolor-반환값"></a>
### 반환값

void: 결과 없음, 오래된 색상 또는 성공 기호. 나중에 설정을 되돌리려면 선택한 hue를 스크립트 변수에 저장하세요.

<a name="entry-api-uo-fontcolor-동작"></a>
### 동작

- 상태만 변경됩니다.FontColor, 메시지를 인쇄하거나 네트워크 패킷을 보내지 않습니다.
- 동일한 런타임에서 다음 FontColor까지 유효합니다. 또 다른 독립 스크립트에는 자체 상태가 있습니다. UO.Print(text,color)는 색상을 직접 설정하고 FontColor를 읽지 않습니다.

<a name="entry-api-uo-fontcolor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-fontcolor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="entry-api-uo-fontcolor-1-하이라이트-재고-경고---직접-스크립트"></a>
#### 1. 하이라이트 재고 경고 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0021 — 색인 hue; 최종 색상은 클라이언트의 색상 파일에 따라 다릅니다. 메시지는 로컬에서 볼 수 있습니다. 캐릭터가 말하지 않습니다.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-fontcolor-2-일반-색상-알림-절차---스크립트-기능"></a>
#### 2. 일반 색상 알림 절차 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전체 공지에는 텍스트와 hue가 허용됩니다. 마지막으로 설치된 hue는 이 런타임의 다음 UOAMessage에도 남아 있습니다. 여기에서는 읽을 수 있는 내장 FontColor()이 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="entry-api-uo-fontcolor-3-알려진-기본-색상으로-되돌리기---스크립트-클래스"></a>
#### 3. 알려진 기본 색상으로 되돌리기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x03B2 — 새 런타임의 초기 값 FontColor. 마지막으로 정상적인 완료/오류 처리 시 선택한 기반을 정확하게 반환합니다. 알 수 없는 이전 값은 복원되지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-fontcolor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**매개변수:** `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-8#helper-89671fd2258300b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-forget"></a>

[Українська](UO-Commands-10#entry-api-uo-forget) · [Русский](RU-UO-Commands-10#entry-api-uo-forget) · [English](EN-UO-Commands-07#entry-api-uo-forget) · [Deutsch](DE-UO-Commands-08#entry-api-uo-forget) · [Français](FR-UO-Commands-08#entry-api-uo-forget) · [Italiano](IT-UO-Commands-08#entry-api-uo-forget) · [Español](ES-UO-Commands-08#entry-api-uo-forget) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-forget) · [日本語](JA-UO-Commands-09#entry-api-uo-forget) · [한국어](KO-UO-Commands-08#entry-api-uo-forget)

<a name="entry-api-uo-forget-uoforget"></a>
## UO.Forget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-forget-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Forget(object? name);
```

메시지 없이 런타임 개체에서 저장된 이름을 제거합니다.

<a name="entry-api-uo-forget-매개변수"></a>
### 매개변수

- `name` — string로 변환되는 항목 이름입니다.

<a name="entry-api-uo-forget-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="entry-api-uo-forget-동작"></a>
### 동작

- 분기는 state.Objects.Remove를 호출합니다. DeleteObject와 달리 이 양식은 확인을 인쇄하거나 누락된 이름을 보고하지 않습니다. 게임 월드 개체는 삭제되지 않습니다.

<a name="entry-api-uo-forget-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-forget-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Forget");
UO.Forget("temporary");
```

<a name="entry-api-uo-forget-1-임시-이름-삭제---직접-스크립트"></a>
#### 1. 임시 이름 삭제 - 직접 스크립트

**매개변수와 실행 흐름:**

- serial와의 이름 연결만 제거됩니다.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

<a name="entry-api-uo-forget-2-이름-누락---스크립트-기능"></a>
#### 2. 이름 누락 - 스크립트 기능

**매개변수와 실행 흐름:**

- 메시지 없이 누락된 이름이 허용됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Forget("missing-example-name");
    return null;
}
```

<a name="entry-api-uo-forget-3-변수의-이름---스크립트-클래스"></a>
#### 3. 변수의 이름 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 삭제는 정확한 이름 문자열을 참조합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-forget-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-forget-uoforgetname--uoforgetany"></a>
#### `UO.Forget(name)` — `UO.Forget(Any)`

**매개변수:** `name` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-D#helper-d3a33f11dfa9fd9d).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](KO-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-foundedparamid"></a>

[Українська](UO-Commands-10#entry-api-uo-foundedparamid) · [Русский](RU-UO-Commands-10#entry-api-uo-foundedparamid) · [English](EN-UO-Commands-08#entry-api-uo-foundedparamid) · [Deutsch](DE-UO-Commands-08#entry-api-uo-foundedparamid) · [Français](FR-UO-Commands-08#entry-api-uo-foundedparamid) · [Italiano](IT-UO-Commands-08#entry-api-uo-foundedparamid) · [Español](ES-UO-Commands-08#entry-api-uo-foundedparamid) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-foundedparamid) · [日本語](JA-UO-Commands-09#entry-api-uo-foundedparamid) · [한국어](KO-UO-Commands-08#entry-api-uo-foundedparamid)

<a name="entry-api-uo-foundedparamid-uofoundedparamid"></a>
## UO.FoundedParamId

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-foundedparamid-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.FoundedParamId();
```

일치하는 검색 패턴 대안의 수를 반환합니다.

<a name="entry-api-uo-foundedparamid-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-foundedparamid-반환값"></a>
### 반환값

int는 |를 통해 비어 있지 않은 대안 목록에 있는 0의 인덱스입니다. 성공|실패는 성공을 의미하는 0, 실패를 의미하는 1를 제공합니다. 적합한 대안이 여러 개 있는 경우 템플릿의 첫 번째 대안이 사용됩니다. 일치하지 않거나 직접 Journal 이후에도 0. 이는 작성자의 serial도 아니고 줄번호도 아니고 메시지의 type도 아닙니다.

<a name="entry-api-uo-foundedparamid-동작"></a>
### 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 먼저 검색결과 확인 > 0. 0 값 자체가 성공을 확인하지는 않습니다. 번호를 매기기 전에 가장자리 공간과 빈 대안이 제거됩니다.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . 이 적응에서 ID는 대안을 나타내며 작성자 및 유형 필드는 LineID/LineMsgType를 통해 별도로 사용할 수 있습니다.

<a name="entry-api-uo-foundedparamid-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-foundedparamid-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.FoundedParamId();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-foundedparamid-1-두-가지-결과---직접-스크립트"></a>
#### 1. 두 가지 결과 - 직접 스크립트

**매개변수와 실행 흐름:**

- 성공은 0의 대안이고, 실패는 1의 대안입니다. 검색 성공 여부는 별도로 확인됩니다.
- 이는 서버의 게임 동작 확인이 아닌 텍스트 분석입니다.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.FoundedParamId();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-foundedparamid-2-대소문자-없는-세-가지-선택---스크립트-기능"></a>
#### 2. 대소문자 없는 세 가지 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- -1는 레지스터를 비활성화합니다. 결과 0, 1, 2는 대안의 순서에 해당합니다.
- 문자열에 여러 옵션이 포함된 경우 순서대로 첫 번째로 일치하는 패턴이 반환됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.FoundedParamId();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-foundedparamid-3-다른-줄을-읽기-전에-결과-저장---스크립트-클래스"></a>
#### 3. 다른 줄을 읽기 전에 결과 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Journal(0)는 선택 사항을 변경하고 ID 대안을 재설정하므로 결과가 미리 저장됩니다.
- Journal 이후의 새로운 getter 호출은 더 이상 이전 패턴을 설명하지 않습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.FoundedParamId();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-foundedparamid-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-foundedparamid-uofoundedparamid--uofoundedparamid"></a>
#### `UO.FoundedParamId()` — `UO.FoundedParamId()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e2e42de373948061).

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "foundedparamid":

                    return new InjectionValue(foundedTextId >= 0 ? foundedTextId : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-frozen"></a>

[Українська](UO-Commands-10#entry-api-uo-frozen) · [Русский](RU-UO-Commands-10#entry-api-uo-frozen) · [English](EN-UO-Commands-08#entry-api-uo-frozen) · [Deutsch](DE-UO-Commands-08#entry-api-uo-frozen) · [Français](FR-UO-Commands-08#entry-api-uo-frozen) · [Italiano](IT-UO-Commands-08#entry-api-uo-frozen) · [Español](ES-UO-Commands-08#entry-api-uo-frozen) · [繁體中文](ZH-TW-UO-Commands-07#entry-api-uo-frozen) · [日本語](JA-UO-Commands-09#entry-api-uo-frozen) · [한국어](KO-UO-Commands-08#entry-api-uo-frozen)

<a name="entry-api-uo-frozen-uofrozen"></a>
## UO.Frozen

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-frozen-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Frozen();
int UO.Frozen(object? value);
```

클라이언트에 알려진 캐릭터의 마비 플래그를 확인합니다.

<a name="entry-api-uo-frozen-매개변수"></a>
### 매개변수

- `value` - 선택 사항 serial/ID mobile: 숫자, 16진수 문자열, self, lasttarget 또는 기타 표준 개체 이름 또는 AddObject 이름. 이것은 graphic/type이 아닙니다. 인수가 없으면 self가 사용됩니다. 알 수 없는 이름은 0에서 해결됩니다. 타겟이 열리지 않습니다.

<a name="entry-api-uo-frozen-반환값"></a>
### 반환값

숫자 플래그 int: 1 (조건 충족) - 로드됨 mobile에는 플래그 IsParalyzed이 있습니다. 0 (조건이 충족되지 않음) - 플래그 없음, mobile 알 수 없음, 삭제되었거나 개체가 항목입니다. 이는 마비 시간이 아니며 0 결과로 이동 능력을 보장하지 않습니다.

<a name="entry-api-uo-frozen-동작"></a>
### 동작

- 마비 플래그를 확인하려면 Paralyzed를 사용하세요. Is/Get, GetParalisa, Frozen 및 GetLocked 옵션은 동일한 플래그를 읽습니다.
- 이 명령은 로컬 데이터만 읽습니다. 마비를 적용하거나 제거하지 않으며, 마비가 끝날 때까지 기다리지 않으며, 서버에 업데이트 요청을 보내지 않습니다.
- 이 명령의 결과는 int 유형입니다. if (value != 0) 또는 if (value == 0)를 사용하세요. true/false 및 C#의 if (값)과의 직접 비교는 허용되지 않습니다. 값은 수량이나 ID이 아닌 플래그의 의미를 유지합니다.

<a name="entry-api-uo-frozen-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-frozen-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Frozen();
UO.Print("Frozen: " + Convert.ToString(result));
```

<a name="entry-api-uo-frozen-1-true---직접-스크립트를-통해-자신을-테스트해-보세요"></a>
#### 1. true - 직접 스크립트를 통해 자신을 테스트해 보세요.

**매개변수와 실행 흐름:**

- 빈 괄호는 self를 선택합니다. 상태는 플래그의 하나의 스냅샷을 저장합니다. true은 수치상수 1입니다.
- false 결과는 벽, 체력 부족 또는 기타 정지 이유를 배제하지 않습니다.

```csharp
var state = UO.Frozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-frozen-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- target은 마지막 타겟의 16진수 문자열 serial을 저장합니다. IsNpc는 플레이어를 포함하여 로드된 mobile인지 확인합니다.
- 인수가 포함된 명령은 대상을 읽습니다. 그녀는 새로운 캐릭터를 선택하거나 변경하지 않습니다 lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Frozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-frozen-3-마비가-제거될-때까지-제한된-대기---시나리오-수업"></a>
#### 3. 마비가 제거될 때까지 제한된 대기 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100ms 동안 10 이상 일시 중지되지 않습니다. 인수 없이 호출할 때마다 self를 다시 읽습니다.
- 루프 후에는 self 존재 여부를 별도로 확인합니다. 이는 약 1초 동안의 관찰과 명령 실행을 합한 것이며 마비가 완전히 제거된다는 보장은 없습니다.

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
        var attempts = 0;
        while (Truth(Truth(UO.Frozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Frozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-frozen-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-frozen-uofrozen--uofrozen"></a>
#### `UO.Frozen()` — `UO.Frozen()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](KO-Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-0#helper-045fc96bd5074114).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-frozen-uofrozenvalue--uofrozenany"></a>
#### `UO.Frozen(value)` — `UO.Frozen(Any)`

**매개변수:** `value` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Frozen]`](KO-Runtime-Helpers-4#helper-431cdec450491481).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](KO-Runtime-Helpers-A#helper-a062bbe7c25d344e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](KO-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](KO-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API 생성:** 이 함수들은 API를 등록합니다. 명령을 호출할 때마다 다시 실행되지 않습니다.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](KO-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


