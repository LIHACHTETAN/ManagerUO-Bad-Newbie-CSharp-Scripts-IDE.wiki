[Українська](API-UO-AttackNearest) · [Русский](RU-API-UO-AttackNearest) · [English](EN-API-UO-AttackNearest) · [Deutsch](DE-API-UO-AttackNearest) · [Français](FR-API-UO-AttackNearest) · [Italiano](IT-API-UO-AttackNearest) · [Español](ES-API-UO-AttackNearest) · [繁體中文](ZH-TW-API-UO-AttackNearest) · [日本語](JA-API-UO-AttackNearest) · [한국어](KO-API-UO-AttackNearest)

# UO.AttackNearest

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.AttackNearest(object? arg0);
int UO.AttackNearest(object? arg0, object? arg1);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.AttackNearest(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
```

하나의 적합한 전투 대상을 선택하고 이를 공격 처리자에게 전달합니다. 필터는 허용되는 문자를 제한합니다. custom classMask는 장비와 클래스 우선순위를 가장 가까운 클래스 내 선택으로 설정합니다.

## 매개변수

- `notoriety` — 서버에서 받은 캐릭터와의 관계 상태: 0 — 알 수 없음, 1 — 무죄, 2 — 동맹, 3 — 회색, 4 — 범죄, 5 — 적, 6 — 살인자, 7 - 무적입니다. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(보통 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 NPC/몬스터를 자동으로 선택하는 대신 적을 선택합니다. 실제 값은 서버에 따라 다릅니다.
- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `body` - 특정 캐릭터의 ID나 착용한 갑옷의 type가 아닌 캐릭터의 신체/NPC 그래픽입니다. 숫자, 16진수 문자열, 문자열 "0x0190|0x0191" 또는 숫자 배열. 0x0190 (400) - 인간 남성; 0x0191 (401) - 여성 인간. 마스크는 두 몸을 하나로 묶습니다. 목록에는 다른 종족, 유령 또는 변신이 자동으로 포함되지 않습니다. 표준 그래픽 신체 유형 표. 음수(기본적으로 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열만 - 모든 본문. 유효한 숫자가 없는 알 수 없는 텍스트는 빈 결과를 생성합니다.
- `maxZ` — 최대 복근(Z 대상 - 캐릭터의 Z)을 포함하며, Z 세계 단위입니다. 이것은 층수나 셀수 X/Y가 아닙니다. maxZ=4 Z 플레이어 10는 Z 대상 6..14를 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z로 원하는 대상을 제거할 수 있습니다. 작은 차이 Z도 바닥의 접근성을 입증하지 못합니다.
- `nearest` - true/1는 기본적으로 가장 가까운 일치 문자를 선택합니다. 더 작은 serial로 동일한 거리가 허용됩니다. false/0 클라이언트 목록 순서에서 첫 번째로 일치하는 개체를 유지하고 가장 먼 개체를 선택하지 않습니다. classMask에서는 클래스 우선순위가 먼저 적용되고 클래스 내 거리가 그 다음으로 적용됩니다.
- `color` — mobile 자체의 색상: int 또는 숫자/16진수 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0은 정확히 hue 0이며 어떤 값도 아닙니다. 악명 높은 스트립의 색상이나 옷의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `classMask` — 동일한 스크립트 런타임에서 UO.SetClassMask에 의해 사전 정의된 규칙의 이름입니다. 예를 들어 "DTMH|hunter|spare" - 왼쪽에서 오른쪽으로 우선순위가 지정됩니다. 문자열 배열도 허용됩니다. 모든 이름, 대소문자는 중요하지 않습니다. 줄 구분 기호: |, 쉼표 또는 ;. 목록 내의 알 수 없는 이름/빈 요소는 전체 선택을 선택 취소합니다. 결과는 0, 공격 없음. 이는 숫자 비트마스크가 아닙니다. 7는 세 가지 클래스를 의미하지 않습니다. 누락된 인수, -1, "-1", "any", "all" 또는 빈 문자열은 클래스 필터를 별도로 비활성화합니다. 마법사/탱크/궁수는 내장되어 있지 않습니다. 이러한 규칙을 등록하지 않으면 일치하는 항목이 없습니다.
- `aliveOnly` - true/1는 IsDead != 0인 모바일을 제외합니다. false/0는 기본적으로 이 조건을 추가하지 않습니다. HP를 0과 비교하지 않고, 시체 아이템을 검색하지 않으며, 대상이 소환된 후에도 살아남을 것이라고 보장하지 않습니다.
- `visibleOnly` - true/1에는 현재 상태 ClassicUO에 따라 IsVisible=1가 필요합니다. false/0는 기본적으로 조건을 추가하지 않습니다. 이는 벽/시선 검사가 아닌 클라이언트에 대한 로드된 객체의 가시성입니다. 기하학적 검사를 위해 좌표가 포함된 별도의 UO.CheckLOS가 있습니다. 서버는 여전히 작업을 거부할 수 있습니다.

## 반환값

int - serial가 선택됨 mobile 또는 적합한 대상이 없거나 classMask가 유효하지 않은 경우 0. 이것은 1/0 플래그도 아니고, body/type 플래그도 아니며, 거리나 타격 확인도 아닙니다. 적을 확인하세요 != 0; 적 == true은 C#에서는 유효하지 않습니다. int는 bool와 비교되지 않습니다. ID가 0이 아닌 경우 ClassicUO 핸들러는 여전히 무고한 공격에 대한 확인을 표시할 수 있습니다. 서버가 작업을 거부할 수 있습니다.

## 동작

- 지역 검색: 이미 다운로드한 모바일에만 해당됩니다. Ignore이 고려됩니다. self는 지원하는 명령에서 명시적으로 includeSelf=true를 제외하고는 제외됩니다. 컨테이너와 아이템은 모바일이 아닙니다.
- 조건이 함께 적용됩니다(AND). body/notoriety 내의 유효한 대안은 OR를 통해 결합됩니다. FindItem, FindCount 및 GetFoundItems에서는 검색이 변경되지 않습니다.
- body/notoriety에서 유효한 숫자가 있는 마스크는 다음을 사용합니다. "any|5"는 여전히 5로 제한됩니다. 유효한 숫자 옆에 있는 공백/잘못된 요소는 무시됩니다. 제한이 없으면 -1를 별도로 전달하세요. 이 규칙을 classMask에 적용하지 마세요. 알 수 없는 클래스 이름은 전체 목록을 거부합니다.
- 팀은 세계의 영역을 열지 않으며 목표를 향해 달리지 않으며 경로의 통과 가능성을 확인하지 않습니다. 선택과 서버 처리 사이에 세상의 상태가 바뀔 수 있습니다.
- true 및 1의 전송은 플래그 false 및 0에도 동일합니다. 0이 아닌 다른 숫자도 true로 변환되지만 8/9는 별도의 모드가 아닙니다. 클리어 true/false를 사용하세요.
- 이름은 서버 직업이 아닌 커스텀 라벨입니다. 규칙을 DTMH, my_group 또는 다른 단어로 호출할 수 있습니다. 엔진은 서버의 스킬/클래스를 캐릭터 이름으로 결정하지 않습니다.
- 필수에서 하나의 type 또는 평면 배열은 목록에서 최소한 하나의 항목을 의미합니다. 그룹 배열이란 각 그룹에서 최소한 하나의 항목이 필요함을 의미합니다. 예를 들어, [leather, staves]에는 가죽과 지팡이가 필요합니다. 이는 대안 세트이며 나열된 옷장 전체를 착용해야 하는 요구 사항은 아닙니다.
- 금지된 항목을 착용한 모든 항목은 필수 항목이 충족되더라도 이 규칙에서 캐릭터를 제외합니다. 가죽과 금지된 체인은 가죽 규정을 통과하지 못합니다. 다른 규칙은 계속 테스트됩니다.
- 배낭 21을 제외하고 레이어 1..24에 착용한 아이템만 포함됩니다. 배낭/가슴, 마운트 25, 탄창 26..28 및 은행 29의 내용물은 의류로 간주되지 않습니다. graphic/type를 비교합니다. serial, 이름 및 hue 항목은 여기서 사용되지 않습니다.
- 적절한 장비가 로드되지 않으면 목록이 일치하지 않습니다. 서버가 아직 장비를 전송하지 않은 경우 로컬 데이터에 금지 항목이 없다고 해서 서버에 해당 항목이 없음을 증명하는 것은 아닙니다. 클라이언트는 숨겨진 데이터를 추측하지 않습니다.
- 규칙은 해당 기능과 포함을 포함하여 하나의 런타임 스크립트에 속합니다. 다른 독립적인 실행으로 전송되지 않으며 프로필에 저장되지 않습니다. 다시 시작할 때 일반 설정 절차 등을 통해 다시 정의하십시오. 반복되는 SetClassMask는 새 데이터가 완전히 검증된 후에만 규칙을 동일한 이름으로 대체합니다.
- 배열은 등록 중에 복사됩니다. 원래 배열을 변경해도 규칙은 변경되지 않습니다. SetClassMask를 반복하세요. 여러 일치 규칙은 classMask의 이름 순서에 따라 결정됩니다. 표준 서버 의류 테이블은 없습니다.
- 1..9 위치 인수가 지원됩니다. 꼬리를 건너뛸 수 있습니다. classMask를 설정하려면 처음 6개의 인수를 전달해야 합니다. 각 위치의 의미를 보려면 var이라는 이름을 사용하세요.
- 하나의 대상이 선택되고 공격이 한 번 전송됩니다. 이것은 자동 전투 주기가 아닙니다. classMask가 없으면 장비 필터 및 아이템 읽기가 수행되지 않습니다.
- 먼저 일반 필터를 적용한 다음 왼쪽에서 오른쪽으로 우선순위를 지정한 다음 가장 가까운 필터를 적용합니다. 가장 가까운=false는 여전히 클래스 우선순위를 유지하지만 첫 번째로 일치하는 클래스 내에서 클라이언트 목록의 첫 번째 mobile를 선택합니다.
- 이름/직위에서 하위 문자열을 검색하려는 이전 시도가 장비 규칙으로 대체되었습니다. 이러한 스크립트를 명시적인 SetClassMask로 이동하세요. 캐릭터의 이름은 더 이상 그를 특정 클래스로 식별하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 5개 셀의 가장 가까운 적: 약식 - 직접 스크립트

**매개변수와 실행 흐름:**

- body=-1, maxZ=FindVertical(), 가장 가까운=true, 색상=-1, classMask 비활성화, aliveOnly=false, visibleOnly=false. 죽은 사람을 제외하려면 아래 전체 양식을 사용하세요.

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 주어진 몸체와 동일한 높이만: 클래스가 없는 모든 플래그 - 스크립트 함수

**매개변수와 실행 흐름:**

- maxZ=0는 엄격한 높이 비교에 유용하지만 단계에서 대상이 잘릴 수 있습니다. visibleOnly는 벽을 확인하지 않습니다. 9개의 인수가 모두 서명되었습니다. true가 아닌 ID를 반환합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 당신의 이름, 당신의 물건과 공격 순서 - 시나리오 수업

**매개변수와 실행 흐름:**

- DTMH가 먼저 선택됩니다. 적합한 DTMH가 없는 경우에만 - 무겁고 사냥꾼입니다. 10 셀의 DTMH는 2 셀의 Heavy보다 우선순위가 높습니다. 순서를 바꾸려면 classMask 줄을 변경하세요. 두 개의 DTMH 중 가장 가까운 것이 선택됩니다.
- 기어는 별도의 명령 UO이 아닌 완전히 축소된 사용자 기능 C#입니다. Gear(가죽, 지팡이)의 두 배열은 두 개의 필수 그룹을 구성합니다. 가죽에 유형을 추가하면 대안이 확장됩니다. 두 개의 가죽 아이템을 착용할 필요가 없습니다.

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
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. 가장 가까운=false: 목록의 첫 번째, 가장 먼 것이 아닌 - 직접 스크립트

**매개변수와 실행 흐름:**

- 10는 반경이고, 4는 허용되는 차이 Z이며, 플래그 비활성화 색상 뒤의 -1와 classMask 둘 다입니다. 월드 업데이트 간 클라이언트 목록의 순서는 보장되지 않습니다. 예측 가능한 근접성을 얻으려면 true를 사용하세요.

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. 사용자 그룹 재정렬 - 스크립트 기능

**매개변수와 실행 흐름:**

- 라벨의 순서만 변경됩니다. 새 의류 테이블이나 이름을 클라이언트에 추가할 필요가 없습니다. 무거운 항목에 대한 폴백을 방지하려면 우선순위에서 제거하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
