[Українська](API-UO-CloseClientGump) · [Русский](RU-API-UO-CloseClientGump) · [English](EN-API-UO-CloseClientGump) · [Deutsch](DE-API-UO-CloseClientGump) · [Français](FR-API-UO-CloseClientGump) · [Italiano](IT-API-UO-CloseClientGump) · [Español](ES-API-UO-CloseClientGump) · [繁體中文](ZH-TW-API-UO-CloseClientGump) · [日本語](JA-API-UO-CloseClientGump) · [한국어](KO-API-UO-CloseClientGump)

# UO.CloseClientGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.CloseClientGump(object? arg0);
```

ServerSerial가 전달된 ID와 일치하는 로컬 서버 검프를 제거합니다.

## 매개변수

- `ID` - int/숫자 ID ServerSerial와 비교해 볼 때. 이것은 목록 색인도 아니고 로컬 serial도 아닙니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- ServerGumpsUnsafe를 반복하고 모든 일치 항목의 스냅샷을 생성하고 Dispose를 호출합니다. 0 버튼이나 양식 결과를 서버로 보내지 않습니다. 일치하는 항목이 없으면 아무것도 변경되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. ID로 첫 번째 검프를 닫습니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- GetGumpID는 서버 ID를 제공합니다. CloseClientGump는 일치하는 로컬 창을 제거합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 변수의 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 원하는 서버 검프의 ID를 지정하세요. 일치하는 항목이 허용되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

### 3. Reclose - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 Dispose 후 두 번째 닫기는 일반적으로 더 이상 창을 찾지 않습니다.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
