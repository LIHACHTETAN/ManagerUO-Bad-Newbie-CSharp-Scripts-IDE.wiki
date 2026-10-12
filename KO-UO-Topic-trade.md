[Українська](UO-Topic-trade) · [Русский](RU-UO-Topic-trade) · [English](EN-UO-Topic-trade) · [Deutsch](DE-UO-Topic-trade) · [Français](FR-UO-Topic-trade) · [Italiano](IT-UO-Topic-trade) · [Español](ES-UO-Topic-trade) · [繁體中文](ZH-TW-UO-Topic-trade) · [日本語](JA-UO-Topic-trade) · [한국어](KO-UO-Topic-trade)

# 거래

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

플레이어 간 안전한 교환을 위한 창: 참가자, 컨테이너, 상태, 확인 및 취소.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| IsTrade | [UO.IsTrade](KO-UO-Topic-trade#uo-istrade) |
| 무역 반대자 | [UO.GetTradeOpponent](KO-UO-Topic-trade#uo-gettradeopponent) · [UO.GetTradeOpponentName](KO-UO-Topic-trade#uo-gettradeopponentname) |
| 무역 컨테이너 | [UO.GetTradeContainer](KO-UO-Topic-trade#uo-gettradecontainer) |
| ConfirmTrade | [UO.ConfirmTrade](KO-UO-Topic-trade#uo-confirmtrade) |
| CancelTrade | [UO.CancelTrade](KO-UO-Topic-trade#uo-canceltrade) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 안전한 거래

[UO.IsTrade](KO-UO-Topic-trade#uo-istrade) · [UO.TradeCount](KO-UO-Topic-trade#uo-tradecount) · [UO.TradeCheck](KO-UO-Topic-trade#uo-tradecheck) · [UO.TradeContainer](KO-UO-Topic-trade#uo-tradecontainer) · [UO.GetTradeContainer](KO-UO-Topic-trade#uo-gettradecontainer) · [UO.TradeOpponent](KO-UO-Topic-trade#uo-tradeopponent) · [UO.GetTradeOpponent](KO-UO-Topic-trade#uo-gettradeopponent) · [UO.TradeName](KO-UO-Topic-trade#uo-tradename) · [UO.GetTradeOpponentName](KO-UO-Topic-trade#uo-gettradeopponentname) · [UO.ConfirmTrade](KO-UO-Topic-trade#uo-confirmtrade) · [UO.CancelTrade](KO-UO-Topic-trade#uo-canceltrade)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.GetTradeContainer

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-trade#uo-gettradecontainer)

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### UO.ConfirmTrade

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-trade#uo-confirmtrade)

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## 전체 명령 참조

---

<a name="uo-canceltrade"></a>
## UO.CancelTrade

[Українська](UO-Topic-trade#uo-canceltrade) · [Русский](RU-UO-Topic-trade#uo-canceltrade) · [English](EN-UO-Topic-trade#uo-canceltrade) · [Deutsch](DE-UO-Topic-trade#uo-canceltrade) · [Français](FR-UO-Topic-trade#uo-canceltrade) · [Italiano](IT-UO-Topic-trade#uo-canceltrade) · [Español](ES-UO-Topic-trade#uo-canceltrade) · [繁體中文](ZH-TW-UO-Topic-trade#uo-canceltrade) · [日本語](JA-UO-Topic-trade#uo-canceltrade) · [한국어](KO-UO-Topic-trade#uo-canceltrade)

<a name="uo-canceltrade-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.CancelTrade(object? tradeNum);
```

선택한 거래소를 취소하고 창을 닫습니다.

<a name="uo-canceltrade-매개변수"></a>
### 매개변수

- `tradeNum` — 정수: 1부터 TradeCount()까지의 현재 창 번호. 0 및 음수 값은 허용되지 않습니다. 이것은 serial가 아닙니다.

<a name="uo-canceltrade-반환값"></a>
### 반환값

int: 1 (조건 충족) - 창이 발견되어 닫히고 닫기를 통해 취소 요청이 전송됩니다. 0 (조건이 충족되지 않음) - 창이 없습니다. 이는 서버 응답을 기다리지 않습니다. 닫힌 창을 다시 취소하면 두 번째 패킷이 전송되지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-canceltrade-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-canceltrade-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-canceltrade-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.CancelTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-canceltrade-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var result = UO.CancelTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canceltrade-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.CancelTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-canceltrade-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.CancelTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-canceltrade-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-canceltrade-uocanceltradetradenum--uocanceltradeany"></a>
#### `UO.CancelTrade(tradeNum)` — `UO.CancelTrade(Any)`

**매개변수:** `tradeNum` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-6adf0f3d34b02c99).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTrade`](KO-Runtime-Helpers-4#helper-475068583e9a6c9f): `bridge.CancelTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "canceltrade": return new InjectionValue(bridge.CancelTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-confirmtrade"></a>
## UO.ConfirmTrade

[Українська](UO-Topic-trade#uo-confirmtrade) · [Русский](RU-UO-Topic-trade#uo-confirmtrade) · [English](EN-UO-Topic-trade#uo-confirmtrade) · [Deutsch](DE-UO-Topic-trade#uo-confirmtrade) · [Français](FR-UO-Topic-trade#uo-confirmtrade) · [Italiano](IT-UO-Topic-trade#uo-confirmtrade) · [Español](ES-UO-Topic-trade#uo-confirmtrade) · [繁體中文](ZH-TW-UO-Topic-trade#uo-confirmtrade) · [日本語](JA-UO-Topic-trade#uo-confirmtrade) · [한국어](KO-UO-Topic-trade#uo-confirmtrade)

<a name="uo-confirmtrade-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.ConfirmTrade(object? tradeNum);
```

선택한 교환에 대한 사용자 정의 동의 플래그를 설정합니다.

<a name="uo-confirmtrade-매개변수"></a>
### 매개변수

- `tradeNum` — 정수: 1부터 TradeCount()까지의 현재 창 번호. 0 및 음수 값은 허용되지 않습니다. 이것은 serial가 아닙니다.

<a name="uo-confirmtrade-반환값"></a>
### 반환값

int: 1 (조건 충족) - 창이 발견되고 자체 계약이 켜져 있습니다(또는 이미 켜져 있습니다). 0 (조건이 충족되지 않음) - 창이 없습니다. 서버에 의한 아이템 전송을 확인하지 않습니다. 다시 전화해도 동의가 삭제되지는 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-confirmtrade-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-confirmtrade-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-confirmtrade-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.ConfirmTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-confirmtrade-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-confirmtrade-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.ConfirmTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-confirmtrade-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.ConfirmTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-confirmtrade-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-confirmtrade-uoconfirmtradetradenum--uoconfirmtradeany"></a>
#### `UO.ConfirmTrade(tradeNum)` — `UO.ConfirmTrade(Any)`

**매개변수:** `tradeNum` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-0fe7128190519bb8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](KO-Runtime-Helpers-6#helper-62e3ccc8649eaeef): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettradecontainer"></a>
## UO.GetTradeContainer

[Українська](UO-Topic-trade#uo-gettradecontainer) · [Русский](RU-UO-Topic-trade#uo-gettradecontainer) · [English](EN-UO-Topic-trade#uo-gettradecontainer) · [Deutsch](DE-UO-Topic-trade#uo-gettradecontainer) · [Français](FR-UO-Topic-trade#uo-gettradecontainer) · [Italiano](IT-UO-Topic-trade#uo-gettradecontainer) · [Español](ES-UO-Topic-trade#uo-gettradecontainer) · [繁體中文](ZH-TW-UO-Topic-trade#uo-gettradecontainer) · [日本語](JA-UO-Topic-trade#uo-gettradecontainer) · [한국어](KO-UO-Topic-trade#uo-gettradecontainer)

<a name="uo-gettradecontainer-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetTradeContainer(object? tradeNum, object? num);
```

두 교환 컨테이너 중 하나의 숫자 serial를 반환합니다.

<a name="uo-gettradecontainer-매개변수"></a>
### 매개변수

- `tradeNum` — 정수: 1부터 TradeCount()까지의 현재 창 번호. 0 및 음수 값은 허용되지 않습니다. 이것은 serial가 아닙니다.
- `num` - 1 - 자체 컨테이너, 2 - 파트너 컨테이너. 나머지 값은 0를 반환합니다.

<a name="uo-gettradecontainer-반환값"></a>
### 반환값

int: 32 비트 serial 컨테이너; 0 창이 없거나 Num.이 잘못된 경우 이것은 type가 아닙니다. 가장 중요한 비트는 보존됩니다. != 0를 확인하고, > 0 또는 == true이 아닌지 확인하세요.

<a name="uo-gettradecontainer-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-gettradecontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gettradecontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetTradeContainer(1, 1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettradecontainer-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-gettradecontainer-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- total — 창 수의 스냅샷; index - 현재 인덱스/번호. 열거 예제는 아무것도 확인하지 않습니다. GetTradeContainer에서 두 번의 호출은 첫 번째 창(1)의 컨테이너(1)와 다른 사람의 컨테이너(2)를 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ours = UO.GetTradeContainer(1, 1);
    var theirs = UO.GetTradeContainer(1, 2);
    UO.Print(Hex(ours) + " / " + Hex(theirs));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-gettradecontainer-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeContainer(index, 1);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettradecontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gettradecontainer-uogettradecontainertradenum-num--uogettradecontaineranyany"></a>
#### `UO.GetTradeContainer(tradeNum, num)` — `UO.GetTradeContainer(Any,Any)`

**매개변수:** `tradeNum` (Any), `num` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a9168436bca9384f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`](KO-Runtime-Helpers-4#helper-4f25c3323732446c): `bridge.GetTradeContainer(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gettradecontainer": return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettradeopponent"></a>
## UO.GetTradeOpponent

[Українська](UO-Topic-trade#uo-gettradeopponent) · [Русский](RU-UO-Topic-trade#uo-gettradeopponent) · [English](EN-UO-Topic-trade#uo-gettradeopponent) · [Deutsch](DE-UO-Topic-trade#uo-gettradeopponent) · [Français](FR-UO-Topic-trade#uo-gettradeopponent) · [Italiano](IT-UO-Topic-trade#uo-gettradeopponent) · [Español](ES-UO-Topic-trade#uo-gettradeopponent) · [繁體中文](ZH-TW-UO-Topic-trade#uo-gettradeopponent) · [日本語](JA-UO-Topic-trade#uo-gettradeopponent) · [한국어](KO-UO-Topic-trade#uo-gettradeopponent)

<a name="uo-gettradeopponent-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetTradeOpponent(object? tradeNum);
```

파트너 캐릭터의 숫자 serial를 반환합니다.

<a name="uo-gettradeopponent-매개변수"></a>
### 매개변수

- `tradeNum` — 정수: 1부터 TradeCount()까지의 현재 창 번호. 0 및 음수 값은 허용되지 않습니다. 이것은 serial가 아닙니다.

<a name="uo-gettradeopponent-반환값"></a>
### 반환값

int: LocalSerial 창의 serial 문자; 0 창이 없는 경우. 컨테이너도 아니고 bool도 아닙니다. != 0를 확인하세요.

<a name="uo-gettradeopponent-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-gettradeopponent-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gettradeopponent-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetTradeOpponent(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettradeopponent-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.GetTradeOpponent(1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-gettradeopponent-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- total — 창 수의 스냅샷; index - 현재 인덱스/번호. 열거 예제는 아무것도 확인하지 않습니다. GetTradeContainer에서 두 번의 호출은 첫 번째 창(1)의 컨테이너(1)와 다른 사람의 컨테이너(2)를 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Hex(value));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-gettradeopponent-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeOpponent(index);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettradeopponent-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gettradeopponent-uogettradeopponenttradenum--uogettradeopponentany"></a>
#### `UO.GetTradeOpponent(tradeNum)` — `UO.GetTradeOpponent(Any)`

**매개변수:** `tradeNum` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-fef7d3a8ed043652).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](KO-Runtime-Helpers-0#helper-0a6d6b7119f461ab): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettradeopponentname"></a>
## UO.GetTradeOpponentName

[Українська](UO-Topic-trade#uo-gettradeopponentname) · [Русский](RU-UO-Topic-trade#uo-gettradeopponentname) · [English](EN-UO-Topic-trade#uo-gettradeopponentname) · [Deutsch](DE-UO-Topic-trade#uo-gettradeopponentname) · [Français](FR-UO-Topic-trade#uo-gettradeopponentname) · [Italiano](IT-UO-Topic-trade#uo-gettradeopponentname) · [Español](ES-UO-Topic-trade#uo-gettradeopponentname) · [繁體中文](ZH-TW-UO-Topic-trade#uo-gettradeopponentname) · [日本語](JA-UO-Topic-trade#uo-gettradeopponentname) · [한국어](KO-UO-Topic-trade#uo-gettradeopponentname)

<a name="uo-gettradeopponentname-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetTradeOpponentName(object? tradeNum);
```

교환창과 함께 받은 파트너명을 반환합니다.

<a name="uo-gettradeopponentname-매개변수"></a>
### 매개변수

- `tradeNum` — 정수: 1부터 TradeCount()까지의 현재 창 번호. 0 및 음수 값은 허용되지 않습니다. 이것은 serial가 아닙니다.

<a name="uo-gettradeopponentname-반환값"></a>
### 반환값

string: 거래소 개설 패키지의 이름; 창이나 이름이 없으면 빈 문자열입니다. 다시는 이름을 묻지 않습니다.

<a name="uo-gettradeopponentname-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-gettradeopponentname-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-gettradeopponentname-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetTradeOpponentName(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettradeopponentname-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.GetTradeOpponentName(1);
UO.Print(Convert.ToString(value));
```

<a name="uo-gettradeopponentname-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- total — 창 수의 스냅샷; index - 현재 인덱스/번호. 열거 예제는 아무것도 확인하지 않습니다. GetTradeContainer에서 두 번의 호출은 첫 번째 창(1)의 컨테이너(1)와 다른 사람의 컨테이너(2)를 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponentName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="uo-gettradeopponentname-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(1);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return "";
        }

        return UO.GetTradeOpponentName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gettradeopponentname-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-gettradeopponentname-uogettradeopponentnametradenum--uogettradeopponentnameany"></a>
#### `UO.GetTradeOpponentName(tradeNum)` — `UO.GetTradeOpponentName(Any)`

**매개변수:** `tradeNum` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a422fc033dd56d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`](KO-Runtime-Helpers-7#helper-7448292fe0f6224a): `bridge.GetTradeOpponentName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponentname": return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-istrade"></a>
## UO.IsTrade

[Українська](UO-Topic-trade#uo-istrade) · [Русский](RU-UO-Topic-trade#uo-istrade) · [English](EN-UO-Topic-trade#uo-istrade) · [Deutsch](DE-UO-Topic-trade#uo-istrade) · [Français](FR-UO-Topic-trade#uo-istrade) · [Italiano](IT-UO-Topic-trade#uo-istrade) · [Español](ES-UO-Topic-trade#uo-istrade) · [繁體中文](ZH-TW-UO-Topic-trade#uo-istrade) · [日本語](JA-UO-Topic-trade#uo-istrade) · [한국어](KO-UO-Topic-trade#uo-istrade)

<a name="uo-istrade-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsTrade();
```

보안 교환 창이 열려 있는지 확인합니다.

<a name="uo-istrade-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-istrade-반환값"></a>
### 반환값

int: 1 (조건 충족) - 공개 교환이 있습니다. 0 (조건이 충족되지 않음) - 아니요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-istrade-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-istrade-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-istrade-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsTrade();
UO.Print("IsTrade: " + Convert.ToString(result));
```

<a name="uo-istrade-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.IsTrade();
UO.Print(Convert.ToString(value));
```

<a name="uo-istrade-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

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

<a name="uo-istrade-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-istrade-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-istrade-uoistrade--uoistrade"></a>
#### `UO.IsTrade()` — `UO.IsTrade()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-0#helper-0ccdc1949a57d12c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](KO-Runtime-Helpers-E#helper-eff247e972bae18d): `bridge.IsTrade()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-tradecheck"></a>
## UO.TradeCheck

[Українська](UO-Topic-trade#uo-tradecheck) · [Русский](RU-UO-Topic-trade#uo-tradecheck) · [English](EN-UO-Topic-trade#uo-tradecheck) · [Deutsch](DE-UO-Topic-trade#uo-tradecheck) · [Français](FR-UO-Topic-trade#uo-tradecheck) · [Italiano](IT-UO-Topic-trade#uo-tradecheck) · [Español](ES-UO-Topic-trade#uo-tradecheck) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradecheck) · [日本語](JA-UO-Topic-trade#uo-tradecheck) · [한국어](KO-UO-Topic-trade#uo-tradecheck)

<a name="uo-tradecheck-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.TradeCheck(object? windowIndex);
dynamic UO.TradeCheck(object? tradeNum, object? num);
int UO.TradeCheck(object? windowIndex, object? checkbox, object? stateValue);
```

동의 플래그를 읽습니다. 3개의 매개변수 형식은 자체 확인란도 수정합니다.

<a name="uo-tradecheck-매개변수"></a>
### 매개변수

- `windowIndex` — 정수: 0부터 TradeCount()-1까지의 현재 창 인덱스. 음수 또는 누락된 인덱스는 빈 결과를 생성합니다. 이것은 serial가 아닙니다.
- `tradeNum` — 정수: 0부터 TradeCount()-1까지의 현재 창 인덱스. 음수 또는 누락된 인덱스는 빈 결과를 생성합니다. 이것은 serial가 아닙니다.
- `num` — 2개의 매개변수 형식만 해당: 1 — 자체 플래그, 2 — 파트너의 플래그 다른 의미는 0를 제공합니다. TradeNum 여기서는 0로 시작합니다.
- `checkbox` — 3개의 매개변수 형식만 해당: 0 — 자신의 플래그, 1 — 파트너의 플래그. 다른 사람의 플래그는 읽기만 가능합니다. 0에는 또 다른 의미가 있습니다.
- `stateValue` — 확인란=0인 경우에만: 0/false는 동의를 제거하고 0이 아닌 숫자/true에는 동의가 포함됩니다. checkbox=1인 경우 값이 무시됩니다.

<a name="uo-tradecheck-반환값"></a>
### 반환값

int: 1 (조건 충족) - 선택한 확인란이 선택되었습니다. 0 (조건이 충족되지 않음) - 제거되었거나, 창이 없거나 측면이 올바르지 않습니다. 기록 양식은 거래 성공 표시가 아닌 상태를 반환합니다. 확인란을 선택 취소하면 0가 반환됩니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-tradecheck-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-tradecheck-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-tradecheck-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.TradeCheck(0);
UO.Print("TradeCheck: " + Convert.ToString(result));
```

<a name="uo-tradecheck-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- UO.TradeCheck(0) 및 UO.TradeCheck(0,1)는 첫 번째 창의 동의서를 읽습니다. UO.TradeCheck(0,2) - 다른 사람의 것. 녹음도 없고 자동 확인도 없습니다.

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

<a name="uo-tradecheck-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- UO.TradeCheck(0,0,false) 동의를 철회합니다. UO.TradeCheck(0,1,false)는 상대방의 동의만 읽습니다. false는 상대방의 입장을 바꿀 수 없습니다. 탈퇴 후 0 결과를 기대합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
```

<a name="uo-tradecheck-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-tradecheck-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-tradecheck-uotradecheckwindowindex--uotradecheckany"></a>
#### `UO.TradeCheck(windowIndex)` — `UO.TradeCheck(Any)`

**매개변수:** `windowIndex` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](KO-Runtime-Helpers-3#helper-3de91eb0fe7f52a4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](KO-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```

<a name="uo-tradecheck-uotradechecktradenum-num--uotradecheckanyany"></a>
#### `UO.TradeCheck(tradeNum, num)` — `UO.TradeCheck(Any,Any)`

**매개변수:** `tradeNum` (Any), `num` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-1#helper-1432cb2754bd1f7b).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](KO-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "tradecheck":

                    // The compatibility reader uses participants 1/2; the legacy

                    // one/three-argument forms use checkbox indices 0/1.

                    int tradeSide = Arg(1);

                    return new InjectionValue(tradeSide is 1 or 2

                        ? bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false) : 0);
```

<a name="uo-tradecheck-uotradecheckwindowindex-checkbox-statevalue--uotradecheckanyanyany"></a>
#### `UO.TradeCheck(windowIndex, checkbox, stateValue)` — `UO.TradeCheck(Any,Any,Any)`

**매개변수:** `windowIndex` (Any), `checkbox` (Any), `stateValue` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](KO-Runtime-Helpers-6#helper-66b335b0beda9251).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](KO-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-tradecontainer"></a>
## UO.TradeContainer

[Українська](UO-Topic-trade#uo-tradecontainer) · [Русский](RU-UO-Topic-trade#uo-tradecontainer) · [English](EN-UO-Topic-trade#uo-tradecontainer) · [Deutsch](DE-UO-Topic-trade#uo-tradecontainer) · [Français](FR-UO-Topic-trade#uo-tradecontainer) · [Italiano](IT-UO-Topic-trade#uo-tradecontainer) · [Español](ES-UO-Topic-trade#uo-tradecontainer) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradecontainer) · [日本語](JA-UO-Topic-trade#uo-tradecontainer) · [한국어](KO-UO-Topic-trade#uo-tradecontainer)

<a name="uo-tradecontainer-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.TradeContainer(object? windowIndex);
```

교환 컨테이너의 serial를 16진수 문자열로 반환합니다.

<a name="uo-tradecontainer-매개변수"></a>
### 매개변수

- `windowIndex` — 정수: 0부터 TradeCount()-1까지의 현재 창 인덱스. 음수 또는 누락된 인덱스는 빈 결과를 생성합니다. 이것은 serial가 아닙니다.

<a name="uo-tradecontainer-반환값"></a>
### 반환값

string: "0x40000011" 형식의 16진수; 창이 없으면 "0x00000000"입니다. 이는 bool나 빈 문자열이 아닌 컨테이너의 ID입니다.

<a name="uo-tradecontainer-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-tradecontainer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-tradecontainer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.TradeContainer(0);
UO.Print("TradeContainer: " + Convert.ToString(result));
```

<a name="uo-tradecontainer-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.TradeContainer(0);
UO.Print(Convert.ToString(value));
```

<a name="uo-tradecontainer-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- total — 창 수의 스냅샷; index - 현재 인덱스/번호. 열거 예제는 아무것도 확인하지 않습니다. GetTradeContainer에서 두 번의 호출은 첫 번째 창(1)의 컨테이너(1)와 다른 사람의 컨테이너(2)를 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeContainer(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="uo-tradecontainer-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeContainer(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-tradecontainer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-tradecontainer-uotradecontainerwindowindex--uotradecontainerany"></a>
#### `UO.TradeContainer(windowIndex)` — `UO.TradeContainer(Any)`

**매개변수:** `windowIndex` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeContainer`](KO-Runtime-Helpers-3#helper-3e1aa8178a082c81).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](KO-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`](KO-Runtime-Helpers-2#helper-278d1f2efa1df76b): `bridge.TradeContainer(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-tradecount"></a>
## UO.TradeCount

[Українська](UO-Topic-trade#uo-tradecount) · [Русский](RU-UO-Topic-trade#uo-tradecount) · [English](EN-UO-Topic-trade#uo-tradecount) · [Deutsch](DE-UO-Topic-trade#uo-tradecount) · [Français](FR-UO-Topic-trade#uo-tradecount) · [Italiano](IT-UO-Topic-trade#uo-tradecount) · [Español](ES-UO-Topic-trade#uo-tradecount) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradecount) · [日本語](JA-UO-Topic-trade#uo-tradecount) · [한국어](KO-UO-Topic-trade#uo-tradecount)

<a name="uo-tradecount-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.TradeCount();
```

열린 교환 창 수를 반환합니다.

<a name="uo-tradecount-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-tradecount-반환값"></a>
### 반환값

int: 0의 창 수. 이는 bool이 아닌 수량입니다. 이용 가능 여부 확인하기 > 0.

<a name="uo-tradecount-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-tradecount-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-tradecount-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.TradeCount();
UO.Print("TradeCount: " + Convert.ToString(result));
```

<a name="uo-tradecount-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-tradecount-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이전/이후 - 500 밀리초 간격의 두 개의 개별 스냅샷입니다. 일시정지는 특정 교환을 기다리지 않습니다. 판독하는 사이에 상태가 여러 번 변경될 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.TradeCount();
    await Delay(500);
    var after = UO.TradeCount();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-tradecount-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.TradeCount();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-tradecount-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-tradecount-uotradecount--uotradecount"></a>
#### `UO.TradeCount()` — `UO.TradeCount()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCount`](KO-Runtime-Helpers-4#helper-4e892098d58c7d3b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](KO-Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-tradename"></a>
## UO.TradeName

[Українська](UO-Topic-trade#uo-tradename) · [Русский](RU-UO-Topic-trade#uo-tradename) · [English](EN-UO-Topic-trade#uo-tradename) · [Deutsch](DE-UO-Topic-trade#uo-tradename) · [Français](FR-UO-Topic-trade#uo-tradename) · [Italiano](IT-UO-Topic-trade#uo-tradename) · [Español](ES-UO-Topic-trade#uo-tradename) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradename) · [日本語](JA-UO-Topic-trade#uo-tradename) · [한국어](KO-UO-Topic-trade#uo-tradename)

<a name="uo-tradename-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.TradeName(object? windowIndex);
```

교환창의 파트너 이름을 0부터 인덱스로 반환합니다.

<a name="uo-tradename-매개변수"></a>
### 매개변수

- `windowIndex` — 정수: 0부터 TradeCount()-1까지의 현재 창 인덱스. 음수 또는 누락된 인덱스는 빈 결과를 생성합니다. 이것은 serial가 아닙니다.

<a name="uo-tradename-반환값"></a>
### 반환값

string: 저장된 파트너 이름; 창/이름이 없으면 빈 문자열입니다. 컨테이너 항목 이름은 사용되지 않습니다.

<a name="uo-tradename-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-tradename-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-tradename-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.TradeName(0);
UO.Print("TradeName: " + Convert.ToString(result));
```

<a name="uo-tradename-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.TradeName(0);
UO.Print(Convert.ToString(value));
```

<a name="uo-tradename-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- total — 창 수의 스냅샷; index - 현재 인덱스/번호. 열거 예제는 아무것도 확인하지 않습니다. GetTradeContainer에서 두 번의 호출은 첫 번째 창(1)의 컨테이너(1)와 다른 사람의 컨테이너(2)를 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="uo-tradename-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "";
        }

        return UO.TradeName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-tradename-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-tradename-uotradenamewindowindex--uotradenameany"></a>
#### `UO.TradeName(windowIndex)` — `UO.TradeName(Any)`

**매개변수:** `windowIndex` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeName`](KO-Runtime-Helpers-A#helper-a38dd701b305e764).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`](KO-Runtime-Helpers-3#helper-30d163f0a3f82410): `bridge.TradeName(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-tradeopponent"></a>
## UO.TradeOpponent

[Українська](UO-Topic-trade#uo-tradeopponent) · [Русский](RU-UO-Topic-trade#uo-tradeopponent) · [English](EN-UO-Topic-trade#uo-tradeopponent) · [Deutsch](DE-UO-Topic-trade#uo-tradeopponent) · [Français](FR-UO-Topic-trade#uo-tradeopponent) · [Italiano](IT-UO-Topic-trade#uo-tradeopponent) · [Español](ES-UO-Topic-trade#uo-tradeopponent) · [繁體中文](ZH-TW-UO-Topic-trade#uo-tradeopponent) · [日本語](JA-UO-Topic-trade#uo-tradeopponent) · [한국어](KO-UO-Topic-trade#uo-tradeopponent)

<a name="uo-tradeopponent-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.TradeOpponent(object? windowIndex);
```

파트너 컨테이너의 serial을 16진수 문자열로 반환합니다. ID 문자가 아닙니다.

<a name="uo-tradeopponent-매개변수"></a>
### 매개변수

- `windowIndex` — 정수: 0부터 TradeCount()-1까지의 현재 창 인덱스. 음수 또는 누락된 인덱스는 빈 결과를 생성합니다. 이것은 serial가 아닙니다.

<a name="uo-tradeopponent-반환값"></a>
### 반환값

string: 다른 사람의 컨테이너 ID2의 16진수 serial; 창이 없으면 "0x00000000"입니다. ID 문자의 경우 GetTradeOpponent(index + 1)를 사용하세요.

<a name="uo-tradeopponent-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="uo-tradeopponent-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-tradeopponent-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.TradeOpponent(0);
UO.Print("TradeOpponent: " + Convert.ToString(result));
```

<a name="uo-tradeopponent-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.TradeOpponent(0);
UO.Print(Convert.ToString(value));
```

<a name="uo-tradeopponent-2-기타-스크립트-및-옵션---스크립트-기능"></a>
#### 2. 기타 스크립트 및 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- total — 창 수의 스냅샷; index - 현재 인덱스/번호. 열거 예제는 아무것도 확인하지 않습니다. GetTradeContainer에서 두 번의 호출은 첫 번째 창(1)의 컨테이너(1)와 다른 사람의 컨테이너(2)를 읽습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="uo-tradeopponent-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
#### 3. 모든 기능을 갖춘 완벽한 도우미 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 도우미는 전체가 제공되며 실제로 Main에서 호출됩니다. Range/ID 검사는 오류 위험을 줄이지만 여러 호출은 원자적이지 않습니다. 창은 호출 간에 변경될 수 있습니다. 작업 expectedPartner — 저장된 serial 문자; 이는 교환 가격이나 내용에 대한 리뷰가 아닙니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeOpponent(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-tradeopponent-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-tradeopponent-uotradeopponentwindowindex--uotradeopponentany"></a>
#### `UO.TradeOpponent(windowIndex)` — `UO.TradeOpponent(Any)`

**매개변수:** `windowIndex` (Any)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeOpponent`](KO-Runtime-Helpers-E#helper-e3e25cb332a4d5d1).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](KO-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](KO-Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
