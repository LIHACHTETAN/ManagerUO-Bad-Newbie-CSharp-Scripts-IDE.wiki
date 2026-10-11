[Українська](API-UO-AlwaysRun) · [Русский](RU-API-UO-AlwaysRun) · [English](EN-API-UO-AlwaysRun) · [Deutsch](DE-API-UO-AlwaysRun) · [Français](FR-API-UO-AlwaysRun) · [Italiano](IT-API-UO-AlwaysRun) · [Español](ES-API-UO-AlwaysRun) · [繁體中文](ZH-TW-API-UO-AlwaysRun) · [日本語](JA-API-UO-AlwaysRun) · [한국어](KO-API-UO-AlwaysRun)

# UO.AlwaysRun

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

현재 ClassicUO 프로필의 지속적인 실행 설정을 읽거나 변경합니다.

## 매개변수

- `enabled` - `0` 지속적인 실행을 비활성화합니다. 0이 아닌 값이면 켜집니다.

## 반환값

인수 없는 형식은 설정이 활성화된 경우 `1`를 반환하고, 그렇지 않으면 `0`을 반환합니다. 인수 형식은 `null`를 반환합니다.

## 동작

- 현재 프로필에서 값을 읽습니다. 설정이 `AlwaysRun` 변경되고 현재 프로필이 저장됩니다. 활성 프로필이 없으면 getter는 `0`를 반환하고 setter는 클라이언트 로그에 오류를 보고하고 설정을 변경하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 설정을 읽으십시오. 1은 지속적인 실행이 활성화되었음을 의미합니다. - 직접 스크립트

**매개변수와 실행 흐름:**

- 설정을 읽으십시오. 1는 지속적인 실행이 활성화되었음을 의미합니다.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

### 2. 지속적인 실행을 활성화하고 현재 프로필 설정을 저장합니다. - 스크립트 기능

**매개변수와 실행 흐름:**

- 지속적인 실행을 활성화하고 현재 프로필 설정을 저장합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

### 3. 현재 활성화되어 있는 경우에만 지속적인 실행을 비활성화하십시오. - 스크립트 클래스

**매개변수와 실행 흐름:**

- 현재 활성화되어 있는 경우에만 지속적인 실행을 비활성화하십시오.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
