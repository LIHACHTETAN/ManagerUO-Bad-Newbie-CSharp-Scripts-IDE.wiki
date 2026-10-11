[Українська](API-UO-FindNotoriety) · [Русский](RU-API-UO-FindNotoriety) · [English](EN-API-UO-FindNotoriety) · [Deutsch](DE-API-UO-FindNotoriety) · [Français](FR-API-UO-FindNotoriety) · [Italiano](IT-API-UO-FindNotoriety) · [Español](ES-API-UO-FindNotoriety) · [繁體中文](ZH-TW-API-UO-FindNotoriety) · [日本語](JA-API-UO-FindNotoriety) · [한국어](KO-API-UO-FindNotoriety)

# UO.FindNotoriety

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

또 다른 mobile를 하나씩 body/type 찾아 악명을 허용합니다. 올바른 태도를 지닌 특정 성격이 필요할 때 적합합니다. 고급 모양을 사용하면 반경, 높이 및 hue를 제한할 수 있습니다. 이것은 공격이 아닌 개체 선택일 뿐입니다.

## 매개변수

- `type` — 하나의 본문 숫자 graphic 또는 16진수 문자열; 착용한 아이템의 serial도, type도 아니고 배열도 아닙니다. 0x0190 (400) - 남성 인간, 0x0191 (401) - 여성 인간; 이들은 다른 정밀 필터입니다. 두 body는 별도의 호출이 필요하거나 마스크를 착용한 GetMobiles이 필요합니다. -1 또는 0xFFFF - 모든 신체.
- `notoriety` — 서버에서 받은 캐릭터와의 관계 상태: 0 — 알 수 없음, 1 — 무죄, 2 — 동맹, 3 — 회색, 4 — 범죄, 5 — 적, 6 — 살인자, 7 - 무적입니다. 숫자는 하나의 상태를 의미합니다. "5|6" 또는 숫자 배열 - 위 항목 중 하나. 옷의 색깔이나 수업의 색깔이 아닙니다. 음수(보통 -1), 0xFFFF, "any", 빈 문자열 또는 빈 배열은 이 필터를 별도로 비활성화합니다. 유효한 숫자가 없는 잘못된 문자열은 누구도 찾을 수 없습니다. 상태 순서에 따라 우선순위가 설정되지 않습니다. 5 필터는 NPC/몬스터를 자동으로 선택하는 대신 적을 선택합니다. 실제 값은 서버에 따라 다릅니다. 여러 값은 OR(숫자 5, 문자열 "5|6") 또는 숫자/숫자 문자열의 단순 배열로 결합됩니다. 평면 배열과 개별 인수를 혼합할 수 있습니다. 값의 순서는 우선순위를 부여하지 않습니다. 숫자가 아닌 토큰은 제외됩니다. 완전히 잘못된 마스크는 아무것도 찾지 못합니다. 중첩 배열은 숫자가 아니며 잘못된 요소로 무시됩니다. 다차원 마스크는 지원되지 않습니다. 두 개의 인수로 구성된 숫자 형식의 특징: 음수 코드만 필터를 비활성화하고 숫자 0xFFFF는 리터럴 코드로 간주되며 일반적으로 누구도 찾지 않습니다.
- `distance` — 셀을 포함한 수평 반경: 5는 거리 0..5를 허용합니다. 거리는 max(abs(dx),abs(dy))이므로 인접한 대각선도 1입니다. 기본적으로 숫자가 음수인 경우에는 무제한 검색이 아닌 UO.FindDistance()을 선택합니다. 0는 동일한 X/Y 셀을 남깁니다. 경로의 길이가 아닙니다. 장애물과 바닥은 이 매개변수로 확인되지 않습니다.
- `nearest` - false/0 기본값: 세계 열거 순서에서 첫 번째 일치, 가장 가깝거나 작은 ID가 보장되지 않습니다. true/1: 가장 가깝고 같으면 더 작음 serial.
- `maxZ` — 최대 복근(Z 대상 - 캐릭터의 Z)을 포함하며, Z 세계 단위입니다. 이것은 층수나 셀수 X/Y가 아닙니다. maxZ=4 Z 플레이어 10는 Z 대상 6..14를 허용합니다. 0에는 정확히 동일한 높이가 필요합니다. 기본적으로/음수의 경우 UO.FindVertical()가 사용됩니다. 계단에서는 Z로 원하는 대상을 제거할 수 있습니다. 작은 차이 Z도 바닥의 접근성을 입증하지 못합니다.
- `color` — mobile 자체의 색상: int 또는 숫자/16진수 문자열. 음수(기본적으로 -1) 및 0xFFFF - 모든 hue; 0은 정확히 hue 0이며 어떤 값도 아닙니다. 악명 높은 스트립의 색상이나 옷의 색상이 아닙니다. 이 파라미터는 착용 중인 아이템의 색상을 확인하지 않습니다.
- `container` - 기본적으로 없음: 세계. 지정된 경우 ground/"ground"/UO.Ground(), 숫자 0/1 및 -1/"my"가 이 특정 명령에서 호환되는 세계 지정으로 허용됩니다. 명시적인 serial 컨테이너 또는 "backpack"는 0을 반환합니다. 컨테이너 내부에는 모바일이 없습니다. 사물 검색을 추가하지 않습니다.

## 반환값

int - 선택한 mobile의 serial 또는 적합한 항목이 없는 경우 0. 이는 graphic/type, 발견된 개체 수 또는 true/false가 아닌 ID입니다. if (found != 0) { ... }, notfound == true를 사용하세요. 발견된 ID는 UO.AddObject, UO.Attack 또는 UO.Follow로 전달될 수 있지만 각 게임 작업은 별도로 호출됩니다.

## 동작

- 검색에서는 클라이언트가 이미 다운로드한 모바일만 읽습니다. 파기된 기록과 Ignore는 제외됩니다. 호출 자체는 대상을 열지 않고, 공격하지 않으며, 대상으로 이동하지 않으며, 서버에 원격 개체를 요청하지 않습니다.
- 거리는 경로 길이가 아닌 기하학적 max(abs(dx),abs(dy))입니다. 근접성이 있다고 해서 벽이 없거나 다른 층에 대한 접근성이 보장되는 것은 아닙니다. 반품 시 상태가 변경될 수 있습니다.
- 생명, 스텔스, 시야는 자동으로 확인되지 않습니다. 중요하다면 GetMobiles를 aliveOnly/visibleOnly와 함께 사용하거나 직접 확인하세요. 적 상태의 서버가 있다고 해서 NPC를 사용할 수 있는 것은 아닙니다.
- 2에서 7 인수. maxZ를 전송하려면 이전 거리와 가장 가까운 거리를 지정해야 합니다. 이 명령의 여러 악명을 얻으려면 두 번째 인수에 단일 마스크 "5|6" 또는 평면 배열을 사용하십시오. 세 번째 인수는 두 번째 상태가 아니라 거리입니다.
- 형식의 중요한 차이점: NUMERIC 악명 호출 브리지.FindNotoriety를 사용하는 두 인수, 이전 FindItem/FindCount/GetFoundItems를 삭제하고 모든 일치 항목을 기록합니다. 두 개의 STRING/ARARY 인수와 3..7 인수가 있는 모든 양식은 동일한 Find* 필드를 유지하면서 ID만 반환합니다. 확장된 쿼리의 결과로 FindCount를 읽지 마세요.
- 모든 양식에서는 self 및 Ignore를 제외하고 Z 제한을 사용합니다. 실시간/가시적 필터가 있으며 시야가 확보되지 않습니다. 일치하는 항목이 반환되지 않습니다 0. 읽을 수 없는 type/distance/maxZ/color로 인해 변환 오류가 발생합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 적 평판을 가진 남성과 여성을 계산 - 직접 스크립트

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

### 2. 두 가지 높이 제한 상태 중 가장 가까운 상태 - 스크립트 기능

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

### 3. 두 번째 매개변수의 상태 배열 - 시나리오 클래스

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
