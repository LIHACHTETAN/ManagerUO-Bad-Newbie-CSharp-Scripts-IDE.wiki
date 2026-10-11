[Українська](API-UO-Ground) · [Русский](RU-API-UO-Ground) · [English](EN-API-UO-Ground) · [Deutsch](DE-API-UO-Ground) · [Français](FR-API-UO-Ground) · [Italiano](IT-API-UO-Ground) · [Español](ES-API-UO-Ground) · [繁體中文](ZH-TW-API-UO-Ground) · [日本語](JA-API-UO-Ground) · [한국어](KO-API-UO-Ground)

# UO.Ground

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Ground();
```

검색 컨테이너 매개변수 또는 전송 대상에 대한 특수 토지 지정자를 반환합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int, 항상 0. 이 0은 false, 검색 오류, ID 항목, graphic, 지도 번호 또는 좌표가 아닌 유효한 지상 지정자입니다. Ground()를 성공의 표시로 확인하지 마세요. 이 값을 전달한 검색 또는 전송 결과를 확인하세요.

## 동작

- 매개변수가 없습니다. Ground() 호출 자체는 아무것도 검색하지 않고, 아무것도 이동하지 않으며, 대상을 열지 않으며, 패킷을 보내지 않으며, 이전 검색 결과를 변경하지 않습니다. 게임에 들어가기 전에는 0도 반환합니다.
- FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx 또는 MoveItem 명령을 컨테이너/대상 위치로 보냅니다. 검색에서는 로드된 월드 개체를 볼 수 있지만 멀리 있는 셀은 로드하지 않습니다. 지상으로 전송하는 경우 X/Y/Z - 컨테이너 창 픽셀이 아닌 세계 좌표입니다.
- FindType(type, color)는 여전히 인벤토리에 표시됩니다. 두 번째 매개변수는 color입니다. 토지의 경우 FindType(type, color, UO.Ground())라고 적습니다. 기존 컴팩트 FindType/MoveItem에서 숫자 -1는 재고를 나타냅니다. 호환되는 FindTypeEx/FindTypesArrayEx/CountEx - 1도 접지로 허용됩니다. UO.Ground() 또는 명시적인 이름 ground을 사용하고, 확인하지 않고 다른 명령 간에 숫자 지정을 전송하지 마십시오.
- 위의 명령과 예제 간의 표기법 차이는 이 클라이언트를 설명합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 토지 기호 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 목적지는 int 0를 수신하고, Print는 이 숫자를 출력합니다. 호출 자체는 아무것도 버리지 않습니다.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

### 2. 땅에서 금더미 찾기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0x0EED - 골드 그래픽; 두 번째 -1는 hue를 의미합니다. Ground()는 전 세계에서 검색을 설정하고, false는 컨테이너 재귀를 비활성화합니다. FindTypeEx는 결과가 없으면 serial 또는 0 중 하나를 반환합니다. != 0는 serial를 확인합니다. 현재 FindDistance/FindVertical 및 목록 Ignore이 사용됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 지구상에서 두 개의 그래프를 찾는 완전한 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- FindGroundTypes(firstType, secondType, 반경, 높이)는 반경=5 및 높이=10로 금 0x0EED 및 흑진주 0x0F7A를 검색합니다. 변수 유형[1]을 선언하면 두 개의 셀이 생성됩니다. 색상[0] 및 컨테이너[0] - 각각 하나씩. 전체 스택은 하나의 결과로 계산됩니다. 유형/색상은 대체 가능하며 교차하는 컨테이너는 중복되지 않습니다 ID. 이 함수는 저장된 배열 serial를 반환합니다. 마지막으로 두 한계를 모두 복원합니다. ID마다 메인 출력이 나옵니다. 기능 코드가 전체적으로 제공됩니다.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

### 4. 알려진 항목을 캐릭터의 셀로 이동 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x40001001를 사용 가능한 항목의 serial로 바꾸세요. IsObjectExists 먼저 로드된 객체를 확인합니다. MoveItem(아이템, 금액, 목적지, X, Y, Z): 금액=0 - 전체 스택, Ground() - 토지, GetX/GetY/GetZ - 캐릭터의 월드 셀. 결과는 클라이언트가 전송 요청을 수락한 경우 1이고, 그렇지 않은 경우 0입니다. 이는 Ground()이 아닌 MoveItem의 결과이며, 서버의 전송 확인이 아닙니다.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
