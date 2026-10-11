[Українська](API-UO-GetEasyUO) · [Русский](RU-API-UO-GetEasyUO) · [English](EN-API-UO-GetEasyUO) · [Deutsch](DE-API-UO-GetEasyUO) · [Français](FR-API-UO-GetEasyUO) · [Italiano](IT-API-UO-GetEasyUO) · [Español](ES-API-UO-GetEasyUO) · [繁體中文](ZH-TW-API-UO-GetEasyUO) · [日本語](JA-API-UO-GetEasyUO) · [한국어](KO-API-UO-GetEasyUO)

# UO.GetEasyUO

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetEasyUO(object? arg0);
```

사용자의 Windows 레지스트리 EasyUO에서 문자열을 읽습니다.

## 매개변수

- `number` - int/NumberConversions.ToInt로 변환된 값. 10진수 이름 레지스트리 값을 구성합니다.

## 반환값

string — 값 HKCU\Software\EasyUO\<번호>; 존재하지 않는 경우 *<number> 이름이 확인됩니다. 키/값이 누락되었거나 Windows 외부에 있는 경우 빈 문자열이 반환됩니다.

## 동작

- 독서는 열쇠를 생성하거나 게임 세계에 접근하지 않습니다. 레거시 레지스트리 인터페이스는 GetGlobal와 다릅니다. 시스템 레지스트리 액세스 오류가 퍼질 수 있습니다. 브릿지에는 별도의 캐치가 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 항목 읽기 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이름을 먼저 읽고(1), 그 다음 *1을 읽습니다.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

### 2. 빈 결과 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 빈 문자열은 값이 없거나 빈 텍스트로 저장될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 저장된 번호 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 숫자는 개체의 serial가 아닌 레지스트리 값을 정의합니다.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```
