[Українська](API-UO-GetARStatus) · [Русский](RU-API-UO-GetARStatus) · [English](EN-API-UO-GetARStatus) · [Deutsch](DE-API-UO-GetARStatus) · [Français](FR-API-UO-GetARStatus) · [Italiano](IT-API-UO-GetARStatus) · [Español](ES-API-UO-GetARStatus) · [繁體中文](ZH-TW-API-UO-GetARStatus) · [日本語](JA-API-UO-GetARStatus) · [한국어](KO-API-UO-GetARStatus)

# UO.GetARStatus

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetARStatus();
```

현재 관리자 세션 또는 글로벌 클라이언트의 자동 재연결을 위한 플래그를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int 1 — 자동 재연결이 활성화됩니다. 0 — 비활성화되었습니다.

## 동작

- SessionControl.AutoReconnect이 우선순위입니다. SessionControl가 누락된 경우에는 Settings.GlobalSettings.Reconnect가 사용됩니다. 이는 설정이며 현재 연결 상태나 시도 횟수가 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기 설정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 읽기가 연결되지 않습니다.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

### 2. 연결에 매핑 - 스크립트 기능

**매개변수와 실행 흐름:**

- AR 설정과 실제 연결은 두 개의 별도 값입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

### 3. AR 꺼진 경우 수동 연결 - 시나리오 수업

**매개변수와 실행 흐름:**

- Connect 자동 재연결이 비활성화된 경우 수동으로 허용됩니다.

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
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
