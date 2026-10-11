[Українська](API-UO-SendGumpSelect) · [Русский](RU-API-UO-SendGumpSelect) · [English](EN-API-UO-SendGumpSelect) · [Deutsch](DE-API-UO-SendGumpSelect) · [Français](FR-API-UO-SendGumpSelect) · [Italiano](IT-API-UO-SendGumpSelect) · [Español](ES-API-UO-SendGumpSelect) · [繁體中文](ZH-TW-API-UO-SendGumpSelect) · [日本語](JA-API-UO-SendGumpSelect) · [한국어](KO-API-UO-SendGumpSelect)

# UO.SendGumpSelect

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

선택한 서버 Gump의 ButtonID를 보냅니다.

## 매개변수

- `triggerId` - int 또는 숫자 문자열 - 서버 ButtonID. 0는 일반적으로 닫기/거부를 의미하지만 정확한 동작은 서버에 의해 결정됩니다. 트리에 표시되는 ButtonID는 필요하지 않습니다.
- `gumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial이 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요. 두 개의 인수 형식(gumpIndex, triggerId)에서만 사용됩니다.
- `serial` — 3/4 인수 형식에서 숫자 32비트 serial가 사용됩니다. 0 또는 -1는 필터 serial를 비활성화합니다. 최상위 비트의 음수를 포함한 나머지 숫자는 정확하게 비교됩니다.
- `gumpId` — 3/4 인수 형식에서 숫자 32 비트 GumpID입니다. 0 또는 -1는 GumpID 필터를 비활성화합니다. 16진수 문자열이 허용됩니다. 여기에는 이름 AddObject이 허용되지 않습니다.
- `timeout` — 선택적인 네 번째 인수, int 일치하는 ID 쌍을 기다리는 데 걸리는 시간(밀리초)입니다. 기본적으로 0는 즉각적인 시도 1회입니다. 부정은 0로 제한됩니다. 간격 20ms를 다시 확인하세요.

## 반환값

int — 1, 라이브 서버 Gump가 발견되고 응답이 호출되는 경우; 0 시간 초과가 만료되기 전에 창을 찾지 못한 경우. 선택한 ID를 반환하지 않으며 서버가 결과를 확인할 때까지 기다리지 않습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 한 인수는 이 스크립트에서 이전에 선택한 검프를 선택합니다. 닫혀 있거나 선택되지 않은 경우 - 현재 목록의 마지막 요소입니다. 두 개의 인수가 엄격한 인덱스를 지정합니다. 3/4 - 필터가 있는 ID 쌍.
- 응답 선택 및 호출은 하나의 게임 스레드 요청에서 발생합니다. 절차를 중지하면 대기가 취소됩니다. 직접적인 서버 응답과 페이지 변경을 혼동하지 마십시오. SwitchPage 버튼에는 NumGumpButton이 필요합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 선택한 창에 답장 - 직접 스크립트

**매개변수와 실행 흐름:**

- SelectGump 유형/serial 0x12345678을 선택하거나 부재를 신고합니다. 100 - 버튼ID.
- 더 이상 선택된 창이 없으면 단일 인수 형식은 사용 가능한 마지막 창을 사용합니다. 엄격한 신원 확인을 위해 ID 두 개가 포함된 양식을 사용하세요.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

### 2. 첫 번째 목록 항목에 응답 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 — 인덱스, 100 — 버튼ID. 이것은 serial=0도 아니고 GumpID=100도 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 스냅샷에서 창에 구체적으로 응답 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. 인덱스를 변경해도 응답이 다른 유형/소유자로 리디렉션되지 않습니다.
- Serial/GumpID 값 ​​0/-1은 제한되지 않은 필터입니다. 동일한 쌍은 다시 열린 인스턴스를 구별하지 않습니다.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. 특정 유형을 기대합니다 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 필터 serial를 비활성화합니다. 0x87654321 — 최상위 비트가 있는 정확한 ID; 100 — 버튼; 2000 — 최대 대기 시간(ms) 무조건적인 와일드카드로 사용되지 않습니다.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```
