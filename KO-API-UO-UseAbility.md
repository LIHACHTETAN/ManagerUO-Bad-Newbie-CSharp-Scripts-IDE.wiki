[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.UseAbility(object? arg0);
```

현재 무기에 사용할 수 있는 능력을 요청합니다.

## 매개변수

- `abilityName` - 능력의 이름 또는 int ID 1..AbilityData.Abilities.Length. 이름은 정규화됩니다. 문자/숫자만 대문자로 저장되고 비교됩니다. 숫자 텍스트는 ID를 의미합니다.
- `abilityId` - 능력의 이름 또는 int ID 1..AbilityData.Abilities.Length. 이름은 정규화됩니다. 문자/숫자만 대문자로 저장되고 비교됩니다. 숫자 텍스트는 ID를 의미합니다.

## 반환값

숫자 플래그 int: 1 - ID는 현재 플레이어의 기본/보조 능력과 일치하며 해당 GameActions가 호출됩니다. 0 - 플레이어 없음, 알 수 없음 ID/이름 또는 능력이 현재 무기에 속하지 않습니다.

## 동작

- 문자열 형식은 ResolveAbility를 사용합니다. 숫자 즉시 브리지.UseAbility. 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 호출합니다.
- 이는 적중, 마나 소모 또는 서버 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID는 GetWeaponAbilities로 읽혀지며, 활성 이름은 GetActiveAbility입니다.
- GameActions는 능력 선택 비트 0x80를 토글합니다. 이미 선택된 능력은 ID 0를 보내고 선택을 취소합니다. 그렇지 않으면 두 선택 비트가 모두 지워지고 선택된 ID가 전송된 다음 해당 비트가 로컬로 설정됩니다. 따라서 다시 호출하면 능력이 꺼질 수 있습니다. 로컬 변경이 성공적인 적중이나 서버 확인을 의미하지는 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 무기에 사용할 수 있는 능력을 요청합니다.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자열 형식은 ResolveAbility를 사용합니다. 숫자 즉시 브리지.UseAbility. 현재 두 가지 능력에서 0x80를 마스크하고 ID와 일치시킨 다음 UsePrimaryAbility 또는 UseSecondaryAbility를 호출합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 적중, 마나 소모 또는 서버 활성화 확인이 아닌 로컬 요청을 수락하는 것입니다. 사용 가능한 ID는 GetWeaponAbilities로 읽혀지며, 활성 이름은 GetActiveAbility입니다.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
