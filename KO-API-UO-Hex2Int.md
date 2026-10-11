[Українська](API-UO-Hex2Int) · [Русский](RU-API-UO-Hex2Int) · [English](EN-API-UO-Hex2Int) · [Deutsch](DE-API-UO-Hex2Int) · [Français](FR-API-UO-Hex2Int) · [Italiano](IT-API-UO-Hex2Int) · [Español](ES-API-UO-Hex2Int) · [繁體中文](ZH-TW-API-UO-Hex2Int) · [日本語](JA-API-UO-Hex2Int) · [한국어](KO-API-UO-Hex2Int)

# UO.Hex2Int

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Hex2Int(object? arg0);
```

숫자 값이나 숫자 텍스트를 int로 변환합니다.

## 매개변수

- `value` — int, double, double-텍스트 또는 0x가 있는 16진수 텍스트. 가장자리와 기호 주변에 공백이 허용됩니다. 여기에는 별칭 문자열 "self"/"lasttarget"이 허용되지 않습니다.

## 반환값

int(32 비트 포함); 16진수 0xFFFFFFFF는 -1을 제공합니다. double는 범위 검사를 통해 0으로 잘립니다. NumberConversions.ToInt의 배열과 null는 0을 제공합니다.

## 동작

- 이름에도 불구하고 10진수 텍스트가 허용됩니다. 잘못된 텍스트는 FormatException을 제공하고, 지원되지 않는 유형은 InvalidCastException를 제공합니다. 오버플로 double—변환 오류.
- 역방향 서식은 UO.Int2Hex입니다. 변환은 객체의 존재를 증명하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 숫자 값이나 숫자 텍스트를 int로 변환합니다.

```csharp
UO.Print(UO.Hex2Int("0x40001234"));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이름에도 불구하고 10진수 텍스트가 허용됩니다. 잘못된 텍스트는 FormatException을 제공하고, 지원되지 않는 유형은 InvalidCastException를 제공합니다. 오버플로 double—변환 오류.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Hex2Int("255"));
    UO.Print(UO.Hex2Int("0xFFFFFFFF"));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 역방향 서식은 UO.Int2Hex입니다. 변환은 객체의 존재를 증명하지 않습니다.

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
        var number = UO.Hex2Int("0x000000FF");
        UO.Print(UO.Int2Hex(number));
        return null;
    }
}
```
