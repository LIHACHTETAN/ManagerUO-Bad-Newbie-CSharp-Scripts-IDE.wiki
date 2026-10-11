[Українська](API-UO-Morph) · [Русский](RU-API-UO-Morph) · [English](EN-API-UO-Morph) · [Deutsch](DE-API-UO-Morph) · [Français](FR-API-UO-Morph) · [Italiano](IT-API-UO-Morph) · [Español](ES-API-UO-Morph) · [繁體中文](ZH-TW-API-UO-Morph) · [日本語](JA-API-UO-Morph) · [한국어](KO-API-UO-Morph)

# UO.Morph

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Morph(object? arg0);
```

현재 캐릭터의 graphic를 로컬에서 변경합니다.

## 매개변수

- `type` - int body graphic 또는 ResolveType로 해결된 문자열 type. 0는 첫 번째 Morph에 저장된 graphic을 복원합니다. 0이 아닌 숫자는 ushort로 줄어듭니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- Bridge.Morph 플레이어가 없으면 아무 것도 변경되지 않습니다. 처음 호출되면 _originalGraphic을 저장한 다음 Player.Graphic에 할당합니다. 플레이어가 없어도 런타임 업데이트 ticksAnim=Timer.
- 이는 서버 변신이나 종족/사용 가능 스킬의 변화가 아닌 로컬 모습입니다. ushort 외부의 값은 이 브리지 기능으로 확인되지 않으며 16 비트로 감소됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 캐릭터의 graphic를 로컬에서 변경합니다.

```csharp
UO.Morph("0x0190");
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.Morph 플레이어가 없으면 아무 것도 변경되지 않습니다. 처음 호출되면 _originalGraphic을 저장한 다음 Player.Graphic에 할당합니다. 플레이어가 없어도 런타임 업데이트 ticksAnim=Timer.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Morph(0);
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이는 서버 변신이나 종족/사용 가능 스킬의 변화가 아닌 로컬 모습입니다. ushort 외부의 값은 이 브리지 기능으로 확인되지 않으며 16 비트로 감소됩니다.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```
