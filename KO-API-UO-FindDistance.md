[Українська](API-UO-FindDistance) · [Русский](RU-API-UO-FindDistance) · [English](EN-API-UO-FindDistance) · [Deutsch](DE-API-UO-FindDistance) · [Français](FR-API-UO-FindDistance) · [Italiano](IT-API-UO-FindDistance) · [Español](ES-API-UO-FindDistance) · [繁體中文](ZH-TW-API-UO-FindDistance) · [日本語](JA-API-UO-FindDistance) · [한국어](KO-API-UO-FindDistance)

# UO.FindDistance

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

기본 수평 검색 반경을 읽거나 수정합니다.

## 매개변수

- `value` - 선택사항 int. 논쟁 없이 - 읽기; 값 - 설정. 값은 0..255 범위로 제한됩니다. 음수는 무제한이 아닌 0가 됩니다. 새 런타임: 18; 복원된 상태에는 다른 값이 포함될 수 있습니다. 분수는 0으로 잘립니다. 숫자 문자열 double/0x도 허용됩니다. 암시적 변환을 피하려면 int를 사용하세요.

## 반환값

인수 없음: int는 현재 제한(셀의 거리)이며 찾을 수 없음 ID, 개체 수 또는 bool입니다. 0는 실패가 아닌 제로 한계를 의미합니다. 값 포함: void - 값 없음; 이것은 true/false 또는 이전 설정이 아닙니다. 설치가 완료되면 FindDistance()을 읽어 저장된 값을 알아보세요.

## 동작

- 거리: 클라이언트 범위의 현재 기준점으로부터 max(abs(dx), abs(dy)); 대각선 정사각형은 1로 계산됩니다. 테두리가 켜져 있습니다. 0의 경우 동일한 X/Y에 있는 개체만 적합합니다. 모바일 이동의 경우 거리는 계단 대기열의 최종 위치를 고려합니다.
- 설정은 현재 스크립트의 런타임에 저장됩니다. 해당 프로시저는 단일 값을 사용합니다. 독립 런타임에는 별도의 설정이 있습니다. 읽기 및 쓰기는 검색을 트리거하지 않으며, FindItem/FindCount/GetFoundItems를 지우고, 패킷을 보내고, 문자를 이동하거나, 멀리 있는 개체를 로드하지 않습니다.
- FindTypeEx 및 FindTypesArrayEx 지상에서 검색할 때는 이러한 제한을 사용하지만 컨테이너 내부에서는 검색하지 않습니다. 나머지 필터는 type, hue, Ignore 및 로드된 객체의 존재 여부입니다. FindAtCoord는 두 가지 제한을 모두 무시합니다. 확장 명령에서는 명시적인 거리/maxZ가 설정을 재정의할 수 있습니다. -1 이러한 매개변수에서는 설정 자체를 -1로 설정하는 것이 아니라 설정을 사용한다는 의미입니다. FindList는 컨테이너를 검색할 때 Z도 필터링합니다. 지정된 컨테이너 예외가 적용되지 않습니다.
- 임시로 검색하기 전에 해당 값을 저장하고 finally로 복원해 보세요. 설치가 자동으로 취소되지 않습니다. 마지막으로 정상적인 완료 및 잡힌 스크립트 오류에 대해 작동합니다. 비상 정지는 청소 장치로 사용할 수 없습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 읽기, 설정 및 범위 제한 - 직접 스크립트

**매개변수와 실행 흐름:**

- 이전 실제 설정을 저장합니다. value:=5는 정상 한계를 설정합니다. 1000는 255까지의 한계를 나타냅니다. Print는 인수 없이 별도의 호출로 결과를 읽습니다. 마지막으로 이전을 복원합니다.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

### 2. 임시 지상 수색 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전 호출 코드의 설정을 저장합니다. 5는 FindDistance만 변경됩니다. 두 번째 한도는 동일하게 유지됩니다. 0x0EED - 골드 그래픽, -1 - 모든 hue, Container=-1 - 월드, false - 컨테이너 재귀 없음. id - 하나 serial; != 0 가용성을 확인합니다. FindCount 전체 개체/스택 수를 계산합니다. 최종적으로 결과 목록이 아닌 설정을 복원합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 전체 기능 CountGroundInRange - 스크립트 클래스

**매개변수와 실행 흐름:**

- CountGroundInRange(graphic, radius, height)는 두 제한을 모두 저장하고, radius=5 및 height=10를 설정하고, graphic=0x0EED를 찾아 FindCount()를 반환합니다. 스택은 하나의 개체로 간주됩니다. 전체 기능은 Main 다음에 제공됩니다. 마지막으로 리턴을 통해 종료하는 경우에도 두 제한을 모두 복원합니다. 검색 결과는 계속 사용 가능합니다.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```
