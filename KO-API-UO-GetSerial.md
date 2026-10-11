[Українська](API-UO-GetSerial) · [Русский](RU-API-UO-GetSerial) · [English](EN-API-UO-GetSerial) · [Deutsch](DE-API-UO-GetSerial) · [Français](FR-API-UO-GetSerial) · [Italiano](IT-API-UO-GetSerial) · [Español](ES-API-UO-GetSerial) · [繁體中文](ZH-TW-API-UO-GetSerial) · [日本語](JA-API-UO-GetSerial) · [한국어](KO-API-UO-GetSerial)

# UO.GetSerial

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetSerial();
string UO.GetSerial(object? arg0);
```

개체 이름을 serial로 확인하고 serial 형식을 16진수 문자열로 지정합니다.

## 매개변수

- `id` - 선택적 문자열: 표준 별칭, 이름 AddObject 또는 숫자 텍스트(10진수/16진수). 인수가 없으면 현재 문자의 serial가 사용됩니다.

## 반환값

"0x40001234" 형식의 string는 고유한 serial/ID 개체로, 0x 뒤에 8자리 16진수가 붙습니다. 해결되지 않은 이름은 "0x00000000"입니다. 이것은 type가 아닙니다. 해당 객체가 로드되지 않은 경우에도 숫자 텍스트의 형식이 지정됩니다. GetSerial 자체는 Exists를 확인하지 않습니다.

## 동작

- 별칭 이름은 현재 스크립트/클라이언트 상태에서 읽습니다. 별칭이 이후에 다른 객체를 가리키는 경우 저장된 문자열 serial은 자동으로 변경되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터의 ID 얻기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없으며 self가 선택되었습니다.
- serial — 16진수 문자열. 0x00000000 값은 serial 문자가 없음을 의미합니다.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

### 2. 선택한 성을 안전하게 사용 - 스크립트 기능

**매개변수와 실행 흐름:**

- id="lasttarget"는 serial 마지막 대상으로 확인됩니다.
- Exists는 객체의 존재를 확인하고, GetName는 클라이언트에 알려진 이름을 읽습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 숫자 표현 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- id는 10진수 serial 1073746484을 포함하는 문자열입니다.
- 결과 0x40001234에는 서식이 표시됩니다. 이것은 숫자의 예이며 객체를 생성하지 않으며 객체의 존재를 보장하지 않습니다.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```
