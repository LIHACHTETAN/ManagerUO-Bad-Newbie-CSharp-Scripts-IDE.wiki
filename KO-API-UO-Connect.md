[Українська](API-UO-Connect) · [Русский](RU-API-UO-Connect) · [English](EN-API-UO-Connect) · [Deutsch](DE-API-UO-Connect) · [Français](FR-API-UO-Connect) · [Italiano](IT-API-UO-Connect) · [Español](ES-API-UO-Connect) · [繁體中文](ZH-TW-API-UO-Connect) · [日本語](JA-API-UO-Connect) · [한국어](KO-API-UO-Connect)

# UO.Connect

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Connect();
```

현재 클라이언트 세션의 연결 또는 재연결을 요청합니다.

## 매개변수

매개변수가 없습니다.

## 반환값

void - 반환 값이 없습니다.

## 동작

- 관리자 세션에서 SessionControl.RequestConnect을 호출합니다. 독립 실행형 클라이언트에서는 활성/준비된 연결이 변경되지 않은 상태로 유지됩니다.
- GameScene의 경우 업데이트 중에 장면이 변경되지 않도록 저장된 재접속을 계획합니다. LoginScene는 현재 계정과 저장된 비밀번호를 사용하여 Reconnect를 켜고 자동 재연결이 꺼진 경우에도 기억된 샤드/캐릭터로 Connect를 호출합니다.
- 팀은 세상에 들어가기를 기다리고 있지 않습니다. 추가 작업에 연결이 필요한 경우 별도의 대기 후 UO.Connected를 확인하세요.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Connect");
UO.Connect();
```

### 1. 연결 - 직접 스크립트

**매개변수와 실행 흐름:**

- 호출은 연결을 시작하기만 합니다.

```csharp
UO.Connect();
```

### 2. 연결이 없을 때 연결 - 스크립트 기능

**매개변수와 실행 흐름:**

- 검증을 통해 재요청을 피할 수 있습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Connected())))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. 나중에 상태 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 1000ms를 기다린다고 해서 진입이 보장되는 것은 아닙니다. 출력에는 실제 현재 플래그가 표시됩니다.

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
        UO.Connect();
        await Delay(1000);
        UO.Print(Convert.ToString(UO.Connected()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

### `UO.Connect()` — `UO.Connect()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-683a7c75997f0e48).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConnectClient`](KO-Runtime-Helpers-0#helper-0b7b94537669ae8f): `bridge.ConnectClient()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
