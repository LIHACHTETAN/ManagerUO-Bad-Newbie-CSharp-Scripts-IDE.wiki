[Українська](API-UO-EUO2Type) · [Русский](RU-API-UO-EUO2Type) · [English](EN-API-UO-EUO2Type) · [Deutsch](DE-API-UO-EUO2Type) · [Français](FR-API-UO-EUO2Type) · [Italiano](IT-API-UO-EUO2Type) · [Español](ES-API-UO-EUO2Type) · [繁體中文](ZH-TW-API-UO-EUO2Type) · [日本語](JA-API-UO-EUO2Type) · [한국어](KO-API-UO-EUO2Type)

# UO.EUO2Type

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.EUO2Type(object? arg0);
```

A=0를 사용하여 기수 26의 EasyUO 리터럴 표기법을 디코딩합니다.

## 매개변수

- `EUO` — EasyUO 문자열/값. 문자는 대문자로 변환됩니다. 문자가 아닌 문자는 건너뜁니다.

## 반환값

int — 결과 32 비트 숫자 값; 이것은 16진수 문자열이 아닙니다.

## 동작

- value=value*26+(letter-A)를 순차적으로 계산합니다. 누산기 uint는 검사되지 않은 상태로 실행되므로 오버플로는 32 비트를 둘러쌉니다. 빈 문자열과 문자가 없는 문자열은 0을 제공합니다. 세상의 어떤 물건도 찾지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 단일 문자 값 - 직접 스크립트

**매개변수와 실행 흐름:**

- B는 숫자 1를 인코딩합니다.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

### 2. 문자가 아닌 문자 - 스크립트 기능

**매개변수와 실행 흐름:**

- 대소문자는 중요하지 않습니다. 하이픈과 느낌표는 건너뜁니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3. Null 항목 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 코드 0; 결과는 발견된 개체를 나타내지 않습니다.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
