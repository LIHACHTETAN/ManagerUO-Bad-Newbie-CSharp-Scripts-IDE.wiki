[Українська](API-UO-GetIgnoreList) · [Русский](RU-API-UO-GetIgnoreList) · [English](EN-API-UO-GetIgnoreList) · [Deutsch](DE-API-UO-GetIgnoreList) · [Français](FR-API-UO-GetIgnoreList) · [Italiano](IT-API-UO-GetIgnoreList) · [Español](ES-API-UO-GetIgnoreList) · [繁體中文](ZH-TW-API-UO-GetIgnoreList) · [日本語](JA-API-UO-GetIgnoreList) · [한국어](KO-API-UO-GetIgnoreList)

# UO.GetIgnoreList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetIgnoreList();
```

Ignore를 통해 serial 필터에 추가된 특정 ID을 보여줍니다. 이미 처리되어 재검색에서 제외된 항목을 확인하는데 도움이 됩니다. AddIgnoreList의 명명된 규칙 type/hue은 이 배열에 포함되지 않습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

배열<int> - Ignore 목록의 serial(숫자 ID의 오름차순). 목록이 비어 있으면 배열이 비어 있습니다. ID은 세상에 더 이상 존재하지 않을 수도 있습니다. 이는 표시되는 항목 목록이 아닌 검색 규칙입니다.

## 동작

- 클라이언트가 이미 다운로드한 데이터를 읽습니다. 이 명령은 전체 서버에서 컨테이너를 열거나 항목을 이동하거나 개체를 다운로드하지 않습니다.
- 배열 - 0부터 시작하는 인덱스가 있는 배열입니다. var에 저장하고, ArrayLength를 확인한 후 접속하세요. 스냅샷을 찍은 후 요소가 세계에서 사라질 수 있습니다. 조치를 취하기 전에 Exists(serial)를 확인하세요.
- 클라이언트에서 세트는 프로필 스크립트의 일반 상태에 속합니다. 배열은 복사본입니다. IgnoreOff(serial)는 하나의 예외를 지우고, IgnoreReset는 모든 serial를 지웁니다. 선택한 규칙 type/hue은 비활성화되지 않습니다. SelectIgnoreList, DeleteIgnoreList 또는 ClearIgnoreList가 필요합니다. 인수가 없는 GetContent/GetEquipment 및 GetWorldItems에는 이 필터 자체가 적용되지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 목록 크기 가져오기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
- 길이 - 레코드 수/ID. 이것은 스택의 양이 아닙니다. 빈 목록은 0을 제공합니다.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. 발견된 모든 항목 탐색 ID - 스크립트 기능

**매개변수와 실행 흐름:**

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
- items[i] — 숫자 serial. 16진수는 출력에만 사용됩니다. 루프는 마지막 인덱스에 액세스하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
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

- 매개변수가 없습니다. 명백한 serial 예외의 스냅샷을 읽습니다. 빈 배열이 명명된 규칙 type/hue이 누락되었음을 의미하지는 않습니다.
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
        var items = UO.GetIgnoreList();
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
