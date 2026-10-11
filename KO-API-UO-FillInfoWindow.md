[Українська](API-UO-FillInfoWindow) · [Русский](RU-API-UO-FillInfoWindow) · [English](EN-API-UO-FillInfoWindow) · [Deutsch](DE-API-UO-FillInfoWindow) · [Français](FR-API-UO-FillInfoWindow) · [Italiano](IT-API-UO-FillInfoWindow) · [Español](ES-API-UO-FillInfoWindow) · [繁體中文](ZH-TW-API-UO-FillInfoWindow) · [日本語](JA-API-UO-FillInfoWindow) · [한국어](KO-API-UO-FillInfoWindow)

# UO.FillInfoWindow

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.FillInfoWindow(object? arg0);
```

텍스트 창에 한 줄을 추가하여 표시합니다.

## 매개변수

- `S` — 줄 텍스트; 값은 string로 변환됩니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 이전에 누적된 행은 MaxTextWindowLines 한도까지 유지됩니다.
- TextPrint는 한 줄을 추가하고 YokoTextWindowGump 자체를 표시합니다. TextOpen는 열린 상태를 확보합니다. 버퍼가 오버플로되면 가장 오래된 줄이 삭제됩니다. 이것은 서버 검프도 아니고 UO.GetInfo도 아닌 별도의 텍스트 창입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 라인 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 텍스트가 클라이언트 텍스트 창으로 전송됩니다.

```csharp
UO.FillInfoWindow("Status ready");
```

### 2. 변수의 텍스트 - 스크립트 기능

**매개변수와 실행 흐름:**

- 스트링은 국부 전류 HP로 구성됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

### 3. 연속된 두 줄 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 두 번째 명령은 첫 번째 뒤에 두 번째를 추가합니다.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```
