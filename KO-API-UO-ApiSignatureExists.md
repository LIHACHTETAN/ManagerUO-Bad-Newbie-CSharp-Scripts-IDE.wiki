[Українська](API-UO-ApiSignatureExists) · [Русский](RU-API-UO-ApiSignatureExists) · [English](EN-API-UO-ApiSignatureExists) · [Deutsch](DE-API-UO-ApiSignatureExists) · [Français](FR-API-UO-ApiSignatureExists) · [Italiano](IT-API-UO-ApiSignatureExists) · [Español](ES-API-UO-ApiSignatureExists) · [繁體中文](ZH-TW-API-UO-ApiSignatureExists) · [日本語](JA-API-UO-ApiSignatureExists) · [한국어](KO-API-UO-ApiSignatureExists)

# UO.ApiSignatureExists

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.ApiSignatureExists(object? arg0, object? arg1);
```

주어진 개수의 인수로 이름 등록을 테스트합니다.

## 매개변수

- `name` - 필수 string: 호출 표현식이 아닌 등록된 정확한 이름입니다. 케이스와 가장자리 공간은 중요하지 않습니다. UO. 자동으로 추가되지 않습니다. 비어 있거나 알 수 없는 이름은 0를 나타냅니다. 사용자 절차는 고려되지 않습니다.
- `argumentCount` — 필수 int: 명시적으로 전달된 선택적 인수를 포함한 위치 인수의 총 개수입니다. 음수이거나 지원되지 않는 수량은 0입니다. 인수 자체의 유형은 확인되지 않습니다.

## 반환값

등록이 존재하는 경우 int 1, 그렇지 않은 경우 0. true/false 또는 1/0와의 비교는 허용됩니다. 결과는 게임 객체의 존재, 액션의 성공, 서버의 해결 여부를 확인하지 않습니다.

## 동작

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. UO.ApiSignatureExists - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 예에서는 명시적인 UO를 사용하여 게임 이름을 테스트합니다. 1을 반환합니다. 테스트 중인 정확한 이름과 필요한 경우 인수 수가 호출에 표시됩니다.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

### 2. UO.ApiSignatureExists — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 두 번째 예에서는 C# 또는 저장된 인수 선택기를 테스트합니다. Int(값)은 존재하지만, Int()는 존재하지 않습니다. backpack는 선택자입니다. 스크립트는 표시된 호출에 따라 1 또는 "1:0"를 반환합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return Convert.ToString(UO.ApiSignatureExists("Int", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("Int", 0));
    return null;
}
```

### 3. UO.ApiSignatureExists - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 세 번째 예에는 완전한 도우미 함수가 포함되어 있습니다. 제거된 짧은 형식이나 지원되지 않는 형식을 사용 가능한 형식과 비교합니다. 매개변수 이름, 첫 번째, 두 번째 및 개수 패스 이름/개수는 변경되지 않습니다. 결과는 호출 확인의 경우 0이고 값 확인의 경우 0:1입니다.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```
