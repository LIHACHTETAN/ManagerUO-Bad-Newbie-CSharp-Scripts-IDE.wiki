[Українська](API-UO-ScanInt) · [Русский](RU-API-UO-ScanInt) · [English](EN-API-UO-ScanInt) · [Deutsch](DE-API-UO-ScanInt) · [Français](FR-API-UO-ScanInt) · [Italiano](IT-API-UO-ScanInt) · [Español](ES-API-UO-ScanInt) · [繁體中文](ZH-TW-API-UO-ScanInt) · [日本語](JA-API-UO-ScanInt) · [한국어](KO-API-UO-ScanInt)

# UO.ScanInt

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

문자열의 position에서 시작하여 첫 번째 부호 있는 double/hex 숫자를 찾습니다.

## 매개변수

- `textValue` — ToString을 통한 문자 메시지. 정규식 [-+]?(?:0[xX][0-9A-Fa-f]+|\d+)와 일치하는 첫 번째 항목을 검색합니다.
- `startValue` - int, 제로 위치 UTF-16. 0..text.Length로 제한됩니다. 1의 색인이 아닙니다.

## 반환값

int는 인식되는 첫 번째 32비트 숫자입니다. 일치하는 항목이 없거나 숫자가 맞지 않습니다. - 0; 실수 0은 0도 제공합니다.

## 동작

- Regex.Match는 하위 문자열(시작)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.
- 음수 시작은 0가 되고 줄 끝 이후의 시작은 text.Length가 되며 결과는 0입니다. 원래 줄은 변경되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 문자열의 position에서 시작하여 첫 번째 부호 있는 double/hex 숫자를 찾습니다.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Regex.Match는 하위 문자열(시작)에 적용됩니다. 첫 번째 일치 항목이 TryStr2Int 변환에 실패하면 다음 숫자는 검색되지 않습니다. .5와 같은 분수 부분은 숫자 토큰에 포함되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 음수 시작은 0가 되고 줄 끝 이후의 시작은 text.Length가 되며 결과는 0입니다. 원래 줄은 변경되지 않습니다.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```
