[Українська](API-UO-CountGround) · [Русский](RU-API-UO-CountGround) · [English](EN-API-UO-CountGround) · [Deutsch](DE-API-UO-CountGround) · [Français](FR-API-UO-CountGround) · [Italiano](IT-API-UO-CountGround) · [Español](ES-API-UO-CountGround) · [繁體中文](ZH-TW-API-UO-CountGround) · [日本語](JA-API-UO-CountGround) · [한국어](KO-API-UO-CountGround)

# UO.CountGround

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

검색을 수행하고 찾은 항목의 단위를 요약합니다.

## 매개변수

- `type` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `ObjType` - 항목의 그래픽/type(예: 0x0EED), serial 아님. -1 또는 0xFFFF - 모든 type.
- `color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.
- `Color` — 항목의 색상; -1 또는 0xFFFF - 모든 색상. Count(type) 및 CountGround(type)에서 기본값은 1입니다.

## 반환값

int — 발견된 항목의 최대 합계(1, Amount); 모든 모바일에는 1가 추가됩니다. 0 일치하는 항목이 없습니다. 이는 스택 수가 아니라 유닛 수입니다. FindItem, FindCount, FindFullQuantity, GetFoundItems가 동시에 업데이트됩니다.

## 동작

- Count는 하나 또는 두 개의 인수를 사용하여 장비 및 중첩된 가방을 포함하여 self가 소유한 항목을 검색합니다. CountGround는 일치하는 모바일을 포함하여 항상 토지를 검색하지만 self는 제외합니다.
- Count(type,color,serial)는 중첩된 백을 우회하고, CountEx(type,color,serial) - 직접 콘텐츠만 사용합니다. 제약 조건 FindDistance/FindVertical는 토지에 적용됩니다. Ignore 발견된 물체에 적용됩니다.
- 결과는 이미 받은 컨테이너의 내용물에 따라 달라집니다. 전체 인벤토리에 대한 자동 열기 또는 서버 요청은 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 금 단위 계산 - 직접 스크립트

**매개변수와 실행 흐름:**

- type=0x0EED, 색상=-1. 지역은 캐릭터 옆의 토지입니다.
- 1000 dast 단위=1000에서 한 발, 1가 아님.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

### 2. 단위 및 개체 수를 별도로 표시 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindCount는 Count 직후, 다른 검색 전에 읽혀집니다.
- 50 두 개의 스택은 2 아이템과 100 유닛을 생산합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

### 3. 수량이 충분한 경우에만 계속 진행 - 시나리오 수업

**매개변수와 실행 흐름:**

- 100는 이 예에서 단위 임계값입니다.
- 이는 상품 예약이 아닌 스냅샷 확인입니다. 검토 후 전송 사이에 수량은 변경될 수 있습니다.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
