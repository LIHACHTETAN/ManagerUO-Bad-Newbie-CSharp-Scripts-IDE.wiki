[Українська](API-UO-IsTrade) · [Русский](RU-API-UO-IsTrade) · [English](EN-API-UO-IsTrade) · [Deutsch](DE-API-UO-IsTrade) · [Français](FR-API-UO-IsTrade) · [Italiano](IT-API-UO-IsTrade) · [Español](ES-API-UO-IsTrade) · [繁體中文](ZH-TW-API-UO-IsTrade) · [日本語](JA-API-UO-IsTrade) · [한국어](KO-API-UO-IsTrade)

# UO.IsTrade

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.IsTrade();
```

보안 교환 창이 열려 있는지 확인합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

int: 1 (조건 충족) - 공개 교환이 있습니다. 0 (조건이 충족되지 않음) - 아니요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.IsTrade();
UO.Print(Convert.ToString(value));
```

### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전/이후 - 500 밀리초 간격의 두 개의 개별 스냅샷입니다. 일시정지는 특정 교환을 기다리지 않습니다. 판독하는 사이에 상태가 여러 번 변경될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.IsTrade();
    await Delay(500);
    var after = UO.IsTrade();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.IsTrade();
    }
}
```
