[Українська](API-UO-Connected) · [Русский](RU-API-UO-Connected) · [English](EN-API-UO-Connected) · [Deutsch](DE-API-UO-Connected) · [Français](FR-API-UO-Connected) · [Italiano](IT-API-UO-Connected) · [Español](ES-API-UO-Connected) · [繁體中文](ZH-TW-API-UO-Connected) · [日本語](JA-API-UO-Connected) · [한국어](KO-API-UO-Connected)

# UO.Connected

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.Connected();
```

현재 세션이 게임 세계에 있는지, 게임 연결이 열려 있는지 확인합니다. 캐릭터 행동 전이나 입장 대기 중에 사용하세요.

## 매개변수

매개변수가 없습니다.

## 반환값

int. 1 - 플레이어, 로드된 카드 및 활성 게임 소켓이 동시에 있습니다. 그렇지 않으면 0. 열린 클라이언트 창, 캐릭터 목록 또는 로그인 단계의 TCP 연결은 1를 의미하지 않습니다. 숫자 플래그 int: 1(조건 충족), 0(조건 충족되지 않음). 이는 숫자 플래그입니다. C#에서 결과를 확인하세요!= 0 또는 결과 == 0입니다. int와 true/false 및 if(결과)를 직접 비교하는 것은 허용되지 않습니다.

명령의 결과는 숫자 플래그입니다. 1는 충족된 조건을 의미하고, 0는 충족되지 않은 조건을 의미합니다. var result = command(...) 후에 (결과 != 0) 또는 (결과 == 0)인지 확인하세요. 한 번의 호출 결과를 저장합니다. 반복된 호출을 통해 해당 작업을 다시 수행하거나 이미 변경된 상태를 읽을 수 있습니다.

## 동작

- 매개변수가 없습니다: serial, type, 캐릭터 이름 및 IP는 전송할 수 없습니다. UO.Online(), UO.Connected(), UO.IsOnline()도 같은 것을 확인하세요. 이는 다른 관리자 프로필이 아닌 해당 세션 소유자의 상태입니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.
- UO.Wait에는 밀리초가 걸립니다. 연결이 끊어지면 자동 일시 중지하고 예제 실행을 수동으로 일시 중지합니다. 시간 초과 확인은 일시 중지가 제거된 후에만 계속됩니다. 이러한 명령은 일시 중지를 해제하지 않으며 자동 재연결을 활성화하지 않습니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. 게임 스킬을 오프라인으로 수행하지 마세요 - 직접 스크립트

**매개변수와 실행 흐름:**

- false는 0와 동일합니다. return은 Main을 UseSkill로 종료합니다. 스킬 이름인 UseSkill의 유일한 매개변수는 하이드입니다. 1를 사용하면 스크립트는 스킬 사용만을 요청합니다. 결과는 캐릭터와 서버의 상태에 따라 달라집니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. 연결이 없을 때 연결 요청 - 스크립트 기능

**매개변수와 실행 흐름:**

- 0과의 비교는 자동 재연결 설정이 아닌 현재 연결 상태를 확인합니다. 인수가 없는 Connect는 저장된 설정을 사용하고 로그인이 완료될 때까지 기다리지 않습니다. 이미 시작된 로그인 중에 명령을 반복해도 두 번째 세션이 생성되어서는 안 됩니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 시간 제한으로 세상이 준비될 때까지 기다리기 - 시나리오 수업

**매개변수와 실행 흐름:**

- WaitForWorld(timeoutMs)는 내장 명령이 아닌 완전히 표시된 사용자 정의 함수입니다. 5000 — 예산(밀리초), UO.Wait(50) — 확인 간격. 음수 값은 false를 제공합니다. 0 기성 세계만 허용됩니다. Timer는 초를 측정하므로 그 차이에 1000을 곱합니다. 자동 일시중지는 미리 꺼야 하며, 그렇지 않으면 기본 종료됩니다. 이 함수는 Connect를 호출하지 않으며 시간이 만료되어도 시작된 입력을 취소하지 않습니다.
- 이 명령은 로컬 상태만 읽습니다. 핑을 보내지 않고, 연결하지 않고, 일시 중지하지 않으며, 인터넷 가용성을 확인하지 않습니다. 읽은 후 연결이 변경될 수 있습니다. 1는 다음 작업의 성공을 보장하지 않습니다.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.Connected()` — `UO.Connected()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](KO-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
