[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetActiveAbility();
```

캐릭터가 활성화한 전투 능력의 이름을 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string은 활성화 능력의 영어 이름입니다(예: Armor Ignore). 활성화된 능력이 없거나 문자가 누락된 경우 문자열 "0"입니다. 이는 int, 0, ID 능력이나 적중 성공 확인이 아닙니다.

## 동작

- 현재 문자의 PrimaryAbility/SecondaryAbility 플래그를 읽습니다. 둘 다 활성화된 경우 기본 능력이 선택됩니다. 이름이 검색되기 전에 활동 플래그가 번호에서 제거됩니다.
- 데이터는 로컬에서 읽혀집니다. 게터 자체는 능력을 활성화하지 않으며 마나를 소비하지 않습니다. 공격 후 서버는 활성화를 제거할 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 활성 능력 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 현재 클라이언트의 문자를 읽습니다.
- 활성화가 없으면 0 문자열이 인쇄됩니다.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2. 활성 능력이 없는 경우에만 기본 능력을 활성화하세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 비교는 문자열 0로 이루어집니다. UsePrimaryAbility는 별도로 호출됩니다.
- 이는 활성화 요청이지 성공적인 경고의 증거가 아닙니다. 사용 가능 여부는 무기 및 서버 규칙에 따라 다릅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 이름을 ID 능력으로 변환 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetAbilityID는 getter가 반환한 이름을 받습니다.
- ID 능력은 serial 무기나 캐릭터가 아닙니다. 첫째, 활성 능력의 부재가 배제됩니다.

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
