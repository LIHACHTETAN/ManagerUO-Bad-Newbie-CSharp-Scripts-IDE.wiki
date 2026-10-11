[Українська](API-UO-FindTypeEx) · [Русский](RU-API-UO-FindTypeEx) · [English](EN-API-UO-FindTypeEx) · [Deutsch](DE-API-UO-FindTypeEx) · [Français](FR-API-UO-FindTypeEx) · [Italiano](IT-API-UO-FindTypeEx) · [Español](ES-API-UO-FindTypeEx) · [繁體中文](ZH-TW-API-UO-FindTypeEx) · [日本語](JA-API-UO-FindTypeEx) · [한국어](KO-API-UO-FindTypeEx)

# UO.FindTypeEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

컨테이너나 지면에서 하나의 그래픽과 색상을 검색하고 찾은 하나를 반환합니다 ID.

## 매개변수

- `ObjType` - 그래픽/body, serial 항목 아님. 0..65534 - 특정 그래픽; -1 또는 0xFFFF - 모두. 이 클라이언트의 다른 부정적인 int도 필터를 제거합니다.
- `Color` — 항목 개수가 아닌 색상입니다. 0 - 도색되지 않은 개체; -1 또는 0xFFFF - 모든 hue. 다른 네거티브 int도 컬러 필터를 제거합니다.
- `Container` - 접지: UO.Ground(), 0, -1, 0xFFFFFFFF 또는 문자열 ground. 배낭: 문자열 backpack 또는 serial. 10진수/16진수 serial 및 이름 AddObject가 허용됩니다. my는 장비와 부착된 가방을 포함한 캐릭터의 전체 인벤토리를 선택합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 결과 serial를 확인하세요. 명시적인 0는 지면을 선택합니다. 이름 ground/backpack은 명령군마다 다른 숫자 지정보다 더 명확합니다.
- `InSub` - 필수 true/false (1/0). false - 특정 컨테이너의 직접적인 콘텐츠입니다. true – 중첩된 가방도 로드됩니다. 지구에 있어서 재귀는 아무것도 바꾸지 않습니다. my는 이미 캐릭터의 모든 장비를 선택하고 있습니다.

## 반환값

int: serial 로컬 순회 순서에서 첫 번째 일치; 0 일치하는 항목이 없는 경우. graphic, 개수, 배열 또는 bool가 아닙니다. 결과를 확인하세요 != 0, 결과가 아님 == true 또는 결과 == 1. 스택은 하나의 개체로 간주됩니다. 모바일 - 하나의 객체와 하나의 유닛. 순서는 근접성을 의미하지 않으며 검색 간에는 보장되지 않습니다.

## 동작

- 네 가지 위치 인수가 모두 필요합니다. 선택적 인수가 없습니다.
- 어스는 이 스크립트의 FindDistance 및 FindVertical를 사용하고 self를 제외하며 적절한 항목과 모바일을 포함합니다. 특정 컨테이너 내에서 검색하면 이러한 거리/높이 제한이 적용되지 않습니다. 두 경우 모두 Ignore 및 파괴된 객체는 제외됩니다.
- 바이패스 전 FindItem, FindCount, FindFullQuantity, GetFoundItems가 클리어됩니다. 그런 다음 이 검색과 관련됩니다. 빈 검색은 0과 빈 배열을 남깁니다. FindFullQuantity는 최대 아이템(1, Amount)을 요약하고, 모바일의 경우 1로 요약합니다. FindQuantity는 현재 수량 FindItem을 읽습니다. 다시 검색한 후에도 이전 목록이 여전히 필요한 경우 GetFoundItems를 저장하세요.
- Bridge는 로드된 항목을 한 번 통과한 다음 Land가 선택된 경우 Mobile을 통과합니다. 유형, 색상 및 하나 이상의 용기가 일치해야 합니다. 여러 조건을 충족하더라도 하나의 개체는 한 번 계산됩니다. 각 조합에 대해 반복되는 완전한 세계 순회는 없습니다.
- 클라이언트가 받은 데이터만 읽습니다. 컨테이너가 열리지 않고, 맵 셀이 로드되지 않으며, 전송이 없습니다. 빈 결과는 서버의 상자가 비어 있다는 것을 증명하지 않습니다. 활성 링크가 필요한 경우 Connected를 확인하세요. 검색 자체가 로컬 상태를 읽습니다.
- 첫 번째 로컬 일치 항목이 여기에 저장됩니다. 알 수 없는 이름은 검색을 배낭으로 전환하지 않습니다. Ground도 0를 허용합니다. FindDistance 기본값 18, 최대 255. 이것이 바로 이 클라이언트의 특징입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 다이렉트 백팩 컨텐츠 - 다이렉트 스크립트

**매개변수와 실행 흐름:**

- 0x0EED - 골드, -1 - 모든 hue; backpack/false 중첩된 백은 제외됩니다. 세 줄은 0x가 없는 16진수로 첫 번째 ID, 객체 수 및 객체의 합을 출력합니다. 20 및 50의 두 스택: 개체 2, 단위 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. 풀타임 지상탐색 기능 - 스크립트 기능

**매개변수와 실행 흐름:**

- 반경=5 및 높이=10는 FindGoldNearSelf 내부에서 작동합니다. 마지막으로 반환 또는 오류가 발생하더라도 두 가지 제한을 모두 복원합니다. 이 함수는 serial gold 또는 0를 반환합니다. 출력 전 주요 확인 != 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 컨테이너 이름 및 중첩된 가방 - 스크립트 클래스

**매개변수와 실행 흐름:**

- GetSerial는 backpack을 허용합니다. 0을 확인하면 무작위 접지 선택이 방지됩니다. AddObject는 ID를 search_bag로 저장합니다. true에는 중첩된 가방이 포함됩니다. GetFoundItems는 별도의 배열을 저장합니다. IsObjectExists는 ID마다 다시 확인합니다.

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
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
