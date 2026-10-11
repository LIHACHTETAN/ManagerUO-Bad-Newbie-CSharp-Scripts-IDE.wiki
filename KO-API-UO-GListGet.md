[Українська](API-UO-GListGet) · [Русский](RU-API-UO-GListGet) · [English](EN-API-UO-GListGet) · [Deutsch](DE-API-UO-GListGet) · [Français](FR-API-UO-GListGet) · [Italiano](IT-API-UO-GListGet) · [Español](ES-API-UO-GListGet) · [繁體中文](ZH-TW-API-UO-GListGet) · [日本語](JA-API-UO-GListGet) · [한국어](KO-API-UO-GListGet)

# UO.GListGet

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GListGet(object? arg0);
```

규칙 또는 카운터 이름별로 임시 목록에서 값을 읽습니다.

## 매개변수

- `nameValue` — object? 문자열로 변환됩니다. 이름은 대소문자를 구분하지 않고 비교됩니다. "bandage"와 "BANDAGE"가 하나의 키입니다. 비어 있지 않은 문자열 이름을 사용하는 것이 좋습니다. 빈 이름도 허용됩니다.

## 반환값

object? — 동일한 유형의 저장된 값입니다. 열쇠가 없으면 int 0. 보존된 0는 없는 GListGet와 구별할 수 없습니다. 이름을 확인하세요.

## 동작

- 목록은 런타임 인스턴스에 속합니다. 다른 스크립트 실행에는 자체 목록이 있습니다. GList는 공유된 프로필 간 저장소가 아닙니다. 이러한 명령은 파일을 쓰지 않으며 저장된 프로필 상태로 들어가지 않습니다. 새 런타임은 빈 목록을 가져옵니다. 또한 var/변수 선언도 아니고 UO.SetGlobal도 아닙니다.
- 새 이름이 끝에 추가됩니다. 대소문자를 구분하지 않는 이름을 반복하면 원래 위치에서 이름의 의미와 철자가 대체됩니다. 읽어도 아무것도 삭제되지 않습니다. 안정적인 색인이 필요한 경우 검색 도중에 레코드를 삭제하거나 추가할 수 없습니다.
- 작업은 로컬에서 수행됩니다. 패킷이 없고 개체 검색이 없으며 대기 시간이 없습니다. Set/이름을 순차적으로 검색합니다. 더 큰 세트의 경우 사전을 사용하십시오. 이 계열에서 하나의 키를 삭제하기 위한 별도의 명령은 없습니다. 지우기는 모든 항목을 지웁니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. GListGet - 1 - 직접 스크립트

**매개변수와 실행 흐름:**

- BANDAGE는 붕대 열쇠를 찾습니다. 0x0E21 - graphic 붕대, 그의 고유한 serial가 아님.

```csharp
UO.GListClear();
UO.GListSet("bandage", 0x0E21);
UO.GListSet("gold", 0x0EED);
var graphic = UO.GListGet("BANDAGE");
if (Truth(graphic == 0x0E21))
{
    UO.Print("Bandage rule selected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. GListGet — 2 — 스크립트 기능

**매개변수와 실행 흐름:**

- 완전한 함수 HasEntry는 이름을 통해 반복됩니다. 따라서 처리된 0는 누락된 것과 다릅니다. 자체 키의 경우 여기에서 ASCII 이름이 사용됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GListClear();
    UO.GListSet("processed", 0);
    if (Truth(HasEntry("processed")))
    {
        var count = UO.GListGet("processed");
        UO.Print("Recorded count: " + Convert.ToString(count));
    }

    if (!(Truth(HasEntry("missing"))))
    {
        UO.Print("No entry named missing");
    }

    return null;
}

dynamic HasEntry(dynamic name)
{
    var i = 0;
    while (Truth(i < UO.GListSize()))
    {
        if (Truth(Convert.ToString(UO.GListPosName(i)) == Convert.ToString(name)))
        {
            return true;
        }

        i = i + 1;
    }

    return false;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GListGet - 3 - 시나리오 수업

**매개변수와 실행 흐름:**

- 지연 — 밀리초 수; UO.Wait는 50–5000 범위의 값에 대해서만 호출됩니다. 이 예에서는 350ms 동안 기다립니다.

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
        UO.GListClear();
        UO.GListSet("delay", 350);
        var delayMs = UO.GListGet("delay");
        if (Truth(delayMs >= 50) && Truth(delayMs <= 5000))
        {
            await Delay(delayMs);
        }
        else
        {
            UO.Print("Delay outside the accepted range");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
