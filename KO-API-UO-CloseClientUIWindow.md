[Українська](API-UO-CloseClientUIWindow) · [Русский](RU-API-UO-CloseClientUIWindow) · [English](EN-API-UO-CloseClientUIWindow) · [Deutsch](DE-API-UO-CloseClientUIWindow) · [Français](FR-API-UO-CloseClientUIWindow) · [Italiano](IT-API-UO-CloseClientUIWindow) · [Español](ES-API-UO-CloseClientUIWindow) · [繁體中文](ZH-TW-API-UO-CloseClientUIWindow) · [日本語](JA-API-UO-CloseClientUIWindow) · [한국어](KO-API-UO-CloseClientUIWindow)

# UO.CloseClientUIWindow

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

특정 개체에 대해 지정된 유형의 로컬 클라이언트 창을 닫습니다. 예를 들어, 캐릭터의 종이 인형, 상태, 배낭 창 등을 제거할 수 있습니다. 이 명령은 게임 클라이언트를 닫지 않으며 서버 검프 버튼에 응답하지 않습니다.

## 매개변수

- `UIWindowType` — 필수 숫자 창 코드: 0 — 종이인형(장비), 1 — 캐릭터 상태, 2 — 프로필, 3 — 컨테이너. 이것은 graphic/type 본문도 아니고 ID 서버 검프도 아닌 4개의 코드로 구성된 별도의 목록입니다. 다른 번호는 창을 찾을 수 없습니다.
- `ID` — 창이 속한 개체의 일련 번호: 유형의 경우 self/serial 문자 0..2, 3 유형의 경우 backpack/serial 컨테이너. 숫자, 16진수 문자열 또는 확인 가능한 개체 별칭을 허용합니다. 이는 목록 InfoGumps에 있는 창 번호가 아닙니다. 알 수 없는 개체 별칭은 0로 변환됩니다.

## 반환값

void - 값이 없습니다. 호출은 var result = 및 if UO.CloseClientUIWindow(...) 없이 별도의 줄에 작성됩니다. 적합한 열린 창이 없으면 아무 일도 일어나지 않습니다. 명령은 true/false를 반환하지 않습니다.

## 동작

- 두 매개변수가 모두 필요합니다. 창 클래스와 LocalSerial가 모두 비교됩니다. (3, self)로 콜하는 것은 배낭을 의미하지 않습니다. 배낭에는 backpack가 필요합니다.
- 우회는 이 유형/serial의 열려 있지만 아직 파괴되지 않은 창에 영향을 미칩니다. 일치하는 모든 창은 게임 스레드에서 닫힙니다. 나머지 창은 열려 있습니다.
- 인터페이스가 닫히고 항목이 컨테이너에서 제거되지 않으며 캐릭터가 세계에서 사라지지 않습니다. 반복하는 것이 안전합니다. 창이 이미 닫혀 있으면 일치하는 항목이 없습니다.
- 서버 측 대화 상자의 경우 [UO.CloseSimpleGump](KO-API-UO-CloseSimpleGump) 및 [UO.NumGumpButton](KO-API-UO-NumGumpButton)을 연구하세요. 이 명령의 코드 0..3는 여기에 적용되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 종이 인형 제거 - 직접 스크립트

**매개변수와 실행 흐름:**

- 캐릭터의 장비 창만 닫힙니다. 그의 상태, 프로필 및 배낭은 별도의 창으로 유지됩니다.

```csharp
UO.CloseClientUIWindow(0, "self");
```

### 2. 작업 후 백팩 창 닫기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 배낭이 열리지 않은 경우 해당 작업은 아무 것도 변경하지 않습니다. 이 명령은 항목을 이동하지 않으며 결과를 반환하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 선택한 캐릭터의 상태 및 프로필 제거 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 1 - 상태, 2 - 프로필. id는 선택된 mobile의 serial입니다. ASC(text,0) 여기서는 문자열 serial를 여분의 0이 있는 숫자로 구문 분석합니다. 사용자 프로시저에서는 창의 존재 여부를 약속하지 않습니다. 두 통화 모두 단위가 있습니다.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
