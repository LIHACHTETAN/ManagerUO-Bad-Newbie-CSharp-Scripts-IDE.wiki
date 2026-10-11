[Українська](API-UO-GetType) · [Русский](RU-API-UO-GetType) · [English](EN-API-UO-GetType) · [Deutsch](DE-API-UO-GetType) · [Français](FR-API-UO-GetType) · [Italiano](IT-API-UO-GetType) · [Español](ES-API-UO-GetType) · [繁體中文](ZH-TW-API-UO-GetType) · [日本語](JA-API-UO-GetType) · [한국어](KO-API-UO-GetType)

# UO.GetType

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetType(object? arg0);
```

항목의 숫자 graphic 또는 문자의 body를 읽습니다.

## 매개변수

## 반환값

int - 아이템의 graphic/type 또는 캐릭터의 body(예: 골드의 경우 0x0EED (3821)). 객체를 찾을 수 없으면 0 값이 반환됩니다. GetType는 serial 또는 "0x..." 텍스트를 반환하지 않습니다. 문자열 형식은 GetGraphic로 제공됩니다.

## 동작

- 이 명령은 클라이언트의 로컬 데이터를 읽습니다. 대상을 보내지 않으며 서버의 개체를 변경하지 않습니다.
- 숫자 0는 유효한 데이터 값일 수 있습니다. 해당 속성 값뿐만 아니라 Exists(serial)를 통해 객체가 없는지 확인합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 숫자 type를 상수와 비교 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjID="lastobject" - 특정 개체의 별칭입니다.
- 0x0EED는 graphic의 수입니다. 비교에서는 serial과 같은 개체를 찾지 않습니다.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. type 나만의 백팩 받기 - 스크립트 기능

**매개변수와 실행 흐름:**

- ObjID="backpack" - 현재 배낭.
- Convert.ToString는 출력을 위해 반환된 숫자의 형식을 지정합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

### 3. 읽기 전에 객체 존재를 확인하세요 type - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 문자열 FindType은 Exists 이전에 확인됩니다.
- Exists는 부울 1/0를 반환합니다. GetType는 숫자 graphic를 반환합니다.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
