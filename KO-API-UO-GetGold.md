[Українська](API-UO-GetGold) · [Русский](RU-API-UO-GetGold) · [English](EN-API-UO-GetGold) · [Deutsch](DE-API-UO-GetGold) · [Français](FR-API-UO-GetGold) · [Italiano](IT-API-UO-GetGold) · [Español](ES-API-UO-GetGold) · [繁體中文](ZH-TW-API-UO-GetGold) · [日本語](JA-API-UO-GetGold) · [한국어](KO-API-UO-GetGold)

# UO.GetGold

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetGold();
```

현재 캐릭터의 상태에서 골드의 양을 읽어옵니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int/double는 음수가 아닌 합 0..4294967295입니다. 2147483647 int까지 double(Double) 위까지 반환되며, 이는 32비트 부호 없는 정수를 정확하게 나타냅니다. 0은 또한 현재 삭제 취소된 플레이어나 받은 금액이 없음을 의미합니다. bool, ID, 스택 수 또는 백팩/뱅크 바이패스가 아닙니다.

## 동작

- 매개변수가 없습니다. CharacterStatus(0x11)에서 Player.Gold 캐시를 읽습니다. 서버는 카운터에 어떤 금이 포함되어 있는지 결정합니다. 팀은 가방을 뒤지거나 은행 잔고를 요구하지 않습니다. 없음/파괴된 플레이어 - 0; 유령 존재는 상태 양을 유지할 수 있습니다.
- ReadGoldValue 브리지를 한 번 읽습니다.Gold. 이전 C# 브리지는 Int32 서명을 유지하고 UInt32 비트를 전송합니다. 확인되지 않은 변환은 부호 없는 합계를 복원합니다. 적은 양은 int로, 많은 양은 double로 변합니다. 가장 중요한 비트가 더 이상 잔액을 마이너스로 바꾸지 않습니다. 변환은 로컬이며 패키지가 없습니다.
- 호출할 때마다 로컬 데이터를 새로 읽습니다. 변수는 스냅샷을 저장합니다. 개별 읽기는 다른 서버 업데이트를 받을 수 있습니다. 0이 아닌 결과는 연결을 테스트하지 않습니다. 0은 값일 수도 있고 데이터가 없을 수도 있습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 받은 금액 인출 - 직접 스크립트

**매개변수와 실행 흐름:**

- amount는 하나의 결과를 저장합니다. 변환합니다.ToString 잡지용으로 포맷합니다. 금은 추구하거나 운반하거나 소비하지 않습니다.

```csharp
var amount = UO.GetGold();
UO.Print("Status gold: " + Convert.ToString(amount));
```

### 2. 큰 가격의 전체 기능 CanAfford - 스크립트 기능

**매개변수와 실행 흐름:**

- 가격=3000000000.0는 한도가 아닌 가격 예시입니다. CanAfford(가격)은 음수 가격을 거부하거나 플레이어가 없는 경우 금액을 한 번 읽고 bool를 반환합니다. true 또는 금액 >= 가격인 경우 false. 금액 자체는 bool가 아닙니다. 이 기능은 아래에 완전히 정의되어 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var price = 3000000000.0;
    if (Truth(Truth(CanAfford(price)) == true))
    {
        UO.Print("Local balance is sufficient");
    }
    else
    {
        UO.Print("Local check failed");
    }

    return null;
}

dynamic CanAfford(dynamic price)
{
    if (Truth(price < 0) || Truth(UO.Self() == 0))
    {
        return false;
    }

    var amount = UO.GetGold();
    return amount >= price;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 밸런스 변화 관찰 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 전/후는 UO.Wait(500) 밀리초로 구분됩니다. 차이=이후-이전은 잔고가 감소할 때 음수일 수 있습니다. 이는 고정된 부호 없는 카운터 오버플로가 아닙니다. 중간 업데이트 및 캐릭터 변경 사항이 누락될 수 있습니다.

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
        var before = UO.GetGold();
        await Delay(500);
        var after = UO.GetGold();
        var difference = after - before;
        UO.Print("Balance change: " + Convert.ToString(difference));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
