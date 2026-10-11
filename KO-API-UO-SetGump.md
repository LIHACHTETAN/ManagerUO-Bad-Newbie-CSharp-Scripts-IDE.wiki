[Українська](API-UO-SetGump) · [Русский](RU-API-UO-SetGump) · [English](EN-API-UO-SetGump) · [Deutsch](DE-API-UO-SetGump) · [Français](FR-API-UO-SetGump) · [Italiano](IT-API-UO-SetGump) · [Español](ES-API-UO-SetGump) · [繁體中文](ZH-TW-API-UO-SetGump) · [日本語](JA-API-UO-SetGump) · [한국어](KO-API-UO-SetGump)

# UO.SetGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

기존 서버 검프의 필드를 변경합니다.

## 매개변수

- `gumpId` - 4개의 인수 형식만 해당: serial/id 또는 0 검프 인덱스. 세 가지 용도로 사용되는 형태 -1 - 선택/마지막 검프.
- `identifier` — 문자열 "checkbox", "radio" 또는 "textentry", 대소문자는 중요하지 않습니다. 지원되지 않는 이름은 필드를 변경하지 않습니다.
- `key` - int: 먼저 LocalSerial/ID 요소, 그 다음에는 지정된 종류의 요소 중 인덱스가 0입니다. 요소 없음 - 오류 메시지입니다.
- `stateValue` — 체크박스/라디오의 경우: "checked", "true" 대소문자를 구분하지 않거나 0이 아닌 인식된 int 포함; 다른 하나는 꺼집니다. 텍스트 입력의 경우 - ToString까지의 모든 텍스트입니다.

## 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

## 동작

- SetGumpValue 전화 TrySetGumpValue; 0를 사용하면 메시지가 표시됩니다. 이미 존재하는 Gump의 로컬 필드를 변경하고 새 창을 기다리는 후크를 등록하지 않습니다.
- 체크박스/텍스트 항목을 변경해도 서버 자체에 응답이 전송되지 않습니다. 전화를 받으려면 SendGumpSelect/WaitGump 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 기존 서버 검프의 필드를 변경합니다.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- SetGumpValue 전화 TrySetGumpValue; 0를 사용하면 메시지가 표시됩니다. 이미 존재하는 Gump의 로컬 필드를 변경하고 새 창을 기다리는 후크를 등록하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 체크박스/텍스트 항목을 변경해도 서버 자체에 응답이 전송되지 않습니다. 전화를 받으려면 SendGumpSelect/WaitGump 버튼을 선택하세요. 라디오 버튼은 별도의 보기에서 처리됩니다.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
