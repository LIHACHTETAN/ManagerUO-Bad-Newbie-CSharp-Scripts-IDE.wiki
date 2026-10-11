[Українська](API-UO-IsGumpCanBeClosed) · [Русский](RU-API-UO-IsGumpCanBeClosed) · [English](EN-API-UO-IsGumpCanBeClosed) · [Deutsch](DE-API-UO-IsGumpCanBeClosed) · [Français](FR-API-UO-IsGumpCanBeClosed) · [Italiano](IT-API-UO-IsGumpCanBeClosed) · [Español](ES-API-UO-IsGumpCanBeClosed) · [繁體中文](ZH-TW-API-UO-IsGumpCanBeClosed) · [日本語](JA-API-UO-IsGumpCanBeClosed) · [한국어](KO-API-UO-IsGumpCanBeClosed)

# UO.IsGumpCanBeClosed

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.IsGumpCanBeClosed(object? arg0);
```

서버 검프의 로컬 마우스 오른쪽 버튼 클릭 닫기가 허용되는지 확인합니다.

## 매개변수

- `GumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

## 반환값

int — 1, 창이 존재하고 CanCloseWithRightClick가 활성화된 경우; 그렇지 않으면 0. 이는 닫았거나 취소 버튼이 있어서 발생하는 것이 아닙니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- NoClose는 CloseSimpleGump을 금지합니다. ButtonID를 서버에 보내는 기능은 별도의 작업입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 조건부 닫기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 색인. 검증과 종결은 서로 다른 과제입니다. 인덱스는 그들 사이에서 변경될 수 있습니다.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 닫기 표시 비활성화 - 스크립트 기능

**매개변수와 실행 흐름:**

- 기존 창에서 closable=0는 창이 없는 것이 아니라 창을 닫을 수 없다는 의미입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 잘못된 인덱스 - 스크립트 클래스

**매개변수와 실행 흐름:**

- -1는 이 인덱스 명령에 유효하지 않으며 0를 제공합니다. 이것은 마지막 창 선택이 아닙니다.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```
