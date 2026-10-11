[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

인수 없이 활성 서버 검프 목록을 엽니다. 인수 포함 - 선택한 검프의 상세한 검사관.

## 매개변수

- `gump` - 선택적 창 선택기. int 또는 숫자 문자열: 먼저 정확한 GumpID/serial 일치를 찾은 다음 0와 색인을 찾습니다. -1은 이 스크립트에서 선택한 Gump이고, 없으면 현재 목록의 마지막 Gump입니다. 다른 부정 int은 32 비트 ID을 유지합니다. 이는 NumGump*의 엄격한 GumpIndex와 반대되는 선택기입니다.

## 반환값

void - 아무것도 반환하지 않습니다. 결과는 서버의 확인이나 bool로 해석되어서는 안 됩니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 검사기는 serial/GumpID, 위치, 크기, 페이지, 버튼 및 해당 ButtonID, 스위치, 입력 필드 및 컨트롤 트리를 표시합니다. 텍스트를 선택하고 복사할 수 있습니다.
- InfoGump 인수가 없으면 선택한/마지막 창을 사용합니다. 인수가 없는 InfoGumps는 모든 창의 인덱스 테이블과 ID를 보여줍니다. 두 명령에 대한 인수는 하나의 창에 대한 자세한 검사기를 엽니다.
- 세부 검사기를 열면 검사 중인 검프가 SendGumpSelect(buttonId)에 선택됩니다. 창이 없으면 메시지가 표시됩니다. 이는 bool를 반환하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 검사기 열기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없습니다. InfoGump는 선택한/마지막 창을 표시하고, InfoGumps는 창 목록을 표시합니다.

```csharp
UO.InfoGumps();
```

### 2. 특정 ID 탐색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x87654321은 최상위 비트가 있는 ID의 예입니다. 정확하게 비교되며 마지막 창으로 대체되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

### 3. 목록을 본 다음 특정 창을 봅니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 호출에서는 목록이 표시됩니다. 그런 다음 첫 번째 창의 GumpID를 읽고 세부 검사기가 열립니다. ID가 동일하면 첫 번째 일치 항목이 선택됩니다.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
