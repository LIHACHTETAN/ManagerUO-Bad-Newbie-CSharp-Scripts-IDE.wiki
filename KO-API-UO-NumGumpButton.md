[Українська](API-UO-NumGumpButton) · [Русский](RU-API-UO-NumGumpButton) · [English](EN-API-UO-NumGumpButton) · [Deutsch](DE-API-UO-NumGumpButton) · [Français](FR-API-UO-NumGumpButton) · [Italiano](IT-API-UO-NumGumpButton) · [Español](ES-API-UO-NumGumpButton) · [繁體中文](ZH-TW-API-UO-NumGumpButton) · [日本語](JA-API-UO-NumGumpButton) · [한국어](KO-API-UO-NumGumpButton)

# UO.NumGumpButton

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.NumGumpButton(object? arg0, object? arg1);
```

엄격한 창 인덱스와 정확한 ButtonID를 기반으로 기존 서버 검프 버튼을 활성화합니다.

## 매개변수

- `GumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `Value` - int - 일반 버튼 설명의 ButtonID입니다. 줄번호도 아니고, graphic 버튼도 아니고, GumpID도 아닙니다.

## 반환값

int (bool) - 1, 창과 버튼이 발견되고 로컬 작업이 수행되는 경우; 0 창/버튼이 없는 경우. 페이지를 변경하면 1도 반환됩니다. 이는 서버 처리에 대한 확인이 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- SwitchPage 버튼은 페이지를 로컬로 전환합니다. 활성화 버튼을 누르면 검프 응답이 발생합니다. 창문은 보통 닫힙니다. SendGumpSelect와 달리 이 명령에는 컨트롤 트리에 기존 ButtonID가 필요합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 잘 알려진 버튼 누르기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0은 창 인덱스이고, 77는 검사기의 ButtonID 예시입니다. 귀하의 양식에는 실제 ID가 필요합니다.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 창 유형을 먼저 확인하세요 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x12345678은 예상되는 GumpID이고, 100는 ButtonID입니다. 이 두 숫자는 서로 다른 공백 ID에 속합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 버튼 앞의 체크박스 변경 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 33 - ID 확인란, 1 - 활성화, 100 - ID 버튼. 확인란 상태는 활성화 버튼에 대한 응답에만 포함됩니다.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
