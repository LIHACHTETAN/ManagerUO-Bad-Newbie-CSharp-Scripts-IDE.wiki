[Українська](API-UO-CastAbility) · [Русский](RU-API-UO-CastAbility) · [English](EN-API-UO-CastAbility) · [Deutsch](DE-API-UO-CastAbility) · [Français](FR-API-UO-CastAbility) · [Italiano](IT-API-UO-CastAbility) · [Español](ES-API-UO-CastAbility) · [繁體中文](ZH-TW-API-UO-CastAbility) · [日本語](JA-API-UO-CastAbility) · [한국어](KO-API-UO-CastAbility)

# UO.CastAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.CastAbility(object? arg0);
```

UseAbility를 통해 현재 무기의 현재 선택된 능력을 전환합니다. 이미 선택한 능력을 다시 호출하면 선택이 취소됩니다.

## 매개변수

- `abilityName` — ResolveClassicUOAbilityId로 해결되는 능력 이름 또는 번호 문자열; 알 수 없는 값은 0를 제공합니다.
- `abilityId` - int에서 1부터 카탈로그 길이 AbilityData까지.능력; 능력은 현재 캐릭터의 기본 또는 보조 능력과 일치해야 합니다.

## 반환값

int 1 — 클라이언트가 현재 기본/보조 능력을 호출했습니다. 0 - 캐릭터 없음, 알 수 없음 ID 또는 능력이 현재 무기와 일치하지 않습니다.

## 동작

- 1는 서버가 리소스를 성공적으로 적중하거나 상쇄하는 것이 아니라 클라이언트 요청을 수락하는 것을 설명합니다. 현재 주/보조 능력이 아닌 ID는 디렉토리에 있어도 0를 반환합니다.
- GameActions.UsePrimaryAbility/UseSecondaryAbility 0x80 비트를 확인하세요. 비트가 꺼지면 다른 옵션을 선택 취소하고 선택한 능력을 보냅니다. 이미 활성화되어 있으면 ID 0를 보내 비활성화하세요. 그런 다음 비트가 전환됩니다. 1를 반환하면 종료를 포함하여 이 클라이언트 분기에 대한 호출이 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 능력 이름 해결 - 직접 스크립트

**매개변수와 실행 흐름:**

- 카탈로그의 가용성은 무기 매칭과 별개입니다.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 이름으로 부르기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이름은 ID로 확인되고 현재 무기와 비교하여 확인됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. 잘못된 ID - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0은 디렉터리 외부에 있으며 활성화 없이 0를 반환합니다.

## 주문 / 주문

[주문/주문](KO-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```
