[Українська](API-UO-IsContainer) · [Русский](RU-API-UO-IsContainer) · [English](EN-API-UO-IsContainer) · [Deutsch](DE-API-UO-IsContainer) · [Français](FR-API-UO-IsContainer) · [Italiano](IT-API-UO-IsContainer) · [Español](ES-API-UO-IsContainer) · [繁體中文](ZH-TW-API-UO-IsContainer) · [日本語](JA-API-UO-IsContainer) · [한국어](KO-API-UO-IsContainer)

# UO.IsContainer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.IsContainer(object? arg0);
```

로드된 항목의 그래픽 유형 타일데이터에서 컨테이너 플래그를 확인합니다.

## 매개변수

- `ObjID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다.

## 반환값

int 1 - 알려진 항목의 graphic 데이터에 컨테이너 속성이 있습니다. int 0 - 해당 기호가 없으며 개체는 mobile이며 알 수 없거나 삭제되었습니다. 이는 용기에 담긴 물건의 개수도 아니고, 열린 검프의 표시도 아니며, 내용물에 대한 접근 확인도 아닙니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 마지막으로 사용한 항목 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- 항목은 개체 type가 아니라 개체 lastobject의 serial입니다.
- 이 명령은 컨테이너 속성만 읽고 열지는 않습니다.

```csharp
var item = UO.GetSerial("lastobject");
if (Truth(UO.IsContainer(item)))
{
    UO.Print("Known container: " + item);
}
else
{
    UO.Print("Not a known container");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 검색 전 컨테이너 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- 가방은 사전에 선택해야 하며, 내용물을 고객에게 알려야 합니다.
- FindType는 type 골드, hue 및 serial 컨테이너를 받습니다. 빈 결과는 서버 컨테이너가 비어 있음을 증명하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bag = UO.GetSerial("lasttarget");
    if (Truth(UO.IsContainer(bag)))
    {
        var found = UO.FindType(0x0EED, -1, bag);
        UO.Print("Known gold item: " + found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 유무 및 분류 별도 확인 - 시나리오 등급

**매개변수와 실행 흐름:**

- Exists과 IsContainer는 동일한 serial에 대한 다른 질문에 답합니다.
- 타일 ​​데이터가 적합하지 않거나 아직 사용할 수 없는 경우 분류가 예상과 다를 수 있습니다. 가슴 권리를 확인하는 데 사용하지 마십시오.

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
        var bag = UO.GetSerial("backpack");
        var exists = UO.Exists(bag);
        var container = UO.IsContainer(bag);
        UO.Print("Loaded: " + Convert.ToString(exists));
        UO.Print("Container flag: " + Convert.ToString(container));
        return null;
    }
}
```
