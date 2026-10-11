[Українська](API-UO-EquipLastWeapon) · [Русский](RU-API-UO-EquipLastWeapon) · [English](EN-API-UO-EquipLastWeapon) · [Deutsch](DE-API-UO-EquipLastWeapon) · [Français](FR-API-UO-EquipLastWeapon) · [Italiano](IT-API-UO-EquipLastWeapon) · [Español](ES-API-UO-EquipLastWeapon) · [繁體中文](ZH-TW-API-UO-EquipLastWeapon) · [日本語](JA-API-UO-EquipLastWeapon) · [한국어](KO-API-UO-EquipLastWeapon)

# UO.EquipLastWeapon

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.EquipLastWeapon();
```

마지막으로 저장된 오른손, 왼손 아이템의 재장착을 요청합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- Bridge는 _lastRightHand 및 _lastLeftHand를 저장합니다. 0이 아닌 오른쪽 serial는 Equip(OneHanded), 0이 아닌 왼쪽은 Equip(TwoHanded)로 전송됩니다. 빈 항목은 건너뜁니다. 이는 서버에 의한 원자 확인 복구가 아닌 두 가지 가능한 요청입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 무기 복원 - 직접 스크립트

**매개변수와 실행 흐름:**

- 저장된 브릿지 serial 손만 사용됩니다.

```csharp
UO.EquipLastWeapon();
```

### 2. 연결이 있는 경우 - 스크립트 기능

**매개변수와 실행 흐름:**

- 요청이 전송되기 전에 연결 테스트가 수행됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 복구 절차 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 완전히 선언된 도우미는 한 세트의 손이 복원되도록 합니다.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```
