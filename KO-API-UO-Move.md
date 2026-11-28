# UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-c-시그니처"></a>
## C# 시그니처

```csharp
int UO.Move();
```

클라이언트 지도에서 캐릭터의 현재 이동 상태를 읽습니다.

<a name="uo-move-매개변수"></a>
## 매개변수

매개변수가 없습니다.

<a name="uo-move-반환값"></a>
## 반환값

정수를 반환합니다. `1`은 다른 칸으로 이동 중임을 뜻합니다. `0`은 정지, 제자리 방향 전환 또는 경로 계산 대기를 뜻합니다.

스크립트 편집기에서 `UO.Move() == 1`과 `UO.Move() == true`는 같습니다. `UO.Move() == 0`과 `UO.Move() == false`도 같습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

<a name="uo-move-동작"></a>
## 동작

- 이 명령은 상태만 읽습니다. 결과가 0이 아니면 호환 타이머 TicksAnim가 업데이트됩니다. 마우스/키로 요청한 단계도 대기열에 남아 있는 동안 계산됩니다.
- 자동 경로를 중지하려면 MoverStop를 사용하세요. MoveOff 기타 키보드 단계를 제어합니다.

<a name="uo-move-독립-실행-c-스크립트"></a>
## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-move-간단한-예제"></a>
### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-상태-표시---직접-스크립트"></a>
### 1. 상태 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다.
- 0는 목표 달성을 증명하지 않습니다. 경로가 취소되었을 수 있습니다.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-제한적으로-정지-대기---스크립트-기능"></a>
### 2. 제한적으로 정지 대기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 100는 50ms 이상 대기하며 대략적인 한계는 5초로 설정됩니다.
- 이 확인을 수행한다고 해서 자체적으로 움직임이 시작되거나 중지되는 것은 아닙니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-활성-경로-중지---스크립트-클래스"></a>
### 3. 활성 경로 중지 - 스크립트 클래스

**매개변수와 실행 흐름:**

- Move()는 활동을 확인하고, MoverStop()는 경로를 제거합니다.
- 이미 전송된 패킷은 서버에서 계속 확인할 수 있습니다.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-move-명령-구현"></a>
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-move-uomove--uomove"></a>
### `UO.Move()` — `UO.Move()`

**매개변수:** 매개변수가 없습니다.

**결과:** `int` / `Integer`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.Move`](KO-Runtime-Helpers-1#helper-154b50b709d95991).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](KO-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](KO-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveoff"></a>
