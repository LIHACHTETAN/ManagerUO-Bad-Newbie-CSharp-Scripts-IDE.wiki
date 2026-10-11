[Українська](API-UO-TradeCheck) · [Русский](RU-API-UO-TradeCheck) · [English](EN-API-UO-TradeCheck) · [Deutsch](DE-API-UO-TradeCheck) · [Français](FR-API-UO-TradeCheck) · [Italiano](IT-API-UO-TradeCheck) · [Español](ES-API-UO-TradeCheck) · [繁體中文](ZH-TW-API-UO-TradeCheck) · [日本語](JA-API-UO-TradeCheck) · [한국어](KO-API-UO-TradeCheck)

# UO.TradeCheck

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
int UO.TradeCheck(object? arg0);
dynamic UO.TradeCheck(object? arg0, object? arg1);
int UO.TradeCheck(object? arg0, object? arg1, object? arg2);
```

동의 플래그를 읽습니다. 3개의 매개변수 형식은 자체 확인란도 수정합니다.

## 매개변수

- `windowIndex` — 정수: 0부터 TradeCount()-1까지의 현재 창 인덱스. 음수 또는 누락된 인덱스는 빈 결과를 생성합니다. 이것은 serial가 아닙니다.
- `TradeNum` — 정수: 0부터 TradeCount()-1까지의 현재 창 인덱스. 음수 또는 누락된 인덱스는 빈 결과를 생성합니다. 이것은 serial가 아닙니다.
- `Num` — 2개의 매개변수 형식만 해당: 1 — 자체 플래그, 2 — 파트너의 플래그 다른 의미는 0를 제공합니다. TradeNum 여기서는 0로 시작합니다.
- `checkbox` — 3개의 매개변수 형식만 해당: 0 — 자신의 플래그, 1 — 파트너의 플래그. 다른 사람의 플래그는 읽기만 가능합니다. 0에는 또 다른 의미가 있습니다.
- `stateValue` — 확인란=0인 경우에만: 0/false는 동의를 제거하고 0이 아닌 숫자/true에는 동의가 포함됩니다. checkbox=1인 경우 값이 무시됩니다.

## 반환값

int: 1 (조건 충족) - 선택한 확인란이 선택되었습니다. 0 (조건이 충족되지 않음) - 제거되었거나, 창이 없거나 측면이 올바르지 않습니다. 기록 양식은 거래 성공 표시가 아닌 상태를 반환합니다. 확인란을 선택 취소하면 0가 반환됩니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- UO.TradeCheck(0) 및 UO.TradeCheck(0,1)는 첫 번째 창의 동의서를 읽습니다. UO.TradeCheck(0,2) - 다른 사람의 것. 녹음도 없고 자동 확인도 없습니다.

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.TradeCheck(0,0,false) 동의를 철회합니다. UO.TradeCheck(0,1,false)는 상대방의 동의만 읽습니다. false는 상대방의 입장을 바꿀 수 없습니다. 탈퇴 후 0 결과를 기대합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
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
        var accepted = BothAccepted(0);
        if (Truth(Truth(accepted) == true))
        {
            UO.Print("Both boxes are checked; server completion is not known");
        }

        return null;
    }

    dynamic BothAccepted(dynamic index)
    {
        if (Truth(index < 0) || Truth(index >= UO.TradeCount()))
        {
            return false;
        }

        var own = UO.TradeCheck(index, 1);
        var other = UO.TradeCheck(index, 2);
        return Truth(Truth(own) == true) && Truth(Truth(other) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
