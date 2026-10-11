[Українська](API-UO-NumGumpRadiobutton) · [Русский](RU-API-UO-NumGumpRadiobutton) · [English](EN-API-UO-NumGumpRadiobutton) · [Deutsch](DE-API-UO-NumGumpRadiobutton) · [Français](FR-API-UO-NumGumpRadiobutton) · [Italiano](IT-API-UO-NumGumpRadiobutton) · [Español](ES-API-UO-NumGumpRadiobutton) · [繁體中文](ZH-TW-API-UO-NumGumpRadiobutton) · [日本語](JA-API-UO-NumGumpRadiobutton) · [한국어](KO-API-UO-NumGumpRadiobutton)

# UO.NumGumpRadiobutton

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

인덱스별로 서버 검프의 라디오 버튼 상태를 설정합니다.

## 매개변수

- `GumpIndex` — 필수 int — 0부터 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 행동하기 전에 GetGumpID/GetGumpSerial를 확인하세요.
- `RadiobuttonID` - int - 검프 설명의 정확한 ID 요소입니다. 이는 요소의 일련번호가 아닙니다. 누락된 ID는 색인으로 대체되지 않습니다.
- `Value` — int — 1 활성화/선택, 0 비활성화. 0이 아닌 숫자 값, true 및 selected도 인식됩니다. 0 및 1를 권장합니다.

## 반환값

int (bool) — 1, 필요한 요소가 발견되고 최종 값이 지정된 요소와 일치하는 경우; 0 색인이 유효하지 않은 경우 ID/요소 유형이 누락되었거나 필드가 정확한 값을 사용하지 않은 경우입니다. 이미 설정된 값을 재설정해도 성공합니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 로컬 상태를 변경합니다. 필드와 선택된 라디오 버튼이 전송되고 버튼 응답이 이어집니다.
- 라디오 버튼을 선택하면 동일한 그룹의 인접한 라디오 버튼이 선택 취소됩니다. 일반 확인란은 독립적입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 값 설정 및 결과 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0 — 창 인덱스; 33 — 정확한 RadiobuttonID; 1 - 새로운 값. 검프에서 33를 ID로 바꾸세요.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 값 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0 필드를 지우거나 선택을 취소합니다. 필드의 새 값이 아닌 변경 성공이 반환됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

### 3. 답장 전 채우기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 100 - 서버 ButtonID 확인 예시; 창문의 ID를 교체해야 합니다. 0 ~ SendGumpSelect(0,100)는 창 인덱스입니다.
- 대답은 검프를 닫고 인덱스를 변경할 수 있습니다. 전송됨은 로컬 전송을 의미하며, 서버에서 확인되지 않은 작업의 결과입니다.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
