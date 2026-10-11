[Українська](API-UO-GetAbilityID) · [Русский](RU-API-UO-GetAbilityID) · [English](EN-API-UO-GetAbilityID) · [Deutsch](DE-API-UO-GetAbilityID) · [Français](FR-API-UO-GetAbilityID) · [Italiano](IT-API-UO-GetAbilityID) · [Español](ES-API-UO-GetAbilityID) · [繁體中文](ZH-TW-API-UO-GetAbilityID) · [日本語](JA-API-UO-GetAbilityID) · [한국어](KO-API-UO-GetAbilityID)

# UO.GetAbilityID

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetAbilityID(object? arg0);
```

ID 클라이언트 디렉터리에서 무기 능력 이름이나 숫자 문자열을 확인합니다.

## 매개변수

- `abilityName` - string: 이름 AbilityData, 열거형 능력 이름 또는 소수점 ID. 이름을 비교할 때 공백/구두점은 제거되며 대소문자를 구분하지 않습니다.

## 반환값

int 1..AbilityData.Abilities.Length - 알려진 능력; 0는 알 수 없는 이름, 정규화된 빈 문자열 또는 디렉터리 외부의 숫자 ID입니다.

## 동작

- ResolveClassicUOAbilityId는 먼저 십진수 int를 구문 분석한 다음 정규화된 디렉터리 이름과 열거형 이름을 비교합니다. 이 명령은 능력을 활성화하거나 현재 무기와의 호환성을 확인하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 이름 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 숫자는 능력의 사용이 아닌 카탈로그의 ID를 나타냅니다.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

### 2. 숫자 문자열 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1 라인은 리졸버의 수치 경로를 통과합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

### 3. 알 수 없는 이름 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 누락된 이름은 0를 반환합니다.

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
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```
