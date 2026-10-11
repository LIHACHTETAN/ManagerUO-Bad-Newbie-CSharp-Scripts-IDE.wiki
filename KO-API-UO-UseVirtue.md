[Українська](API-UO-UseVirtue) · [Русский](RU-API-UO-UseVirtue) · [English](EN-API-UO-UseVirtue) · [Deutsch](DE-API-UO-UseVirtue) · [Français](FR-API-UO-UseVirtue) · [Italiano](IT-API-UO-UseVirtue) · [Español](ES-API-UO-UseVirtue) · [繁體中文](ZH-TW-API-UO-UseVirtue) · [日本語](JA-API-UO-UseVirtue) · [한국어](KO-API-UO-UseVirtue)

# UO.UseVirtue

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.UseVirtue(object? arg0);
```

미덕의 적용을 요청합니다.

## 매개변수

- `VirtueName` — 명예/희생/용맹/연민/정직/겸손/정의/영성을 대소문자 구분 없이, 공백을 제거하고, 또는 double-text ID 1..8로 이름을 지정하세요.

## 반환값

숫자 플래그 int: 1 - 유효한 ID 1..8가 Send_InvokeVirtueRequest를 통해 전송되었습니다. 0 - 알 수 없는 이름/잘못된 ID. 이는 서버 효과를 확인하는 것이 아닙니다.

## 동작

- 이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. 이 함수의 숫자 구문 분석에서는 0x 변환이 아닌 int.TryParse를 사용합니다.
- 팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이는 서버에 의해 결정됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 미덕의 적용을 요청합니다.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이름은 ID에 해당합니다: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. 이 함수의 숫자 구문 분석에서는 0x 변환이 아닌 int.TryParse를 사용합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 팀 자체에서는 후속 목표를 설정하거나 미덕 포인트/가용성을 확인하지 않습니다. 이는 서버에 의해 결정됩니다.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
