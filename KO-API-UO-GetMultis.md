[Українська](API-UO-GetMultis) · [Русский](RU-API-UO-GetMultis) · [English](EN-API-UO-GetMultis) · [Deutsch](DE-API-UO-GetMultis) · [Français](FR-API-UO-GetMultis) · [Italiano](IT-API-UO-GetMultis) · [Español](ES-API-UO-GetMultis) · [繁體中文](ZH-TW-API-UO-GetMultis) · [日本語](JA-API-UO-GetMultis) · [한국어](KO-API-UO-GetMultis)

# UO.GetMultis

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetMultis();
```

클라이언트가 홈/멀티로 인식한 로드된 개체 목록입니다.

## 매개변수

매개변수가 없습니다.

## 반환값

배열<int>은 IsHouse가 1를 반환하는 월드 아이템의 serial입니다. 그러한 객체가 없으면 빈 배열입니다. 이것은 ID 주택이며 그래픽 구성 요소 목록도 아니고 좌표 목록도 아니며 서버의 모든 주택 목록도 아닙니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 로드된 월드 아이템에서 데이터를 읽습니다. 한 집의 구성 요소에는 GetMultiAllParts(serial)를 사용하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 로드된 하우스/멀티 아이템이 선택됩니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 로드된 하우스/멀티 아이템이 선택됩니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMultis();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 읽기 전에 첫 번째 기록을 확인하세요 - 스크립트 수업

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 로드된 하우스/멀티 아이템이 선택됩니다.
- 두 가지 다른 사항, 즉 스냅샷의 기록과 현재 개체의 존재 여부를 확인합니다. 명시적인 정렬이 없는 순서는 친밀함을 의미하지 않습니다.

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
        var items = UO.GetMultis();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
