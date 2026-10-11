[Українська](API-UO-GetClilocByID) · [Русский](RU-API-UO-GetClilocByID) · [English](EN-API-UO-GetClilocByID) · [Deutsch](DE-API-UO-GetClilocByID) · [Français](FR-API-UO-GetClilocByID) · [Italiano](IT-API-UO-GetClilocByID) · [Español](ES-API-UO-GetClilocByID) · [繁體中文](ZH-TW-API-UO-GetClilocByID) · [日本語](JA-API-UO-GetClilocByID) · [한국어](KO-API-UO-GetClilocByID)

# UO.GetClilocByID

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetClilocByID(object? arg0, object? arg1);
```

게임 파일의 cliloc 템플릿을 변환하고 전달된 매개변수를 대체합니다.

## 매개변수

- `ClilocID` - 필수 int - 현지화된 메시지의 ID. 객체의 serial나 graphic가 아닙니다. 예를 들어 결과 GetTooltipRec의 행[0]에 있는 숫자입니다.
- `Params` — ~1_...~, ~2_...~ 순서로 대체 배열<string>이 ​​필수입니다. 하나의 스칼라 값이 허용됩니다. 이는 하나의 문자열로 구성된 배열이 됩니다. 매개변수가 없는 템플릿의 경우 빈 문자열을 전달할 수 있습니다. #number 요소는 다른 cliloc을 참조합니다. 요소는 문자열로 변환됩니다. 문자열을 명시적으로 전달하는 것이 좋습니다.

## 반환값

string — Params의 대체 항목으로 번역된 템플릿입니다. cliloc 로더가 없으면 빈 문자열이 반환됩니다. ID을 알 수 없는 경우 로드된 ClilocLoader는 진단 텍스트 MegaCliloc를 반환합니다. 이 숫자와 대체 매개변수가 누락되었습니다. cliloc ID 또는 성공 기호를 반환하지 않습니다.

## 동작

- 개체 속성의 경우 먼저 GetTooltipRec(ObjID): 메시지 번호와 개체가 다릅니다 ID. 모든 속성의 미리 만들어진 텍스트를 보려면 GetTooltip(ObjID)를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 와일드카드가 없는 템플릿 - 직접 스크립트

**매개변수와 실행 흐름:**

- ClilocID=1042971 — 예시 번호; 필요한 것으로 교체하십시오. Params는 단일 빈 값으로 전달된 빈 문자열입니다.
- 와일드카드 표시가 없는 패턴의 경우 빈 매개변수는 텍스트를 변경하지 않습니다. 템플릿에 데이터가 필요한 경우 다음 예와 같이 배열을 전달합니다.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

### 2. 두 개의 값 전달 - 스크립트 함수

**매개변수와 실행 흐름:**

- ClilocID=1042971는 템플릿의 예입니다. args[0] 및 args[1]는 첫 번째 및 두 번째 매개변수의 위치를 ​​차지합니다.
- 인덱스 변수 선언[1]은 0부터 1까지 두 가지 요소를 생성합니다. 적절한 매개변수가 필요한 ID 템플릿을 사용하세요.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

### 3. 첫 번째 부동산 번역 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 인수는 clilocID 속성입니다. 두 번째는 이미 만들어진 Params 배열입니다.
- 하나 이상의 레코드가 있는지 확인됩니다. 모든 매개변수는 서버로부터 수신되며 ID와 함께 전송됩니다.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
