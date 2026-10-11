[Українська](API-UO-GetAbilityName) · [Русский](RU-API-UO-GetAbilityName) · [English](EN-API-UO-GetAbilityName) · [Deutsch](DE-API-UO-GetAbilityName) · [Français](FR-API-UO-GetAbilityName) · [Italiano](IT-API-UO-GetAbilityName) · [Español](ES-API-UO-GetAbilityName) · [繁體中文](ZH-TW-API-UO-GetAbilityName) · [日本語](JA-API-UO-GetAbilityName) · [한국어](KO-API-UO-GetAbilityName)

# UO.GetAbilityName

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetAbilityName(object? arg0);
```

ID 디렉토리에서 무기 능력의 이름을 반환합니다.

## 매개변수

- `abilityId` - int: 인덱싱 ID은 1로 시작합니다. 브리지는 AbilityData.Abilities[abilityId-1]를 읽습니다.

## 반환값

string 디렉토리 이름. ID가 1보다 작거나 디렉터리 길이보다 큰 경우 빈 문자열이 반환됩니다.

## 동작

- 판독값은 지역적이며 능력을 활성화하지 않습니다. 카탈로그의 ID는 현재 무기에 해당 능력이 존재한다는 의미는 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 이름 - 직접 스크립트

**매개변수와 실행 흐름:**

- ID 1은 디렉터리의 첫 번째 요소와 일치합니다.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

### 2. 역방향 해결 - 스크립트 기능

**매개변수와 실행 흐름:**

- 리졸버가 찾은 ID를 기반으로 이름이 반환됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 잘못된 ID - 스크립트 클래스

**매개변수와 실행 흐름:**

- ID 0는 길이가 0인 문자열을 반환합니다.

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
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```
