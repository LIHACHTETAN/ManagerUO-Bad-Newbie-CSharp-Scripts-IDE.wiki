[Українська](API-UO-GetTooltip) · [Русский](RU-API-UO-GetTooltip) · [English](EN-API-UO-GetTooltip) · [Deutsch](DE-API-UO-GetTooltip) · [Français](FR-API-UO-GetTooltip) · [Italiano](IT-API-UO-GetTooltip) · [Español](ES-API-UO-GetTooltip) · [繁體中文](ZH-TW-API-UO-GetTooltip) · [日本語](JA-API-UO-GetTooltip) · [한국어](KO-API-UO-GetTooltip)

# UO.GetTooltip

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetTooltip(object? arg0);
```

OPL에서 완성된 개체 속성 텍스트를 읽습니다. GetTooltip 및 GetCliloc는 동의어입니다.

## 매개변수

- `ObjID` — 필수 serial/ID 객체. type도 아니고 cliloc도 아닙니다. int, 10진수/16진수 문자열, self, backpack, lasttarget, finditem 또는 이름 AddObject를 허용합니다. 0는 개체가 없음을 의미합니다.

## 반환값

string — 속성의 이름과 텍스트를 줄 바꿈으로 구분하거나 비어 있지 않은 부분만 구분합니다. ObjID=0이거나 속성이 수신되지 않은 경우 빈 문자열입니다. 이것은 이미 만들어진 텍스트입니다. 숫자 ID cliloc 및 매개변수는 GetTooltipRec에 의해 반환됩니다.

## 동작

- 항목이 OPL에 이미 존재하는 경우 해당 텍스트가 즉시 반환됩니다. 항목이 없으면 속성 요청이 전송되고 10ms마다 확인하여 최대 200ms까지 응답이 예상됩니다. 일시 중지가 응답을 보장하지는 않습니다.
- 접근 가능한 객체와 서버의 속성 지원이 필요합니다. 빈 결과는 객체가 없다는 증거가 아닙니다. Exists만 사용하세요.
- 텍스트에는 서버 마크업이 포함될 수 있습니다. 숫자 속성을 줄 위치로 구문 분석하지 마세요. 이를 위해 GetTooltipRec를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 배낭에 있는 아이템의 속성 - 직접 스크립트

**매개변수와 실행 흐름:**

- FindType: 골드 0x0EED, 모든 hue=-1, 직접 콘텐츠 backpack. ObjID=항목 - serial을 찾았습니다.
- getter 결과는 금의 양이 아니라 텍스트입니다. 수량은 FindCount(항목)을 사용하세요.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 응답 없음 처리 - 스크립트 기능

**매개변수와 실행 흐름:**

- ObjID=lasttarget는 원하는 개체를 가리켜야 합니다.
- 빈 문자열은 별도로 처리됩니다. 무한 루프에서 요청을 자동으로 반복할 필요가 없습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var text = UO.GetTooltip("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 다음 작업까지 텍스트 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- id와 save는 별도의 변수입니다. 즉, 개체의 고유한 ID와 해당 텍스트의 스냅샷입니다.
- 나중에 서버의 속성이 변경되더라도 저장된 내용은 자동으로 변경되지 않습니다.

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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```
