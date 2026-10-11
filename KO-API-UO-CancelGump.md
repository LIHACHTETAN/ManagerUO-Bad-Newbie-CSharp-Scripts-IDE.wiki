[Українська](API-UO-CancelGump) · [Русский](RU-API-UO-CancelGump) · [English](EN-API-UO-CancelGump) · [Deutsch](DE-API-UO-CancelGump) · [Français](FR-API-UO-CancelGump) · [Italiano](IT-API-UO-CancelGump) · [Español](ES-API-UO-CancelGump) · [繁體中文](ZH-TW-API-UO-CancelGump) · [日本語](JA-API-UO-CancelGump) · [한국어](KO-API-UO-CancelGump)

# UO.CancelGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

호환 가능한 리졸버 CloseSimpleGump를 통해 선택한 서버 Gump를 닫습니다.

## 매개변수

- `gumpId` - 선택사항 int/숫자 값. 리졸버는 먼저 일치하는 서버/로컬 serial를 찾은 다음 서버 검프 인덱스를 찾습니다. 인수가 없으면 -1가 전달되고 마지막 검프가 선택됩니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- gumpId라는 인수는 ID만 검색한다고 보장하지 않습니다. CloseGumpUnsafe 서버 검프의 경우 0 버튼을 보낸 다음 로컬 창을 삭제합니다. Gump가 발견되지 않으면 아무런 조치도 취하지 않습니다. 이는 CancelMenu도 아니고 보류 중인 WaitGump를 지우는 것도 아닙니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 마지막 검프 닫기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 양식은 사용 가능한 최신 서버 검프를 선택합니다.

```csharp
UO.CancelGump();
```

### 2. 알려진 ID로 검프를 닫습니다 - 스크립트 기능

**매개변수와 실행 흐름:**

- 첫 번째 검프의 실제 ID가 사용됩니다. 목록은 통화 간에 변경될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 명시적 마지막 인덱스 - 스크립트 클래스

**매개변수와 실행 흐름:**

- -1 값은 리졸버의 마지막 검프를 명시적으로 선택합니다.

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
        UO.CancelGump(-1);
        return null;
    }
}
```
