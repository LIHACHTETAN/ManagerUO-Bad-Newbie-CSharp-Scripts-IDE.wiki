[Українська](API-UO-FindMobile) · [Русский](RU-API-UO-FindMobile) · [English](EN-API-UO-FindMobile) · [Deutsch](DE-API-UO-FindMobile) · [Français](FR-API-UO-FindMobile) · [Italiano](IT-API-UO-FindMobile) · [Español](ES-API-UO-FindMobile) · [繁體中文](ZH-TW-API-UO-FindMobile) · [日本語](JA-API-UO-FindMobile) · [한국어](KO-API-UO-FindMobile)

# UO.FindMobile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

결합 문자열 필터를 사용하여 가장 가까운 로드된 캐릭터/생물을 찾습니다. 플레이어 자신은 제외됩니다.

## 매개변수

- `stateFilter` - 보통 모두/살아있음/죽음; 선택 과목. 구현의 모든 인수는 필터 문자열이므로 하나의 인수에 여러 단어를 결합하는 것이 허용됩니다.
- `rangeFilter` - 일반적으로 모두 / 근거리(0..4) / 중간(5..9) / 원거리(10에서 전체 반경까지). 이 위치에서는 숫자 반경이 허용되지 않습니다. 전체 한도는 UO.FindDistance(value)을 통해 변경됩니다.
- `verticalFilter` - 모두/위/아래. 위: Candidate.Z > self.Z, 아래: Candidate.Z < self.Z. 이것은 바닥이나 Z 수치 공차가 아닙니다.
- `directionOrKind` — 4개의 인수(모두, 북쪽/남쪽/동쪽/서쪽 또는 인간/npc/몹)가 있는 양식의 네 번째 위치입니다. 복합 문자열일 수 있습니다.
- `directionFilter` — 5개의 인수가 있는 양식의 네 번째 위치: 모두 또는 비교 X/Y 북쪽/남쪽/동쪽/서쪽. 이는 보는 방향이 아닌 self를 기준으로 한 위치입니다.
- `kindFilter` - 다섯 번째 위치: all/human/npc/mob. 인간에는 남성과 여성의 신체가 포함됩니다. 0x0190 - 남성 인간, 0x0191 - 여성 인간, 그리고 표준 엘프/가고일 및 유령 신체도 포함됩니다. 전체 목록: 인간. npc - IsNpc 및 인간; 폭도 - IsNpc 인간이 아닙니다. 괴물, 여성이라는 단어는 용납되지 않습니다.

## 반환값

int: 하나의 serial mobile 또는 일치하는 항목이 없는 경우 0. 수량도 아니고 배열도 아니고 type도 아니고 bool도 아닙니다. 확인 결과 != 0는 결과가 있음을 의미합니다. 비교 발견 == true는 C#에서 유효하지 않습니다. int는 bool와 비교할 수 없습니다.

## 동작

- UO.FindMobile: 0 ~ 5 인수에 적용됩니다. 누락된 꼬리 인수가 모두 있습니다. 각 인수에는 공백, 탭, 쉼표, 세미콜론, |로 구분된 한 단어 또는 여러 단어가 포함될 수 있습니다. or +. 모든 조건은 AND을 통해 결합됩니다. 기호 | 여기서는 OR를 의미하지 않습니다.
- 검색은 다운로드된 모바일만 살펴보고 self을 제외하고 거리를 최대(1, UO.FindDistance())로 제한합니다. 거리는 max(abs(dx), abs(dy)) 규칙에 따라 측정됩니다. 대각선 정사각형은 1로 계산됩니다. 움직이는 물체의 경우 거리는 계단의 대기열을 고려할 수 있으며 X/Y/Z 비교는 현재 좌표를 읽습니다.
- 적합한 것 중에서 가장 가까운 것이 선택됩니다. 같은 거리에서 - 더 작음 serial. true/false, 개수 또는 배열 대신 int serial 또는 0를 반환합니다.
- UO.FindMobile는 변경되지 않으며 FindItem/FindCount/GetFoundItems는 Ignore 및 UO.FindVertical에 적용되지 않으며 가시성, 통행성 또는 시선을 확인하지 않습니다. 원격 개체를 이동하거나 대상으로 지정하거나 로드하지 않습니다.
- 숫자 반경/Z/방향, 단어 몬스터, 북동쪽, 북서쪽, 남동쪽, 남서쪽은 필터가 아닙니다. 후보자 확인 시 알 수 없는 단어로 인해 오류가 발생합니다. 후보자가 없을 경우 이 섹션은 실행되지 않을 수 있습니다. 대각선 지역의 경우 북동쪽 등을 결합합니다. 수치 확인을 위해서는 발견된 객체의 속성 또는 UO.GetMobiles()를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 검색 및 결과 확인 - 직접 스크립트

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

### 2. 조건과 시간 반경의 조합 - 스크립트 기능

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

### 3. 복합 필터를 위한 완전한 기능 - 스크립트 클래스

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

### 4. 생물을 찾아서 정확한 거리를 따로 확인하세요 - 다이렉트 스크립트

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
