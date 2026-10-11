[Українська](API-UO-PredictedDirection) · [Русский](RU-API-UO-PredictedDirection) · [English](EN-API-UO-PredictedDirection) · [Deutsch](DE-API-UO-PredictedDirection) · [Français](FR-API-UO-PredictedDirection) · [Italiano](IT-API-UO-PredictedDirection) · [Español](ES-API-UO-PredictedDirection) · [繁體中文](ZH-TW-API-UO-PredictedDirection) · [日本語](JA-API-UO-PredictedDirection) · [한국어](KO-API-UO-PredictedDirection)

# UO.PredictedDirection

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.PredictedDirection();
```

캐릭터가 이미 대기 중인 단계 이후에 예상되는 방향을 읽습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int 방향 0..7, 실행 비트 없음. 0 - 북쪽 또는 문자가 없습니다.

## 동작

- 구문에 표시된 함수만 인수가 없는 UO입니다. 목표, serial, type, 목표, 거리 또는 시간 제한 매개변수가 없습니다. bool, ID이 아닌 숫자 또는 타일 표기: 1는 목표 달성을 의미하지 않습니다.
- GetEndPosition는 이미 마지막으로 추가된 모바일의 X/Y/Z/방향을 읽습니다.Step. 대기열이 비어 있으면 캐릭터의 현재 위치/방향을 읽습니다. 이는 O(1) 읽기입니다. 단계가 검색되지 않고, 모션과 패킷이 전송되지 않고, 경로가 계산되지 않고, 명령이 성취를 기다리지 않습니다.
- 세계 방향: 0 북쪽, 1 북동쪽, 2 동쪽, 3 남동쪽, 4 남쪽, 5 남서쪽, 6 서쪽, 7 북서쪽. 화면은 아이소메트릭입니다. Direction.Mask는 실행 플래그를 제거합니다. 속도가 돌아오지 않습니다.
- 이는 확정된 도착이 아닌 현지 예보입니다. 새로운/완료된 단계, 서버 오류, 대기열 삭제 또는 순간 이동으로 인해 변경될 수 있습니다. 개별 구성요소 호출은 원자적이지 않습니다. X 일치는 Y/Z 일치 또는 서버 확인을 증명하지 않습니다.
- Invoke는 게임 스레드에서 읽기를 수행합니다. 작업자 스레드는 관리자가 요청을 처리하기를 기다리고 있습니다. 스크립트를 취소하면 대기가 중단됩니다. 일시중지 및 추가 네트워크 요청은 추가되지 않습니다.
- IPredictedMovementBridge가 없는 IApiBridge의 외부 구현은 현재 좌표/방향의 대체 판독값을 유지합니다. 클래식 UO은 대기열 인식 인터페이스를 구현합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 하나의 구성요소 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 예측은 인수 없이 호출 하나를 저장합니다. Convert.ToString는 로그 번호의 형식을 지정합니다.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

### 2. 예측 변화 관찰 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.Wait(100)는 100ms 동안 예제를 일시 중지합니다. 전후는 중간 움직임과도 일치할 수 있습니다. 이 판독값은 움직임을 시작하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 완전한 비교 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예상 - 기본 명령에 대한 인수가 아닌 좌표/높이/방향의 예입니다. PredictionEquals는 UO.Self()를 확인하고 값을 한 번 읽고 같으면 1(조건 충족)을 반환하고, 그렇지 않으면 0(조건 충족되지 않음)을 반환합니다. 전체 기능 코드는 Main 아래에 표시됩니다. 하나의 구성요소가 일치한다고 해서 도착을 의미하는 것은 아닙니다.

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
