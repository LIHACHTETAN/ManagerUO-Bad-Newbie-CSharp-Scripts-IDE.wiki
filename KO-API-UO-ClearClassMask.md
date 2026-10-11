[Українська](API-UO-ClearClassMask) · [Русский](RU-API-UO-ClearClassMask) · [English](EN-API-UO-ClearClassMask) · [Deutsch](DE-API-UO-ClearClassMask) · [Français](FR-API-UO-ClearClassMask) · [Italiano](IT-API-UO-ClearClassMask) · [Español](ES-API-UO-ClearClassMask) · [繁體中文](ZH-TW-API-UO-ClearClassMask) · [日本語](JA-API-UO-ClearClassMask) · [한국어](KO-API-UO-ClearClassMask)

# UO.ClearClassMask

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? arg0);
```

현재 스크립트 런타임의 하나의 사용자 정의 장비 규칙 또는 모든 규칙을 제거합니다. 세트를 재구성하거나 임시 우선순위를 비활성화하기 전에 유용합니다.

## 매개변수

- `name` — SetClassMask에 전달된 선택적 이름입니다. 사례는 중요하지 않습니다. 인수가 없으면 이 런타임에 대한 모든 규칙이 삭제됩니다. 이것은 우선순위 문자열이 아닙니다. 여기서는 "mage|tank"가 허용되지 않습니다. 한 번에 하나씩 제거하거나 인수 없이 호출하세요.

## 반환값

int — 삭제된 규칙 수. 1라는 이름은 삭제됨을 의미하고, 0에는 그러한 규칙이 없습니다. 인수가 없으면 부울 플래그가 아닌 0..N이 반환됩니다. 따라서 전체 결과를 true이 아닌 > 0와 비교하세요.

## 동작

- 이미 전송된 공격을 취소하지 않으며 스크립트를 중지하지 않습니다. 캐릭터 장비는 변경되지 않습니다.
- 일단 삭제되면 이름은 다음 AttackNearest에서 알 수 없는 상태로 유지됩니다. classMask에서도 제거하거나 다시 등록하세요. 알 수 없는 이름은 모든 선택을 차단합니다.
- 다른 사람의 런타임과 해당 규칙은 영향을 받지 않습니다. 클래스가 없는 일반 검색의 경우 빈 필수복 세트 대신 classMask=-1를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 임시 클래스를 제거하고 나머지 하나를 사용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 제거해도 무기가 바뀌거나 전투가 끝나지는 않습니다. 추가 분류만 변경됩니다.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 다른 작업에 대한 모든 규칙을 다시 생성 - 스크립트 기능

**매개변수와 실행 흐름:**

- 제거됨 - 제거된 규칙 수입니다. 클라이언트를 다시 시작하지 않고 동일한 런타임에 새 세트가 생성됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 규칙을 재설정하고 일반 즉시 대상으로 이동 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 원격 이름을 전달하지 마십시오. 결과는 0입니다. -1는 옷만 비활성화합니다. 다른 필터는 계속 작동합니다.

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
