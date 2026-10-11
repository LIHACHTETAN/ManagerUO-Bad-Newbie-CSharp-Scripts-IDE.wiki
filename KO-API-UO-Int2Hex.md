[Українська](API-UO-Int2Hex) · [Русский](RU-API-UO-Int2Hex) · [English](EN-API-UO-Int2Hex) · [Deutsch](DE-API-UO-Int2Hex) · [Français](FR-API-UO-Int2Hex) · [Italiano](IT-API-UO-Int2Hex) · [Español](ES-API-UO-Int2Hex) · [繁體中文](ZH-TW-API-UO-Int2Hex) · [日本語](JA-API-UO-Int2Hex) · [한국어](KO-API-UO-Int2Hex)

# UO.Int2Hex

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.Int2Hex(object? arg0);
```

int 형식을 16진수 serial 문자열로 지정합니다.

## 매개변수

- `value` - int 또는 숫자/16진수 텍스트; double는 오버플로 검사를 통해 0으로 잘립니다. 개체 별칭을 찾을 수 없습니다.

## 반환값

string "0xXXXXXXXX": 8자리 16진수, 모두 32 비트 int. 음수 값은 2의 보수로 표시됩니다.

## 동작

- NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.
- 숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists로 별도로 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- int 형식을 16진수 serial 문자열로 지정합니다.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists로 별도로 확인됩니다.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```
