[Українська](API-UO-CircleTrans) · [Русский](RU-API-UO-CircleTrans) · [English](EN-API-UO-CircleTrans) · [Deutsch](DE-API-UO-CircleTrans) · [Français](FR-API-UO-CircleTrans) · [Italiano](IT-API-UO-CircleTrans) · [Español](ES-API-UO-CircleTrans) · [繁體中文](ZH-TW-API-UO-CircleTrans) · [日本語](JA-API-UO-CircleTrans) · [한국어](KO-API-UO-CircleTrans)

# UO.CircleTrans

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? arg0);
```

활성 프로필의 투명도 원 설정을 읽거나 변경합니다.

## 매개변수

- `enabled` - int: 0 비활성화, 0이 아닌 값은 활성화됩니다. 인수가 없으면 설정은 읽기 전용입니다.

## 반환값

인수 없음 int 1/0; 인수가 있는 양식은 null을 반환합니다.

## 동작

- 프로필 없이 읽으면 0이 표시됩니다. 프로필이 없는 항목은 오류를 인쇄합니다. 프로필이 있으면 UseCircleOfTransparency를 변경하고 프로필을 저장합니다. 이는 클라이언트의 시각적 사용자 정의입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 읽어도 프로필은 변경되지 않습니다.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

### 2. 투명도 활성화 - 스크립트 기능

**매개변수와 실행 흐름:**

- 녹음 시 투명도 원이 켜진 상태로 유지됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CircleTrans(1);
    return null;
}
```

### 3. 이전 값 복원 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 임시 설정 변경 후 저장된 플래그가 복원됩니다.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```
