[Українська](API-UO-GetMobiles) · [Русский](RU-API-UO-GetMobiles) · [English](EN-API-UO-GetMobiles) · [Deutsch](DE-API-UO-GetMobiles) · [Français](FR-API-UO-GetMobiles) · [Italiano](IT-API-UO-GetMobiles) · [Español](ES-API-UO-GetMobiles) · [繁體中文](ZH-TW-API-UO-GetMobiles) · [日本語](JA-API-UO-GetMobiles) · [한국어](KO-API-UO-GetMobiles)

# UO.GetMobiles

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetMobiles();
dynamic UO.GetMobiles(object? arg0);
dynamic UO.GetMobiles(object? arg0, object? arg1);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
dynamic UO.GetMobiles(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

일치하는 로드된 문자/NPC의 배열 ID을 가져옵니다. 스크립트가 여러 대상을 확인하거나, 자체 대상을 선택하거나, 환경을 계산하거나, 작업 전에 자체 조건을 추가해야 할 때 필요합니다.

## 매개변수

- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `notoriety` — 서버에서 받은 캐릭터와의 관계 상태: 0 — 알 수 없음, 1 — 무죄, 2 — 동맹, 3 — 회색, 4 — 범죄, 5 — 적, 6 — 살인자, 7 - 무적입니다. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(보통 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 NPC/몬스터를 자동으로 선택하는 대신 적을 선택합니다. 실제 값은 서버에 따라 다릅니다.
- `body` - 특정 캐릭터의 ID나 착용한 갑옷의 type가 아닌 캐릭터의 신체/NPC 그래픽입니다. 숫자, 16진수 문자열, 문자열 "0x0190|0x0191" 또는 숫자 배열. 0x0190 (400) - 인간 남성; 0x0191 (401) - 여성 인간. 마스크는 두 몸을 하나로 묶습니다. 목록에는 다른 종족, 유령 또는 변신이 자동으로 포함되지 않습니다. 표준 그래픽 신체 유형 표. 음수(기본적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열만 - 모든 본문. 유효한 숫자가 없는 알 수 없는 텍스트는 빈 결과를 생성합니다.
- `maxZ` — 최대 복근(Z 대상 - 캐릭터의 Z)을 포함하며, Z 세계 단위입니다. 이것은 층수나 셀수 X/Y가 아닙니다. maxZ=4 Z 플레이어 10는 Z 대상 6..14를 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z로 원하는 대상을 제거할 수 있습니다. 작은 차이 Z도 바닥의 접근성을 입증하지 못합니다.
- `nearest` - true/1 배열을 가까운 것부터 먼 것 순으로 정렬한 다음, 같으면 serial로 정렬합니다. false/0는 기본적으로 클라이언트 순서를 유지합니다. 이는 추가 반경이나 하나의 개체 선택이 아닙니다.
- `includeSelf` - true/1를 사용하면 다른 모든 필터와 Ignore가 허용하는 경우 self를 활성화할 수 있습니다. false/0는 기본적으로 self를 제외합니다. 포함한다고 해서 결과에 self가 존재한다고 보장되는 것은 아닙니다.
- `aliveOnly` - true/1는 IsDead != 0인 모바일을 제외합니다. false/0는 기본적으로 이 조건을 추가하지 않습니다. HP를 0과 비교하지 않고, 시체 아이템을 검색하지 않으며, 대상이 소환된 후에도 살아남을 것이라고 보장하지 않습니다.
- `visibleOnly` - true/1에는 현재 상태 ClassicUO에 따라 IsVisible=1가 필요합니다. false/0는 기본적으로 조건을 추가하지 않습니다. 이는 벽/시선 검사가 아닌 클라이언트에 대한 로드된 객체의 가시성입니다. 기하학적 검사를 위해 좌표가 포함된 별도의 UO.CheckLOS가 있습니다. 서버는 여전히 작업을 거부할 수 있습니다.

## 반환값

배열<int> - serial 모바일. 빈 배열은 일치하는 항목이 없음을 의미합니다. 목표[0] 전에 ArrayLength를 확인하세요. body/type도 아니고, 전체 HP도 아니고, 1/0도 아닙니다. 인수 없는 형식은 FindDistance/FindVertical/Ignore에 계속 적용되고 self는 제외됩니다.

## 동작

- 지역 검색: 이미 다운로드한 모바일에만 해당됩니다. Ignore이 고려됩니다. self는 지원하는 명령에서 명시적으로 includeSelf=true를 제외하고는 제외됩니다. 컨테이너와 아이템은 모바일이 아닙니다.
- 조건이 함께 적용됩니다(AND). body/notoriety 내의 유효한 대안은 OR를 통해 결합됩니다. FindItem, FindCount 및 GetFoundItems에서는 검색이 변경되지 않습니다.
- body/notoriety에서 유효한 숫자가 있는 마스크는 다음을 사용합니다. "any|5"는 여전히 5로 제한됩니다. 유효한 숫자 옆에 있는 공백/잘못된 요소는 무시됩니다. 제한이 없으면 -1를 별도로 전달하세요. 이 규칙을 classMask에 적용하지 마세요. 알 수 없는 클래스 이름은 전체 목록을 거부합니다.
- 팀은 세계의 영역을 열지 않으며 목표를 향해 달리지 않으며 경로의 통과 가능성을 확인하지 않습니다. 선택과 서버 처리 사이에 세상의 상태가 바뀔 수 있습니다.
- true 및 1의 전송은 플래그 false 및 0에도 동일합니다. 0이 아닌 다른 숫자도 true로 변환되지만 8/9는 별도의 모드가 아닙니다. 클리어 true/false를 사용하세요.
- 0..8 위치 인수가 지원됩니다. classMask 및 색상은 이 명령에 없습니다. 여기서 인수 AttackNearest의 순서를 이어받지 마세요.
- 배열 - 스냅샷 ID. 대상은 나중에 사라질 수 있습니다. 검색과 작업 사이에 대기 시간이 있었는지 Exists를 다시 확인하세요. 그 자체로는 아무것도 공격하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 가장 가까운 동맹을 선택하고 다음을 활성화합니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- nearestFirst=true는 아군[0]을 가장 가까운 아군으로 만듭니다. Follow에는 배경 걷기가 포함됩니다. UO.Follow(0)을 정차합니다. 아군의 이름/클래스는 이 명령으로 결정되지 않습니다.

```csharp
var radius = 12;
var allyStatus = 2;
var anyBody = -1;
var maxHeight = 8;
dynamic nearestFirst = true;
dynamic includeMe = false;
dynamic livingOnly = true;
dynamic visibleOnly = true;
var allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly);
if (Truth(ArrayLength(allies) == 0))
{
    return null;
}
UO.AddObject("leader", allies[0]);
UO.Follow(allies[0], 2, false);

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 위험한 대상의 수를 세고 그 수에 따라 조치를 선택하십시오 - 스크립트 기능

**매개변수와 실행 흐름:**

- 여기서는 Nearest=false가 적절합니다. 카운터가 중요합니다. ArrayLength는 스택에 있는 항목 수가 아니라 모바일 수입니다. Alarm는 로그에 알림을 인쇄합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true);
    var count = ArrayLength(enemies);
    if (Truth(count == 1))
    {
        UO.Attack(enemies[0]);
    }
    else if (Truth(count > 1))
    {
        UO.Alarm();
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 자신을 포함하여 동일한 셀 및 높이에 나열 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 거리=0 - 동일 X/Y, maxZ=0 - 동일 Z. body는 2개의 graphic로 제한됩니다. includeSelf=true는 self를 허용하지만 여전히 body 및 aliveOnly와 일치해야 합니다. 이 예에서는 동일한 사각형에 있는 다른 문자를 보고합니다.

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
        var sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false);
        var i = 0;
        var others = 0;
        while (Truth(i < ArrayLength(sameCell)))
        {
            if (Truth(sameCell[i] != UO.GetSerial("self")))
            {
                others += 1;
            }

            i += 1;
        }

        if (Truth(others > 0))
        {
            UO.Alarm();
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
