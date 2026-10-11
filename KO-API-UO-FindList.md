[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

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

## 매개변수

- `list` — 비어 있지 않은 집합의 이름 AddFindList; 또는 숫자로 구성된 평면 배열 type; 또는 "0x0EED|0x0F7A"와 같이 |, 쉼표, 세미콜론 또는 공백으로 구분된 유형의 문자열입니다. 배열/문자열 유형은 hue를 사용합니다. 배열 내의 [type,hue] 쌍은 지원되지 않습니다. hue의 경우 명명된 세트를 만듭니다. 항목의 순서에 따라 우선순위가 결정됩니다. 항목의 그래픽/type은 serial이 아닌 body mobile입니다. 일반적으로 int 0..65535(0x0EED 포함); -1 또는 0xFFFF는 검색 시 type를 의미합니다. 항목당 하나의 값을 제공하십시오. 여러 유형이 별도의 호출로 추가됩니다.
- `container` — 기본값 -1: 루트 컨테이너가 문자인 아이템(중첩된 가방 및 장비 포함) "my" = -1. ground, "ground", UO.Ground(), 숫자 0 또는 1 세계 선택: self를 제외한 지상 및 모바일 아이템. 컨테이너의 "backpack" 또는 serial >1 재귀 없이 직접 콘텐츠만 검색합니다. 개체 별칭은 serial로 확인됩니다. 잘못된 별칭은 0를 제공할 수 있으므로 미리 GetSerial로 확인하세요.
- `distance` — max(abs(dx),abs(dy))에 따른 음수가 아닌 셀 반경; 대각선 - 하나의 셀. 검색에 유효함 ground; 컨테이너의 직접적인 내용물은 거리에 의해 제한되지 않습니다. 기본적으로 음수 인수를 사용하면 UO.FindDistance()가 사용됩니다. 0 - 동일 X/Y.
- `notoriety` — 기본값 - 1, 모든 코드. 단일 숫자, 문자열 "5|6" 또는 단순 숫자 배열은 허용되는 휴대폰 코드를 지정합니다. 이 필터를 사용하면 항목이 제외됩니다. 코드: 0 알 수 없음, 1 결백, 2 동맹, 3 회색, 4 범죄자, 5 적, 6 살인자, 7 무적; 관계의 의미는 서버에 의해 결정됩니다. 특정 코드가 없는 빈 마스크 /any/-1는 제한적이지 않습니다. 와일드카드와 코드를 혼합하는 경우 특정 코드에는 제한이 따릅니다. 숫자가 아닌 토큰은 유효한 토큰 옆에 무시됩니다. 잘못된 토큰으로만 구성된 마스크는 아무것도 찾지 못합니다.
- `nearest` — 기본값 false. false/0: 항목 우선순위를 먼저 나열한 다음 우선순위를 낮춥니다 serial. true/1: 거리 우선, 녹화 우선순위, serial 순입니다. 추가 필터가 아닌 주문입니다.
- `maxZ` — Z와 문자 사이에 허용되는 절대 차이가 있습니다. 기본 또는 음수 인수는 UO.FindVertical()입니다. 0는 동일한 Z만 허용합니다. 명시적인 serial 컨테이너 >1의 경우 로드된 컨테이너의 Z를 가져옵니다(아무것도 없으면 Z 항목). 다른 모드의 경우 - Z 후보. Gump에 있는 사물의 좌표는 세계의 높이가 아닙니다.
- `includeIgnored` — 기본적으로 false: 이 런타임의 Ignore에서 serial가 제외됩니다. true/1는 이 검색에만 포함되며 Ignore는 삭제되지 않습니다.

## 반환값

string: 첫 번째 결과의 16진수-serial(예: "0x40000011") 또는 일치하는 항목이 없는 경우 빈 문자열 ""입니다. 이것은 type이 아닌 ID, bool이 아닌 수량입니다. 결과를 확인하세요 != "", 결과 == true가 아닙니다. 비어 있지 않은 일반적인 쿼리의 경우 FindItem는 동일한 ID 숫자, FindCount() - 개별 객체의 수, GetFoundItems() - 숫자 배열 serial을 저장합니다.

## 동작

- 1 ~ 7 위치 인수; 꼬리만 건너뛸 수 있습니다. maxZ를 지정하려면 앞의 인수를 명시적으로 전달하세요. 검색은 로컬로 로드된 상태를 기반으로 동기식으로 이루어집니다. 즉, 컨테이너를 열지 않고, 콘텐츠를 로드하지 않고, 시선/가용성을 확인하지 않고, 공격하지 않습니다.
- 여러 규칙과 일치하더라도 각 개체는 한 번만 포함됩니다. 우선순위는 일치하는 첫 번째 항목입니다. 알 수 없는 이름은 유형 문자열로 구문 분석을 시도합니다. 읽을 수 없는 type/hue로 인해 변환 오류가 발생합니다.
- 비어 있지 않은 쿼리는 선택 전 이전 FindItem/FindCount/GetFoundItems를 지웁니다. 일치하는 항목이 없으면 빈 결과가 남습니다. 예외: 빈 배열 또는 빈 문자열 목록은 검색하기 전에 ""를 반환하고 이전 결과를 유지합니다. 이러한 호출 후에는 FindCount를 새로운 결과로 간주하지 마세요.
- AddFindList/ClearFindList/DeleteFindList 정의를 변경해도 이미 발견된 세트는 변경되지 않습니다. 이 런타임의 다른 검색은 FindItem 및 전체 배열을 대체하므로 중첩 검색 앞에 GetFoundItems를 저장하세요.
- 정의는 지정된 스크립트 런타임 상태에 있습니다. 독립적인 다른 런타임에는 자체 세트가 있습니다. IDE 창을 닫아도 이러한 규칙은 지워지지 않습니다. 이것은 설정 파일이나 전역 게임 개체 목록이 아닙니다.
- AddFindList 항목을 끝에 추가합니다. 반복은 삭제되지 않습니다. 키트를 다시 프로비저닝하려면 먼저 ClearFindList("name")으로 전화하세요. 정의를 변경해도 이미 수신된 FindItem/FindCount/GetFoundItems는 지워지지 않습니다.
- 레코드는 텍스트 필드를 저장합니다. 숫자 리터럴 0x0EED은 "3821"로 저장되고, 문자열 "0x0EED"은 "0x0EED"로 저장됩니다. 검색은 두 옵션을 모두 숫자로 변환하고 DeleteFindList는 저장된 텍스트를 비교합니다. 추가 및 삭제 시에도 동일한 양식을 사용하세요.
- FindList의 알 수 없는 이름은 빈 등록 세트가 아닙니다. 엔진은 이를 숫자 유형 목록으로 구문 분석하려고 시도합니다. 숫자가 아닌 이름을 사용하면 변환 오류가 발생합니다. 마지막 항목을 삭제한 후 해당 이름을 검색하기 전에 새 세트를 만드십시오.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 우선순위에 따라 리소스를 선택하고 하나의 스택을 전송 - 직접 스크립트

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

### 2. 두 악명 중 가장 가까운 mobile 저장 - 스크립트 기능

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

### 3. 배열에서 여러 유형의 주식 계산 - 스크립트 클래스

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
