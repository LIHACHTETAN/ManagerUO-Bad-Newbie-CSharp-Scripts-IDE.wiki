[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

현재 지도의 정확한 X/Y 타일 하나에서 로드된 세계 객체를 검색합니다.

## 매개변수

- `X` — 수평 세계 좌표, int 0..65535. 필수적인; 이는 컨테이너 창 픽셀이 아닙니다.
- `Y`는 수직 세계 좌표, int 0..65535입니다. 필수의. Z, 지도, type 또는 반경에 대한 추가 옵션은 없습니다.

## 반환값

int - serial 해당 클라이언트의 결과 목록에서 첫 번째로 일치하는 항목입니다. 0: 일치 항목 없음, 문자 누락/삭제 또는 0..65535 외부 좌표. 이는 type, 수량 또는 bool가 아닌 개체의 ID입니다. 모든 32 비트가 저장됩니다. != 0를 확인하세요. == true이 아니고 > 0이 아닙니다. 동일한 ID이 FindItem()에 기록됩니다.

## 동작

- 이 셀에 있는 캐릭터 자신을 포함하여 지상과 모바일에 있는 삭제되지 않은 아이템을 확인합니다. 컨테이너 및 착용 아이템의 내용물은 제외됩니다. 해당 아이템의 X/Y는 세계 좌표로 간주될 수 없습니다. 일련번호는 목록 Ignore에서 제외됩니다.
- 주어진 X/Y의 모든 높이 Z가 적합합니다. FindDistance 및 FindVertical는 이 검색을 정확한 셀로 제한하지 않습니다. 현재 세계의 로드된 객체만 표시됩니다. 풍경, 정적 및 기타 지도는 로드되지 않습니다. 패킷이 전송되지 않고, 대상이 열리지 않으며, 항목이 이동되지 않습니다.
- 각 호출은 먼저 이전 검색을 지웁니다. FindCount()는 개체 수를 계산하고, FindFullQuantity()는 스택의 단위를 합산하고(모바일은 1개 추가), GetFoundItems()는 찾은 항목을 반환합니다 serial. 항목이 먼저 검색된 다음 모바일이 검색됩니다. 컬렉션 내에서는 현재 열거 순서가 적용됩니다. 결과를 대체하는 다음 검색을 위해 목록을 저장합니다.
- 위의 선택 순서와 필터는 이 클라이언트의 구현을 설명합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 하나 받기 ID - 직접 스크립트

**매개변수와 실행 흐름:**

- 1445 및 1690는 전 세계 X/Y의 예입니다. 이를 셀로 교체하세요. ID는 하나를 저장합니다 serial; HEX는 16진수로 출력합니다. != 0 수량이 아닌 결과가 있는지 확인합니다.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 모든 개체를 문자 사각형으로 보기 - 스크립트 기능

**매개변수와 실행 흐름:**

- x/y는 문자에서 읽혀집니다. ids는 현재 검색 목록을 저장합니다. 각 ID는 전체 스택을 포함하여 하나의 개체를 나타냅니다. GetType(id)는 graphic/body를 읽습니다. 항목이 선택되거나 사용되지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. 전체 기능 CountGraphicAt - 스크립트 클래스

**매개변수와 실행 흐름:**

- CountGraphicAt(x, y, graphic)는 셀을 한 번 검색하고 저장된 ID를 반복하며 원하는 그래픽이 포함된 개체의 수를 셉니다. graphic=0x0EED – 금. true/false가 아닌 개체/스택의 개수가 반환됩니다. 개체/스택의 개수가 반환되지 않습니다. 하나의 스택이 하나를 만듭니다. 이 기능은 Main 다음에 완전히 정의됩니다.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
