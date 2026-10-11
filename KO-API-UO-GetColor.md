[Українська](API-UO-GetColor) · [Русский](RU-API-UO-GetColor) · [English](EN-API-UO-GetColor) · [Deutsch](DE-API-UO-GetColor) · [Français](FR-API-UO-GetColor) · [Italiano](IT-API-UO-GetColor) · [Español](ES-API-UO-GetColor) · [繁體中文](ZH-TW-API-UO-GetColor) · [日本語](JA-API-UO-GetColor) · [한국어](KO-API-UO-GetColor)

# UO.GetColor

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetColor();
string UO.GetColor(object? arg0);
```

hue 개체를 읽고 16진수 문자열로 형식을 지정합니다.

## 매개변수

- `id`는 graphic/type가 아니라 객체의 Serial/ID입니다. 숫자, 16진수 문자열, 표준 이름 self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse 또는 이름 AddObject. 별칭을 설정해야 합니다. 존재 여부는 Exists로 확인합니다. 인수가 없는 등록 양식은 self을 사용합니다.

## 반환값

string 형식 "0x0481" - 코드 hue/color, 0x 뒤의 4자리 16진수. 누락된 객체의 경우 "0x0000"가 반환됩니다. 도색되지 않은 항목에도 동일한 코드가 발생합니다. 색상이 graphic/type 또는 고유한 serial가 아닙니다.

## 동작

- 클라이언트에 이미 알려진 최신 데이터를 읽습니다. 업데이트 요청이 서버로 전송되지 않습니다.
- 알 수 없는 개체와 아직 검색되지 않은 속성은 null/빈 값을 가질 수 있습니다. Exists와 특정 동작의 조건을 확인하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 마지막 항목의 색상 알아보기 - 직접 스크립트

**매개변수와 실행 흐름:**

- id=lastobject - 마지막으로 사용된 개체입니다.
- 결과는 이미 16진수 문자열이므로 Int2Hex가 필요하지 않습니다.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

### 2. 같은 색의 물체 찾기 - 스크립트 기능

**매개변수와 실행 흐름:**

- type과 hue는 샘플의 서로 다른 특성입니다. FindType는 두 가지 16진수 표현을 모두 허용합니다.
- 일치 - serial 또는 빈 문자열을 찾았습니다. 색상은 type을 대체하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 비교를 위해 hue를 정수로 변환 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetColor는 self을 읽습니다. Hex2Int는 16진수 텍스트를 int로 변환합니다.
- null hue 자체만으로는 캐릭터가 세계에 존재하는지 여부를 알 수 없습니다.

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
