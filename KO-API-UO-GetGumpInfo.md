[Українська](API-UO-GetGumpInfo) · [Русский](RU-API-UO-GetGumpInfo) · [English](EN-API-UO-GetGumpInfo) · [Deutsch](DE-API-UO-GetGumpInfo) · [Français](FR-API-UO-GetGumpInfo) · [Italiano](IT-API-UO-GetGumpInfo) · [Español](ES-API-UO-GetGumpInfo) · [繁體中文](ZH-TW-API-UO-GetGumpInfo) · [日本語](JA-API-UO-GetGumpInfo) · [한국어](KO-API-UO-GetGumpInfo)

# UO.GetGumpInfo

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

단일 서버 Gump의 식별자 및 요소에 대한 일관된 스냅샷을 반환합니다.

## 매개변수

- `GumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

## 반환값

배열 - 정확히 5개의 요소: [0] int serial; [1] int GumpID; [2] 비어 있지 않은 텍스트 배열<string>; [3] 일반 버튼의 배열<string> 설명; [4] 중첩된 요소를 포함하여 모든 살아있는 요소에 대한 배열<string> 설명입니다. 이 스크립트에 의해 유효하지 않거나 닫히거나 무시된 검프는 빈 배열 []을 생성합니다. 최상위 비트가 있는 ID는 음수 int로 표시됩니다. 빈 텍스트 배열 자체가 창이 없다는 의미는 아닙니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 전체 스냅샷은 하나의 게임 스레드 요청으로 복사됩니다. 반환 후 창을 변경/닫아도 저장된 배열은 변경되지 않습니다.
- 컨트롤 설명은 유형, 페이지, ID, X/Y, 크기를 나타냅니다. 버튼에는 ButtonID, 작업, toPage 및 graphic가 추가로 포함됩니다. 스위치 - ID, 선택됨, 비활성/활성. 텍스트에는 공백과 =가 포함될 수 있습니다. 문자열은 무조건 공백으로 구문 분석할 수 없습니다.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial 현재 스크립트에서 이 읽기 결과만 숨깁니다. ClearGumpsIgnore는 이러한 필터를 제거합니다. GetGumpsCount는 감소하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. ID 둘 다 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- GumpIndex=0 — 첫 번째 서버 검프. 길이 검사는 누락된 창 필드에 대한 액세스를 보호합니다.
- info[0] — serial, info[1] — GumpID; 둘 다 동일한 녹음에 속합니다.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 실제 ButtonID 나열 - 스크립트 기능

**매개변수와 실행 흐름:**

- info[3] — 버튼 설명 배열; 해당 줄의 ButtonID 필드는 응답에 대해 ID를 지정합니다. i는 ButtonID가 아닌 행 인덱스일 뿐입니다.
- 라디오 버튼은 라디오 버튼이며 일반 버튼 목록이 아닌 정보[4]에 나타납니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 닫을 때까지 텍스트 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- info[2] - 텍스트 사본. 닫는 것은 금지되지 않은 창 NoClose에만 허용됩니다.
- 닫아도 저장된 텍스트는 지워지지 않습니다. 기존 창에는 빈 텍스트 배열도 허용됩니다.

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
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
