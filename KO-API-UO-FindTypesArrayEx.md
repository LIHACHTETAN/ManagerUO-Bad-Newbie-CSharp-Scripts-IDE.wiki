[Українська](API-UO-FindTypesArrayEx) · [Русский](RU-API-UO-FindTypesArrayEx) · [English](EN-API-UO-FindTypesArrayEx) · [Deutsch](DE-API-UO-FindTypesArrayEx) · [Français](FR-API-UO-FindTypesArrayEx) · [Italiano](IT-API-UO-FindTypesArrayEx) · [Español](ES-API-UO-FindTypesArrayEx) · [繁體中文](ZH-TW-API-UO-FindTypesArrayEx) · [日本語](JA-API-UO-FindTypesArrayEx) · [한국어](KO-API-UO-FindTypesArrayEx)

# UO.FindTypesArrayEx

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

한 번의 순회에서 다양한 그래픽, 색상 및 컨테이너를 검색하고 찾은 항목 ID을 반환합니다. 전체 목록은 GetFoundItems를 통해 읽습니다.

## 매개변수

- `ObjTypes` - 그래픽/body, serial 항목 아님. 0..65534 - 특정 그래픽; -1 또는 0xFFFF - 모두. 이 클라이언트의 다른 부정적인 int도 필터를 제거합니다.
- `Colors` — 항목 개수가 아닌 색상입니다. 0 - 도색되지 않은 개체; -1 또는 0xFFFF - 모든 hue. 다른 네거티브 int도 컬러 필터를 제거합니다.
- `Containers` - 접지: UO.Ground(), 0, -1, 0xFFFFFFFF 또는 문자열 ground. 배낭: 문자열 backpack 또는 serial. 10진수/16진수 serial 및 이름 AddObject가 허용됩니다. my는 장비와 부착된 가방을 포함한 캐릭터의 전체 인벤토리를 선택합니다. 알 수 없는 이름으로 인해 스크립트 오류가 발생합니다. 결과 serial를 확인하세요. 명시적인 0는 지면을 선택합니다. 이름 ground/backpack은 명령군마다 다른 숫자 지정보다 더 명확합니다.
- `InSub` - 필수 true/false (1/0). false - 특정 컨테이너의 직접적인 콘텐츠입니다. true – 중첩된 가방도 로드됩니다. 지구에 있어서 재귀는 아무것도 바꾸지 않습니다. my는 이미 캐릭터의 모든 장비를 선택하고 있습니다.

## 반환값

int: serial 로컬 순회 순서에서 첫 번째 일치; 0 일치하는 항목이 없는 경우. graphic, 개수, 배열 또는 bool가 아닙니다. 결과를 확인하세요 != 0, 결과가 아님 == true 또는 결과 == 1. 스택은 하나의 개체로 간주됩니다. 모바일 - 하나의 객체와 하나의 유닛. 순서는 근접성을 의미하지 않으며 검색 간에는 보장되지 않습니다.

## 동작

- 배열이 전달되었습니다. 단일 값은 하나의 요소로 구성된 배열로도 처리됩니다. 변수 값[1]을 선언하면 인덱스 0 및 1가 생성됩니다. 각각을 채웁니다. 종류와 색상은 색인별 쌍이 아닌 독립적인 옵션입니다. 임의의 위치에 있는 "모든" 마스크 또는 유형/색상의 빈 배열은 이 필터를 제거합니다. 빈 컨테이너 배열은 캐릭터의 인벤토리를 선택합니다. 컨테이너의 반복과 교차는 ID와 중복되지 않습니다.
- 네 가지 위치 인수가 모두 필요합니다. 선택적 인수가 없습니다.
- 어스는 이 스크립트의 FindDistance 및 FindVertical를 사용하고 self를 제외하며 적절한 항목과 모바일을 포함합니다. 특정 컨테이너 내에서 검색하면 이러한 거리/높이 제한이 적용되지 않습니다. 두 경우 모두 Ignore 및 파괴된 객체는 제외됩니다.
- 바이패스 전 FindItem, FindCount, FindFullQuantity, GetFoundItems가 클리어됩니다. 그런 다음 이 검색과 관련됩니다. 빈 검색은 0과 빈 배열을 남깁니다. FindFullQuantity는 최대 아이템(1, Amount)을 요약하고, 모바일의 경우 1로 요약합니다. FindQuantity는 현재 수량 FindItem을 읽습니다. 다시 검색한 후에도 이전 목록이 여전히 필요한 경우 GetFoundItems를 저장하세요.
- Bridge는 로드된 항목을 한 번 통과한 다음 Land가 선택된 경우 Mobile을 통과합니다. 유형, 색상 및 하나 이상의 용기가 일치해야 합니다. 여러 조건을 충족하더라도 하나의 개체는 한 번 계산됩니다. 각 조합에 대해 반복되는 완전한 세계 순회는 없습니다.
- 클라이언트가 받은 데이터만 읽습니다. 컨테이너가 열리지 않고, 맵 셀이 로드되지 않으며, 전송이 없습니다. 빈 결과는 서버의 상자가 비어 있다는 것을 증명하지 않습니다. 활성 링크가 필요한 경우 Connected를 확인하세요. 검색 자체가 로컬 상태를 읽습니다.
- 첫 번째 로컬 일치 항목이 여기에 저장됩니다. 알 수 없는 이름은 검색을 배낭으로 전환하지 않습니다. Ground도 0를 허용합니다. FindDistance 기본값 18, 최대 255. 이것이 바로 이 클라이언트의 특징입니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 지상에 있는 두 개의 그래프 - 직접 스크립트

**매개변수와 실행 흐름:**

- 유형에는 금 0x0EED 및 흑진주 0x0F7A가 포함됩니다. 하나의 색상=-1 - 모든 hue, 하나의 Ground - 지구. false는 지구상에 아무것도 바꾸지 않습니다. 현재 검색 제한이 적용됩니다. ID, 개체 수와 단위의 합이 출력됩니다.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. 배낭과 지상의 금 - 스크립트 기능

**매개변수와 실행 흐름:**

- 유형 - 금만; 색상 - 모든 hue. 컨테이너 - backpack 및 토지; true에는 중첩된 가방이 포함됩니다. 두 영역 모두의 개체/스택 및 단위가 출력되며 각 개체는 한 번씩 계산됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

### 3. 결과 목록이 포함된 완전한 함수 - 스크립트 클래스

**매개변수와 실행 흐름:**

- SearchTypesIn(container,firstType,secondType)는 Array<int>를 반환하는 반면, 내장 명령은 단일 int ID를 반환합니다. 위의 전체 함수는 배열을 채우고 재귀적으로 검색한 후 즉시 GetFoundItems를 복사합니다. 메인은 저장된 ID 각각을 확인하여 출력합니다.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
