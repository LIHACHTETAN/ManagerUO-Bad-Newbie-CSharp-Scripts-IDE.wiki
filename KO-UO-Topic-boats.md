[Українська](UO-Topic-boats) · [Русский](RU-UO-Topic-boats) · [English](EN-UO-Topic-boats) · [Deutsch](DE-UO-Topic-boats) · [Français](FR-UO-Topic-boats) · [Italiano](IT-UO-Topic-boats) · [Español](ES-UO-Topic-boats) · [繁體中文](ZH-TW-UO-Topic-boats) · [日本語](JA-UO-Topic-boats) · [한국어](KO-UO-Topic-boats)

# 보트

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

보트의 이동 및 정지를 제어합니다. 팀 가용성은 현재 보트와 서버에 따라 결정됩니다.

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| MoveBoat | [UO.MoveBoat](KO-UO-Topic-boats#uomoveboat-1) |
| StopBoat | [UO.StopBoat](KO-UO-Topic-boats#uostopboat-1) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 보트 제어

[UO.MoveBoat](KO-UO-Topic-boats#uomoveboat-1) · [UO.StopBoat](KO-UO-Topic-boats#uostopboat-1)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.MoveBoat

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-boats#uomoveboat-1)

```csharp
UO.MoveBoat(0, 1);
```

### UO.StopBoat

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-boats#uostopboat-1)

```csharp
UO.StopBoat();
```

## 전체 명령 참조

---

<a name="uo-moveboat"></a>
## UO.MoveBoat

[Українська](UO-Topic-boats#uomoveboat-1) · [Русский](RU-UO-Topic-boats#uomoveboat-1) · [English](EN-UO-Topic-boats#uomoveboat-1) · [Deutsch](DE-UO-Topic-boats#uomoveboat-1) · [Français](FR-UO-Topic-boats#uomoveboat-1) · [Italiano](IT-UO-Topic-boats#uomoveboat-1) · [Español](ES-UO-Topic-boats#uomoveboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uomoveboat-1) · [日本語](JA-UO-Topic-boats#uomoveboat-1) · [한국어](KO-UO-Topic-boats#uomoveboat-1)

<a name="uo-moveboat-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

보트의 방향과 속도를 요청합니다.

<a name="uo-moveboat-매개변수"></a>
### 매개변수

- `direction` - int, 낮은 3 비트는 방향을 설정합니다. 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` - int, 0..255로 제한되고 byte로 축소됩니다. 0—중지 요청. 셀/초 단위의 속도가 아닌 프로토콜 코드입니다.

<a name="uo-moveboat-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-moveboat-동작"></a>
### 동작

- Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(방향&7), 클램프(속도,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.
- 패스파인더를 통해 캐릭터를 이동하지 않고, 발걸음을 기다리지 않으며, 보트 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.

<a name="uo-moveboat-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-moveboat-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 보트의 방향과 속도를 요청합니다.

```csharp
UO.MoveBoat(0, 1);
```

<a name="uo-moveboat-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- Bridge.MoveBoat는 BoatMovingManager.MoveRequest((Direction)(방향&7), 클램프(속도,0,255))를 호출합니다. 현재 보트 및 제어 권한은 클라이언트/서버에 의해 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="uo-moveboat-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 패스파인더를 통해 캐릭터를 이동하지 않고, 발걸음을 기다리지 않으며, 보트 좌표를 반환하지 않습니다. 서버가 요청을 거부할 수 있습니다.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-moveboat-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**매개변수:** `direction` (Any), `speed` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](KO-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stopboat"></a>
## UO.StopBoat

[Українська](UO-Topic-boats#uostopboat-1) · [Русский](RU-UO-Topic-boats#uostopboat-1) · [English](EN-UO-Topic-boats#uostopboat-1) · [Deutsch](DE-UO-Topic-boats#uostopboat-1) · [Français](FR-UO-Topic-boats#uostopboat-1) · [Italiano](IT-UO-Topic-boats#uostopboat-1) · [Español](ES-UO-Topic-boats#uostopboat-1) · [繁體中文](ZH-TW-UO-Topic-boats#uostopboat-1) · [日本語](JA-UO-Topic-boats#uostopboat-1) · [한국어](KO-UO-Topic-boats#uostopboat-1)

<a name="uo-stopboat-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.StopBoat();
```

보트의 이동을 중지하도록 요청합니다.

<a name="uo-stopboat-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-stopboat-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-stopboat-동작"></a>
### 동작

- StopBoat는 Player.Direction(또는 플레이어가 없는 북쪽) 및 속도=0를 사용하여 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.
- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

<a name="uo-stopboat-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-stopboat-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.StopBoat");
UO.StopBoat();
```

<a name="uo-stopboat-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 보트의 이동을 중지하도록 요청합니다.

```csharp
UO.StopBoat();
```

<a name="uo-stopboat-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- StopBoat는 Player.Direction(또는 플레이어가 없는 북쪽) 및 속도=0를 사용하여 BoatMovingManager.MoveRequest를 호출합니다. 요청은 보트의 서버 위치를 반환하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.StopBoat();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stopboat-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 예제에서 UO.Wait는 스크립트 일시 중지만 지정합니다. 일시 중지가 끝났다고 해서 서버가 요청을 완료했음을 증명하는 것은 아닙니다.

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
        UO.StopBoat();
        UO.Wait(250);
        UO.Print(UO.GetX());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stopboat-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-stopboat-uostopboat--uostopboat"></a>
#### `UO.StopBoat()` — `UO.StopBoat()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e460f47bf939d01c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopBoat`](KO-Runtime-Helpers-3#helper-37051420ade6521c): `bridge.StopBoat()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "stopboat": bridge.StopBoat(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
