[Українська](API-UO-GetWeaponAbilities) · [Русский](RU-API-UO-GetWeaponAbilities) · [English](EN-API-UO-GetWeaponAbilities) · [Deutsch](DE-API-UO-GetWeaponAbilities) · [Français](FR-API-UO-GetWeaponAbilities) · [Italiano](IT-API-UO-GetWeaponAbilities) · [Español](ES-API-UO-GetWeaponAbilities) · [繁體中文](ZH-TW-API-UO-GetWeaponAbilities) · [日本語](JA-API-UO-GetWeaponAbilities) · [한국어](KO-API-UO-GetWeaponAbilities)

# UO.GetWeaponAbilities

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge는 Player.Abilities를 읽고 ((byte)값 & 0x7F)를 적용하고 양수 ID를 원래 순서대로 저장합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

현재 무기의 긍정적인 int ID 능력 배열입니다. 높은 플래그 0x80가 제거됩니다. 0 값은 제외됩니다. 플레이어 없음 - 빈 배열입니다.

## 동작

- Bridge는 Player.Abilities를 읽고 ((byte)값 & 0x7F)을 적용하고 양수 ID를 원래 순서대로 저장합니다. 활성 모드의 사실이나 이름이 아닌 사용 가능한 ID을 반환합니다.
- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- Bridge는 Player.Abilities를 읽고 ((byte)값 & 0x7F)를 적용하고 양수 ID를 원래 순서대로 저장합니다.

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge는 Player.Abilities를 읽고 ((byte)값 & 0x7F)을 적용하고 양수 ID를 원래 순서대로 저장합니다. 활성 모드의 사실이나 이름이 아닌 사용 가능한 ID을 반환합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 로컬 상태를 읽습니다. 패키지, 대상 또는 자동 업데이트가 없습니다. 개별 읽기에서는 다른 상태가 나타날 수 있습니다.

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
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
