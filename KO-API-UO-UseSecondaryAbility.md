[Українська](API-UO-UseSecondaryAbility) · [Русский](RU-API-UO-UseSecondaryAbility) · [English](EN-API-UO-UseSecondaryAbility) · [Deutsch](DE-API-UO-UseSecondaryAbility) · [Français](FR-API-UO-UseSecondaryAbility) · [Italiano](IT-API-UO-UseSecondaryAbility) · [Español](ES-API-UO-UseSecondaryAbility) · [繁體中文](ZH-TW-API-UO-UseSecondaryAbility) · [日本語](JA-API-UO-UseSecondaryAbility) · [한국어](KO-API-UO-UseSecondaryAbility)

# UO.UseSecondaryAbility

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.UseSecondaryAbility();
```

추가 무기 능력을 소환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.
- GameActions는 능력 선택 비트 0x80를 토글합니다. 이미 선택된 능력은 ID 0를 보내고 선택을 취소합니다. 그렇지 않으면 두 선택 비트가 모두 지워지고 선택된 ID가 전송된 다음 해당 비트가 로컬로 설정됩니다. 따라서 다시 호출하면 능력이 꺼질 수 있습니다. 로컬 변경이 성공적인 적중이나 서버 확인을 의미하지는 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 추가 무기 능력을 소환합니다.

```csharp
UO.UseSecondaryAbility();
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UseSecondaryAbility는 Invoke를 통해 GameActions.UseSecondaryAbility(_world)를 전송합니다. 반환된 수락 표시가 없습니다. 활성 능력은 별도로 확인됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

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
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
