[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

지정된 방향에서 다음 단계의 예상 높이를 계산합니다.

## 매개변수

- `CurrX` — 초기 세계 X, 일반적으로 UO.GetX().
- `CurrY` — 초기 세계 Y, 일반적으로 UO.GetY().
- `DestX` — X 목적지. 특정 단계 하나를 확인하려면 인접한 셀을 전달하세요.
- `DestY` — Y 목적지; DestX와 함께 전체 경로가 아닌 한 걸음의 방향을 설정합니다.
- `WorldNum` — 카드/패싯 번호; UO.WorldNum()를 사용하세요. 현재 로드된 카드만 읽습니다.
- `CurrZ` — 초기 높이 Z, 일반적으로 UO.GetZ(); 기하학적 계산에서는 -128..127 범위를 사용합니다.

## 반환값

int — 다음 단계의 Z를 계산합니다. 0 및 음수는 유효한 높이입니다. 캐릭터나 다른 카드가 비활성화된 경우 0. 이 메소드는 실패하더라도 Z 검사 구성요소를 반환합니다. 번호 자체는 통과 확인이 아닙니다. 플래그와 높이를 함께 보려면 IsWorldCellPassable를 사용하고 [0]/[1]를 읽으세요.

## 동작

- 이 명령은 로컬 지도를 읽고 이동이나 대상을 트리거하지 않습니다. 맵 크기를 벗어난 셀은 인접한 열의 셀로 대체되지 않습니다.
- Z, graphic/type의 높이, hue의 색상, 깃발 및 장비 레이어는 서로 다른 의미를 갖습니다. Null graphic 또는 Z=0는 유효한 데이터일 수 있습니다. 결과 양식을 확인하세요.
- 계산은 한 걸음도 떼지 않고 문을 열지 않습니다. 로컬 지오메트리를 확인합니다. 서버는 실제 이동을 거부할 수 있습니다. 브리지가 Z를 반환하지 않으면 CurrZ가 사용됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 동쪽 계단의 예상 높이 알아보기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 6개의 매개변수: 원본 X/Y, 인접 X/Y, 지도 및 원본 Z. nextZ는 높이이며 true/false이 아닙니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2. 실제 고도와 별도의 여행 0 - 스크립트 기능

**매개변수와 실행 흐름:**

- 연결이 알려진 경우에만 호출이 이루어집니다. 확인과 읽기 사이에 연결이 끊어질 수 있습니다. Z=0는 아직 성공 코드가 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 현재 높이에서 다음 단계 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 소스 셀과 타겟 셀의 좌표는 별도로 전송됩니다. 결과는 장애물이 있더라도 예상 높이입니다. 통과 플래그는 별도로 IsWorldCellPassable를 제공합니다.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
