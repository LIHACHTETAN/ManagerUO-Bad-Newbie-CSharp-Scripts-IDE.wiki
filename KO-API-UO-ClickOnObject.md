[Українська](API-UO-ClickOnObject) · [Русский](RU-API-UO-ClickOnObject) · [English](EN-API-UO-ClickOnObject) · [Deutsch](DE-API-UO-ClickOnObject) · [Français](FR-API-UO-ClickOnObject) · [Italiano](IT-API-UO-ClickOnObject) · [Español](ES-API-UO-ClickOnObject) · [繁體中文](ZH-TW-API-UO-ClickOnObject) · [日本語](JA-API-UO-ClickOnObject) · [한국어](KO-API-UO-ClickOnObject)

# UO.ClickOnObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.ClickOnObject(object? arg0);
```

GameActions.SingleClick를 통해 개체에 대한 단일 클릭을 보냅니다.

## 매개변수

- `ObjID` — self/backpack/lasttarget/저장된 객체의 객체 일련번호 또는 지원되는 이름입니다. 숫자 문자열과 0x 문자열은 런타임에 의해 해결됩니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- Click는 ObjectChecked를 통해 링크를 해결합니다. ClickOnObject는 먼저 serial에 Arg를 사용하고 Click(int)를 호출합니다. 이는 DoubleClick 또는 아이템 사용이 아닌 아이템의 서명/정보에 대한 요청입니다. 서버 응답은 비동기적으로 제공됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 캐릭터 클릭 - 직접 스크립트

**매개변수와 실행 흐름:**

- 한 번의 클릭은 self로 전송됩니다.

```csharp
UO.ClickOnObject("self");
```

### 2. 마지막 대상 클릭 - 스크립트 기능

**매개변수와 실행 흐름:**

- 전송하기 전에 대상의 로컬 존재 여부를 확인합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 그들은 배낭을 클릭할 것입니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 배낭을 한 번 클릭하면 두 번 클릭하는 것처럼 열리지 않습니다.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
