[Українська](API-UO-SetClassMask) · [Русский](RU-API-UO-SetClassMask) · [English](EN-API-UO-SetClassMask) · [Deutsch](DE-API-UO-SetClassMask) · [Français](FR-API-UO-SetClassMask) · [Italiano](IT-API-UO-SetClassMask) · [Español](ES-API-UO-SetClassMask) · [繁體中文](ZH-TW-API-UO-SetClassMask) · [日本語](JA-API-UO-SetClassMask) · [한국어](KO-API-UO-SetClassMask)

# UO.SetClassMask

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.SetClassMask(object? arg0, object? arg1);
int UO.SetClassMask(object? arg0, object? arg1, object? arg2);
```

classMask에 대한 사용자 정의 장비 클래스를 UO.AttackNearest로 생성하거나 교체합니다. 이름과 graphic/type 항목을 선택합니다. 내장된 직책은 필요하지 않습니다.

## 매개변수

- `name` — 이름이 포함된 비어 있지 않은 문자열(예: "DTMH", "my_group", "archer_with_shield") 대소문자는 중요하지 않으며 가장자리 주변의 공백은 제거됩니다. | , ; 금지됨: 우선순위 구분 기호입니다. any/all/-1는 필터를 비활성화하기 위해 예약되어 있습니다.
- `required` — 하나의 type, 대체 항목의 단순 배열 또는 필수 그룹의 배열입니다. 각 그룹은 type 또는 평면 배열입니다. 각 그룹에서 최소한 한 가지가 필요합니다. 빈 필수 그룹은 허용되지 않습니다. 각 type는 int/숫자/16진수 문자열 1..65534입니다. 그룹 배열보다 더 깊게 중첩되는 것은 허용되지 않습니다. 이는 serial이나 body 문자가 아닌 graphic 항목입니다.
- `forbidden` — 선택적 type 또는 잘못된 유형의 평면 배열입니다. 기본적으로 금지된 품목은 없습니다. 빈 배열도 허용됩니다. 그러한 품목을 착용하면 규칙이 일치하지 않습니다. 동일한 경계 1..65534; -1/여기에서는 허용되지 않습니다. 필수 그룹에 대한 모든 대안을 완전히 금지하는 것은 불가능합니다.

## 반환값

int 1 - 규칙을 확인하고 기록했습니다. 잘못된 유형/이름/빈 필수 그룹/불일치로 인해 스크립트 오류가 발생하며, 이는 try/CATCH에 의해 포착될 수 있습니다. 이전 규칙이 그대로 유지됩니다. serial 또는 발견된 문자를 반환하지 않으며 공격을 시작하지 않습니다.

## 동작

- 이름은 서버 직업이 아닌 커스텀 라벨입니다. 규칙을 DTMH, my_group 또는 다른 단어로 호출할 수 있습니다. 엔진은 서버의 스킬/클래스를 캐릭터 이름으로 결정하지 않습니다.
- 필수에서 하나의 type 또는 평면 배열은 목록에서 최소한 하나의 항목을 의미합니다. 그룹 배열이란 각 그룹에서 최소한 하나의 항목이 필요함을 의미합니다. 예를 들어, [leather, staves]에는 가죽과 지팡이가 필요합니다. 이는 대안 세트이며 나열된 옷장 전체를 착용해야 하는 요구 사항은 아닙니다.
- 금지된 항목을 착용한 모든 항목은 필수 항목이 충족되더라도 이 규칙에서 캐릭터를 제외합니다. 가죽과 금지된 체인은 가죽 규정을 통과하지 못합니다. 다른 규칙은 계속 테스트됩니다.
- 배낭 21을 제외하고 레이어 1..24에 착용한 아이템만 포함됩니다. 배낭/가슴, 마운트 25, 탄창 26..28 및 은행 29의 내용물은 의류로 간주되지 않습니다. graphic/type를 비교합니다. serial, 이름 및 hue 항목은 여기서 사용되지 않습니다.
- 적절한 장비가 로드되지 않으면 목록이 일치하지 않습니다. 서버가 아직 장비를 전송하지 않은 경우 로컬 데이터에 금지 항목이 없다고 해서 서버에 해당 항목이 없음을 증명하는 것은 아닙니다. 클라이언트는 숨겨진 데이터를 추측하지 않습니다.
- 규칙은 해당 기능과 포함을 포함하여 하나의 런타임 스크립트에 속합니다. 다른 독립적인 실행으로 전송되지 않으며 프로필에 저장되지 않습니다. 다시 시작할 때 일반 설정 절차 등을 통해 다시 정의하십시오. 반복되는 SetClassMask는 새 데이터가 완전히 검증된 후에만 규칙을 동일한 이름으로 대체합니다.
- 배열은 등록 중에 복사됩니다. 원래 배열을 변경해도 규칙은 변경되지 않습니다. SetClassMask를 반복하세요. 여러 일치 규칙은 classMask의 이름 순서에 따라 결정됩니다. 표준 서버 의류 테이블은 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. DTMH: 체인 없는 나만의 스킨 - 직접 스크립트

**매개변수와 실행 흐름:**

- DTMH - 당신 이름만요. myLeather/forbiddenChain의 값은 예시입니다. 서버의 실제 graphic로 대체/보충하세요. 플랫 목록은 전체 세트가 아닌 OR를 의미합니다.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 귀하의 이름, 귀하의 물건 및 공격 순서 - 스크립트의 기능

**매개변수와 실행 흐름:**

- DTMH가 먼저 선택됩니다. 적합한 DTMH가 없는 경우에만 - 무겁고 사냥꾼입니다. 10 셀의 DTMH는 2 셀의 Heavy보다 우선순위가 높습니다. 순서를 바꾸려면 classMask 줄을 변경하세요. 두 개의 DTMH 중 가장 가까운 것이 선택됩니다.
- 기어는 별도의 명령 UO이 아닌 완전히 축소된 사용자 기능 C#입니다. Gear(가죽, 지팡이)의 두 배열은 두 개의 필수 그룹을 구성합니다. 가죽에 유형을 추가하면 대안이 확장됩니다. 두 개의 가죽 아이템을 착용할 필요가 없습니다.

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
```

### 3. 변수 선언을 통한 필수 유형 전체 세트 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 변수 필수[1]를 선언하면 인덱스 0 및 1가 있는 두 요소가 생성됩니다. 두 개의 중첩된 그룹에는 몸통과 무기가 필요합니다. flat [torsoType,weaponType]은 몸통 또는 무기를 의미합니다.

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. 다음 공격 전에 규칙의 옷을 갈아입으세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 재등록하면 규칙 사본이 대체됩니다. 이전 이름은 동일하게 유지되므로 우선순위 행을 다시 작성할 필요가 없습니다.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
