[Українська](API-UO-GetInfo) · [Русский](RU-API-UO-GetInfo) · [English](EN-API-UO-GetInfo) · [Deutsch](DE-API-UO-GetInfo) · [Français](FR-API-UO-GetInfo) · [Italiano](IT-API-UO-GetInfo) · [Español](ES-API-UO-GetInfo) · [繁體中文](ZH-TW-API-UO-GetInfo) · [日本語](JA-API-UO-GetInfo) · [한국어](KO-API-UO-GetInfo)

# UO.GetInfo

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetInfo(object? arg0);
```

정확한 문자 선택기에 대해서만 문자 이름을 반환합니다.

## 매개변수

- `arg` - string. 문자 호출의 정확한 대소문자 구분 값 GetName("self"); 다른 값은 인식되지 않습니다.

## 반환값

string — 캐릭터의 캐릭터 이름입니다. 다른 모든 인수의 경우 문자열 리터럴 UNKNOWN. 문자가 없으면 이름이 비어 있을 수 있습니다.

## 동작

- 비교 StringComparison.Ordinal은 대소문자를 구분합니다. 문자 선택기만 지원됩니다. 이 명령은 네트워크를 요청하지 않으며 로컬 문자 모델에서 이름을 읽습니다. 창 FillInfoWindow은 별도로 제어됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터 이름 - 직접 스크립트

**매개변수와 실행 흐름:**

- 정확한 문자 리터럴은 self입니다.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

### 2. 기타 사례 - 스크립트 기능

**매개변수와 실행 흐름:**

- 문자가 일치하지 않고 UNKNOWN를 반환합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

### 3. 알 수 없는 선택기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 프로필은 이 구현에서 지원되지 않습니다.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```
