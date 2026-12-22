# UO 명령 18

<a name="entry-api-uo-istrade"></a>

[Українська](UO-Commands-20#entry-api-uo-istrade) · [Русский](RU-UO-Commands-21#entry-api-uo-istrade) · [English](EN-UO-Commands-16#entry-api-uo-istrade) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istrade) · [Français](FR-UO-Commands-17#entry-api-uo-istrade) · [Italiano](IT-UO-Commands-17#entry-api-uo-istrade) · [Español](ES-UO-Commands-17#entry-api-uo-istrade) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istrade) · [日本語](JA-UO-Commands-19#entry-api-uo-istrade) · [한국어](KO-UO-Commands-18#entry-api-uo-istrade)

<a name="entry-api-uo-istrade-uoistrade"></a>
## UO.IsTrade

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-istrade-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsTrade();
```

보안 교환 창이 열려 있는지 확인합니다.

<a name="entry-api-uo-istrade-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-istrade-반환값"></a>
### 반환값

int: 1 (조건 충족) - 공개 교환이 있습니다. 0 (조건이 충족되지 않음) - 아니요.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-istrade-동작"></a>
### 동작

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade 1 숫자 창; TradeContainer/TradeOpponent/TradeName 및 모든 형태의 TradeCheck - 0 포함. 이는 이 클라이언트의 명백한 호환성입니다. 다양한 엔진의 외부 참조 서적은 서로 다른 참조 지점을 사용합니다.
- 읽기는 현재 세계의 라이브 창을 사용하여 게임 스레드에서 수행됩니다. 닫힌 창은 포함되지 않습니다. 읽기 호출은 패킷을 보내지 않으며 응답을 기다리지 않습니다. UI의 순서는 창을 열고 닫고 위로 이동할 때 바뀔 수 있습니다. 번호는 영구 식별자가 아닙니다.
- ConfirmTrade 및 해당 TradeCheck 레코드는 동의가 변경된 경우에만 패킷을 보냅니다. 다른 사람의 동의는 서버에 의해 결정됩니다. CancelTrade는 취소를 한 번 보냅니다. 1/true는 현지 상태/처리이며 교환 완료를 보장하지 않습니다. 이름과 두 계약 모두 항목의 구성이 변경되지 않았음을 증명하지 않습니다.

<a name="entry-api-uo-istrade-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-istrade-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsTrade();
UO.Print("IsTrade: " + Convert.ToString(result));
```

<a name="entry-api-uo-istrade-1-직접-읽기-또는-작업---직접-스크립트"></a>
#### 1. 직접 읽기 또는 작업 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출이 한 번 이루어지면 결과는 value/result에 저장됩니다. 0는 첫 번째 인덱스이고, 1는 첫 번째 숫자입니다(이 명령의 구문 참조). HEX는 숫자 serial를 표시합니다. Convert.ToString — 숫자 또는 문자열.

```csharp
var value = UO.IsTrade();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-istrade-2-기타-스크립트-및-옵션---스크립트-기능"></a>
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

<a name="entry-api-uo-istrade-3-모든-기능을-갖춘-완벽한-도우미---스크립트-클래스"></a>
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
<a name="entry-api-uo-istrade-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-istrade-uoistrade--uoistrade"></a>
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


<a name="entry-api-uo-istreetile"></a>

[Українська](UO-Commands-20#entry-api-uo-istreetile) · [Русский](RU-UO-Commands-21#entry-api-uo-istreetile) · [English](EN-UO-Commands-16#entry-api-uo-istreetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istreetile) · [Français](FR-UO-Commands-17#entry-api-uo-istreetile) · [Italiano](IT-UO-Commands-17#entry-api-uo-istreetile) · [Español](ES-UO-Commands-17#entry-api-uo-istreetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istreetile) · [日本語](JA-UO-Commands-19#entry-api-uo-istreetile) · [한국어](KO-UO-Commands-18#entry-api-uo-istreetile)

<a name="entry-api-uo-istreetile-uoistreetile"></a>
## UO.IsTreeTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-istreetile-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsTreeTile(object? x, object? y);
```

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

<a name="entry-api-uo-istreetile-매개변수"></a>
### 매개변수

- `x` — 현재 카드의 int X 셀; 화면 픽셀이 아닌 세계 좌표.
- `y` — 현재 카드의 int Y 셀; 화면 픽셀이 아닌 세계 좌표.

<a name="entry-api-uo-istreetile-반환값"></a>
### 반환값

숫자 플래그 int: 1 — 조건과 일치하는 개체가 발견되었습니다. 0 - 그러한 물체가 없거나 셀/카드에 접근할 수 없습니다.

<a name="entry-api-uo-istreetile-동작"></a>
### 동작

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsTreeTile: StaticFilters.IsTree에 의해 인식되는 정적/다중.
- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

<a name="entry-api-uo-istreetile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-istreetile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-istreetile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-istreetile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsTreeTile: StaticFilters.IsTree에 의해 인식되는 정적/다중.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-istreetile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istreetile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-istreetile-uoistreetilex-y--uoistreetileanyany"></a>
#### `UO.IsTreeTile(x, y)` — `UO.IsTreeTile(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTreeTile`](KO-Runtime-Helpers-6#helper-6dcd41d0b81b99cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](KO-Runtime-Helpers-8#helper-8578db0117182c4c): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswaittargetactive"></a>

[Українська](UO-Commands-20#entry-api-uo-iswaittargetactive) · [Русский](RU-UO-Commands-21#entry-api-uo-iswaittargetactive) · [English](EN-UO-Commands-16#entry-api-uo-iswaittargetactive) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Français](FR-UO-Commands-18#entry-api-uo-iswaittargetactive) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Español](ES-UO-Commands-17#entry-api-uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswaittargetactive) · [日本語](JA-UO-Commands-19#entry-api-uo-iswaittargetactive) · [한국어](KO-UO-Commands-18#entry-api-uo-iswaittargetactive)

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive"></a>
## UO.IsWaitTargetActive

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-iswaittargetactive-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.IsWaitTargetActive();
```

준비된 응답이 대상 대기열에 남아 있는지 확인합니다.

<a name="entry-api-uo-iswaittargetactive-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-iswaittargetactive-반환값"></a>
### 반환값

int 1 - 취소되지 않은 지연된 물체, 타일 또는 다음 광경의 ​​취소가 있습니다. 0 - 대기열이 비어 있습니다. 열린 커서가 없습니다. 커서 사용의 경우 TargetPresent/Targeting.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-iswaittargetactive-동작"></a>
### 동작

- 전체 클라이언트의 대기열을 읽습니다. 여러 프로시저가 동시에 실행되는 경우 각 프로시저의 응답이 고려됩니다.
- 0은 보류 중인 응답이 없음을 의미합니다. 서버에서 스킬이나 주문의 성공적인 사용을 확인하지는 않습니다.

<a name="entry-api-uo-iswaittargetactive-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-iswaittargetactive-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-iswaittargetactive-1-준비-확인---직접-스크립트"></a>
#### 1. 준비 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- WaitTargetSelf 이후 및 서버 대상 1 이전이 예상됩니다.
- CancelWaitTarget 대기열을 지웁니다. 다음 테스트는 0을 제공합니다.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-iswaittargetactive-2-응답이-소비될-때까지-제한적으로-대기---스크립트-기능"></a>
#### 2. 응답이 소비될 때까지 제한적으로 대기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 수표에는 매개변수가 없습니다. UO.Wait=50ms, 최대 20 기대치.
- 답변이 남아 있으면 취소됩니다. 서버 액션 결과에 대한 확인을 별도로 추가합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswaittargetactive-3-대기열과-시력의-차이점-표시---스크립트-클래스"></a>
#### 3. 대기열과 시력의 차이점 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 첫 번째 줄에는 지연된 응답이 표시되고 두 번째 줄에는 시력 상태가 표시됩니다.
- 커서가 없는 큐와 큐가 없는 커서가 가능합니다. 이 값은 서로 바꿔 사용할 수 없습니다.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswaittargetactive-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive--uoiswaittargetactive"></a>
#### `UO.IsWaitTargetActive()` — `UO.IsWaitTargetActive()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-78ff6b4281589647).
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](KO-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswarmode"></a>

[Українська](UO-Commands-21#entry-api-uo-iswarmode) · [Русский](RU-UO-Commands-21#entry-api-uo-iswarmode) · [English](EN-UO-Commands-16#entry-api-uo-iswarmode) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswarmode) · [Français](FR-UO-Commands-18#entry-api-uo-iswarmode) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswarmode) · [Español](ES-UO-Commands-17#entry-api-uo-iswarmode) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswarmode) · [日本語](JA-UO-Commands-19#entry-api-uo-iswarmode) · [한국어](KO-UO-Commands-18#entry-api-uo-iswarmode)

<a name="entry-api-uo-iswarmode-uoiswarmode"></a>
## UO.IsWarMode

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-iswarmode-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsWarMode(object? objID);
```

전투 자세를 확인합니다 mobile.

<a name="entry-api-uo-iswarmode-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. 인수는 필수입니다. 직접 self를 통과하세요.

<a name="entry-api-uo-iswarmode-반환값"></a>
### 반환값

int 1 - 로드됨 mobile에는 InWarMode 속성이 있습니다. int 0 - 속성이 누락되었거나 개체가 mobile가 아니거나 알 수 없거나 삭제되었습니다. 캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-iswarmode-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

<a name="entry-api-uo-iswarmode-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-iswarmode-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsWarMode("self");
UO.Print("IsWarMode: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswarmode-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- self 인수는 해당 문자를 명시적으로 선택합니다. 상태 - 1/0에만 해당됩니다.
- 캐릭터가 누구를 공격하고 있는지 알려주지 않으며 전투 모드를 켜지도 않습니다. 외부 모드 읽기는 서버에서 받은 데이터로 제한됩니다.

```csharp
var state = UO.IsWarMode("self");
if (Truth(state))
{
    UO.Print("Combat stance is active");
}
else
{
    UO.Print("Combat stance is inactive");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswarmode-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- IsNpc 제목 및 알 수 없는 개체는 제외됩니다. target은 변경되는 lasttarget에 대한 실시간 참조가 아닌 단일 serial을 저장합니다.
- 결과는 InWarMode 필드를 참조합니다. 클라이언트가 적절한 상태를 수신한 후에만 데이터가 업데이트됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsWarMode(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswarmode-3-일시-중지-전과-후의-상태-비교---스크립트-클래스"></a>
#### 3. 일시 중지 전과 후의 상태 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait(500) — 밀리초 단위로 일시 중지됩니다. 이후에는 mobile이 여전히 존재하는지 별도로 확인합니다.
- 두 이미지가 비교됩니다. 중간 변경 사항이 누락될 수 있으며 이는 서버 이벤트에 대한 지속적인 구독이 아닙니다.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsWarMode(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsWarMode(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswarmode-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-iswarmode-uoiswarmodeobjid--uoiswarmodeany"></a>
#### `UO.IsWarMode(objID)` — `UO.IsWarMode(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9a336a317d3ff622).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](KO-Runtime-Helpers-8#helper-873267b0dfd86703): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](KO-Runtime-Helpers-2#helper-2663962ee080d5f2): `WarMode()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswatertile"></a>

[Українська](UO-Commands-21#entry-api-uo-iswatertile) · [Русский](RU-UO-Commands-21#entry-api-uo-iswatertile) · [English](EN-UO-Commands-16#entry-api-uo-iswatertile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswatertile) · [Français](FR-UO-Commands-18#entry-api-uo-iswatertile) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswatertile) · [Español](ES-UO-Commands-17#entry-api-uo-iswatertile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswatertile) · [日本語](JA-UO-Commands-19#entry-api-uo-iswatertile) · [한국어](KO-UO-Commands-18#entry-api-uo-iswatertile)

<a name="entry-api-uo-iswatertile-uoiswatertile"></a>
## UO.IsWaterTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-iswatertile-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsWaterTile(object? x, object? y);
```

로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

<a name="entry-api-uo-iswatertile-매개변수"></a>
### 매개변수

- `x` — 현재 카드의 int X 셀; 화면 픽셀이 아닌 세계 좌표.
- `y` — 현재 카드의 int Y 셀; 화면 픽셀이 아닌 세계 좌표.

<a name="entry-api-uo-iswatertile-반환값"></a>
### 반환값

숫자 플래그 int: 1 — 조건과 일치하는 개체가 발견되었습니다. 0 - 그러한 물체가 없거나 셀/카드에 접근할 수 없습니다.

<a name="entry-api-uo-iswatertile-동작"></a>
### 동작

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet 또는 유효한 정적 graphic 및 플래그 IsWet가 있는 물체에 착륙합니다.
- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

<a name="entry-api-uo-iswatertile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-iswatertile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswatertile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 지도 데이터와 비교하여 셀의 특성을 확인합니다.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-iswatertile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- AnyTileAt는 로드된 셀의 TNext 체인을 우회합니다. 조건 IsWaterTile: TileData.IsWet 또는 유효한 정적 graphic 및 플래그 IsWet가 있는 물체에 착륙합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswatertile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 검사에서는 로컬 타일 데이터/필터를 설명합니다. 채굴된 자원의 가용성, 국가 간 능력, 채굴 범위 또는 서버 권한을 약속하지 않습니다.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswatertile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-iswatertile-uoiswatertilex-y--uoiswatertileanyany"></a>
#### `UO.IsWaterTile(x, y)` — `UO.IsWaterTile(Any,Any)`

**매개변수:** `x` (Any), `y` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.IsWaterTile`](KO-Runtime-Helpers-1#helper-174e3f1711c255a3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](KO-Runtime-Helpers-7#helper-7c40fe2ad071ff48): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isworldcellpassable"></a>

[Українська](UO-Commands-21#entry-api-uo-isworldcellpassable) · [Русский](RU-UO-Commands-21#entry-api-uo-isworldcellpassable) · [English](EN-UO-Commands-16#entry-api-uo-isworldcellpassable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Français](FR-UO-Commands-18#entry-api-uo-isworldcellpassable) · [Italiano](IT-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Español](ES-UO-Commands-17#entry-api-uo-isworldcellpassable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isworldcellpassable) · [日本語](JA-UO-Commands-19#entry-api-uo-isworldcellpassable) · [한국어](KO-UO-Commands-18#entry-api-uo-isworldcellpassable)

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassable"></a>
## UO.IsWorldCellPassable

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isworldcellpassable-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.IsWorldCellPassable(object? currX, object? currY, object? currZ, object? destX, object? destY, object? destZ, object? worldNum);
```

인접한 월드 셀로의 전환 하나를 확인하고 높이와 함께 통과 가능한 플래그를 반환합니다.

<a name="entry-api-uo-isworldcellpassable-매개변수"></a>
### 매개변수

- `currX` — 소스 셀의 필수 세계 X 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `currY` — 소스 셀의 필수 세계 Y 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `currZ` — 필수 초기 높이 −128..127. 이것은 층수가 아닌 세계의 높이입니다. 잘못된 높이는 거부되고 잘리지 않습니다.
- `destX` — 대상 셀의 필수 세계 X 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `destY` — 대상 셀의 필수 세계 Y 좌표입니다. 로드된 지도 내의 정수 0..65535; 이것은 검프 좌표가 아닙니다.
- `destZ` - 필수 입력 예비 Z, 일반적으로 CurrZ. 이는 var가 아닙니다. 변수가 변경되지 않고 필요한 층을 설정하지 않습니다. 결과[1]에서 계산된 높이를 읽어옵니다. 이 다리는 항상 높이를 반환합니다. Pascal 형식과의 호환성을 위해서는 인수가 필요합니다.
- `worldNum` — 필수 카드 번호: UO.WorldNum(). 알려진 치수가 있는 현재 지도만 확인됩니다. 다른 지도는 로드되지 않습니다.

<a name="entry-api-uo-isworldcellpassable-반환값"></a>
### 반환값

2개의 배열 int: [0] - 통과 가능성, 1(조건 충족), 0(조건 충족 안 됨); [1] - Z을 계산했습니다. 첫 번째 요소만 논리적입니다. 배열 자체는 true와 비교할 수 없습니다. 높이 0/음수는 허용됩니다. [0]=0의 경우 높이는 도달 가능성을 증명하지 않습니다. 인수를 거부하면 [0, CurrZ]가 반환됩니다.

<a name="entry-api-uo-isworldcellpassable-동작"></a>
### 동작

- 움직임, 문 열림, 십자선 또는 네트워크 패킷이 없습니다. 기존 로컬 지오메트리를 읽습니다. 서버는 나중에 단계를 거부할 수 있습니다. 두 요청이 서로 다른 상태를 볼 수 있습니다.
- 인접한 셀이 허용됩니다(X/Y 차이는 1 이하). 더 먼 대상, 지도 너머, 캐릭터/카드 부재 및 IsDestroyed 계산 전 거부를 제공합니다. 전체 경로를 확인하려면 GetPathArray를 사용하세요.
- 동일 유효 X/Y는 충돌 검사 없이 [1, CurrZ]를 제공합니다. 단계가 필요하지 않습니다. 이것은 새장에서 탈출하는 능력을 테스트하는 것이 아닙니다. 캐릭터의 상태와 현재 패스파인더 규칙은 인접한 단계에 영향을 미칩니다. 로드된 형상이 없으면 거부될 수 있습니다.

<a name="entry-api-uo-isworldcellpassable-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isworldcellpassable-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isworldcellpassable-1-동쪽-셀-확인---직접-스크립트"></a>
#### 1. 동쪽 셀 확인 - 직접 스크립트

**매개변수와 실행 흐름:**

- x/y/z는 시작 위치, x+1/y는 인접 셀, 여섯 번째 매개변수 z는 예비 Z, 마지막 매개변수는 현재 카드입니다. 결과[1]를 사용하기 전에 결과[0]를 확인합니다.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-2-입력-인수를-변경하지-않고-z-읽기---스크립트-기능"></a>
#### 2. 입력 인수를 변경하지 않고 Z 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 호출 후에도 proposedZ는 0로 유지됩니다. targetZ은 인수가 아닌 결과[1]에서 가져옵니다. 실패 시 예제에서는 높이에 대해 추론하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-3-전체-기능-iscellopen---스크립트-클래스"></a>
#### 3. 전체 기능 IsCellOpen - 스크립트 클래스

**매개변수와 실행 흐름:**

- Main 아래의 전체 도우미는 소스 X/Y/Z, 대상 X/Y 및 맵을 허용합니다. 필요한 여섯 번째 인수를 추가하고 배열이 아닌 int 1/0만 반환합니다. 따라서 IsCellOpen의 결과는 true와 비교할 수 있습니다. 코드는 문자를 이동하지 않습니다.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isworldcellpassable-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassablecurrx-curry-currz-destx-desty-destz-worldnum--uoisworldcellpassableanyanyanyanyanyanyany"></a>
#### `UO.IsWorldCellPassable(currX, currY, currZ, destX, destY, destZ, worldNum)` — `UO.IsWorldCellPassable(Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `currX` (Any), `currY` (Any), `currZ` (Any), `destX` (Any), `destY` (Any), `destZ` (Any), `worldNum` (Any)

**결과:** `dynamic` / `Array`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a658a6365e8b74ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](KO-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isyellowhits"></a>

[Українська](UO-Commands-21#entry-api-uo-isyellowhits) · [Русский](RU-UO-Commands-21#entry-api-uo-isyellowhits) · [English](EN-UO-Commands-16#entry-api-uo-isyellowhits) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isyellowhits) · [Français](FR-UO-Commands-18#entry-api-uo-isyellowhits) · [Italiano](IT-UO-Commands-17#entry-api-uo-isyellowhits) · [Español](ES-UO-Commands-17#entry-api-uo-isyellowhits) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isyellowhits) · [日本語](JA-UO-Commands-19#entry-api-uo-isyellowhits) · [한국어](KO-UO-Commands-18#entry-api-uo-isyellowhits)

<a name="entry-api-uo-isyellowhits-uoisyellowhits"></a>
## UO.IsYellowHits

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-isyellowhits-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.IsYellowHits(object? objID);
```

노란색 체력 바 플래그 mobile를 확인합니다.

<a name="entry-api-uo-isyellowhits-매개변수"></a>
### 매개변수

- `objID` — 특정 개체의 필수 serial/ID: int, 16진수 문자열 또는 별칭 self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse 또는 이름 AddObject. 이것은 graphic/type이 아닙니다. 지정되지 않은 이름은 0로 해석됩니다. 이 명령은 새 대상을 열지 않습니다. 인수는 필수입니다. 직접 self를 통과하세요.

<a name="entry-api-uo-isyellowhits-반환값"></a>
### 반환값

int 1 - 로드된 mobile에는 IsYellowHits 속성이 있습니다. int 0 - 속성이 누락되었거나 객체가 mobile이 아니거나 알 수 없거나 삭제되었습니다. 이는 테마 색상 IDE 또는 수량 HP이 아닌 서버/호환 플래그입니다. 플래그가 없다고 해서 취약성이 입증되는 것은 아닙니다. 서버가 보호를 다르게 나타낼 수 있습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="entry-api-uo-isyellowhits-동작"></a>
### 동작

- 로컬 클라이언트 모델을 읽습니다. 서버에 대한 요청도 없고 기다리거나 이동할 필요도 없습니다.
- 결과는 읽는 순간을 가리킨다. UO.Wait 또는 다른 작업 후에 개체와 해당 플래그가 변경될 수 있습니다.
- 이것은 테마 색상 IDE 또는 수량 HP이 아닌 서버/호환 플래그입니다. 플래그가 없다고 해서 취약성이 입증되는 것은 아닙니다. 서버가 보호를 다르게 나타낼 수 있습니다.

<a name="entry-api-uo-isyellowhits-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-isyellowhits-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.IsYellowHits("self");
UO.Print("IsYellowHits: " + Convert.ToString(result));
```

<a name="entry-api-uo-isyellowhits-1-자신의-상태를-확인하세요---직접-스크립트"></a>
#### 1. 자신의 상태를 확인하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- self 인수는 해당 문자를 명시적으로 선택합니다. 상태 - 1/0에만 해당됩니다.
- 이것은 테마 색상 IDE 또는 수량 HP이 아닌 서버/호환 플래그입니다. 플래그가 없다고 해서 취약성이 입증되는 것은 아닙니다. 서버가 보호를 다르게 나타낼 수 있습니다.

```csharp
var state = UO.IsYellowHits("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="entry-api-uo-isyellowhits-2-선택됨-확인-mobile---스크립트-기능"></a>
#### 2. 선택됨 확인 mobile - 스크립트 기능

**매개변수와 실행 흐름:**

- IsNpc 제목 및 알 수 없는 개체는 제외됩니다. target은 변경되는 lasttarget에 대한 실시간 참조가 아닌 단일 serial을 저장합니다.
- 결과는 IsYellowHits 필드를 참조합니다. 클라이언트가 적절한 상태를 수신한 후에만 데이터가 업데이트됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsYellowHits(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isyellowhits-3-일시-중지-전과-후의-상태-비교---스크립트-클래스"></a>
#### 3. 일시 중지 전과 후의 상태 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- UO.Wait(500) — 밀리초 단위로 일시 중지됩니다. 이후에는 mobile이 여전히 존재하는지 별도로 확인합니다.
- 두 이미지가 비교됩니다. 중간 변경 사항이 누락될 수 있으며 이는 서버 이벤트에 대한 지속적인 구독이 아닙니다.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsYellowHits(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsYellowHits(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isyellowhits-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-isyellowhits-uoisyellowhitsobjid--uoisyellowhitsany"></a>
#### `UO.IsYellowHits(objID)` — `UO.IsYellowHits(Any)`

**매개변수:** `objID` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-91ca3b3a37424af8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](KO-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journal"></a>

[Українська](UO-Commands-21#entry-api-uo-journal) · [Русский](RU-UO-Commands-21#entry-api-uo-journal) · [English](EN-UO-Commands-16#entry-api-uo-journal) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journal) · [Français](FR-UO-Commands-18#entry-api-uo-journal) · [Italiano](IT-UO-Commands-17#entry-api-uo-journal) · [Español](ES-UO-Commands-17#entry-api-uo-journal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journal) · [日本語](JA-UO-Commands-19#entry-api-uo-journal) · [한국어](KO-UO-Commands-18#entry-api-uo-journal)

<a name="entry-api-uo-journal-uojournal"></a>
## UO.Journal

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-journal-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.Journal(object? index);
```

현재 인덱스에 있는 줄의 텍스트를 읽고 GetFoundedText/Line*에 대한 해당 항목을 선택합니다.

<a name="entry-api-uo-journal-매개변수"></a>
### 매개변수

- `index` - 필수 int - 현재 색인: 0는 최신 줄을 의미하고, 1 - 이전 줄을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 패턴의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

<a name="entry-api-uo-journal-반환값"></a>
### 반환값

string — 문자열의 텍스트이거나 색인이 올바르지 않거나 저널이 비어 있는 경우 빈 문자열입니다. 기존 행에는 빈 텍스트가 있을 수도 있습니다. 읽은 후 LineIndex >= 0는 항목이 선택되었음을 확인합니다. 줄 수는 아닙니다.

<a name="entry-api-uo-journal-동작"></a>
### 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 직접 읽기는 ID 대안을 재설정합니다. GetFoundedTextID/FoundedParamId 뒤에는 0가 옵니다. Journal 자체는 LineCount를 다시 계산하지 않습니다.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

<a name="entry-api-uo-journal-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-journal-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Journal(0);
UO.Print("Journal: " + Convert.ToString(result));
```

<a name="entry-api-uo-journal-1-마지막-줄과-그-작성자는-직접-스크립트입니다"></a>
#### 1. 마지막 줄과 그 작성자는 직접 스크립트입니다.

**매개변수와 실행 흐름:**

- 0는 최신 라인입니다. 먼저 텍스트와 저자를 읽은 다음 결과를 표시합니다.
- Print는 메시지를 추가할 수 있습니다. 저장된 텍스트/작성자는 이전에 선택한 항목을 참조합니다.

```csharp
var text = UO.Journal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

<a name="entry-api-uo-journal-2-이전-줄이-존재하는-경우-스크립트-함수입니다"></a>
#### 2. 이전 줄이 존재하는 경우 스크립트 함수입니다.

**매개변수와 실행 흐름:**

- 1는 이전 항목이고, HighJournal는 사용 가능한 최대 인덱스입니다.
- 통화 간에 로그가 변경될 수 있습니다. 이미 발견된 행의 데이터에 대해서는 GetFoundedText를 사용하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.Journal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journal-3-문자열이-없는-것과-빈-텍스트-구별---스크립트-클래스"></a>
#### 3. 문자열이 없는 것과 빈 텍스트 구별 - 스크립트 클래스

**매개변수와 실행 흐름:**

- LineIndex=-1는 선택한 항목이 누락/삭제되었음을 의미합니다. Len(text)=0 자체는 이것을 의미하지 않습니다.
- 진단 출력이 로그에 추가될 때까지 테스트 결과를 저장합니다.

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
        var text = UO.Journal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journal-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-journal-uojournalindex--uojournalany"></a>
#### `UO.Journal(index)` — `UO.Journal(Any)`

**매개변수:** `index` (Any/Integer)

**결과:** `string` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-3#helper-3168d49df456227a).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](KO-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a name="entry-api-uo-journal-uojournalindex--uojournalinteger"></a>
#### `UO.Journal(index)` — `UO.Journal(Integer)`

**매개변수:** `index` (Any/Integer)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](KO-Runtime-Helpers-0#helper-06acf6150c9a526d).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](KO-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](KO-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalcolor"></a>

[Українська](UO-Commands-21#entry-api-uo-journalcolor) · [Русский](RU-UO-Commands-21#entry-api-uo-journalcolor) · [English](EN-UO-Commands-16#entry-api-uo-journalcolor) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalcolor) · [Français](FR-UO-Commands-18#entry-api-uo-journalcolor) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalcolor) · [Español](ES-UO-Commands-17#entry-api-uo-journalcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalcolor) · [日本語](JA-UO-Commands-19#entry-api-uo-journalcolor) · [한국어](KO-UO-Commands-18#entry-api-uo-journalcolor)

<a name="entry-api-uo-journalcolor-uojournalcolor"></a>
## UO.JournalColor

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-journalcolor-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.JournalColor(object? index);
```

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 hue 필드를 읽습니다.

<a name="entry-api-uo-journalcolor-매개변수"></a>
### 매개변수

- `index` - 필수 int - 현재 색인: 0는 최신 줄을 의미하고, 1 - 이전 줄을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 패턴의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

<a name="entry-api-uo-journalcolor-반환값"></a>
### 반환값

string - UO hue 0x0044; 색인 0x0000가 잘못된 경우. 이것은 RGB이 아닙니다.

<a name="entry-api-uo-journalcolor-동작"></a>
### 동작

- 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일치하는 텍스트 및 필드의 경우 먼저 Journal(색인)을 입력한 다음 GetFoundedText/Line*을 입력하세요. Null 값은 실제 데이터일 수 있습니다.

<a name="entry-api-uo-journalcolor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-journalcolor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.JournalColor(0);
UO.Print("JournalColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalcolor-1-새-레코드-필드---직접-스크립트"></a>
#### 1. 새 레코드 필드 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
- string - UO hue 0x0044; 색인 0x0000가 잘못된 경우. 이것은 RGB이 아닙니다.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-2-이전-레코드-필드---스크립트-기능"></a>
#### 2. 이전 레코드 필드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1는 serial=1이 아닌 이전 줄입니다.
- 검색에서 선택한 항목 GetFoundedText/Line*은 변경되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-3-다음-작업-전에-값-저장---스크립트-클래스"></a>
#### 3. 다음 작업 전에 값 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 값은 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
- 현재 줄 0을 다시 읽으려면 명령을 다시 호출하세요. 이것은 이미 다른 항목일 수 있습니다.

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
        var value = UO.JournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalcolor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-journalcolor-uojournalcolorindex--uojournalcolorinteger"></a>
#### `UO.JournalColor(index)` — `UO.JournalColor(Integer)`

**매개변수:** `index` (Integer)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalColor`](KO-Runtime-Helpers-8#helper-83a282b59164d61f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](KO-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalserial"></a>

[Українська](UO-Commands-21#entry-api-uo-journalserial) · [Русский](RU-UO-Commands-21#entry-api-uo-journalserial) · [English](EN-UO-Commands-16#entry-api-uo-journalserial) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalserial) · [Français](FR-UO-Commands-18#entry-api-uo-journalserial) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalserial) · [Español](ES-UO-Commands-17#entry-api-uo-journalserial) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalserial) · [日本語](JA-UO-Commands-19#entry-api-uo-journalserial) · [한국어](KO-UO-Commands-18#entry-api-uo-journalserial)

<a name="entry-api-uo-journalserial-uojournalserial"></a>
## UO.JournalSerial

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-journalserial-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.JournalSerial(object? index);
```

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다.

<a name="entry-api-uo-journalserial-매개변수"></a>
### 매개변수

- `index` - 필수 int - 현재 색인: 0는 최신 줄을 의미하고, 1 - 이전 줄을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 패턴의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

<a name="entry-api-uo-journalserial-반환값"></a>
### 반환값

string - serial 저자의 0x00001234; 색인 0x00000000이 잘못된 경우.

<a name="entry-api-uo-journalserial-동작"></a>
### 동작

- 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일치하는 텍스트 및 필드의 경우 먼저 Journal(색인)을 입력한 다음 GetFoundedText/Line*을 입력하세요. Null 값은 실제 데이터일 수 있습니다.

<a name="entry-api-uo-journalserial-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-journalserial-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.JournalSerial(0);
UO.Print("JournalSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalserial-1-새-레코드-필드---직접-스크립트"></a>
#### 1. 새 레코드 필드 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
- string - serial 저자의 0x00001234; 색인 0x00000000이 잘못된 경우.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-2-이전-레코드-필드---스크립트-기능"></a>
#### 2. 이전 레코드 필드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1는 serial=1이 아닌 이전 줄입니다.
- 검색에서 선택한 항목 GetFoundedText/Line*은 변경되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-3-다음-작업-전에-값-저장---스크립트-클래스"></a>
#### 3. 다음 작업 전에 값 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 값은 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
- 현재 줄 0을 다시 읽으려면 명령을 다시 호출하세요. 이것은 이미 다른 항목일 수 있습니다.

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
        var value = UO.JournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalserial-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-journalserial-uojournalserialindex--uojournalserialinteger"></a>
#### `UO.JournalSerial(index)` — `UO.JournalSerial(Integer)`

**매개변수:** `index` (Integer)

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalSerial`](KO-Runtime-Helpers-1#helper-14f838d465e5408e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](KO-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journaltimer"></a>

[Українська](UO-Commands-21#entry-api-uo-journaltimer) · [Русский](RU-UO-Commands-21#entry-api-uo-journaltimer) · [English](EN-UO-Commands-16#entry-api-uo-journaltimer) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journaltimer) · [Français](FR-UO-Commands-18#entry-api-uo-journaltimer) · [Italiano](IT-UO-Commands-17#entry-api-uo-journaltimer) · [Español](ES-UO-Commands-17#entry-api-uo-journaltimer) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journaltimer) · [日本語](JA-UO-Commands-19#entry-api-uo-journaltimer) · [한국어](KO-UO-Commands-18#entry-api-uo-journaltimer)

<a name="entry-api-uo-journaltimer-uojournaltimer"></a>
## UO.JournalTimer

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-journaltimer-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.JournalTimer(object? index);
```

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 타임스탬프 필드를 읽습니다.

<a name="entry-api-uo-journaltimer-매개변수"></a>
### 매개변수

- `index` - 필수 int - 현재 색인: 0는 최신 줄을 의미하고, 1 - 이전 줄을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 패턴의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

<a name="entry-api-uo-journaltimer-반환값"></a>
### 반환값

int — 런타임 시작부터 밀리초 단위로 레이블을 기록하며 Now()와 호환됩니다. 0 런타임 전 녹화용; -1: 잘못된 인덱스/시간. 이것은 기록의 나이도 아니고 10분의 1초 UO.Timer()도 아닙니다.

<a name="entry-api-uo-journaltimer-동작"></a>
### 동작

- 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일치하는 텍스트 및 필드의 경우 먼저 Journal(색인)을 입력한 다음 GetFoundedText/Line*을 입력하세요. Null 값은 실제 데이터일 수 있습니다.

<a name="entry-api-uo-journaltimer-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-journaltimer-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.JournalTimer(0);
UO.Print("JournalTimer: " + Convert.ToString(result));
```

<a name="entry-api-uo-journaltimer-1-새-레코드-필드---직접-스크립트"></a>
#### 1. 새 레코드 필드 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
- int — 런타임 시작부터 밀리초 단위로 레이블을 기록하며 Now()와 호환됩니다. 0 런타임 전 녹화용; -1: 잘못된 인덱스/시간. 이것은 기록의 나이도 아니고 10분의 1초 UO.Timer()도 아닙니다.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-2-이전-레코드-필드---스크립트-기능"></a>
#### 2. 이전 레코드 필드 - 스크립트 기능

**매개변수와 실행 흐름:**

- 1는 serial=1이 아닌 이전 줄입니다.
- 검색에서 선택한 항목 GetFoundedText/Line*은 변경되지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalTimer(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-3-다음-작업-전에-값-저장---스크립트-클래스"></a>
#### 3. 다음 작업 전에 값 저장 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 값은 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
- 현재 줄 0을 다시 읽으려면 명령을 다시 호출하세요. 이것은 이미 다른 항목일 수 있습니다.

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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journaltimer-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-journaltimer-uojournaltimerindex--uojournaltimerinteger"></a>
#### `UO.JournalTimer(index)` — `UO.JournalTimer(Integer)`

**매개변수:** `index` (Integer)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimer`](KO-Runtime-Helpers-0#helper-0c35a47d75a68f4f).
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](KO-Runtime-Helpers-6#helper-6f9bab2b0df7c587): `JournalEntryTime(index)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-keepgumpopen"></a>

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen"></a>
<a name="entry-api-uo-keepgumpopen-uokeepgumpopen"></a>
## UO.KeepGumpOpen

[진입점 구현](KO-Runtime-Entry-Points#entry-uo-keepgumpopen)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-signatures"></a>
<a name="entry-api-uo-keepgumpopen-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-purpose"></a>
<a name="entry-api-uo-keepgumpopen-목적"></a>
### 목적

게임 창 열린 상태 유지.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-parameters"></a>
<a name="entry-api-uo-keepgumpopen-매개변수"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `selector` | `object` | `"last"`는 마지막 서버 gump를 고르고, 없으면 마지막 논리 컨테이너를 고릅니다. `"all"`은 해당하는 모든 창이며, 0이 아닌 숫자는 gump ID 또는 컨테이너 serial입니다. 알 수 없는 창은 오류를 일으킵니다. |
| `enabled` | `bool` | `true`는 클라이언트의 거리 기반 자동 닫기만 막고 `false`는 다시 켭니다. 이 인수를 생략하면 `true`입니다. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-returns"></a>
<a name="entry-api-uo-keepgumpopen-반환값"></a>
### 반환값

`void`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-ownership"></a>
<a name="entry-api-uo-keepgumpopen-적용-범위"></a>
### 적용 범위

이 정책은 게임 세션과 구체적인 서버 창에 속하며 GUI Profile에는 속하지 않습니다. 스크립트 종료나 UI 분리 후에도 유지됩니다. 해당 명령, 창 닫기 또는 월드 초기화가 정책을 제거합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-behavior"></a>
<a name="entry-api-uo-keepgumpopen-실제-동작"></a>
### 실제 동작

세션의 논리 창 정책이 실제 클라이언트 거리 닫기 검사를 제어합니다. `all`은 이후에 열리는 해당 창에도 적용되고 개별 false는 all의 예외가 될 수 있습니다.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

서버의 닫기, 객체 삭제, 사용자의 명시적 닫기는 계속 적용됩니다. 창을 유지해도 서버 규칙을 넘어선 동작이나 최신 내용에 접근할 권한이 생기지 않습니다.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-examples"></a>
<a name="entry-api-uo-keepgumpopen-독립-실행-예제"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-chat"></a>
<a name="entry-api-uo-keepgumpopen-채팅에서-실행"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-related"></a>
<a name="entry-api-uo-keepgumpopen-관련-명령"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)


<a name="entry-api-uo-keypress"></a>

[Українська](UO-Commands-21#entry-api-uo-keypress) · [Русский](RU-UO-Commands-21#entry-api-uo-keypress) · [English](EN-UO-Commands-16#entry-api-uo-keypress) · [Deutsch](DE-UO-Commands-17#entry-api-uo-keypress) · [Français](FR-UO-Commands-18#entry-api-uo-keypress) · [Italiano](IT-UO-Commands-17#entry-api-uo-keypress) · [Español](ES-UO-Commands-17#entry-api-uo-keypress) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-keypress) · [日本語](JA-UO-Commands-19#entry-api-uo-keypress) · [한국어](KO-UO-Commands-18#entry-api-uo-keypress)

<a name="entry-api-uo-keypress-uokeypress"></a>
## UO.KeyPress

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-keypress-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

하나 이상의 가상 키 누르기를 합성합니다.

<a name="entry-api-uo-keypress-매개변수"></a>
### 매개변수

- `key` - int 가상 키 Windows, byte로 축소되었습니다. 문자열도 아니고 ID 대상도 아닙니다.
- `count` — 선택적 반복 횟수, 기본값 1. 0/음수 - 누르거나 기다리지 않습니다.
- `delay` - 마지막 버튼을 포함하여 각 버튼을 누른 후 밀리초 동안 일시 중지할 수 있습니다. 기본값은 105입니다. 브리지를 통해 전송됩니다.Wait 이 기능에 의한 추가 제한은 없습니다.

<a name="entry-api-uo-keypress-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-keypress-동작"></a>
### 동작

- Press는 모든 양식을 KeyPress로 전달합니다. KeyPress 루프 카운트 실행>0: 브리지.KeyPress(키), 브리지.Wait(지연), 카운트--. Bridge는 user32 keybd_event를 다운/업으로 보냅니다.
- 입력 포커스가 있는 개방형 그래픽 ClassicUO이 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

<a name="entry-api-uo-keypress-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-keypress-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 하나 이상의 가상 키 누르기를 합성합니다.

```csharp
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Press는 모든 양식을 KeyPress로 전달합니다. KeyPress 루프 카운트 실행>0: 브리지.KeyPress(키), 브리지.Wait(지연), 카운트--. Bridge는 user32 keybd_event를 다운/업으로 보냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="entry-api-uo-keypress-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 입력 포커스가 있는 개방형 그래픽 ClassicUO이 필요합니다. 그렇지 않으면 RequireGameInput에서 오류가 발생합니다. 클릭은 현재 인터페이스/매크로를 처리하며 서버 명령의 결과는 반환되지 않습니다.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-keypress-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**매개변수:** `key` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](KO-Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](KO-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="entry-api-uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**매개변수:** `key` (Integer), `count` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](KO-Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](KO-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="entry-api-uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**매개변수:** `key` (Integer), `count` (Integer), `delay` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](KO-Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](KO-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](KO-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lclick"></a>

[Українська](UO-Commands-21#entry-api-uo-lclick) · [Русский](RU-UO-Commands-21#entry-api-uo-lclick) · [English](EN-UO-Commands-16#entry-api-uo-lclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lclick) · [Français](FR-UO-Commands-18#entry-api-uo-lclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-lclick) · [Español](ES-UO-Commands-17#entry-api-uo-lclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lclick) · [日本語](JA-UO-Commands-19#entry-api-uo-lclick) · [한국어](KO-UO-Commands-18#entry-api-uo-lclick)

<a name="entry-api-uo-lclick-uolclick"></a>
## UO.LClick

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-lclick-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.LClick(object? x, object? y);
```

단일 마우스 클릭을 합성합니다: 왼쪽 버튼.

<a name="entry-api-uo-lclick-매개변수"></a>
### 매개변수

- `x` - int X 창 픽셀 ClassicUO, 세계 좌표 아님.
- `y` - int Y 창 픽셀 ClassicUO, 세계 좌표 아님.

<a name="entry-api-uo-lclick-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-lclick-동작"></a>
### 동작

- 브리지는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton 아래/위로 한 번 실행합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.
- 입력 포커스가 있는 열린 ClassicUO 그래픽 창이 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException을 던집니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

<a name="entry-api-uo-lclick-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-lclick-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 단일 마우스 클릭을 합성합니다: 왼쪽 버튼.

```csharp
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 브리지는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton 아래/위로 한 번 실행합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="entry-api-uo-lclick-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 입력 포커스가 있는 열린 ClassicUO 그래픽 창이 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException을 던집니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lclick-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**매개변수:** `x` (Integer), `y` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](KO-Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](KO-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ldblclick"></a>

[Українська](UO-Commands-21#entry-api-uo-ldblclick) · [Русский](RU-UO-Commands-21#entry-api-uo-ldblclick) · [English](EN-UO-Commands-16#entry-api-uo-ldblclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ldblclick) · [Français](FR-UO-Commands-18#entry-api-uo-ldblclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-ldblclick) · [Español](ES-UO-Commands-17#entry-api-uo-ldblclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-ldblclick) · [日本語](JA-UO-Commands-19#entry-api-uo-ldblclick) · [한국어](KO-UO-Commands-18#entry-api-uo-ldblclick)

<a name="entry-api-uo-ldblclick-uoldblclick"></a>
## UO.LDblClick

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-ldblclick-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.LDblClick(object? x, object? y);
```

더블 마우스 클릭을 합성합니다: 왼쪽 버튼.

<a name="entry-api-uo-ldblclick-매개변수"></a>
### 매개변수

- `x` - int X 창 픽셀 ClassicUO, 세계 좌표 아님.
- `y` - int Y 창 픽셀 ClassicUO, 세계 좌표 아님.

<a name="entry-api-uo-ldblclick-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-ldblclick-동작"></a>
### 동작

- 브리지는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton 아래/위를 두 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.
- 입력 포커스가 있는 열린 ClassicUO 그래픽 창이 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException을 던집니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

<a name="entry-api-uo-ldblclick-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-ldblclick-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 더블 마우스 클릭을 합성합니다: 왼쪽 버튼.

```csharp
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 브리지는 WarpMouse(x,y)를 호출하고 Mouse.Position 및 SDL_WarpMouseInWindow를 업데이트한 다음 MouseButton 아래/위를 두 번 업데이트합니다. 두 번 클릭 사이에는 일시 중지가 없습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="entry-api-uo-ldblclick-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 입력 포커스가 있는 열린 ClassicUO 그래픽 창이 필요합니다. 그렇지 않으면 RequireGameInput가 InvalidOperationException을 던집니다. user32 mouse_event는 Windows에서 사용할 수 있습니다. 점 아래의 버튼/개체는 현재 인터페이스에 따라 다릅니다.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ldblclick-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**매개변수:** `x` (Integer), `y` (Integer)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](KO-Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](KO-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-losoptions"></a>

[Українська](UO-Commands-21#entry-api-uo-losoptions) · [Русский](RU-UO-Commands-21#entry-api-uo-losoptions) · [English](EN-UO-Commands-16#entry-api-uo-losoptions) · [Deutsch](DE-UO-Commands-17#entry-api-uo-losoptions) · [Français](FR-UO-Commands-18#entry-api-uo-losoptions) · [Italiano](IT-UO-Commands-17#entry-api-uo-losoptions) · [Español](ES-UO-Commands-17#entry-api-uo-losoptions) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-losoptions) · [日本語](JA-UO-Commands-19#entry-api-uo-losoptions) · [한국어](KO-UO-Commands-18#entry-api-uo-losoptions)

<a name="entry-api-uo-losoptions-uolosoptions"></a>
## UO.LOSOptions

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-losoptions-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? value);
```

로컬 매개변수 마스크 LOS 런타임을 읽거나 저장합니다.

<a name="entry-api-uo-losoptions-매개변수"></a>
### 매개변수

- `value` - 선택사항 int; 인수 없음 읽기 전용. 이 스레드에서는 범위와 개별 비트가 확인되지 않습니다. 보조 byte(값 & 0xFF)은 알고리즘 1..4을 선택합니다. CheckLosCell의 부 byte의 다른 값은 3 알고리즘을 사용합니다. 알고리즘 1/2는 벽 및 통행 불가능을 차단하고, 3는 NoShoot를 추가로 차단하고, 4는 0x200로만 NoShoot를 활성화하고 0x400로만 창 장애물을 허용합니다. 비트 0x100는 선택한 알고리즘에 대해 각 대각선 빔 단계의 양쪽 측면 셀을 추가로 확인합니다. value=0는 추가 CheckLosCell/대각선 검사를 비활성화하지만 BadLocations 및 CheckWorldStep는 그대로 유지됩니다. 예를 들어 4+0x100+0x200+0x400는 세 개의 플래그로 사용자 정의를 선택합니다. setter는 정규화된 알고리즘이 아닌 원본 int을 유지합니다.

<a name="entry-api-uo-losoptions-반환값"></a>
### 반환값

int - 상태.LosOptions 녹화 가능 후. 이는 bool가 아닌 매개변수 코드/마스크이며 가시성 검사 결과도 아닙니다.

<a name="entry-api-uo-losoptions-동작"></a>
### 동작

- ExecuteClientApiCompatibility는 상태를 할당합니다. LosOptions 인수가 주어지면 동일한 필드를 반환합니다. 호출은 CheckLOS를 실행하지 않으며 벽을 확인하지 않습니다.
- 설정은 런타임에 속합니다. 서버 가시성을 보장하지 않으며 장애물을 통과하는 방법도 아닙니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.
- 사소한 byte(값 & 0xFF)은 알고리즘 1..4을 선택합니다. CheckLosCell의 부 byte의 다른 값은 3 알고리즘을 사용합니다. 알고리즘 1/2는 벽 및 통행 불가능을 차단하고, 3는 추가로 NoShoot, 4는 0x200에서만 NoShoot를 활성화하고 0x400에서만 창 장애물을 허용합니다. 비트 0x100는 선택한 알고리즘에 대해 각 대각선 빔 단계의 양쪽 측면 셀을 추가로 확인합니다. value=0는 추가 CheckLosCell/대각선 검사를 비활성화하지만 BadLocations 및 CheckWorldStep는 그대로 유지됩니다. 예를 들어 4+0x100+0x200+0x400는 세 개의 플래그로 사용자 정의를 선택합니다. setter는 정규화된 알고리즘이 아닌 원본 int을 유지합니다.
- 0이 아닌 길이의 빔은 현재 로드된 _world.Map/World.Map만 읽습니다. CheckWorldStep를 통해 WorldNum == _world.MapIndex 및 라이브 Player.Pathfinder가 필요합니다. 다른 패싯은 로드되거나 요청되지 않습니다. 지도/캐릭터/패스파인더가 없거나 해당 단계를 사용할 수 없습니다. - 0. 동일한 X/Y를 제외하면 전체 세포 주기를 건너뜁니다. 0..65535의 X/Y, 0..255의 WorldNum 및 abs(Zfrom-Zto)<=20는 로드된 카드가 없거나 다른 카드 번호를 사용해도 1를 반환합니다. 이는 기하학이나 도달 가능성에 대한 증거가 아닙니다. 결과는 LOS 서버 솔루션이 아닌 로컬입니다.
- CheckLosCell는 한 셀의 로드된 Land/Static/Multi/Item을 우회합니다. ABS(rayZ-land.Z)<=20에 있는 통과할 수 없는 토지 블록. 정적/다중/항목 플래그는 범위 타일에서만 유효합니다.Z-2 .. 타일.Z+max(1,Height)+2; 허용되는 사용자 정의 창은 Wall/Impassable/NoShoot가 선택될 때까지 건너뜁니다. 빔 X/Y는 Bresenham을 사용하며 최대 4096 단계입니다. Z는 표면 CheckWorldStep에서 가져오며 Zto에 보간되지 않고 최종 높이 공차는 20입니다.

<a name="entry-api-uo-losoptions-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-losoptions-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-losoptions-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 로컬 매개변수 마스크 LOS 런타임을 읽거나 저장합니다.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="entry-api-uo-losoptions-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteClientApiCompatibility는 상태를 할당합니다. LosOptions 인수가 주어지면 동일한 필드를 반환합니다. 호출은 CheckLOS를 실행하지 않으며 벽을 확인하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="entry-api-uo-losoptions-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 설정은 런타임에 속합니다. 서버 가시성을 보장하지 않으며 장애물을 통과하는 방법도 아닙니다.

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-losoptions-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-losoptions-uolosoptions--uolosoptions"></a>
#### `UO.LOSOptions()` — `UO.LOSOptions()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a name="entry-api-uo-losoptions-uolosoptionsvalue--uolosoptionsany"></a>
#### `UO.LOSOptions(value)` — `UO.LOSOptions(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastgump"></a>

[Українська](UO-Commands-21#entry-api-uo-lastgump) · [Русский](RU-UO-Commands-21#entry-api-uo-lastgump) · [English](EN-UO-Commands-16#entry-api-uo-lastgump) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastgump) · [Français](FR-UO-Commands-18#entry-api-uo-lastgump) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastgump) · [Español](ES-UO-Commands-17#entry-api-uo-lastgump) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastgump) · [日本語](JA-UO-Commands-19#entry-api-uo-lastgump) · [한국어](KO-UO-Commands-18#entry-api-uo-lastgump)

<a name="entry-api-uo-lastgump-uolastgump"></a>
## UO.LastGump

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-lastgump-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.LastGump(object? identifier);
dynamic UO.LastGump(object? identifier, object? key);
```

선택한 서버 Gump의 한 필드를 읽습니다. 이 스크립트에 의해 선택된 창이나 현재 목록의 마지막 요소를 사용합니다.

<a name="entry-api-uo-lastgump-매개변수"></a>
### 매개변수

- `identifier` - string 대소문자를 구분하지 않습니다. 지원되는 모든 값과 결과 유형은 반품 섹션에 나열되어 있습니다. 알 수 없는 이름은 빈 문자열을 반환합니다.
- `key` - 선택 사항 int, 기본값 - 1. 버튼/텍스트/object/명령의 경우 0로 색인을 생성하세요. 이것은 ID 제어가 아닙니다. 음수 인덱스와 범위를 벗어나면 버튼의 경우 0이 되고 텍스트 필드의 경우 빈 문자열이 표시됩니다. 다른 식별자는 키를 사용하지 않습니다.

<a name="entry-api-uo-lastgump-반환값"></a>
### 반환값

결과 유형은 식별자에 따라 다릅니다. int: Buttonlen — 일반 버튼 수; 버튼 — 인덱스 키별 ButtonID입니다. textlen — 사용 가능한 텍스트 요소 수; injid — 현재 창 인덱스; 회신 — 0 (응답 내역은 저장되지 않습니다); inclient — 발견된 라이브 창의 경우 1, 없는 경우 0; objectcount - 중첩된 컨트롤을 포함한 라이브 컨트롤의 수입니다. string: serial 및 gumpid - 16진수 문자열 0xXXXXXXXX; text — 인덱스 키의 요소 텍스트입니다. object — 컨트롤 유형 이름; 명령 — 컨트롤에 대한 설명(유형, 페이지, ID, 좌표, 크기 및 지원되는 필드) 창이 없으면 숫자 식별자는 0를 제공하고 문자열 식별자는 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 색인입니다. 0 자체만으로는 창이 없음을 증명하지 않습니다. 이것은 Array나 Pascal TGumpInfo가 아닙니다.

<a name="entry-api-uo-lastgump-동작"></a>
### 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- SelectGump/InfoGump는 현재 런타임에서만 선택한 창을 지정합니다. 선택한 창이 닫히면 현재 목록의 마지막 항목이 사용됩니다. 이는 반드시 가장 최근 항목일 필요는 없습니다.
- textlen/text는 서버 패키지의 원래 문자열 풀이 아닌 사용 가능한 텍스트 컨트롤을 참조합니다. object/command는 라이브 컨트롤의 전체 트리를 나타냅니다. 다른 목록의 인덱스는 혼합될 수 없습니다.
- 각 호출은 현재 상태를 개별적으로 읽습니다. 일치하는 serial, GumpID 및 목록의 경우 GetGumpInfo를 사용하세요.

<a name="entry-api-uo-lastgump-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-lastgump-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastgump-1-선택한-창의-id-읽기---직접-스크립트"></a>
#### 1. 선택한 창의 ID 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- gumpid 및 serial는 이미 16진수로 형식화된 문자열을 반환합니다. 추가 16진수가 필요하지 않습니다. 빈 줄은 읽을 때 창이 없음을 의미합니다.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="entry-api-uo-lastgump-2-buttonid-열거---스크립트-함수"></a>
#### 2. ButtonID 열거 - 스크립트 함수

**매개변수와 실행 흐름:**

- Buttonlen — 버튼 수; i는 0부터 count-1까지의 행 인덱스입니다. 버튼 - 그래픽이나 색인이 아닌 답변용 ID입니다. 창을 변경할 때 목록을 다시 읽으십시오.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lastgump-3-선택-후-텍스트-읽기---스크립트-클래스"></a>
#### 3. 선택 후 텍스트 읽기 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 0x12345678는 GumpID/serial의 예입니다. ID를 원하는 형식으로 바꾸세요. key=0인 텍스트는 사용 가능한 첫 번째 텍스트 컨트롤을 읽습니다. 이것은 버튼과 다른 목록입니다.
- SelectGump는 지정된 창이 없다고 보고하지만 후속 읽기를 차단하지 않습니다. 필요한 경우 반환된 gumpid를 별도로 확인하세요.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastgump-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-lastgump-uolastgumpidentifier--uolastgumpstring"></a>
#### `UO.LastGump(identifier)` — `UO.LastGump(String)`

**매개변수:** `identifier` (String)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-4#helper-401e20bd202fb9a7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a name="entry-api-uo-lastgump-uolastgumpidentifier-key--uolastgumpstringinteger"></a>
#### `UO.LastGump(identifier, key)` — `UO.LastGump(String,Integer)`

**매개변수:** `identifier` (String), `key` (Integer)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](KO-Runtime-Helpers-7#helper-7961ca739090ec56).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](KO-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](KO-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastjournalmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastjournalmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastjournalmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastjournalmessage) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastjournalmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastjournalmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastjournalmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastjournalmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastjournalmessage)

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage"></a>
## UO.LastJournalMessage

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-lastjournalmessage-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.LastJournalMessage();
```

최신 로컬 로그 항목의 텍스트를 읽습니다.

<a name="entry-api-uo-lastjournalmessage-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-lastjournalmessage-반환값"></a>
### 반환값

string — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 텍스트가 포함된 경우 빈 문자열입니다.

<a name="entry-api-uo-lastjournalmessage-동작"></a>
### 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에서 단일 항목의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 잘못된 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- Journal(0)과 동일한 방식으로 Line* 선택 및 필드를 업데이트합니다.

<a name="entry-api-uo-lastjournalmessage-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-lastjournalmessage-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.LastJournalMessage();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastjournalmessage-1-텍스트-읽기-및-저장---직접-스크립트"></a>
#### 1. 텍스트 읽기 및 저장 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. text는 현재 마지막 줄을 복사합니다.
- 읽은 후 인쇄된 내용 자체가 마지막 메시지가 될 수 있습니다.

```csharp
var text = UO.LastJournalMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastjournalmessage-2-하위-문자열-확인---스크립트-기능"></a>
#### 2. 하위 문자열 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindText는 1 또는 0의 위치를 ​​반환합니다. 마지막 줄만 확인됩니다.
- 전체 로그를 검색하려면 InJournal를 사용하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastJournalMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastjournalmessage-3-검색결과와-비교---스크립트-클래스"></a>
#### 3. 검색결과와 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 일치하는 항목은 최신 항목을 읽을 때까지 저장되므로 새 선택 항목으로 변경되지 않습니다.
- 마지막 메시지는 발견된 메시지와 다를 수 있습니다. 발견 > 0는 검색 성공을 의미합니다.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastjournalmessage-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage--uolastjournalmessage"></a>
#### `UO.LastJournalMessage()` — `UO.LastJournalMessage()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-9262b63927d260f2).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](KO-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastmessage) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lastmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastmessage)

<a name="entry-api-uo-lastmessage-uolastmessage"></a>
## UO.LastMessage

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-lastmessage-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.LastMessage();
```

최신 로컬 로그 항목의 텍스트를 읽습니다.

<a name="entry-api-uo-lastmessage-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-lastmessage-반환값"></a>
### 반환값

string — 새 항목의 텍스트입니다. 로그가 없거나 항목 자체에 빈 텍스트가 포함된 경우 빈 문자열입니다.

<a name="entry-api-uo-lastmessage-동작"></a>
### 동작

- 이 getter는 새 항목을 읽지만 이전 선택 항목인 GetFoundedText/Line*을 유지합니다. 마지막 항목을 선택하려면 LastJournalMessage 또는 Journal(0)를 사용하세요.
- 기본 디렉터리: https://forum.yoko.com.ua/viewtopic.php?p=27633.

<a name="entry-api-uo-lastmessage-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-lastmessage-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.LastMessage();
UO.Print("LastMessage: " + Convert.ToString(result));
```

<a name="entry-api-uo-lastmessage-1-텍스트-읽기-및-저장---직접-스크립트"></a>
#### 1. 텍스트 읽기 및 저장 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. text는 현재 마지막 줄을 복사합니다.
- 읽은 후 인쇄된 내용 자체가 마지막 메시지가 될 수 있습니다.

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastmessage-2-하위-문자열-확인---스크립트-기능"></a>
#### 2. 하위 문자열 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- FindText는 1 또는 0의 위치를 ​​반환합니다. 마지막 줄만 확인됩니다.
- 전체 로그를 검색하려면 InJournal를 사용하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastmessage-3-검색결과와-비교---스크립트-클래스"></a>
#### 3. 검색결과와 비교 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 일치하는 항목은 최신 항목을 읽을 때까지 저장되므로 새 선택 항목으로 변경되지 않습니다.
- 마지막 메시지는 발견된 메시지와 다를 수 있습니다. 발견 > 0는 검색 성공을 의미합니다.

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
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastmessage-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-lastmessage-uolastmessage--uolastmessage"></a>
#### `UO.LastMessage()` — `UO.LastMessage()`

**매개변수:** 매개변수가 없습니다.

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastMessage`](KO-Runtime-Helpers-F#helper-fee22eee2bf104fb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`](KO-Runtime-Helpers-1#helper-11649e9542d02552): `bridge.LastMessage()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => bridge.LastMessage();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatus"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatus) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatus) · [English](EN-UO-Commands-16#entry-api-uo-laststatus) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatus) · [Français](FR-UO-Commands-18#entry-api-uo-laststatus) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatus) · [Español](ES-UO-Commands-17#entry-api-uo-laststatus) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatus) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatus) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatus)

<a name="entry-api-uo-laststatus-uolaststatus"></a>
## UO.LastStatus

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-laststatus-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.LastStatus();
```

클라이언트가 상태를 수락한 마지막 개체의 serial를 반환합니다.

<a name="entry-api-uo-laststatus-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-laststatus-반환값"></a>
### 반환값

int는 32 비트 serial이며, type도 아니고 논리적 결과도 아닙니다. 0: 아직 승인된 상태가 없거나 월드가 클리어되었습니다. 가장 중요한 비트가 유지됩니다. 음수는 serial를 나타낼 수도 있습니다. != 0를 확인하세요. > 0이 아니고 == true가 아닙니다.

<a name="entry-api-uo-laststatus-동작"></a>
### 동작

- 매개변수가 없습니다. 읽기는 패킷을 보내거나 창을 열거나 응답을 기다리지 않습니다. UO.GetStatus(id), RequestStats 및 UpdateObject는 데이터만 요청합니다. 전송은 변경되지 않습니다 LastStatus.
- 수신된 패키지 0x11는 모든 스크립트에 대해 serial 및 클라이언트에 알려진 X/Y를 World에 함께 저장합니다. 알 수 없거나 파괴된 개체 및 불완전한 기본 패키지는 항목을 대체하지 않습니다. 다른 객체의 후속 패키지가 이를 대체할 수 있습니다.
- X/Y는 현재 위치가 아닌 수신 당시 엔터티의 스냅샷입니다. mobile의 경우 이는 월드 셀입니다. 컨테이너 내부 항목의 경우 이는 내용의 좌표가 될 수 있습니다. 상태 패키지 자체는 X/Y를 전송하지 않습니다. 수신 후 물체를 이동/제거해도 이미지는 변경되지 않습니다. World.Clear가 재설정됩니다. 기존 지형지물의 현재 좌표를 보려면 GetX/GetY를 사용하세요.
- 개별 호출은 원자적 스냅샷을 형성하지 않습니다. 서버는 그들 사이의 기록을 업데이트할 수 있습니다. 동등성 serial은 귀하의 쿼리에 대한 새로운 답변을 구체적으로 증명하지 않습니다. 괄호가 없는 laststatus는 스크립트가 변수로 재정의하지 않은 경우 라이브 내장 값입니다. UO.LastStatus()는 등록된 기능입니다.

<a name="entry-api-uo-laststatus-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-laststatus-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.LastStatus();
UO.Print("LastStatus: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatus-1-마지막-값-읽기---직접-스크립트"></a>
#### 1. 마지막 값 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번 읽혀집니다. serial의 경우 HEX는 편리한 16진수 표기법을 유지합니다. 좌표 Convert.ToString의 경우 숫자를 인쇄합니다. 호출은 개체를 선택하지 않습니다.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-laststatus-2-상태-쿼리-및-알려진-데이터-읽기---스크립트-기능"></a>
#### 2. 상태 쿼리 및 알려진 데이터 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 제목 — serial self. 500는 밀리초 단위의 일시 중지이며 예시로만 선택되었습니다. 이는 답변을 보장하지 않습니다. 현재 레코드가 표시되며, 이는 오래되었거나 다른 개체에 속할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatus-3-전체-도우미-readsavedstatus---스크립트-클래스"></a>
#### 3. 전체 도우미 ReadSavedStatus - 스크립트 클래스

**매개변수와 실행 흐름:**

- expectedId - serial, 메인에 저장됨. 도우미는 아래에 완전히 정의되어 있습니다. -1는 선택한 항목이 더 이상 존재하지 않으며 명령 자체의 결과가 아님을 의미합니다. 검사 전/후는 객체가 섞이는 위험을 줄여주지만, 동일한 serial를 업데이트할 때 원자성을 보장하지는 않습니다.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatus-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-laststatus-uolaststatus--uolaststatus"></a>
#### `UO.LastStatus()` — `UO.LastStatus()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-4#helper-4229dc78479af25d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](KO-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusx"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusx) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusx) · [English](EN-UO-Commands-17#entry-api-uo-laststatusx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusx) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusx) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusx) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusx) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusx) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusx)

<a name="entry-api-uo-laststatusx-uolaststatusx"></a>
## UO.LastStatusX

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-laststatusx-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.LastStatusX();
```

마지막으로 승인된 상태 객체의 저장된 X 좌표를 반환합니다.

<a name="entry-api-uo-laststatusx-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-laststatusx-반환값"></a>
### 반환값

int은 X의 저장된 좌표이며, 상태창의 픽셀도 아니고 bool도 아닙니다. 첫 번째 상태 전 또는 월드 클리어 후 - 0; 좌표 0 자체도 허용됩니다. 누락된 항목을 구별하려면 UO.LastStatus()를 확인하세요.

<a name="entry-api-uo-laststatusx-동작"></a>
### 동작

- 매개변수가 없습니다. 읽기는 패킷을 보내거나 창을 열거나 응답을 기다리지 않습니다. UO.GetStatus(id), RequestStats 및 UpdateObject는 데이터만 요청합니다. 전송은 변경되지 않습니다 LastStatus.
- 수신된 패키지 0x11는 모든 스크립트에 대해 serial 및 클라이언트에 알려진 X/Y를 World에 함께 저장합니다. 알 수 없거나 파괴된 개체 및 불완전한 기본 패키지는 항목을 대체하지 않습니다. 다른 객체의 후속 패키지가 이를 대체할 수 있습니다.
- X/Y는 현재 위치가 아닌 수신 당시 엔터티의 스냅샷입니다. mobile의 경우 이는 월드 셀입니다. 컨테이너 내부 항목의 경우 이는 내용의 좌표가 될 수 있습니다. 상태 패키지 자체는 X/Y를 전송하지 않습니다. 수신 후 물체를 이동/제거해도 이미지는 변경되지 않습니다. World.Clear가 재설정됩니다. 기존 지형지물의 현재 좌표를 보려면 GetX/GetY를 사용하세요.
- 개별 호출은 원자적 스냅샷을 형성하지 않습니다. 서버는 그들 사이의 기록을 업데이트할 수 있습니다. 동등성 serial은 귀하의 쿼리에 대한 새로운 답변을 구체적으로 증명하지 않습니다. 괄호가 없는 laststatus는 스크립트가 변수로 재정의하지 않은 경우 라이브 내장 값입니다. UO.LastStatus()는 등록된 기능입니다.

<a name="entry-api-uo-laststatusx-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-laststatusx-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.LastStatusX();
UO.Print("LastStatusX: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusx-1-마지막-값-읽기---직접-스크립트"></a>
#### 1. 마지막 값 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번 읽혀집니다. serial의 경우 HEX는 편리한 16진수 표기법을 유지합니다. 좌표 Convert.ToString의 경우 숫자를 인쇄합니다. 호출은 개체를 선택하지 않습니다.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusx-2-상태-쿼리-및-알려진-데이터-읽기---스크립트-기능"></a>
#### 2. 상태 쿼리 및 알려진 데이터 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 제목 — serial self. 500는 밀리초 단위의 일시 중지이며 예시로만 선택되었습니다. 이는 답변을 보장하지 않습니다. 현재 레코드가 표시되며, 이는 오래되었거나 다른 개체에 속할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusx-3-전체-도우미-readsavedstatus---스크립트-클래스"></a>
#### 3. 전체 도우미 ReadSavedStatus - 스크립트 클래스

**매개변수와 실행 흐름:**

- expectedId - serial, 메인에 저장됨. 도우미는 아래에 완전히 정의되어 있습니다. -1는 선택한 항목이 더 이상 존재하지 않으며 명령 자체의 결과가 아님을 의미합니다. 검사 전/후는 객체가 섞이는 위험을 줄여주지만, 동일한 serial를 업데이트할 때 원자성을 보장하지는 않습니다.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusx-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-laststatusx-uolaststatusx--uolaststatusx"></a>
#### `UO.LastStatusX()` — `UO.LastStatusX()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusX`](KO-Runtime-Helpers-5#helper-5a7c58019c9a3e56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](KO-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int LastStatusX() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusy"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusy) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusy) · [English](EN-UO-Commands-17#entry-api-uo-laststatusy) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusy) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusy) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusy) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusy) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusy) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusy) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusy)

<a name="entry-api-uo-laststatusy-uolaststatusy"></a>
## UO.LastStatusY

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-laststatusy-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.LastStatusY();
```

마지막으로 승인된 상태 객체의 저장된 Y 좌표를 반환합니다.

<a name="entry-api-uo-laststatusy-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-laststatusy-반환값"></a>
### 반환값

int은 Y의 저장된 좌표이며, 상태창의 픽셀도 아니고 bool도 아닙니다. 첫 번째 상태 전 또는 월드 클리어 후 - 0; 좌표 0 자체도 허용됩니다. 누락된 항목을 구별하려면 UO.LastStatus()를 확인하세요.

<a name="entry-api-uo-laststatusy-동작"></a>
### 동작

- 매개변수가 없습니다. 읽기는 패킷을 보내거나 창을 열거나 응답을 기다리지 않습니다. UO.GetStatus(id), RequestStats 및 UpdateObject는 데이터만 요청합니다. 전송은 변경되지 않습니다 LastStatus.
- 수신된 패키지 0x11는 모든 스크립트에 대해 serial 및 클라이언트에 알려진 X/Y를 World에 함께 저장합니다. 알 수 없거나 파괴된 개체 및 불완전한 기본 패키지는 항목을 대체하지 않습니다. 다른 객체의 후속 패키지가 이를 대체할 수 있습니다.
- X/Y는 현재 위치가 아닌 수신 당시 엔터티의 스냅샷입니다. mobile의 경우 이는 월드 셀입니다. 컨테이너 내부 항목의 경우 이는 내용의 좌표가 될 수 있습니다. 상태 패키지 자체는 X/Y를 전송하지 않습니다. 수신 후 물체를 이동/제거해도 이미지는 변경되지 않습니다. World.Clear가 재설정됩니다. 기존 지형지물의 현재 좌표를 보려면 GetX/GetY를 사용하세요.
- 개별 호출은 원자적 스냅샷을 형성하지 않습니다. 서버는 그들 사이의 기록을 업데이트할 수 있습니다. 동등성 serial은 귀하의 쿼리에 대한 새로운 답변을 구체적으로 증명하지 않습니다. 괄호가 없는 laststatus는 스크립트가 변수로 재정의하지 않은 경우 라이브 내장 값입니다. UO.LastStatus()는 등록된 기능입니다.

<a name="entry-api-uo-laststatusy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-laststatusy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.LastStatusY();
UO.Print("LastStatusY: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusy-1-마지막-값-읽기---직접-스크립트"></a>
#### 1. 마지막 값 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 값은 한 번 읽혀집니다. serial의 경우 HEX는 편리한 16진수 표기법을 유지합니다. 좌표 Convert.ToString의 경우 숫자를 인쇄합니다. 호출은 개체를 선택하지 않습니다.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusy-2-상태-쿼리-및-알려진-데이터-읽기---스크립트-기능"></a>
#### 2. 상태 쿼리 및 알려진 데이터 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 제목 — serial self. 500는 밀리초 단위의 일시 중지이며 예시로만 선택되었습니다. 이는 답변을 보장하지 않습니다. 현재 레코드가 표시되며, 이는 오래되었거나 다른 개체에 속할 수 있습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusy-3-전체-도우미-readsavedstatus---스크립트-클래스"></a>
#### 3. 전체 도우미 ReadSavedStatus - 스크립트 클래스

**매개변수와 실행 흐름:**

- expectedId - serial, 메인에 저장됨. 도우미는 아래에 완전히 정의되어 있습니다. -1는 선택한 항목이 더 이상 존재하지 않으며 명령 자체의 결과가 아님을 의미합니다. 검사 전/후는 객체가 섞이는 위험을 줄여주지만, 동일한 serial를 업데이트할 때 원자성을 보장하지는 않습니다.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-laststatusy-uolaststatusy--uolaststatusy"></a>
#### `UO.LastStatusY()` — `UO.LastStatusY()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusY`](KO-Runtime-Helpers-B#helper-b61438d97552e9e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](KO-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int LastStatusY() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststepquseddoor"></a>

<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-c-시그니처"></a>
<a name="entry-api-uo-laststepquseddoor-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? value);
```

마지막 StepQ 명령의 도어 열기 시도 플래그를 읽거나 수동으로 변경합니다.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-매개변수"></a>
<a name="entry-api-uo-laststepquseddoor-매개변수"></a>
### 매개변수

- `value` — 선택적 정수. 정확히 이 숫자는 인수와 함께 저장됩니다. 인수가 없으면 읽기가 수행됩니다.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-반환값"></a>
<a name="entry-api-uo-laststepquseddoor-반환값"></a>
### 반환값

int — 저장된 표시. 일반적인 StepQ는 이를 0로 재설정하고 moveOpenDoor가 활성화되면 TryOpenDoorForStep의 결과를 기록합니다. 시도가 감지되면 1, 그렇지 않으면 0입니다. 수동 양식에서는 다른 번호를 허용합니다. 이것은 serial 문이나 열림 확인이 아닙니다.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-동작"></a>
<a name="entry-api-uo-laststepquseddoor-동작"></a>
### 동작

- 검사는 서버에서 도어 상태를 읽지 않습니다. 대체 호출 OpenDoor은 0 표시를 변경하지 않습니다.
- 접속/내구력으로 인해 StepQ가 조기에 실패할 경우 아직 재설정이 이루어지지 않아 이전 값이 그대로 유지될 수 있습니다.
- 이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다. 독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-독립-실행-c-스크립트"></a>
<a name="entry-api-uo-laststepquseddoor-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-간단한-예제"></a>
<a name="entry-api-uo-laststepquseddoor-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-1-읽기-표시---직접-스크립트"></a>
<a name="entry-api-uo-laststepquseddoor-1-읽기-표시---직접-스크립트"></a>
#### 1. 읽기 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으면 저장된 숫자를 읽습니다.
- UseObject에 ID처럼 사용하지 마세요.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-2-단계를-시도하기-전에-재설정---스크립트-기능"></a>
<a name="entry-api-uo-laststepquseddoor-2-단계를-시도하기-전에-재설정---스크립트-기능"></a>
#### 2. 단계를 시도하기 전에 재설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- value=0 이전 표시를 지웁니다. 방향=2 — E; 실행=false.
- StepQ 결과와 도어마크는 다른 의미를 가지고 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-3-저장-및-복원-표시---스크립트-클래스"></a>
<a name="entry-api-uo-laststepquseddoor-3-저장-및-복원-표시---스크립트-클래스"></a>
#### 3. 저장 및 복원 표시 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이전 — 저장된 값.
- 수동 복구는 도어에 대해 어떤 작업도 수행하지 않습니다.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-명령-구현"></a>
<a name="entry-api-uo-laststepquseddoor-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
#### `UO.LastStepQUsedDoor()` — `UO.LastStepQUsedDoor()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
#### `UO.LastStepQUsedDoor(value)` — `UO.LastStepQUsedDoor(Any)`

**매개변수:** `value` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-laststepquseddoor-uo-move"></a>


<a name="entry-api-uo-lasttarget"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttarget) · [Русский](RU-UO-Commands-21#entry-api-uo-lasttarget) · [English](EN-UO-Commands-17#entry-api-uo-lasttarget) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttarget) · [Français](FR-UO-Commands-18#entry-api-uo-lasttarget) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttarget) · [Español](ES-UO-Commands-18#entry-api-uo-lasttarget) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttarget) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttarget) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttarget)

<a name="entry-api-uo-lasttarget-uolasttarget"></a>
## UO.LastTarget

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-lasttarget-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.LastTarget();
```

마지막으로 저장된 대상 객체의 serial를 읽어옵니다.

<a name="entry-api-uo-lasttarget-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-lasttarget-반환값"></a>
### 반환값

int - serial/ID, type도 아니고 bool도 아닙니다. 0은 목표 객체가 없음을 의미합니다. 지상 및 정적에도 serial 0가 있지만 좌표는 저장할 수 있습니다. 모든 32 비트가 유지됩니다. 0이 아닌 ID를 확인하려면 > 0 또는 == true가 아닌 != 0을 사용하세요.

<a name="entry-api-uo-lasttarget-동작"></a>
### 동작

- 매개변수가 없습니다. 조준경을 켜지 않으며, 새로운 대상을 선택하지 않으며, 공격하거나 패킷을 보내지 않습니다. LastTarget는 LastAttack 및 LastStatus와 다릅니다. 일반적인 선택 self는 마지막 대상을 대체하지 않습니다. 명시적인 ClientMarkChar로 변경할 수 있습니다.
- SetEntity에는 알려진 엔터티가 보존됩니다.X/Y; 컨테이너에 있는 항목의 경우 이는 내용의 좌표가 될 수 있습니다. SetLand/SetStatic 선택한 지점의 X/Y 세상을 구하세요. 이후에 개체를 이동/제거해도 저장된 좌표는 변경되지 않습니다. 현재 위치는 GetX/GetY(serial)를 사용하세요.
- Clear 및 World.Clear 클리어 녹음(스크립트가 저장될 때 포함). 명시적 설정의 알 수 없는 serial는 이전 X/Y를 상속하지 않으며 0가 됩니다. 이는 대상이 서버에 존재함을 보장하지 않습니다.
- 별도의 명령으로 serial 및 X/Y를 읽는 것은 원자적이지 않습니다. 대상 객체의 경우 LastTile는 네트워크 X/Y=65535를 저장합니다. 이는 저장된 개체 위치가 아닙니다. 접지/정적 LastTile(1)/(2) 읽기 선택 X/Y. 괄호가 없는 lasttarget는 변수로 재정의되지 않는 한 내장된 실시간 값입니다.
- World.Clear 호출 ClearWorldState: 활성 콜백, 저장된 대상 및 재생 패킷을 재설정합니다. 정상적인 재설정은 기록을 저장합니다. 내부 TargetLast는 저장된 패킷을 활성 서버 대상에만 보냅니다. 기록이 없거나 로컬 콜백의 경우 아무것도 보내지 않고 대상을 저장합니다. 활성 클라이언트 콜백은 취소로 null를 한 번 수신합니다. 응답이 비어 있으면 ClientTargetResponsePresent는 1가 됩니다. 완료된 선택은 다시 알림을 받지 않습니다.

<a name="entry-api-uo-lasttarget-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-lasttarget-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttarget-1-저장된-값-읽기---직접-스크립트"></a>
#### 1. 저장된 값 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 명령의 유일한 결과입니다. HEX는 ID, Convert를 표시합니다.ToString는 좌표입니다. 호출에서는 아무것도 선택되지 않습니다.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-lasttarget-2-저장된-위치와-현재-위치-비교---스크립트-기능"></a>
#### 2. 저장된 위치와 현재 위치 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- id — 저장됨 serial. Exists는 GetX/GetY 이전에 객체가 있는지 확인합니다. 저장된 좌표와 현재 좌표가 다를 수 있습니다. serial=0를 사용하면 예제에서는 선택한 점을 인쇄하지만 0 자체에서는 해당 점이 선택되었음을 증명하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttarget-3-전체-도우미-readtargetvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 ReadTargetValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소/최대는 API 매개변수가 아닌 어시스턴트 결과의 허용 가능한 범위를 지정합니다. 어시스턴트는 완전히 정의되어 있습니다. -1는 자체적으로 범위를 벗어났다는 신호입니다. ID의 경우 검사에서는 범위 대신 최상위 비트를 포함하여 0이 아닌 모든 serial를 저장합니다.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttarget-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-lasttarget-uolasttarget--uolasttarget"></a>
#### `UO.LastTarget()` — `UO.LastTarget()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-943919f6cf2f615d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargetx"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargetx) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargetx) · [English](EN-UO-Commands-17#entry-api-uo-lasttargetx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargetx) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargetx) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargetx) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargetx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargetx) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargetx) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargetx)

<a name="entry-api-uo-lasttargetx-uolasttargetx"></a>
## UO.LastTargetX

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-lasttargetx-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.LastTargetX();
```

마지막 대상을 선택했을 때 저장된 X 좌표를 읽어옵니다.

<a name="entry-api-uo-lasttargetx-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-lasttargetx-반환값"></a>
### 반환값

int은 화면 픽셀이 아닌 X의 저장된 좌표입니다. 지우기 전/후 또는 알 수 없는 물체에 대해 - 0; 실제 좌표 0도 허용됩니다. bool가 아닙니다. 지상/정적의 경우 LastTarget()=0에서도 작동합니다.

<a name="entry-api-uo-lasttargetx-동작"></a>
### 동작

- 매개변수가 없습니다. 조준경을 켜지 않으며, 새로운 대상을 선택하지 않으며, 공격하거나 패킷을 보내지 않습니다. LastTarget는 LastAttack 및 LastStatus와 다릅니다. 일반적인 선택 self는 마지막 대상을 대체하지 않습니다. 명시적인 ClientMarkChar로 변경할 수 있습니다.
- SetEntity에는 알려진 엔터티가 보존됩니다.X/Y; 컨테이너에 있는 항목의 경우 이는 내용의 좌표가 될 수 있습니다. SetLand/SetStatic 선택한 지점의 X/Y 세상을 구하세요. 이후에 개체를 이동/제거해도 저장된 좌표는 변경되지 않습니다. 현재 위치는 GetX/GetY(serial)를 사용하세요.
- Clear 및 World.Clear 클리어 녹음(스크립트가 저장될 때 포함). 명시적 설정의 알 수 없는 serial는 이전 X/Y를 상속하지 않으며 0가 됩니다. 이는 대상이 서버에 존재함을 보장하지 않습니다.
- 별도의 명령으로 serial 및 X/Y를 읽는 것은 원자적이지 않습니다. 대상 객체의 경우 LastTile는 네트워크 X/Y=65535를 저장합니다. 이는 저장된 개체 위치가 아닙니다. 접지/정적 LastTile(1)/(2) 읽기 선택 X/Y. 괄호가 없는 lasttarget는 변수로 재정의되지 않는 한 내장된 실시간 값입니다.
- World.Clear 호출 ClearWorldState: 활성 콜백, 저장된 대상 및 재생 패킷을 재설정합니다. 정상적인 재설정은 기록을 저장합니다. 내부 TargetLast는 저장된 패킷을 활성 서버 대상에만 보냅니다. 기록이 없거나 로컬 콜백의 경우 아무것도 보내지 않고 대상을 저장합니다. 활성 클라이언트 콜백은 취소로 null를 한 번 수신합니다. 응답이 비어 있으면 ClientTargetResponsePresent는 1가 됩니다. 완료된 선택은 다시 알림을 받지 않습니다.

<a name="entry-api-uo-lasttargetx-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-lasttargetx-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargetx-1-저장된-값-읽기---직접-스크립트"></a>
#### 1. 저장된 값 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 명령의 유일한 결과입니다. HEX는 ID, Convert를 표시합니다.ToString는 좌표입니다. 호출에서는 아무것도 선택되지 않습니다.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargetx-2-저장된-위치와-현재-위치-비교---스크립트-기능"></a>
#### 2. 저장된 위치와 현재 위치 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- id — 저장됨 serial. Exists는 GetX/GetY 이전에 객체가 있는지 확인합니다. 저장된 좌표와 현재 좌표가 다를 수 있습니다. serial=0를 사용하면 예제에서는 선택한 점을 인쇄하지만 0 자체에서는 해당 점이 선택되었음을 증명하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargetx-3-전체-도우미-readtargetvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 ReadTargetValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소/최대는 API 매개변수가 아닌 어시스턴트 결과의 허용 가능한 범위를 지정합니다. 어시스턴트는 완전히 정의되어 있습니다. -1는 자체적으로 범위를 벗어났다는 신호입니다. ID의 경우 검사에서는 범위 대신 최상위 비트를 포함하여 0이 아닌 모든 serial를 저장합니다.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargetx-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-lasttargetx-uolasttargetx--uolasttargetx"></a>
#### `UO.LastTargetX()` — `UO.LastTargetX()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetX`](KO-Runtime-Helpers-A#helper-a7aa0244cda16d72).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](KO-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargety"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargety) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargety) · [English](EN-UO-Commands-17#entry-api-uo-lasttargety) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargety) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargety) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargety) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargety) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargety) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargety) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargety)

<a name="entry-api-uo-lasttargety-uolasttargety"></a>
## UO.LastTargetY

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-lasttargety-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.LastTargetY();
```

마지막 대상을 선택했을 때 저장된 Y 좌표를 읽어옵니다.

<a name="entry-api-uo-lasttargety-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-lasttargety-반환값"></a>
### 반환값

int은 화면 픽셀이 아닌 Y의 저장된 좌표입니다. 지우기 전/후 또는 알 수 없는 물체에 대해 - 0; 실제 좌표 0도 허용됩니다. bool가 아닙니다. 지상/정적의 경우 LastTarget()=0에서도 작동합니다.

<a name="entry-api-uo-lasttargety-동작"></a>
### 동작

- 매개변수가 없습니다. 조준경을 켜지 않으며, 새로운 대상을 선택하지 않으며, 공격하거나 패킷을 보내지 않습니다. LastTarget는 LastAttack 및 LastStatus와 다릅니다. 일반적인 선택 self는 마지막 대상을 대체하지 않습니다. 명시적인 ClientMarkChar로 변경할 수 있습니다.
- SetEntity에는 알려진 엔터티가 보존됩니다.X/Y; 컨테이너에 있는 항목의 경우 이는 내용의 좌표가 될 수 있습니다. SetLand/SetStatic 선택한 지점의 X/Y 세상을 구하세요. 이후에 개체를 이동/제거해도 저장된 좌표는 변경되지 않습니다. 현재 위치는 GetX/GetY(serial)를 사용하세요.
- Clear 및 World.Clear 클리어 녹음(스크립트가 저장될 때 포함). 명시적 설정의 알 수 없는 serial는 이전 X/Y를 상속하지 않으며 0가 됩니다. 이는 대상이 서버에 존재함을 보장하지 않습니다.
- 별도의 명령으로 serial 및 X/Y를 읽는 것은 원자적이지 않습니다. 대상 객체의 경우 LastTile는 네트워크 X/Y=65535를 저장합니다. 이는 저장된 개체 위치가 아닙니다. 접지/정적 LastTile(1)/(2) 읽기 선택 X/Y. 괄호가 없는 lasttarget는 변수로 재정의되지 않는 한 내장된 실시간 값입니다.
- World.Clear 호출 ClearWorldState: 활성 콜백, 저장된 대상 및 재생 패킷을 재설정합니다. 정상적인 재설정은 기록을 저장합니다. 내부 TargetLast는 저장된 패킷을 활성 서버 대상에만 보냅니다. 기록이 없거나 로컬 콜백의 경우 아무것도 보내지 않고 대상을 저장합니다. 활성 클라이언트 콜백은 취소로 null를 한 번 수신합니다. 응답이 비어 있으면 ClientTargetResponsePresent는 1가 됩니다. 완료된 선택은 다시 알림을 받지 않습니다.

<a name="entry-api-uo-lasttargety-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-lasttargety-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargety-1-저장된-값-읽기---직접-스크립트"></a>
#### 1. 저장된 값 읽기 - 직접 스크립트

**매개변수와 실행 흐름:**

- value는 명령의 유일한 결과입니다. HEX는 ID, Convert를 표시합니다.ToString는 좌표입니다. 호출에서는 아무것도 선택되지 않습니다.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargety-2-저장된-위치와-현재-위치-비교---스크립트-기능"></a>
#### 2. 저장된 위치와 현재 위치 비교 - 스크립트 기능

**매개변수와 실행 흐름:**

- id — 저장됨 serial. Exists는 GetX/GetY 이전에 객체가 있는지 확인합니다. 저장된 좌표와 현재 좌표가 다를 수 있습니다. serial=0를 사용하면 예제에서는 선택한 점을 인쇄하지만 0 자체에서는 해당 점이 선택되었음을 증명하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargety-3-전체-도우미-readtargetvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 ReadTargetValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 최소/최대는 API 매개변수가 아닌 어시스턴트 결과의 허용 가능한 범위를 지정합니다. 어시스턴트는 완전히 정의되어 있습니다. -1는 자체적으로 범위를 벗어났다는 신호입니다. ID의 경우 검사에서는 범위 대신 최상위 비트를 포함하여 0이 아닌 모든 serial를 저장합니다.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargety-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-lasttargety-uolasttargety--uolasttargety"></a>
#### `UO.LastTargetY()` — `UO.LastTargetY()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetY`](KO-Runtime-Helpers-1#helper-15518b60f8a79430).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](KO-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttile"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttile) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttile) · [English](EN-UO-Commands-17#entry-api-uo-lasttile) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttile) · [Français](FR-UO-Commands-18#entry-api-uo-lasttile) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttile) · [Español](ES-UO-Commands-18#entry-api-uo-lasttile) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttile) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttile) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttile)

<a name="entry-api-uo-lasttile-uolasttile"></a>
## UO.LastTile

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-lasttile-c-시그니처"></a>
### C# 시그니처

```csharp
string UO.LastTile();
int UO.LastTile(object? index);
```

마지막으로 저장된 타일 대상을 읽습니다.

<a name="entry-api-uo-lasttile-매개변수"></a>
### 매개변수

- `index` - 선택사항 int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. 범위를 벗어났습니다. - 0. 인덱스가 없으면 전체 레코드의 행이 반환됩니다.

<a name="entry-api-uo-lasttile-반환값"></a>
### 반환값

인수 없음 string "graphic X Y Z" 십진수 필드 포함; 인덱스 포함 - 한 필드의 int. 누락/짧은 항목은 0으로 채워집니다.

<a name="entry-api-uo-lasttile-동작"></a>
### 동작

- NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 이 줄에는 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.
- 이 명령은 저장된 타일 대상만 읽습니다. 대상을 생성하거나 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")은 별도의 레코드 존재 확인을 사용합니다.

<a name="entry-api-uo-lasttile-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-lasttile-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttile-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 마지막으로 저장된 타일 대상을 읽습니다.

```csharp
UO.Print(UO.LastTile());
```

<a name="entry-api-uo-lasttile-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- NormalizeLastTile는 누락된 필드를 4개로 완성합니다. 이 줄에는 map/hue/serial가 포함되어 있지 않습니다. 0 값은 실제 graphic/좌표 또는 필드 없음을 의미할 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

<a name="entry-api-uo-lasttile-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 명령은 저장된 타일 대상만 읽습니다. 대상을 생성하거나 새 셀을 선택하지 않습니다. WaitTargetTile("lasttile")은 별도의 레코드 존재 확인을 사용합니다.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttile-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-lasttile-uolasttile--uolasttile"></a>
#### `UO.LastTile()` — `UO.LastTile()`

**매개변수:** 매개변수가 없습니다.

**결과:** `string` / `String`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](KO-Runtime-Helpers-E#helper-ef038c5ed03de882).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](KO-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](KO-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a name="entry-api-uo-lasttile-uolasttileindex--uolasttileany"></a>
#### `UO.LastTile(index)` — `UO.LastTile(Any)`

**매개변수:** `index` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](KO-Runtime-Helpers-A#helper-a1e741a1e7ef9294).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](KO-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int LastTile(InjectionValue index)

        {

            var i = NumberConversions.ToInt(index);

            if (i < 0 || i > 3)

                return 0;



            return NormalizeLastTile(bridge?.LastTile())[i];



        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-launch"></a>

[Українська](UO-Commands-22#entry-api-uo-launch) · [Русский](RU-UO-Commands-22#entry-api-uo-launch) · [English](EN-UO-Commands-17#entry-api-uo-launch) · [Deutsch](DE-UO-Commands-18#entry-api-uo-launch) · [Français](FR-UO-Commands-18#entry-api-uo-launch) · [Italiano](IT-UO-Commands-18#entry-api-uo-launch) · [Español](ES-UO-Commands-18#entry-api-uo-launch) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-launch) · [日本語](JA-UO-Commands-20#entry-api-uo-launch) · [한국어](KO-UO-Commands-18#entry-api-uo-launch)

<a name="entry-api-uo-launch-uolaunch"></a>
## UO.Launch

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-launch-c-시그니처"></a>
### C# 시그니처

```csharp
int UO.Launch(object? file);
int UO.Launch(object? file, object? parameters);
int UO.Launch(object? file, object? parameters, object? workingDirectory);
int UO.Launch(object? file, object? parameters, object? workingDirectory, object? hidden);
```

<a name="entry-api-uo-launch-매개변수"></a>
### 매개변수

- `file` — 프로그램 또는 문서의 필수 경로/이름입니다. 텍스트로 변환되면 바깥쪽 공백이 제거됩니다. 값이 비어 있으면 0 및 오류 메시지가 표시됩니다. 정확한 프로그램을 선택하려면 전체 경로를 사용하십시오. 파일 자체에 외부 따옴표를 추가할 필요가 없습니다.
- `workingDirectory` — 프로세스의 선택적 작업 폴더입니다. 누락된 부분이나 빈 줄이 있는 경우 현재 스크립트의 폴더를 가져옵니다. 런타임에 해당 폴더가 없으면 브리지는 클라이언트의 현재 작업 폴더를 사용합니다. 항상 게임 폴더나 EXE 클라이언트 폴더는 아닙니다.
- `hidden` — 선택적 부울 값, 기본값은 false입니다. true는 OS 셸을 통한 열기를 비활성화하고 콘솔 창 없이 실행을 요청합니다. 실행 파일이 필요합니다. false는 문서 연결을 허용합니다. GUI 프로그램 자체는 여전히 창을 표시할 수 있습니다.

<a name="entry-api-uo-launch-반환값"></a>
### 반환값

int: 1 (true) Process.Start가 프로세스 객체를 반환한 경우; 그렇지 않으면 0 (false). C#에서 결과 확인 == 1 또는 결과 != 0; int는 true와 직접 비교할 수 없습니다. 이는 PID, 종료 코드, 작업 완료 확인이 아닙니다. 예외가 발생하면 오류가 출력되고 0가 반환됩니다. 이미 실행 중인 프로그램을 통해 문서를 열 때 OS가 때때로 새 프로세스를 반환하지 않는 경우가 있습니다. 0 이 경우 문서가 열리지 않았음을 증명하지 않습니다.

<a name="entry-api-uo-launch-동작"></a>
### 동작

- 지정된 순서대로 1~4개 인수의 오버로드만 허용됩니다. 숨김을 지정하고 기본 작업 폴더를 그대로 두려면 빈 문자열을 세 번째 인수로 전달합니다. 파일/매개변수/workingDirectory를 텍스트로 변환할 때 파일의 존재 여부를 미리 확인하지 않습니다.
- 기본 폴더는 현재 실행 중인 스크립트에 따라 결정됩니다. Hidden=true을 사용하면 상대 프로그램 경로가 먼저 workingDirectory에 대해 확인됩니다. 부분적인 OS 이름 조회 및 연결은 시스템마다 다릅니다. 전체 경로는 모호성을 제거합니다. 작업 폴더나 프로그램을 사용할 수 없는 경우 시작이 실패할 수 있습니다.
- 외부 프로세스는 독립적으로 실행됩니다. Launch는 완료될 때까지 기다리지 않고, stdout/stderr을 읽지 않으며, 스크립트가 중지될 때 종료하지 않습니다. true 숨겨진 경우 실행 방법을 요청하는 것이지 모든 창을 볼 수 없게 보장하는 것은 아닙니다. Process 객체는 요청 후에 해제됩니다. 실행 중인 프로그램 자체는 계속 실행됩니다.

<a name="entry-api-uo-launch-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-launch-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Launch("loot-report.txt");
UO.Print("Launch: " + Convert.ToString(result));
```

<a name="entry-api-uo-launch-1-미리-만들어진-마이닝-보고서-열기---직접-스크립트"></a>
#### 1. 미리 만들어진 마이닝 보고서 열기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 기존 loot-report.txt를 스크립트 옆에 배치하세요. OS는 .txt에 할당된 애플리케이션을 사용하여 이를 엽니다. Main은 보고서 내용이나 읽었는지 확인하는 것이 아니라 Launch 요청의 결과를 반환합니다.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

<a name="entry-api-uo-launch-2-공백이-포함된-경로를-편집기에-전달---스크립트-기능"></a>
#### 2. 공백이 포함된 경로를 편집기에 전달 - 스크립트 기능

**매개변수와 실행 흐름:**

- 폴더와 보고서가 존재해야 합니다. 그것들을 당신의 것으로 교체하십시오. Chr(34)은 인수 내부에서 보고서의 전체 경로를 큰따옴표로 묶습니다. notepad.exe는 시스템에 액세스할 수 있어야 합니다. false는 일반 편집기 창을 활성화합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-launch-3-콘솔-창-없이-로컬-로그-목록-준비---스크립트-클래스"></a>
#### 3. 콘솔 창 없이 로컬 로그 목록 준비 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Windows 예제에서는 내장된 cmd.exe를 실행합니다. 스크립트 폴더에는 *.logs 목록이 포함된 log-files.txt가 생성되거나 덮어쓰여집니다. 빈 세 번째 인수는 스크립트 폴더를 저장하고, true는 콘솔을 숨깁니다. Main의 true은 실행만 의미합니다. 파일이 아직 준비되지 않았을 수 있으며 *.log가 없거나 유틸리티 오류가 발생해도 이미 얻은 결과 Launch는 변경되지 않습니다.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-launch-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-launch-uolaunchfile--uolaunchany"></a>
#### `UO.Launch(file)` — `UO.Launch(Any)`

**매개변수:** `file` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](KO-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](KO-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters--uolaunchanyany"></a>
#### `UO.Launch(file, parameters)` — `UO.Launch(Any,Any)`

**매개변수:** `file` (Any), `parameters` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](KO-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](KO-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory--uolaunchanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory)` — `UO.Launch(Any,Any,Any)`

**매개변수:** `file` (Any), `parameters` (Any), `workingDirectory` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](KO-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](KO-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory-hidden--uolaunchanyanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory, hidden)` — `UO.Launch(Any,Any,Any,Any)`

**매개변수:** `file` (Any), `parameters` (Any), `workingDirectory` (Any), `hidden` (Any)

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](KO-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](KO-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

호출 시 저장된 처리기 delegate를 실행합니다. 등록 메서드는 API를 구성할 때 이 delegate를 만듭니다.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-life"></a>

[Українська](UO-Commands-22#entry-api-uo-life) · [Русский](RU-UO-Commands-22#entry-api-uo-life) · [English](EN-UO-Commands-17#entry-api-uo-life) · [Deutsch](DE-UO-Commands-18#entry-api-uo-life) · [Français](FR-UO-Commands-18#entry-api-uo-life) · [Italiano](IT-UO-Commands-18#entry-api-uo-life) · [Español](ES-UO-Commands-18#entry-api-uo-life) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-life) · [日本語](JA-UO-Commands-20#entry-api-uo-life) · [한국어](KO-UO-Commands-18#entry-api-uo-life)

<a name="entry-api-uo-life-uolife"></a>
## UO.Life

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-life-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.Life();
```

로컬 모델에서 현재 상태를 읽습니다.

<a name="entry-api-uo-life-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="entry-api-uo-life-반환값"></a>
### 반환값

int는 bool나 백분율이 아닌 Hits 필드의 값입니다. 0는 실제 값이거나 누락된 데이터를 나타낼 수 있습니다. 최대값 0은 제수로 사용할 수 없습니다. 다른 사람의 mobile의 경우 의미가 알려지지 않았을 수 있습니다. HP/HitsMax에는 정확한 포인트 대신 상대적인 서버 규모가 포함될 수 있습니다. HP=0는 사망을 증명하지 않습니다. 이에 대한 Dead/IsDead이 있습니다.

<a name="entry-api-uo-life-동작"></a>
### 동작

- 이 명령은 상태를 열지 않으며 서버 업데이트를 요청하지 않습니다. 클라이언트는 이미 로드된 데이터만 읽습니다. 특성을 변경하지 않으며 패킷을 보내지 않습니다.
- 결과는 별도의 독서입니다. Exists와 다음 도전 사이에 세상이 바뀔 수도 있습니다. 여러 쿼리는 원자성 스냅샷을 형성하지 않습니다.
- 객체를 읽을 때 World.Get은 누락된 또는 IsDestroyed를 거부하고 결과는 0입니다. HP/HitsMax는 이러한 필드가 있는 항목을 포함하여 엔터티에서 읽습니다. Mana/Stamina - 모바일 전용입니다. 논쟁 없이 self을 읽으세요. 매개변수가 없는 동일한 이름의 변형이 반드시 ID를 포함한 변형을 가질 필요는 없습니다. 서명을 참조하세요.
- 인수 없이 읽으면 누락되거나 파괴된 플레이어에 대해 0도 반환됩니다. 이는 World.Get을 통한 형식뿐만 아니라 직접 Mana/Stamina 및 최대값에 적용됩니다. 현재 죽은 캐릭터는 값을 유지할 수 있습니다.

<a name="entry-api-uo-life-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-life-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.Life();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-life-1-캐릭터의-가치를-인쇄하세요---직접-스크립트"></a>
#### 1. 캐릭터의 가치를 인쇄하세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없는 호출은 self로 표시됩니다. 값은 하나의 숫자를 저장하고 변환합니다.ToString는 메시지용으로만 변환합니다.

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="entry-api-uo-life-2-확인-또는-계산-시-값-적용---스크립트-기능"></a>
#### 2. 확인 또는 계산 시 값 적용 - 스크립트 기능

**매개변수와 실행 흐름:**

- 이 필드에 적용된 임계값 또는 계산이 표시됩니다. 조건의 숫자는 서버 제한이 아닌 예시 설정입니다. 최대값으로 나누기 전에 양성 여부를 확인합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-life-3-전체-도우미-기능-readvalue---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 ReadValue - 스크립트 클래스

**매개변수와 실행 흐름:**

- 이 이름에는 ID 형식이 없습니다. ReadValue 매개변수가 없으면 self를 읽습니다. 두 호출은 UO.Wait(1000)로 구분됩니다. 두 개의 스냅샷을 비교하면 중간 변경 사항이 누락될 수 있습니다.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-life-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-life-uolife--uolife"></a>
#### `UO.Life()` — `UO.Life()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-A#helper-a186b54dc25a72ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](KO-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](KO-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-light"></a>

[Українська](UO-Commands-22#entry-api-uo-light) · [Русский](RU-UO-Commands-22#entry-api-uo-light) · [English](EN-UO-Commands-17#entry-api-uo-light) · [Deutsch](DE-UO-Commands-18#entry-api-uo-light) · [Français](FR-UO-Commands-18#entry-api-uo-light) · [Italiano](IT-UO-Commands-18#entry-api-uo-light) · [Español](ES-UO-Commands-18#entry-api-uo-light) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-light) · [日本語](JA-UO-Commands-20#entry-api-uo-light) · [한국어](KO-UO-Commands-18#entry-api-uo-light)

<a name="entry-api-uo-light-uolight"></a>
## UO.Light

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

<a name="entry-api-uo-light-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Light();
void UO.Light(object? value);
```

클라이언트의 전체 조명을 로컬로 설정합니다.

<a name="entry-api-uo-light-매개변수"></a>
### 매개변수

- `value` — 선택적 정수: 0..30, 이 범위로 제한됩니다. 인수 없는 형식은 0를 사용합니다. 이것은 읽기가 아니라 쓰기입니다.

<a name="entry-api-uo-light-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="entry-api-uo-light-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall과 Light.RealOverall에 byte의 제한된 값을 할당합니다.
- 다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 조명 서버 패키지가 값을 대체할 수 있습니다.

<a name="entry-api-uo-light-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="entry-api-uo-light-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="entry-api-uo-light-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 클라이언트의 전체 조명을 로컬로 설정합니다.

```csharp
UO.Light();
```

<a name="entry-api-uo-light-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 Arg(0)를 전달합니다. 여기서 누락된 인수는 0입니다. SetLight는 Light.Overall과 Light.RealOverall에 byte의 제한된 값을 할당합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="entry-api-uo-light-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 다른 플레이어의 조명을 변경하지 않으며 서버에 요청하지 않습니다. 다음 조명 서버 패키지가 값을 대체할 수 있습니다.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-light-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="entry-api-uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](KO-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="entry-api-uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](KO-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


