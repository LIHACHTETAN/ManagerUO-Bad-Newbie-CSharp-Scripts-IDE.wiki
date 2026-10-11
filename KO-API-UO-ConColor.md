[Українська](API-UO-ConColor) · [Русский](RU-API-UO-ConColor) · [English](EN-API-UO-ConColor) · [Deutsch](DE-API-UO-ConColor) · [Français](FR-API-UO-ConColor) · [Italiano](IT-API-UO-ConColor) · [Español](ES-API-UO-ConColor) · [繁體中文](ZH-TW-API-UO-ConColor) · [日本語](JA-API-UO-ConColor) · [한국어](KO-API-UO-ConColor)

# UO.ConColor

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ConColor(object? arg0);
```

이 스크립트 런타임의 후속 시스템 메시지에 대해 UO hue를 설정합니다.

## 매개변수

- `color` - UO hue, RGB 아님. 숫자 또는 16진수 문자열. 브리지는 낮은 16 비트를 사용합니다. graphic/type와 혼동하지 마세요. 예시에서는 0x0044가 선택된 hue입니다.

## 반환값

반환 유형이 `void`인 메서드에 대한 호출은 독립 실행형 문 C#로 작성됩니다. 결과를 할당하거나 확인할 수 없습니다. 명세서를 작성한다고 해서 게임 서버의 확인이 이루어지는 것은 아닙니다.

## 동작

- 후속 UO.ClientPrint, UO.AddToJournal 및 UO.AddToSystemJournal에 영향을 미칩니다. 이전 줄을 다시 칠하지 않고, SpeechHue 프로필을 변경하지 않으며, 색상 인수 없이 UO.Print의 색상을 변경하지 않습니다. 이전 색상 getter는 여기에 없습니다. 선택한 일반 hue를 해당 변수에 저장하세요.
- [UO.Print](KO-API-UO-Print) · [UO.CharPrint](KO-API-UO-CharPrint) · [UO.Say](KO-API-UO-Say) · [UO.ConColor](KO-API-UO-ConColor)

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. UO.ConColor - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0044은 다음 시스템 라인의 색상이 됩니다. ConColor 자체는 아무것도 인쇄하지 않습니다.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

### 2. UO.ConColor — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 일반 Print은 0x03B2 색상을 유지하고 AddToJournal는 지정된 0x0044를 사용합니다. 두 메시지 모두 로컬입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

### 3. UO.ConColor - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- usualHue=0x0440는 읽은 이전 값이 아니라 분명히 선택된 일반 색상입니다. 시도는 임시 0x0035를 사용합니다. `finally`는 usualHue를 반환하고 다음 줄은 다시 일반 색상으로 인쇄됩니다.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```
