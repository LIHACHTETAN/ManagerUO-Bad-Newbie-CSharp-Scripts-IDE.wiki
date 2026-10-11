[Українська](API-UO-FindType) · [Русский](RU-API-UO-FindType) · [English](EN-API-UO-FindType) · [Deutsch](DE-API-UO-FindType) · [Français](FR-API-UO-FindType) · [Italiano](IT-API-UO-FindType) · [Español](ES-API-UO-FindType) · [繁體中文](ZH-TW-API-UO-FindType) · [日本語](JA-API-UO-FindType) · [한국어](KO-API-UO-FindType)

# UO.FindType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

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

## 매개변수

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

## 반환값

string: 예를 들어 "0x40001234"입니다. 아무것도 발견되지 않은 경우 - "". 빈 문자열과 비교하여 결과를 확인합니다. 발견된 개체 수 또는 해당 개체에 대한 단계 수와 혼동하지 마십시오.

## 동작

- 1~14 인수를 갖는 형식이 있지만 이는 임의로 매개변수를 생략한 하나의 긴 서명이 아닙니다. 정확한 구문 행을 선택하십시오. 인수는 위치적으로 전달됩니다.
- 양식 1–5는 일반 검색을 사용하고 FindItem/FindCount/ 결과 목록을 업데이트합니다. 6~14 형식의 경우 반환된 문자열을 직접 사용하세요. 문자 필터링은 별도의 방식으로 수행되며 이러한 공유 값 업데이트를 약속하지 않습니다.
- 짧은 형식의 경우 기본적으로 검색은 재귀 없이 전 세계, 모든 색상, 거리 FindDistance에서 수행됩니다. 문자열 "my"는 하위 컨테이너가 포함된 배낭을 나타내는 특별한 약칭 형태입니다.
- 6개의 인수 형식은 먼저 일치하는 문자를 찾습니다. 악명 필터와 적합한 캐릭터가 없으면 개체 검색이 가능합니다. 7~14 형식은 해결된 후보를 결합하고 추가 필터를 적용합니다.
- 인수 수를 5개에서 6개로 변경하는 것이 특히 중요합니다. 재귀는 악명으로 대체되고 가장 가까운 인수는 여섯 번째 인수가 됩니다. 5 위치의 1 값은 재귀 순회가 아닌 순회를 의미합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 배낭 최상층에서 골드를 찾아 부족한 결과를 처리 - 직접 스크립트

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

### 2. 배낭에 담긴 가방에서 항목을 재귀적으로 검색 - 스크립트 기능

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

### 3. 두 가지 평판 중 하나를 가진 가장 가까운 캐릭터 찾기 - 시나리오 클래스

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

### 4. 14개 매개변수 모두: 적절한 이름을 가진 실시간으로 표시되는 몹 - 직접 스크립트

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

### 5. 배낭 검색의 약식 - 스크립트 기능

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
