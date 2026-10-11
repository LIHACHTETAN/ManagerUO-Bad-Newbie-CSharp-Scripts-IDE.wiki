[Українська](API-UO-GetPlayerStatusText) · [Русский](RU-API-UO-GetPlayerStatusText) · [English](EN-API-UO-GetPlayerStatusText) · [Deutsch](DE-API-UO-GetPlayerStatusText) · [Français](FR-API-UO-GetPlayerStatusText) · [Italiano](IT-API-UO-GetPlayerStatusText) · [Español](ES-API-UO-GetPlayerStatusText) · [繁體中文](ZH-TW-API-UO-GetPlayerStatusText) · [日本語](JA-API-UO-GetPlayerStatusText) · [한국어](KO-API-UO-GetPlayerStatusText)

# UO.GetPlayerStatusText

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetPlayerStatusText(object? arg0);
```

개체의 이름과 상태에 대한 짧은 텍스트를 생성합니다.

## 매개변수

- `ObjID` — 특정 객체의 일련번호/ID: int, 10진수/16진수 문자열 또는 별칭 설정 self, backpack, lasttarget, lastobject 또는 이름 AddObject. 이것은 graphic/type가 아닙니다.

## 반환값

string "이름 HP/MaxHP" 형식입니다. 예를 들어 "Raven 75/100"입니다. 알 수 없는 개체의 경우 일반적으로 선행 공백이 있는 "0/0"입니다. 이는 구조가 아닌 텍스트, bool 또는 공개 상태 검프입니다.

## 동작

- GetName/GetHP/GetMaxHP는 업데이트를 요청하지 않고 읽습니다. ID 또는 HP를 얻기 위해 공백으로 텍스트를 구문 분석하지 마세요. 이름에 공백이 포함될 수 있으므로 숫자에는 별도의 getter 명령을 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 건강을 보여주세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjID=self - 현재 캐릭터.
- Print에는 저널의 완성된 텍스트가 표시됩니다.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

### 2. 표시하기 전에 대상 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- 마지막 대상의 ObjID=serial입니다.
- Exists는 0/0와 같은 알 수 없는 객체의 출력을 방지합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 두 개의 스냅샷 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 500 - 판독 사이의 밀리초.
- 이름/HP의 텍스트를 비교하는 것이지 캐릭터의 모든 특성을 비교하는 것은 아닙니다.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
