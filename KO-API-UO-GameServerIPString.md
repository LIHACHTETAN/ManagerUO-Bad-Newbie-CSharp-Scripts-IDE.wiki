[Українська](API-UO-GameServerIPString) · [Русский](RU-API-UO-GameServerIPString) · [English](EN-API-UO-GameServerIPString) · [Deutsch](DE-API-UO-GameServerIPString) · [Français](FR-API-UO-GameServerIPString) · [Italiano](IT-API-UO-GameServerIPString) · [Español](ES-API-UO-GameServerIPString) · [繁體中文](ZH-TW-API-UO-GameServerIPString) · [日本語](JA-API-UO-GameServerIPString) · [한국어](KO-API-UO-GameServerIPString)

# UO.GameServerIPString

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GameServerIPString();
```

클라이언트의 전역 설정에서 구성된 서버 주소를 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string — Settings.GlobalSettings.IP 또는 값이 없는 경우 빈 문자열입니다.

## 동작

- 현재 브리지의 GameServerAddress는 전역 설정 IP을 읽습니다. 이는 DNS/network 요청도 아니고 실제 피어의 주소를 확인하는 것도 아닙니다. 관리자 세션은 자체 연결 매개변수를 가질 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 주소 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 현재 전역 설정 IP이 반환됩니다.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

### 2. 빈 주소 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 공백 값은 구성이 없음을 나타내며 측정된 네트워크 오류가 아님을 나타냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 스냅샷 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 변수는 첫 번째 호출에서 얻은 문자열을 저장합니다.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
