[Українська](API-UO-Random) · [Русский](RU-API-UO-Random) · [English](EN-API-UO-Random) · [Deutsch](DE-API-UO-Random) · [Français](FR-API-UO-Random) · [Italiano](IT-API-UO-Random) · [Español](ES-API-UO-Random) · [繁體中文](ZH-TW-API-UO-Random) · [日本語](JA-API-UO-Random) · [한국어](KO-API-UO-Random)

# UO.Random

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.Random(object? arg0);
int UO.Random(object? arg0, object? arg1);
```

임의의 정수를 반환합니다. 새로운 양식 UO.Random(min, max)는 최소부터 최대까지의 숫자를 선택합니다. 이전 형식 UO.Random(max)은 그대로 유지됩니다. 즉, 0에서 max−1까지 선택됩니다. 결과는 변수에 저장되어 지연, 좌표, 인덱스 또는 조건으로 사용될 수 있습니다.

## 매개변수

- `min` — 2개 인수 형식의 첫 번째 인수만 포함된 하한이며, −2147483648부터 2147483647까지의 정수입니다. 음수, 0 또는 양수일 수 있습니다. 최대값을 초과할 수 없습니다. 단일 인수 형식에는 최소값이 없으며 전달된 숫자는 최대값을 의미합니다.
- `max` — 두 개의 인수 형식에서 −2147483648에서 2147483647까지의 상한 int를 포함하는 두 번째 인수입니다. 이전의 단일 인수 형식에서는 단일 인수, EXCLUDED 상한, 0에서 2147483647까지의 정수; Random(0)는 0을 반환합니다. 단일 인수 형식의 음수 최대값은 허용되지 않습니다.

## 반환값

int는 하나의 의사 난수 정수입니다. 두 개의 인수 min ≤ result ≤ max; 두 테두리가 모두 빠질 수 있습니다. 하나의 긍정적인 인수를 사용하면 0 ≤ 결과 < 최대값입니다. 이전에 추첨된 숫자를 반복하는 것은 허용됩니다. 팀은 반복 없이 숫자를 선택하지 않습니다.

## 동작

- 정확히 두 가지 형식, 즉 UO.Random(max) 및 UO.Random(min, max)이 지원됩니다. 인수가 없는 호출은 등록되지 않습니다. "시작 및 끝" 범위의 경우 두 개의 인수를 사용합니다.
- Random(5, 5)은 항상 5를 반환합니다. Random(10, 1)은 범위 오류를 보고합니다. 경계는 자동으로 교환되지 않습니다. Random(-10, -1)은 −10이 −1보다 작기 때문에 정확합니다.
- 두 경계 모두 정수 int입니다. 소수의 경우 원하는 척도의 전체 단위를 선택한 다음 나눌 수 있습니다. 예를 들어, Random(0, 100) / 100.0는 0부터 1까지 0,01 단위로 이산 값을 제공합니다.
- 전체 범위 Random(-2147483648, 2147483647)가 유효합니다. 구현 시 int의 최대값에 1를 추가하지 않으므로 상한에서 오버플로되지 않습니다. 넓은 범위의 경우 분할의 나머지 부분이 선택을 편향시키지 않도록 추가 값을 버리는 것이 사용됩니다.
- 호출은 로컬에서 번호를 계산하고, 패킷을 보내지 않으며, 자체적으로 일시 중지되지 않습니다. 무작위로 일시중지하려면 결과를 UO.Wait에 전달하세요. 스크립트는 서버에 필요한 최소 대기 시간을 유지해야 합니다.
- 동일한 숫자가 여러 번 필요한 경우 결과를 var에 저장하세요. Random에 대한 두 번의 개별 호출은 서로 다른 값을 반환할 수 있습니다. 이 명령은 선택한 사각형이 이동 또는 이동에 유효한지 확인하지 않습니다. 이는 해당 게임 명령으로 확인합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 1부터 6까지의 난수 - 직접 스크립트

**매개변수와 실행 흐름:**

- 최소값은 낮아짐=1, 최대값은 높아짐=6. 가능한 값은 정확히 6개입니다: 1, 2, 3, 4, 5 및 6.
- 롤에는 수신된 번호가 하나 저장됩니다. Print는 정확히 이것을 표시합니다. Convert.ToString는 int를 문자열로 변환합니다. 다시 실행하면 같은 숫자가 나올 수 있습니다.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

### 2. 350 및 700 밀리초 사이의 무작위 일시 중지 - 스크립트 기능

**매개변수와 실행 흐름:**

- min=350 및 max=700는 활성화된 지연 제한을 정의합니다. 350, 512 또는 700와 같은 결과가 지연에 기록됩니다.
- UO.Wait는 밀리초 단위로 하나의 지연 인수를 받습니다. 일시 중지는 UO.Wait에서 발생합니다. Random는 숫자만 계산합니다.
- 서버의 작업 및 요구 사항에 따라 하한을 선택하십시오. 무작위 지연은 다음 작업에 해당 응답이 필요한 경우 서버가 응답할 때까지 기다리는 것을 대체하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

### 3. 세 가지 작업 중 하나를 조건으로 선택 - 시나리오 클래스

**매개변수와 실행 흐름:**

- min=1, max=3: 선택은 1, 2 또는 3입니다. 각 분기는 유효한 숫자 중 하나에 해당합니다.
- Random에 대한 호출은 if 전에 한 번 실행됩니다. 각 조건에서 다시 호출하면 다른 선택이 됩니다.
- Print를 스크립트에서 원하는 작업으로 바꾸고 해당 작업에 대한 조건, 범위 및 서버 응답 확인을 유지합니다.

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. 배낭 내부 MassMove 위치 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- 첫 번째 Random: min=50, max=90, 결과 x. 두 번째: min=60, max=100, 결과 y. 이는 화면 좌표나 지도 좌표가 아닌 컨테이너 내부의 두 개의 독립적인 좌표입니다.
- MassMove 지연=350 ms, 수량=10 정수 항목에서 type=0는 첫 번째 수동 전송인 목적지=backpack에 의해 결정되며 x/y는 변수 z=0에서 가져옵니다.
- 명령 후 원본 컨테이너에서 마우스로 샘플을 드래그합니다. MassMove 전체 포함은 하나의 선택된 위치를 사용합니다. 각 개별 항목의 위치를 ​​무작위로 지정하려면 MassMove에 대한 단일 호출이 아닌 별도의 MoveItem를 사용하는 루프가 필요합니다.
- 배낭의 사용 가능한 영역 내에서 X/Y 범위를 선택합니다. 서버는 아이템의 배치를 변경할 수 있습니다.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

### 5. 원래 좌표를 기준으로 음수 오프셋 - 스크립트 기능

**매개변수와 실행 흐름:**

- min=−2 및 max=2 호출 모두에서: −2, −1, 0, 1, 2이 가능합니다. GetX/GetY 인수 없이 캐릭터의 좌표를 읽습니다.
- x/y는 문자 주위의 사각형에 있는 계산된 셀입니다. 이 예에서는 물체를 움직이거나 던지기 시작하지 않습니다.
- 무작위 셀은 통과할 수 없거나 지도 경계를 넘어설 수 있습니다. 게임 동작 전에 적절한 좌표와 경로 확인을 사용하십시오.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

### 6. Random(max) - 시나리오 클래스와의 호환성 유지

**매개변수와 실행 흐름:**

- Random(count)에는 max=10만 있습니다: 상한 없음, 0..9 가능합니다. 숫자 10가 표시되지 않습니다.
- Random(0, count−1) min=0 및 max=9 포함: 유효한 범위는 동일하지만 호출은 새로운 독립적 선택을 만듭니다.
- 인덱스를 선택하려면 count가 양수여야 합니다. 특별한 호환 사례인 Random(0)=0은 빈 컬렉션의 인덱스 0에 요소가 있다는 의미는 아닙니다.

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

### 7. 동일한 경계 및 전체 범위 int - 직접 스크립트

**매개변수와 실행 흐름:**

- min=7 및 max=7는 단일 결과 7를 제공합니다.
- min=−100 및 max=−50는 두 경계를 모두 포함하여 음수만 제공합니다.
- 마지막 호출은 서명된 전체 32비트 int을 다룹니다. 그 결과는 양수, 음수 또는 0일 수 있습니다.
- 경계는 더 작은 것에서 더 큰 것으로 전달됩니다. Random(10, 1)에 대한 잘못된 호출은 min must not also max; 메시지와 함께 중지됩니다. 반전된 범위에는 사용할 필요가 없습니다.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```
