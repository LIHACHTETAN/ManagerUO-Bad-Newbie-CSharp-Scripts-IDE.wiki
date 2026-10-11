[Українська](API-UO-GetGraphic) · [Русский](RU-API-UO-GetGraphic) · [English](EN-API-UO-GetGraphic) · [Deutsch](DE-API-UO-GetGraphic) · [Français](FR-API-UO-GetGraphic) · [Italiano](IT-API-UO-GetGraphic) · [Español](ES-API-UO-GetGraphic) · [繁體中文](ZH-TW-API-UO-GetGraphic) · [日本語](JA-API-UO-GetGraphic) · [한국어](KO-API-UO-GetGraphic)

# UO.GetGraphic

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? arg0);
```

항목의 graphic 또는 문자의 body을 읽고 16진수 텍스트로 반환합니다.

## 매개변수

- `id` — 특정 개체의 일련 번호 또는 확인 가능한 별칭(예: "self", "backpack", "lasttarget" 또는 AddObject에서 저장한 이름)입니다. 그래픽/type는 여기로 전송되지 않습니다. 인수 없는 형식에서는 self를 사용합니다.

## 반환값

string "0x0EED" 형식 - 그래픽 type/body 개체. 이는 고유한 ID/serial가 아닙니다. 알 수 없는 객체의 경우 브리지는 "0x0000" 형식의 graphic 0를 반환합니다. 이 명령은 true/false를 반환하지 않습니다.

## 동작

- 이 명령은 클라이언트의 로컬 데이터를 읽습니다. 대상을 보내지 않으며 서버의 개체를 변경하지 않습니다.
- 숫자 0는 유효한 데이터 값일 수 있습니다. 해당 속성 값뿐만 아니라 Exists(serial)를 통해 객체가 없는지 확인합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 찾은 항목의 type 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- FindType는 type 골드를 받고 serial를 반환합니다.
- GetGraphic(serial)는 "0x0EED" 텍스트를 반환합니다. 변수 항목과 graphic는 다른 의미를 갖습니다.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 캐릭터의 body 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 인수 없는 형식에서는 self를 사용합니다.
- body는 serial이 아닌 캐릭터의 외모에 대한 코드입니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

### 3. 읽기 graphic를 새 검색에 전달 - 스크립트 클래스

**매개변수와 실행 흐름:**

- lastobject—샘플; graphic는 FindType가 type로 허용하는 16진수 문자열입니다.
- -1는 모든 색상을 허용하고, backpack는 검색 영역을 지정합니다. sameType는 다시 serial입니다.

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
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
